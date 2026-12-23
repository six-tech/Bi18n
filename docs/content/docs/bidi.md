---
title: Text direction
description: Keep placeholders from reordering surrounding text in mixed left-to-right and right-to-left messages using BidiIsolation.Default and the u:dir option.
group: Messages
order: 50
---

When a Hebrew name sits inside an English sentence, or a number inside an Arabic one, the Unicode Bidirectional Algorithm can reorder adjacent punctuation and words. Bidi isolation wraps placeholders in invisible isolate characters so they cannot disturb surrounding text.

Isolation is **off by default** (`BidiIsolation.None`). Enable it on a `MessageFormatter` or `Translator`:

```blood
provide { bi18n.IdentityNormalizer, bi18n.NoCustomFunctions, bintl.GregorianCalendar } {
    let message: bi18n.Message = bi18n.Message.parse(r"{$name} has {$points :number} points")?
    let args: bi18n.Args = bi18n.Args.new().with_str("name", "שלום").with_i64("points", 5i64)

    let plain: bi18n.MessageFormatter = bi18n.MessageFormatter.new(bintl.parse_locale("en")?)
    assert plain.format(message, args).text == "שלום has 5 points"

    let isolated: bi18n.MessageFormatter = plain.with_bidi_isolation(.Default)
    assert isolated.format(message, args).text == "\u{2068}שלום\u{2069} has 5 points"
}
```

On a translator, call `tr.set_bidi_isolation(.Default)`. `Message.format` always uses `BidiIsolation.None`.

## What gets wrapped

With `BidiIsolation.Default`, wrapping depends on the value's direction and the message locale's script direction (`ar` and `he` are right-to-left):

| Value | In an LTR message | In an RTL message |
|---|---|---|
| Text (arguments, literals, `:string`): direction unknown | `U+2068` FSI ... `U+2069` PDI | FSI ... PDI |
| Number or date: formatted locale's direction | not wrapped | `U+2067` RLI ... PDI |
| Forced with `u:dir=ltr` or `u:dir=rtl` | LRI or RLI ... PDI | LRI or RLI ... PDI |

Fallbacks (`{$name}`) are never wrapped. Isolates are included in `Part.Value.text` when calling `format_to_parts`.

```blood
provide { bi18n.IdentityNormalizer, bi18n.NoCustomFunctions, bintl.GregorianCalendar } {
    let ar: bi18n.MessageFormatter = bi18n.MessageFormatter.new(bintl.parse_locale("ar")?)
        .with_bidi_isolation(.Default)
    let message: bi18n.Message = bi18n.Message.parse(r"{$n :number}")?
    assert ar.format(message, bi18n.Args.new().with_i64("n", 5i64)).text == "\u{2067}5\u{2069}"
}
```

## Choosing direction explicitly

The `u:dir` option on any function accepts `ltr`, `rtl`, `auto` (FSI), or `inherit` (default):

```blood
provide { bi18n.IdentityNormalizer, bi18n.NoCustomFunctions, bintl.GregorianCalendar } {
    let ar: bi18n.MessageFormatter = bi18n.MessageFormatter.new(bintl.parse_locale("ar")?)
        .with_bidi_isolation(.Default)
    let message: bi18n.Message = bi18n.Message.parse(r"{$phone :string u:dir=ltr}")?
    let text: str = ar.format(message, bi18n.Args.new().with_str("phone", "+385 1 234 5678")).text
    assert text == "\u{2066}+385 1 234 5678\u{2069}"
}
```

Invalid values report `FormatError.BadOption` and behave as `inherit`. `u:dir` is rejected on markup. When bidi isolation is `.None`, `u:dir` leaves output unchanged.

## Text direction in your UI

Isolation protects individual placeholders; it does not set the container direction. Ask [BIntl](https://six-tech.github.io/BIntl/) for the locale's writing direction:

```blood
assert bintl.direction(bintl.parse_locale("ar")?) == .Rtl
assert bintl.direction(bintl.parse_locale("hr")?).as_str() == "ltr"
```

Next: [Built-in functions](./functions.md).
