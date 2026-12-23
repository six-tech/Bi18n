---
title: Get started
description: Add bi18n and bintl to your Blood package, load a JSON resource per language, and format your first plural message through a Translator.
group: Start
order: 10
---

`bi18n` turns [Unicode MessageFormat 2](https://www.unicode.org/reports/tr35/tr35-messageFormat.html) (MF2) messages into text for the user's language. Reach for it when an app needs to say "1 item" and "3 items" properly in every language, show a price or date in the user's regional conventions, and fall back sensibly when a translation is missing.

## Workspace packages

The repository ships three pure-Blood packages with zero `unsafe`:

| Package | Path | Capabilities | Purpose |
|---|---|---|---|
| `bi18n` | `pkg/bi18n` | `caps: []` | Core MF2 parser, validator, formatter, 9 built-in functions, `Bundle`, `Translator`, and ergonomic helpers (`t`, `t0`, `args`) |
| `bi18n.nfc` | `pkg/bi18n_nfc` | `caps: []` | Opt-in Unicode UAX #15 NFC normalization (`layer UnicodeNfc: bi18n.Normalizer`) |
| `bi18n.check` | `pkg/bi18n_check` | `caps: [.Fs]` | Locale JSON catalog validator and deterministic typed Blood `t_*` wrapper codegen (depends on `toml`) |

## Install

Releases are git tags (`v0.1.2`). Add `bi18n` (and `bintl` if you construct `Locale`, `Number`, or `DateTime` directly) via the Blood CLI:

```bash
blood pkg add github:six-tech/Bi18n@v0.1.2 --path pkg/bi18n
blood pkg add github:six-tech/BIntl@v0.1.2 --path pkg/bintl
```

Or declare the dependencies in your `package.blood`:

```blood
Package {
    name: "my_app"
    version: "0.1.0"
    caps: []
    deps: [
        Dep { name: "bi18n", source: .Git { url: "https://github.com/six-tech/Bi18n.git", tag: "v0.1.2", path: "pkg/bi18n" } }
        Dep { name: "bintl", source: .Git { url: "https://github.com/six-tech/BIntl.git", tag: "v0.1.2", path: "pkg/bintl" } }
    ]
}
```

To enable full Unicode NFC equivalence for identifiers, argument names, variant keys, and `:string` selection, also add `bi18n.nfc` (`path: "pkg/bi18n_nfc"`). To validate locale JSON catalogs and emit typed `t_*` wrappers, add `bi18n.check` (`path: "pkg/bi18n_check"`).

:::warning Keep one bintl version
Numbers, dates, and locales are [BIntl](https://six-tech.github.io/BIntl/)'s types. Keep your `bintl` tag aligned with the tag declared in `pkg/bi18n/package.blood` (`v0.1.2`).
:::

The core `bi18n` and `bi18n.nfc` packages are strictly `caps: []` with no I/O, no async, and no UI framework dependencies.

## Services and `provide`

Bi18n uses Blood's effect/service system instead of global registries or feature flags:

- `service bi18n.Normalizer` defaults to `bi18n.IdentityNormalizer` (zero-cost no-op). Provide `bi18n_nfc.UnicodeNfc` when you need Unicode NFC equivalence.
- `service bi18n.CustomFunctions` defaults to `bi18n.NoCustomFunctions`. Provide your own `layer` to register custom `:ns:name` functions.
- `bintl.CalendarSystem` (for example `bintl.GregorianCalendar`) is needed whenever formatting messages that may evaluate `:date`, `:time`, or `:datetime`.

## A first translator

A `Bundle` holds one language's messages, a `Translator` picks the bundle for the user's locale, and `Args` carries the values a message formats.

```blood
namespace app

pub fn run() -> () needs { bi18n.Normalizer, bi18n.CustomFunctions, bintl.CalendarSystem } fails { bintl.IntlError, bi18n.LoadError } {
    let en: bi18n.Bundle = bi18n.Bundle.new(bintl.parse_locale("en")?)
    en.add_json(r#"{
      "greeting": "Hello, {$name}!",
      "cart": {
        "summary": ".input {$count :number} .match $count 0 {{Your cart is empty.}} one {{One item in your cart.}} * {{{$count} items in your cart.}}"
      }
    }"#)?

    let hr: bi18n.Bundle = bi18n.Bundle.new(bintl.parse_locale("hr")?)
    hr.add_json(r#"{
      "greeting": "Bok, {$name}!",
      "cart": {
        "summary": ".input {$count :number} .match $count 0 {{Košarica je prazna.}} one {{{$count} artikl u košarici.}} few {{{$count} artikla u košarici.}} * {{{$count} artikala u košarici.}}"
      }
    }"#)?

    let tr: bi18n.Translator = bi18n.Translator.new(bintl.parse_locale("en")?)
    tr.add_bundle(en)
    tr.add_bundle(hr)

    let a: bi18n.Args = bi18n.Args.new().with_str("name", "Ana").with_i64("count", 3i64)
    assert tr.format("greeting", a) == "Hello, Ana!"
    assert tr.format("cart.summary", a) == "3 items in your cart."

    tr.set_locale(bintl.parse_locale("hr-HR")?)
    assert tr.format("greeting", a) == "Bok, Ana!"
    assert tr.format("cart.summary", a) == "3 artikla u košarici."
}

pub fn main() -> () fails { bintl.IntlError, bi18n.LoadError } {
    provide { bi18n.IdentityNormalizer, bi18n.NoCustomFunctions, bintl.GregorianCalendar } {
        run()?
    }
}
```

What happened:

- `add_json` read a JSON object via `std.json.Cursor`. The nested key `cart` / `summary` became the id `cart.summary`.
- The `cart.summary` message is a *matcher*: `.input` says `$count` is a number, and `.match` picks the matching variant. `0` matches zero, `one` and `few` are CLDR plural categories, and `*` catches the rest. Croatian has a `few` form; English does not.
- `set_locale(bintl.parse_locale("hr-HR")?)` made the translator select the `hr` bundle first. There is no `hr-HR` bundle and none is needed: lookup walks from the user's locale to the closest bundle you registered.
- `format` always returns a `str`. Missing messages display their id (or `""` with `MissingMessage.Empty`), and failing placeholders display a fallback like `{$count}`. [Errors and fallbacks](./errors.md) covers inspecting typed diagnostics.

## How the pieces fit

```mermaid
flowchart TB
  json["JSON resources"] --> bundle["Bundle: one locale's messages"]
  bundle --> translator["Translator: user locale, fallbacks, default"]
  args["Args: names and values"] --> translator
  translator --> formatter["MessageFormatter: built-ins, CustomFunctions, bidi isolation"]
  formatter --> intl["bintl: plurals, numbers, dates"]
  formatter --> out["str, or Vec&lt;Part&gt; for markup"]
```

You can use any layer alone. `Message.parse(source)?.format(locale, args)` formats a single message with no bundles, `MessageFormatter` adds bidi isolation and error reporting, `Translator` manages lookup across languages, and `provide` selects `Normalizer` and `CustomFunctions`.

## Where to go from here

| You want to | Read |
|---|---|
| Write messages | [Message syntax](./message-syntax.md), [Selecting variants](./matching.md) |
| Format numbers, money, dates | [Built-in functions](./functions.md) |
| Organize translations per language | [Bundles and JSON](./bundles.md), [The Translator](./translator.md) |
| Validate catalogs & generate typed helpers | [Helpers and codegen](./macros.md) |
| Render `{#b}bold{/b}` or links | [Markup and parts](./markup-and-parts.md) |
| Look up a recipe | [Cookbook](./cookbook.md) |

Next: [Message syntax](./message-syntax.md) for the language messages are written in, or [The Translator](./translator.md) for the lookup rules.
