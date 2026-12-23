---
title: Selecting variants
description: Choose between message variants with .match - plural and ordinal categories, exact numbers, text keys, several selectors, offsets, and the ranking rules that pick the winner.
group: Messages
order: 30
---

A matcher chooses one of several patterns from the value of one or more variables. It is how a message says "1 item" and "3 items" in English, "1 artikl", "3 artikla", and "5 artikala" in Croatian, or picks a form by grammatical gender.

```blood
provide { bi18n.IdentityNormalizer, bi18n.NoCustomFunctions, bintl.GregorianCalendar } {
    let message: bi18n.Message = bi18n.Message.parse(
        ".input {$$count :number}\n.match $$count\n0   {{Your cart is empty.}}\none {{One item in your cart.}}\n*   {{{$$count} items in your cart.}}",
    )?
    let en: bintl.Locale = bintl.parse_locale("en")?
    assert message.format(en, bi18n.Args.new().with_i64("count", 0i64)) == "Your cart is empty."
    assert message.format(en, bi18n.Args.new().with_i64("count", 1i64)) == "One item in your cart."
    assert message.format(en, bi18n.Args.new().with_i64("count", 1200i64)) == "1,200 items in your cart."
}
```

`.match $count` names the selector. Each variant after it has one key per selector and a quoted pattern. Three rules are enforced when parsing:

- Every selector must carry a function, either on its `.input`/`.local` declaration or through the declarations it refers to. Otherwise parsing fails with `DataModelError.MissingSelectorAnnotation`.
- One variant must have only `*` keys (the fallback).
- Every variant must have exactly one key per selector, and no two variants may share normalized keys.

Variant order does not matter; selection follows the ranking rules below.

## Plural categories

Numbers select by CLDR plural category: `zero`, `one`, `two`, `few`, `many`, or `other`. Each language uses its own subset, and `*` serves as the catch-all (`other`) variant.

| Language | Categories | Examples |
|---|---|---|
| `en`, `de` | `one`, `other` | 1 is `one` |
| `fr` | `one`, `many`, `other` | 0 and 1 are `one`, 1,000,000 is `many` |
| `hr` | `one`, `few`, `other` | 1 and 21 `one`, 2-4 and 22 `few`, 5 and 11 `other` |
| `pl` | `one`, `few`, `many`, `other` | 1 `one`, 2-4 `few`, 0, 5 and 21 `many` |
| `ru` | `one`, `few`, `many`, `other` | 1 and 21 `one`, 2-4 `few`, 0, 5 and 11 `many` |
| `ar` | all six | 0 `zero`, 1 `one`, 2 `two`, 3-10 `few`, 11-99 `many`, 100 `other` |
| `ja` | `other` | everything is `other` |

