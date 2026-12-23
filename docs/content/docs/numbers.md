---
title: Numbers and money
description: Options for :number, :integer, :percent, :currency, and :offset - fraction and integer digits, grouping, sign display, rounding, currencies, and exact decimal arguments.
group: Functions
order: 70
---

Number functions format using the message's locale: its digits, decimal and grouping separators, percent patterns, and currency patterns. All numeric formatting and CLDR data come from [BIntl](https://six-tech.github.io/BIntl/).

```blood
provide { bi18n.IdentityNormalizer, bi18n.NoCustomFunctions, bintl.GregorianCalendar } {
    let message: bi18n.Message = bi18n.Message.parse(r"{$n :number}")?
    let args: bi18n.Args = bi18n.Args.new().with_f64("n", 1234567.5)

    assert message.format(bintl.parse_locale("en")?, args) == "1,234,567.5"
    assert message.format(bintl.parse_locale("de")?, args) == "1.234.567,5"
    assert message.format(bintl.parse_locale("de-CH")?, args) == "1'234'567.5"
    assert message.format(bintl.parse_locale("hi")?, args) == "12,34,567.5"
    assert message.format(bintl.parse_locale("en-u-nu-arab")?, args) == "١,٢٣٤,٥٦٧.٥"
}
```

The last example applies the user's `-u-nu-` numbering-system preference ([The Translator](./translator.md#user-preferences)).

## `:number`

| Option | Values | Default |
|---|---|---|
| `style` | `decimal`, `percent`, `currency` | `decimal` |
| `currency` | ISO 4217 code (three ASCII letters, e.g. `EUR`). Required for `style=currency`. | none |
| `minimumIntegerDigits` | `0` to `100`. Pads with leading zeros. | `1` |
| `minimumFractionDigits` | `0` to `100`. Pads with trailing zeros. | `0` |
| `maximumFractionDigits` | `0` to `100`. Rounds half away from zero. | `3` (`0` for `percent`), never below minimum |
| `useGrouping` | `auto`, `always`, `never` (`false` also means `never`), `min2` | `auto` |
| `signDisplay` | `auto`, `always`, `exceptZero`, `negative`, `never` | `auto` |
| `select` | `plural`, `ordinal`, `exact` (literal only) | `plural` |

Options accept literals or variables (except `select`, which must be a literal). An out-of-range value records `FormatError.BadOption` and is ignored.

```blood
provide { bi18n.IdentityNormalizer, bi18n.NoCustomFunctions, bintl.GregorianCalendar } {
    let en: bi18n.MessageFormatter = bi18n.MessageFormatter.new(bintl.parse_locale("en")?)
    let n: bi18n.Args = bi18n.Args.new().with_f64("n", 1234.5678)

    assert en.format(bi18n.Message.parse(r"{$n :number}")?, n).text == "1,234.568"
    assert en.format(bi18n.Message.parse(r"{$n :number maximumFractionDigits=1}")?, n).text == "1,234.6"
    assert en.format(bi18n.Message.parse(r"{$n :number minimumFractionDigits=2}")?, bi18n.Args.new().with_i64("n", 3i64)).text == "3.00"
    assert en.format(bi18n.Message.parse(r"{$n :number minimumIntegerDigits=3}")?, bi18n.Args.new().with_i64("n", 7i64)).text == "007"
    assert en.format(bi18n.Message.parse(r"{$n :number useGrouping=never}")?, bi18n.Args.new().with_i64("n", 1234567i64)).text == "1234567"
    assert en.format(bi18n.Message.parse(r"{$n :number useGrouping=min2}")?, bi18n.Args.new().with_i64("n", 1234i64)).text == "1234"
    assert en.format(bi18n.Message.parse(r"{$n :number useGrouping=min2}")?, bi18n.Args.new().with_i64("n", 12345i64)).text == "12,345"
    assert en.format(bi18n.Message.parse(r"{$n :number signDisplay=always}")?, bi18n.Args.new().with_i64("n", 5i64)).text == "+5"
    assert en.format(bi18n.Message.parse(r"{$n :number signDisplay=exceptZero}")?, bi18n.Args.new().with_i64("n", 0i64)).text == "0"
}
```

Options can also come from variables: `{$n :number minimumFractionDigits=$digits}` with `.with_i64("digits", 2i64)`.

### Arguments and exact decimals

Numbers are exact decimals (`bintl.Number`), preserving all integer digits. Non-finite floats become `Value.String` and report `BadOperand`. For money, parse from text so no float is involved:

```blood
provide { bi18n.IdentityNormalizer, bi18n.NoCustomFunctions, bintl.GregorianCalendar } {
    let price: bintl.Number = bintl.Number.parse("19.99")?
    let args: bi18n.Args = bi18n.Args.new().with_number("price", price)
    let message: bi18n.Message = bi18n.Message.parse(r"{$price :currency currency=USD}")?
    assert message.format(bintl.parse_locale("en-US")?, args) == "$19.99"
}
```

