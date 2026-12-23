---
title: The Translator
description: How Translator locates a message - the lookup chain from user locale through territory parents and fallback locales to default - which locale formats values, user preferences, and missing messages.
group: Translating
order: 100
---

A `Translator` holds your bundles, the active user locale, optional intermediate fallback locales, and a default locale. `format(id, args)` selects the first matching bundle in the lookup chain and formats the message. Switch languages at runtime with `set_locale`.

```blood
provide { bi18n.IdentityNormalizer, bi18n.NoCustomFunctions, bintl.GregorianCalendar } {
    let en: bi18n.Bundle = bi18n.Bundle.new(bintl.parse_locale("en")?)
    en.add_json(r#"{ "hello": "Hello", "bye": "Goodbye" }"#)?
    let de: bi18n.Bundle = bi18n.Bundle.new(bintl.parse_locale("de")?)
    de.add_json(r#"{ "hello": "Hallo" }"#)?
    let de_at: bi18n.Bundle = bi18n.Bundle.new(bintl.parse_locale("de-AT")?)
    de_at.add_json(r#"{ "hello": "Servus" }"#)?

    let tr: bi18n.Translator = bi18n.Translator.new(bintl.parse_locale("en")?)
    tr.add_bundle(en)
    tr.add_bundle(de)
    tr.add_bundle(de_at)

    tr.set_locale(bintl.parse_locale("de-AT")?)
    assert tr.format("hello", bi18n.Args.new()) == "Servus"

    tr.set_locale(bintl.parse_locale("de-CH")?)
    assert tr.format("hello", bi18n.Args.new()) == "Hallo"
    assert tr.format("bye", bi18n.Args.new()) == "Goodbye"
}
```

`Translator.new(default_locale)` sets both the default and the initial active locale. Adding a bundle for an existing locale merges its entries (overwriting colliding ids). The lookup chain is recomputed automatically on every `add_bundle`, `set_locale`, and `set_fallbacks`.

## The lookup chain

When resolving a message id, `Translator` checks bundles in this order:

```mermaid
flowchart TB
  user["The user's locale: closest bundle"] --> parents["Parent bundles without territory: de-AT, then de"]
  parents --> fallbacks["Each fallback locale, the same way"]
  fallbacks --> default["The default locale, the same way"]
  default --> missing["No bundle: the id, or empty text"]
```