Plural rules come from CLDR via [BIntl](https://six-tech.github.io/BIntl/).

:::warning The category follows the digits shown
The number is rounded and padded as the function formats it, then selected. `{$n :number minimumFractionDigits=1}` turns `1` into `1.0`, which is `other` in English rather than `one`.
:::

### Exact numbers come first

A key that parses as an MF2 number matches that exact numeric value before any plural category. In the cart message, `0` wins for zero even in languages where zero belongs to `one`, `many`, or `other`. Keys compare numerically with trailing zeros stripped and `-0` normalized to `0`, so `1`, `1.0`, and `|1|` are treated as the same numeric value at selection time.

To select strictly by exact numeric match, pass `select=exact`:

```blood
provide { bi18n.IdentityNormalizer, bi18n.NoCustomFunctions, bintl.GregorianCalendar } {
    let message: bi18n.Message = bi18n.Message.parse(
        r".input {$n :number select=exact} .match $n one {{category}} 1 {{exact}} * {{other}}",
    )?
    let en: bintl.Locale = bintl.parse_locale("en")?
    assert message.format(en, bi18n.Args.new().with_i64("n", 1i64)) == "exact"
    assert message.format(en, bi18n.Args.new().with_i64("n", 2i64)) == "other"
}
```

## Ordinals

`select=ordinal` selects by ordinal category (`1st`, `2nd`, `3rd`). In English, `one` covers 1, 21, 31; `two` covers 2, 22; `few` covers 3, 23; and `other` covers the rest including 11–13.

```blood
provide { bi18n.IdentityNormalizer, bi18n.NoCustomFunctions, bintl.GregorianCalendar } {
    let message: bi18n.Message = bi18n.Message.parse(
        ".input {$$place :number select=ordinal}\n.match $$place\none {{{$$place}st}}\ntwo {{{$$place}nd}}\nfew {{{$$place}rd}}\n*   {{{$$place}th}}",
    )?
    let en: bintl.Locale = bintl.parse_locale("en")?
    let places: Vec<str> = []
    for n in [1i64, 2i64, 3i64, 4i64, 11i64, 21i64, 22i64] {
        places.push(message.format(en, bi18n.Args.new().with_i64("place", n)))
    }
    assert places == ["1st", "2nd", "3rd", "4th", "11th", "21st", "22nd"]
}
```

`select` must be a literal on the expression declaring the selector (`select=ordinal`, never `select=$mode`). Passing a variable reports `FormatError.BadOption` and disables selection. `:integer` selects on its rounded value.

## Text keys

`:string` selects the variant whose key equals the text (case-sensitive). When `bi18n_nfc.UnicodeNfc` is provided, keys and values compare in Unicode NFC so composed and decomposed accents match.

```blood
provide { bi18n_nfc.UnicodeNfc, bi18n.NoCustomFunctions, bintl.GregorianCalendar } {
    let message: bi18n.Message = bi18n.Message.parse(
        ".input {$$gender :string}\n.match $$gender\nfemale {{She replied.}}\nmale   {{He replied.}}\n*      {{They replied.}}",
    )?
    let en: bintl.Locale = bintl.parse_locale("en")?
    assert message.format(en, bi18n.Args.new().with_str("gender", "female")) == "She replied."
    assert message.format(en, bi18n.Args.new().with_str("gender", "nonbinary")) == "They replied."
}
```

Bare keys accept names and numbers; quote anything else with `|two words|`. Drive selection from fixed strings your code controls, not raw user input.

## Several selectors

List multiple selectors after `.match` and give each variant one key per selector. Earlier selectors take precedence: a better match on the first selector beats any improvement on later selectors.

```blood
provide { bi18n.IdentityNormalizer, bi18n.NoCustomFunctions, bintl.GregorianCalendar } {
    let message: bi18n.Message = bi18n.Message.parse(
        ".input {$$gender :string}\n.input {$$count :number}\n.match $$gender $$count\nfemale one {{She has one new message.}}\nfemale *   {{She has {$$count} new messages.}}\n*      one {{They have one new message.}}\n*      *   {{They have {$$count} new messages.}}",
    )?
    let en: bintl.Locale = bintl.parse_locale("en")?
    assert message.format(en, bi18n.Args.new().with_str("gender", "female").with_i64("count", 1i64)) == "She has one new message."
    assert message.format(en, bi18n.Args.new().with_str("gender", "female").with_i64("count", 5i64)) == "She has 5 new messages."
    assert message.format(en, bi18n.Args.new().with_str("gender", "male").with_i64("count", 1i64)) == "They have one new message."
    assert message.format(en, bi18n.Args.new().with_str("gender", "male").with_i64("count", 2i64)) == "They have 2 new messages."
}
```

## Plurals with an offset

`:offset` adds or subtracts a non-negative integer so a message can say "Ana and 2 others". Select on the original count for exact cases and on the offset value for the plural form of the remainder:

```blood
provide { bi18n.IdentityNormalizer, bi18n.NoCustomFunctions, bintl.GregorianCalendar } {
    let message: bi18n.Message = bi18n.Message.parse(
        ".input {$$count :number}\n.local $$rest = {$$count :offset subtract=1}\n.match $$count $$rest\n0 *   {{Nobody likes this.}}\n1 *   {{{$$name} likes this.}}\n* one {{{$$name} and one other like this.}}\n* *   {{{$$name} and {$$rest} others like this.}}",
    )?
    let en: bintl.Locale = bintl.parse_locale("en")?
    assert message.format(en, bi18n.Args.new().with_i64("count", 0i64).with_str("name", "Ana")) == "Nobody likes this."
    assert message.format(en, bi18n.Args.new().with_i64("count", 1i64).with_str("name", "Ana")) == "Ana likes this."
    assert message.format(en, bi18n.Args.new().with_i64("count", 2i64).with_str("name", "Ana")) == "Ana and one other like this."
    assert message.format(en, bi18n.Args.new().with_i64("count", 5i64).with_str("name", "Ana")) == "Ana and 4 others like this."
}
```

## How the winner is chosen

For each selector, the resolved value produces an ordered preference list of matching keys: exact numbers first, then its plural or ordinal category (for numbers), or the equal text (for `:string`). Then:

1. A variant is a candidate only if every key is either in that selector's preference list or is `*`.
2. Each candidate gets a rank per selector: its index in the preference list, with `*` placed after every real match.
3. The candidate with the lexicographically lowest rank vector wins.

Because duplicate key tuples are rejected during parsing, there is always exactly one winner.

## When a selector cannot select

If a selector is unresolved, receives an incompatible operand, or comes from a function that cannot select, only `*` matches it. Formatting still finishes using the fallback variant, and `errors` receives `FormatError.BadSelector` along with the underlying cause.

| Selector | Selects by |
|---|---|
| `:number`, `:integer`, `:percent` | Exact numbers, then plural (default), ordinal, or exact per `select` |
| `:string` | Equal text (NFC when `bi18n_nfc.UnicodeNfc` is provided) |
| `:currency`, `:date`, `:time`, `:datetime` | Nothing: only `*` matches, and `BadSelector` is reported |
| `:offset` | The offset number, plural by default |
| Custom function | Whatever `CustomFunctions.select_custom` returns ([Custom functions](./custom-functions.md)) |

A `select` option already set on an earlier declaration cannot be overridden on a derived declaration. Put `select=ordinal` after `:offset` (`.local $o = {$n :number select=ordinal}`) and match on `$o`.

Next: [Markup and parts](./markup-and-parts.md), or [Built-in functions](./functions.md) for every option a selector accepts.