Trailing zeros in input text are not kept unless you set `minimumFractionDigits`. The formatted (rounded/padded) digits are what plural selection inspects ([Selecting variants](./matching.md#plural-categories)).

## `:integer`

`:integer` rounds to a whole number, half away from zero (`2.5` -> `3`). It honors `minimumIntegerDigits`, `useGrouping`, `signDisplay`, and `select`, ignores fraction-digit options, and selects on the rounded value.

```blood
provide { bi18n.IdentityNormalizer, bi18n.NoCustomFunctions, bintl.GregorianCalendar } {
    let message: bi18n.Message = bi18n.Message.parse(r".input {$n :integer} .match $n one {{one}} * {{other: {$n}}}")?
    let en: bintl.Locale = bintl.parse_locale("en")?
    assert message.format(en, bi18n.Args.new().with_f64("n", 1.2)) == "one"
    assert message.format(en, bi18n.Args.new().with_f64("n", 2.6)) == "other: 3"
}
```

## `:percent`

The operand is a fraction (`0.256` -> `26%`). Default fraction digits are `0`, and other `:number` options except `style` apply.

```blood
provide { bi18n.IdentityNormalizer, bi18n.NoCustomFunctions, bintl.GregorianCalendar } {
    let rounded: bi18n.Message = bi18n.Message.parse(r"{$n :percent}")?
    let precise: bi18n.Message = bi18n.Message.parse(r"{$n :percent maximumFractionDigits=1}")?
    let args: bi18n.Args = bi18n.Args.new().with_f64("n", 0.256)
    assert rounded.format(bintl.parse_locale("en")?, args) == "26%"
    assert precise.format(bintl.parse_locale("en")?, args) == "25.6%"
    assert rounded.format(bintl.parse_locale("de")?, args) == "26\u{a0}%"
}
```

`{$n :number style=percent}` is equivalent. Selection inspects the scaled value, so `50` matches `0.5`.

## `:currency`

`:currency` requires `currency` and expects the amount in major units (dollars, not cents).

```blood
provide { bi18n.IdentityNormalizer, bi18n.NoCustomFunctions, bintl.GregorianCalendar } {
    let message: bi18n.Message = bi18n.Message.parse(r"{$amount :currency currency=EUR}")?
    let args: bi18n.Args = bi18n.Args.new().with_f64("amount", 1234.5)
    assert message.format(bintl.parse_locale("en")?, args) == "€1,234.50"
    assert message.format(bintl.parse_locale("de-DE")?, args) == "1.234,50\u{a0}€"

    let yen: bi18n.Message = bi18n.Message.parse(r"{$amount :currency currency=JPY}")?
    assert yen.format(bintl.parse_locale("en")?, args) == "¥1,235"
}
```

What to know:

- Fraction digits come from the currency itself (two for `EUR`, zero for `JPY`). `minimumIntegerDigits` and `signDisplay` apply; `useGrouping` does not remove currency grouping.
- Currency codes must be three ASCII letters and may come from a variable (`currency=$code`). Invalid codes report `BadOption` and fall back.
- Unknown three-letter codes format with the code prefix; `XXX` displays `¤`.
- `:currency` cannot select variants: matching on it records `FormatError.BadSelector` and falls back to `*`.

## `:offset`

`:offset` adds or subtracts a non-negative integer before formatting or selection. Pass exactly one of `add` or `subtract`.

```blood
provide { bi18n.IdentityNormalizer, bi18n.NoCustomFunctions, bintl.GregorianCalendar } {
    let message: bi18n.Message = bi18n.Message.parse(r"{$n :offset add=1} {$n :offset subtract=3}")?
    let text: str = message.format(bintl.parse_locale("en")?, bi18n.Args.new().with_i64("n", 41i64))
    assert text == "42 38"
}
```

Passing both options, a negative value, or neither reports `BadOption` and renders the fallback. Unlike floating-point implementations, `bi18n` performs `:offset` arithmetic directly on decimal digit strings (`add_integer_to_decimal_str`), preserving exact precision across arbitrarily large integers and fractional digits. For the "and N others" pattern, see [Selecting variants](./matching.md#plurals-with-an-offset).

## Options accepted and ignored

For compatibility with messages authored for other MF2 implementations, unknown options (such as `minimumSignificantDigits`, `maximumSignificantDigits`, `notation`, `compactDisplay`, `currencyDisplay`, and `currencySign`) are ignored without error. Rounding is always half away from zero.

Next: [Dates and times](./dates-and-times.md), or [Arguments and values](./arguments.md) for passing numeric values.
