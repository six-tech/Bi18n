---
title: Bi18n
description: Translations for Blood apps with Unicode MessageFormat 2 messages - plurals, numbers, currencies, dates, JSON bundles, locale fallback, opt-in NFC normalization, and catalog codegen - pure Blood with zero unsafe.
eyebrow: Translations for Blood
headline: MessageFormat 2 messages, formatted in pure Blood.
lede: >-
  bi18n parses and formats Unicode MessageFormat 2 messages, loads them from JSON resources, and
  finds the right bundle for the user's locale and its fallbacks. Plurals, numbers, money, and dates
  come from BIntl's embedded CLDR data with zero unsafe and no UI framework dependency.
install: |-
  blood pkg add github:six-tech/Bi18n@v0.1.2 --path pkg/bi18n
  blood pkg add github:six-tech/BIntl@v0.1.2 --path pkg/bintl
facts:
  - { label: Messages, value: "Unicode MessageFormat 2" }
  - { label: Conformance, value: "462/462 WG cases pass" }
  - { label: Capabilities, value: "caps: [] (pure core)" }
  - { label: Safety, value: "zero unsafe" }
  - { label: Addons, value: "bi18n.nfc · bi18n.check" }
  - { label: Locale data, value: "CLDR via BIntl" }
heroTitle: main.blood
heroLang: blood
heroCode: |
  namespace app

  pub fn main() -> () needs { std.sys.Stdio } fails { bintl.IntlError, bi18n.LoadError } {
      provide { bi18n.IdentityNormalizer, bi18n.NoCustomFunctions, bintl.GregorianCalendar } {
          let hr: bi18n.Bundle = bi18n.Bundle.new(bintl.parse_locale("hr")?)
          hr.add_json(r#"{ "cart": { "summary":
            ".input {$count :number} .match $count 0 {{Košarica je prazna.}} one {{{$count} artikl.}} few {{{$count} artikla.}} * {{{$count} artikala.}}"
          } }"#)?

          let tr: bi18n.Translator = bi18n.Translator.new(bintl.parse_locale("en")?)
          tr.add_bundle(hr)
          tr.set_locale(bintl.parse_locale("hr-HR")?)

          for count in [0i64, 1i64, 3i64, 5i64] {
              let args: bi18n.Args = bi18n.Args.new().with_i64("count", count)
              std.sys.Stdio.println(tr.format("cart.summary", args))
          }
      }
  }
features:
  - title: The whole of MessageFormat 2
    text: Simple and complex messages, .input and .local declarations, matchers with any number of selectors, markup, fallbacks, and bidi isolation, checked against the data model when parsed.
    link: ./docs/message-syntax.md
  - title: Plurals for every CLDR language
    text: Cardinal and ordinal categories, exact numbers, and text keys pick the variant, so Croatian gets its few form and Arabic its six. The category reads the digits actually shown.
    link: ./docs/matching.md
  - title: Numbers, money, and dates in the user's style
    text: ":number, :integer, :percent, :currency, :offset, :date, :time, and :datetime with their options, plus -u-hc-h23 clock, -u-nu- digits, and calendar preferences."
    link: ./docs/functions.md
  - title: JSON bundles and a lookup chain
    text: Nested JSON creates dotted ids like cart.summary. A Translator walks from the user's locale through region parents and fallback locales to the default, formatting values in the matching language.
    link: ./docs/translator.md
  - title: Effect-based extensibility
    text: Plug in Unicode NFC with bi18n.nfc (layer UnicodeNfc) and custom MF2 functions via service CustomFunctions with closed ResolvedValue variants—zero heap closures or dynamic casts.
    link: ./docs/custom-functions.md
  - title: Catalog validation and typed codegen
    text: bi18n.check validates locale JSON catalogs against a default locale with typo suggestions and emits deterministic typed Blood t_* wrapper functions.
    link: ./docs/macros.md
next:
  - { title: Get started, text: "Add the package and format your first plural message.", link: ./docs/getting-started.md }
  - { title: Message syntax, text: "Placeholders, declarations, and the parse errors you can get.", link: ./docs/message-syntax.md }
  - { title: The Translator, text: "How a message is found and which locale formats it.", link: ./docs/translator.md }
  - { title: Cookbook, text: "Loading translations, checking catalogs, and sharing a translator.", link: ./docs/cookbook.md }
---

## Pick the plural form for the language

A matcher lists variants by key. `0` is an exact number, `one` and `few` are the language's plural categories, and `*` is the fallback every matcher needs.

```blood
provide { bi18n.IdentityNormalizer, bi18n.NoCustomFunctions, bintl.GregorianCalendar } {
    let message: bi18n.Message = bi18n.Message.parse(
        ".input {$$count :number}\n.match $$count\n0   {{Your cart is empty.}}\none {{One item in your cart.}}\n*   {{{$$count} items in your cart.}}",
    )?
    let en: bintl.Locale = bintl.parse_locale("en")?
    assert message.format(en, bi18n.Args.new().with_i64("count", 1200i64)) == "1,200 items in your cart."
}
```

See [Selecting variants](./docs/matching.md) for ordinals, text keys, and several selectors.

## Format in the user's locale and preferences

The locale carries the user's territory and Unicode extensions. A `de-CH` user sees Swiss separators in a `de` message, and `-u-hc-h23` turns every time into a 24-hour clock.

