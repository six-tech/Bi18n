---
title: Built-in functions
description: "The nine built-in functions (:string, :number, :integer, :offset, :percent, :currency, :date, :time, and :datetime), operand rules, composition, and u: options."
group: Functions
order: 60
---

A function transforms an operand into formatted text and, optionally, variant selection preferences. Write it after the operand in a placeholder: `{$count :number}`, `{$when :date style=long}`. `bi18n` dispatches nine built-in functions directly through `enum BuiltinFunction` with zero heap closures.

```blood
provide { bi18n.IdentityNormalizer, bi18n.NoCustomFunctions, bintl.GregorianCalendar } {
    let message: bi18n.Message = bi18n.Message.parse(r"{$count} {$count :integer} {$ratio :percent} {$text :number}")?
    let args: bi18n.Args = bi18n.Args.new()
        .with_f64("count", 2.6)
        .with_f64("ratio", 0.256)
        .with_str("text", "1e3")
    assert message.format(bintl.parse_locale("en")?, args) == "2.6 3 26% 1,000"
}
```

| Function | Operand | Formats | Selects |
|---|---|---|---|
| `:string` | Any value except a date | The value as unlocalized text. | Equal text. |
| `:number` | Number or numeric text | A decimal number, percent, or currency via `style`. [Numbers and money](./numbers.md) | Plural, ordinal, or exact. |
| `:integer` | Same as `:number` | Rounded to a whole number. | Same as `:number`, on the rounded value. |
| `:offset` | Same as `:number` | Number plus `add` or minus `subtract` (exact decimal arithmetic). | Same as `:number`. |
| `:percent` | Same as `:number` | Fraction as a percentage (`0.256` -> `26%`). | Same as `:number`. |
| `:currency` | Same as `:number` | Money amount for `currency`. | Nothing. |
| `:date` | Date or ISO 8601 local text | A date. [Dates and times](./dates-and-times.md) | Nothing. |
| `:time` | Date/time or ISO 8601 local text | A time of day. | Nothing. |
| `:datetime` | Same as `:time` | A date, a time, or both. | Nothing. |

MF2 standardizes `:string`, `:number`, and `:integer`; the remaining six follow the specification's draft function definitions.

## Which function to pick

| You want | Use |
|---|---|
| A number in locale separators | `{$n}` or `{$n :number}` |
| Fixed or capped fraction digits | `:number minimumFractionDigits=N`, `maximumFractionDigits=N` |
| A rounded whole number | `:integer` |
| A fraction as a percentage | `:percent` |
| Money | `:currency currency=EUR` |
| "N and M others" arithmetic | `:offset add=1`, `subtract=1` |
| A date (or date and time) | `:date` / `:datetime` |
| A time of day | `:time` |
| Select by exact text | `.input {$x :string}` then `.match $x` |
| Format one placeholder in another locale | `u:locale=en` on any function |

## Accepted operands

| Operand | `:number` family | `:date` family | `:string` |
|---|---|---|---|
| `Value.Number` | Formats it. | `BadOperand`. | Plain unlocalized digits. |
| `Value.String` | Valid JSON number literal (`42`, `-1.5`, `1e3`); else `BadOperand`. | ISO 8601 local date or date-time; else `BadOperand`. | Used as-is. |
| `Value.DateTime` | `BadOperand`. | Formats it. | `BadOperand`. |
| `Value.Resolved` | Continues if `.Number` or `.Text`. | Continues if `.DateTime` or `.Text`. | Calls `ResolvedValue.format()`. |
| None (`{:number}`) | `BadOperand`. | `BadOperand`. | `BadOperand`. |

Number text is strict: no leading `+` or `.`, no spaces, no `0x`, no `_`.

### Bare placeholders

A placeholder without a function (`{$value}`) formats according to the runtime `Value` variant: `.Number` uses `:number` defaults, `.DateTime` uses `:datetime` defaults, and `.String` renders verbatim.

## Options

Options follow the function name as `name=value` (literal or variable). Unknown options are ignored without error.

| Failure | Result |
|---|---|
| Invalid value for a known option (`useGrouping=nope`) | `BadOption` error; option ignored, value still formats. |
| Unusable operand | `BadOperand` error; placeholder renders fallback. |
| Conflicting options (`minimumFractionDigits=3 maximumFractionDigits=1`) | `Function` error; placeholder renders fallback. |

`select` must always be a **literal** (`select=ordinal`, never `select=$mode`).

## Composition

Declared variables retain their resolved options so subsequent functions build on them:

```blood
provide { bi18n.IdentityNormalizer, bi18n.NoCustomFunctions, bintl.GregorianCalendar } {
    let message: bi18n.Message = bi18n.Message.parse(
        ".input {$$price :number minimumFractionDigits=2}\n.local $$next = {$$price :offset add=1}\n{{{$$price} then {$$next}}}",
    )?
    let args: bi18n.Args = bi18n.Args.new().with_i64("price", 3i64)
    assert message.format(bintl.parse_locale("en")?, args) == "3.00 then 4.00"
}
```

`:offset` preserves `minimumFractionDigits=2`, so `$next` formats as `4.00`. Composition works within the number family and within the date family; mixing them produces `BadOperand`.

## The `u:` options

Every function accepts the reserved `u:` options:

| Option | Effect |
|---|---|
| `u:locale=tag` | Overrides the formatting locale for this placeholder. Invalid tags report `BadOption` and keep the message locale. |
| `u:dir=ltr\|rtl\|auto\|inherit` | Overrides the value's writing direction for [bidi isolation](./bidi.md). |
| `u:id=name` | Accepted for compatibility and ignored. |

```blood
provide { bi18n.IdentityNormalizer, bi18n.NoCustomFunctions, bintl.GregorianCalendar } {
    let message: bi18n.Message = bi18n.Message.parse(r"{$n :number} / {$n :number u:locale=en}")?
    let args: bi18n.Args = bi18n.Args.new().with_f64("n", 1234.5)
    assert message.format(bintl.parse_locale("de")?, args) == "1.234,5 / 1,234.5"
}
```

## `:string`

`:string` selects by equal text (Unicode NFC when `bi18n_nfc.UnicodeNfc` is provided). As a formatter, numbers keep plain digits (`1234.5`, not `1,234.5`), which is useful for IDs and years. Calling `:string` without an operand or with a date reports `BadOperand`.

## Unknown functions

If a function name is not one of the nine built-ins, `bi18n` delegates to `service bi18n.CustomFunctions.call`. Returning `.None` records `FormatError.UnknownFunction` and renders the placeholder fallback (`{$n}` or `{:name}`). See [Custom functions](./custom-functions.md).

Next: [Numbers and money](./numbers.md) and [Dates and times](./dates-and-times.md) list every option.