"Closest bundle" uses [`bintl.negotiate`](https://six-tech.github.io/BIntl/), following CLDR fallback rules (`de-CH` -> `de`, `zh-CN` -> `zh-Hans`). If the matched bundle carries a `territory` and a bundle without that `territory` is also registered, the parent bundle follows immediately (`de-AT`, then `de`). With bundles `en`, `de`, `de-AT`, `pt-BR`, `pt`, and `zh-Hans` (default `en`):

| User's locale | Lookup chain |
|---|---|
| `de-AT` | `de-AT`, `de`, `en` |
| `de-CH` | `de`, `en` |
| `pt-BR` | `pt-BR`, `pt`, `en` |
| `pt-PT` | `pt`, `en` |
| `zh-CN` | `zh-Hans`, `en` |
| `zh-TW` | `en` (different script) |
| `fr` | `en` |

```blood
provide { bi18n.IdentityNormalizer } {
    let tr: bi18n.Translator = bi18n.Translator.new(bintl.parse_locale("en")?)
    for tag in ["en", "de", "de-AT"] {
        tr.add_bundle(bi18n.Bundle.new(bintl.parse_locale(tag)?))
    }
    tr.set_locale(bintl.parse_locale("de-AT")?)

    let chain: Vec<bintl.Locale> = tr.lookup_chain()
    assert chain.len() == 3u64
    assert chain[0u64].to_str() == "de-AT"
    assert chain[1u64].to_str() == "de"
    assert chain[2u64].to_str() == "en"
}
```

### Fallback locales

`set_fallbacks` inserts intermediate locales between the user's locale and the default (for example, Catalan falling back to Spanish before English):

```blood
provide { bi18n.IdentityNormalizer, bi18n.NoCustomFunctions, bintl.GregorianCalendar } {
    let tr: bi18n.Translator = bi18n.Translator.new(bintl.parse_locale("en")?)
    let en: bi18n.Bundle = bi18n.Bundle.new(bintl.parse_locale("en")?)
    en.add_json(r#"{ "hi": "Hi" }"#)?
    let es: bi18n.Bundle = bi18n.Bundle.new(bintl.parse_locale("es")?)
    es.add_json(r#"{ "hi": "Hola" }"#)?
    tr.add_bundle(en)
    tr.add_bundle(es)

    tr.set_fallbacks([bintl.parse_locale("es")?])
    tr.set_locale(bintl.parse_locale("ca")?)
    assert tr.format("hi", bi18n.Args.new()) == "Hola"
}
```

## Which locale formats values

- If the matched bundle has the same `language` as the user's locale, the **user's full locale** formats numbers, dates, and plurals (`de` message for `de-CH` formats `1234.5` as `1'234.5`).
- Otherwise, the **bundle's locale** is used with the user's `-u-` preferences copied over (an English fallback message for an `it-u-nu-arab` user keeps English separators with Arabic-Indic digits).

```blood
provide { bi18n.IdentityNormalizer, bi18n.NoCustomFunctions, bintl.GregorianCalendar } {
    let tr: bi18n.Translator = bi18n.Translator.new(bintl.parse_locale("en")?)
    for tag in ["en", "de"] {
        let b: bi18n.Bundle = bi18n.Bundle.new(bintl.parse_locale(tag)?)
        b.add_json(r#"{ "price": "{$p :number}" }"#)?
        tr.add_bundle(b)
    }
    let a: bi18n.Args = bi18n.Args.new().with_f64("p", 1234.5)

    tr.set_locale(bintl.parse_locale("de-CH")?)
    assert tr.format("price", a) == "1'234.5"

    tr.set_locale(bintl.parse_locale("it-u-nu-arab")?)
    assert tr.format("price", a) == "١,٢٣٤.٥"
}
```

## User preferences

Unicode `-u-` extensions on the locale tag travel through fallback resolution and apply to numbers and dates:

| Extension | Effect | Example |
|---|---|---|
| `-u-hc-h23` | 24-hour clock (`h11`, `h12`, `h23`, `h24`) | `en-US-u-hc-h23` |
| `-u-nu-arab` | Arabic-Indic digits (any CLDR numbering system) | `it-u-nu-arab` |
| `-u-ca-buddhist` | Buddhist calendar | `en-u-ca-buddhist` |

`bintl.parse_locale` accepts both BCP 47 tags and POSIX forms such as `pt_BR.UTF-8` (`pt-BR`). `bi18n` reads no OS environment variables.

## Missing messages

When no bundle in the chain contains `id`, `format` returns `id` by default (`MissingMessage.Id`). Switch to empty output with `tr.set_missing_message(.Empty)`:

```blood
provide { bi18n.IdentityNormalizer, bi18n.NoCustomFunctions, bintl.GregorianCalendar } {
    let tr: bi18n.Translator = bi18n.Translator.new(bintl.parse_locale("en")?)
    assert tr.format("cart.title", bi18n.Args.new()) == "cart.title"

    tr.set_missing_message(.Empty)
    assert tr.format("cart.title", bi18n.Args.new()) == ""
    assert !tr.contains("cart.title")
    assert (try tr.try_format("cart.title", bi18n.Args.new())) == .Err(.Missing("cart.title"))
}
```

## Settings and inspection

| Method | Purpose |
|---|---|
| `set_bidi_isolation(BidiIsolation)` | Controls placeholder bidi isolation ([Text direction](./bidi.md)). |
| `set_missing_message(MissingMessage)` | Sets `.Id` or `.Empty` for missing messages. |
| `set_fallbacks(move Vec<bintl.Locale>)` | Sets intermediate fallback locales. |
| `available_locales()`, `bundles()` | Registered locales and bundles in insertion order. |
| `locale()`, `default_locale()` | Active user locale and default locale. |
| `lookup_chain()` | Active bundle locales in resolution order. |

Custom functions and Unicode normalization are supplied lexically via `provide { bi18n_nfc.UnicodeNfc, MyFunctions, bintl.GregorianCalendar }` rather than stored inside `Translator`.

Next: [Helpers and codegen](./macros.md), or [Arguments and values](./arguments.md).