```blood
provide { bi18n.IdentityNormalizer, bi18n.NoCustomFunctions, bintl.GregorianCalendar } {
    let tr: bi18n.Translator = bi18n.Translator.new(bintl.parse_locale("en")?)
    let en: bi18n.Bundle = bi18n.Bundle.new(bintl.parse_locale("en")?)
    en.add_json(r#"{ "at": "At {$t :time}." }"#)?
    let de: bi18n.Bundle = bi18n.Bundle.new(bintl.parse_locale("de")?)
    de.add_json(r#"{ "price": "{$p :number}" }"#)?
    tr.add_bundle(en)
    tr.add_bundle(de)

    tr.set_locale(bintl.parse_locale("de-CH")?)
    assert tr.format("price", bi18n.Args.new().with_f64("p", 1234.5)) == "1'234.5"

    tr.set_locale(bintl.parse_locale("en-US-u-hc-h23")?)
    let at: bi18n.Args = bi18n.Args.new().with_datetime("t", bintl.DateTime.new(2026i32, 10u8, 27u8, 15u8, 45u8, 0u8)?)
    assert tr.format("at", at) == "At 15:45."
}
```

See [The Translator](./docs/translator.md) for the lookup chain and [Dates and times](./docs/dates-and-times.md).

## Render markup without string surgery

Translators put `{#link}` where the link belongs in their language. `format_to_parts` gives you the pieces, with markup options resolved.

```blood
provide { bi18n.IdentityNormalizer, bi18n.NoCustomFunctions, bintl.GregorianCalendar } {
    let en: bi18n.Bundle = bi18n.Bundle.new(bintl.parse_locale("en")?)
    en.add("terms", r"Read the {#link href=$url}terms{/link} first.")?
    let tr: bi18n.Translator = bi18n.Translator.new(bintl.parse_locale("en")?)
    tr.add_bundle(en)

    let a: bi18n.Args = bi18n.Args.new().with_str("url", "https://example.com/terms")
    let .Some(formatted) = tr.format_to_parts("terms", a) else { return () }
    assert formatted.text.len() == 5u64
    // [Text("Read the "), Markup { kind: .Open, name: "link", options: [("href", ..)] },
    //  Text("terms"), Markup { kind: .Close, name: "link", options: [] }, Text(" first.")]
}
```

See [Markup and parts](./docs/markup-and-parts.md) for a renderer.

## Errors that stay on screen

Formatting never panics and never returns nothing. What cannot be resolved shows as a fallback, and typed errors come back next to the text.

```blood
provide { bi18n.IdentityNormalizer, bi18n.NoCustomFunctions, bintl.GregorianCalendar } {
    let message: bi18n.Message = bi18n.Message.parse(r"Hello {$name}, you have {$n :number} messages.")?
    let formatter: bi18n.MessageFormatter = bi18n.MessageFormatter.new(bintl.parse_locale("en")?)
    let formatted: bi18n.Formatted<str> = formatter.format(message, bi18n.Args.new().with_str("n", "many"))

    assert formatted.text == r"Hello {$name}, you have {$n} messages."
    assert formatted.errors[0u64] == .UnresolvedVariable("name")
}
```

See [Errors and fallbacks](./docs/errors.md).

## Add your own function with a Blood service layer

Custom functions implement `service bi18n.CustomFunctions` and return a closed `bi18n.ResolvedValue` variant (`Custom(CustomValue)`), provided lexically with `provide`.

```blood
layer ShoutFunctions: bi18n.CustomFunctions {
    pub fn call(
        name: str,
        mut ctx: bi18n.FunctionContext,
        operand: Option<bi18n.Value>,
        options: bi18n.Options,
    ) -> Option<bi18n.ResolvedValue> fails { bi18n.FunctionError } {
        if name != "my:shout" {
            return .None
        }
        let .Some(.String(text)) = operand else { fail .BadOperand("expected text") }
        let mark: str = options.raw_text("mark") ?? ""
        let combined: str = "$text$mark"
        let out: std.bytes.Bytes = std.bytes.Bytes.new()
        let pos: u64 = 0u64
        while pos < combined.len() {
            let d: std.text.Decoded = std.text.decode_char(combined, pos)
            out.push_scalar(std.text.upper_char(d.c))
            pos += d.len
        }
        let upper: str = out.into_str() catch { std.Malformed { .. } => combined }
        .Some(.Custom(bi18n.CustomValue.new("shout", upper)))
    }

    pub fn format_custom(val: bi18n.CustomValue) -> str fails { bi18n.FunctionError } {
        if val.tag == "shout" { return val.payload.clone() }
        fail .Failed("unknown custom value")
    }

    pub fn select_custom(val: bi18n.CustomValue, keys: [str]) -> Option<Vec<u64>> {
        .None
    }
}

provide { bi18n.IdentityNormalizer, ShoutFunctions, bintl.GregorianCalendar } {
    let fmt: bi18n.MessageFormatter = bi18n.MessageFormatter.new(bintl.parse_locale("en")?)
    let msg: bi18n.Message = bi18n.Message.parse(r"Welcome, {$name :my:shout}!")?
    assert fmt.format(msg, bi18n.Args.new().with_str("name", "ana")).text == "Welcome, ANA!"
}
```

See [Custom functions](./docs/custom-functions.md).
