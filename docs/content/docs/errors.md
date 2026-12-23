---
title: Errors and fallbacks
description: Formatting never aborts - unresolved placeholders show a fallback like {$name} - and how to inspect FormatError with MessageFormatter, Translator.try_format, and TranslateError.
group: Translating
order: 120
---

A translation bug should never blank out a screen. `Translator.format`, `Message.format`, and `MessageFormatter.format` always return text: anything that cannot resolve displays as a **fallback**, while typed errors are recorded alongside the output.

```blood
provide { bi18n.IdentityNormalizer, bi18n.NoCustomFunctions, bintl.GregorianCalendar } {
    let message: bi18n.Message = bi18n.Message.parse(r"Hello {$name}, you have {$n :number} messages.")?
    let formatter: bi18n.MessageFormatter = bi18n.MessageFormatter.new(bintl.parse_locale("en")?)
    let formatted: bi18n.Formatted<str> = formatter.format(message, bi18n.Args.new().with_str("n", "many"))

    assert formatted.text == r"Hello {$name}, you have {$n} messages."
    assert formatted.errors[0u64] == .UnresolvedVariable("name")
    assert formatted.errors[1u64] is .BadOperand { function: "number", .. }
}
```

`Formatted<T>` contains `pub text: T` and `pub errors: Vec<FormatError>` in evaluation order. One placeholder can produce multiple errors (for instance, an unresolved variable passed into `:number` records `UnresolvedVariable` and then `BadOperand`).

Two stages report errors: **parsing** (`Message.parse`, `Bundle.add`, `Bundle.add_json`) catches syntax and data-model errors up front ([Message syntax](./message-syntax.md#parse-errors)), while **formatting** reports runtime issues tied to argument values.

## Fallback text

| Placeholder | Failure | Rendered fallback |
|---|---|---|
| `{$name}` | Missing argument | `{$name}` |
| `{$n :number}` | Non-numeric `$n` | `{$n}` |
| `{\|2026-13-01\| :date}` | Invalid date | `{\|2026-13-01\|}` |
| `{:clock}` | Unknown function `clock` | `{:clock}` |
| `{$x :nope}` | Unknown function `nope` | `{$x}` |
| `{$x}` after `.local $x = {$missing :number}` | Declaration failed | `{$x}` |

Literals are quoted with `|` (escaping `\` and `|`), variables carry `$`, and operand-less functions show `:name`. In [parts](./markup-and-parts.md), a fallback is `Part.Fallback("$name")` without the outer braces.

A failing selector still picks the `*` fallback variant and appends `FormatError.BadSelector` ([Selecting variants](./matching.md#when-a-selector-cannot-select)).

## `FormatError`

| Variant | Raised when | Example |
|---|---|---|
| `UnresolvedVariable(str)` | No argument or declaration exists. | `{$name}` with missing `name` |
| `UnknownFunction(str)` | Neither built-in nor `CustomFunctions` matched. | `{$n :nope}` |
| `BadOperand { function, reason }` | Missing, wrong type, or fallback operand. | `{$n :number}` with `"many"` |
| `BadOption { function, option, reason }` | Invalid option value (option ignored, value still formats). | `{$n :number useGrouping=nope}` |
| `BadSelector(str)` | Selector cannot select; only `*` matched. | `.match` on `:currency` |
| `Function { function, reason }` | Other function failure. | `minimumFractionDigits=3 maximumFractionDigits=1` |

`FormatError` derives `Eq` and implements `std.Show` and `to_str()`. `function` omits the leading colon (`"number"`), except markup (`"#name"`) and `u:` options (`":number"`).

## Reading the errors

| Method | Return type | Best for |
|---|---|---|
| `Translator.format(id, args)` | `str` | UI rendering (non-aborting). |
| `Translator.try_format(id, args)` | `str fails { TranslateError }` | Logging, tests, tooling. |
| `Translator.format_to_parts(id, args)` | `Option<Formatted<Vec<Part>>>` | Rich rendering (`.None` if missing). |
| `MessageFormatter.format(msg, args)` | `Formatted<str>` | Single-message formatting with diagnostics. |

`try_format` succeeds only when the message exists and produces zero `FormatError` entries:

```blood
provide { bi18n.IdentityNormalizer, bi18n.NoCustomFunctions, bintl.GregorianCalendar } {
    let bundle: bi18n.Bundle = bi18n.Bundle.new(bintl.parse_locale("en")?)
    bundle.add("price", r"Price: {$amount :currency currency=EUR}")?
    let tr: bi18n.Translator = bi18n.Translator.new(bintl.parse_locale("en")?)
    tr.add_bundle(bundle)

    match (try tr.try_format("price", bi18n.Args.new())) {
        .Ok(text) => assert text == "never"
        .Err(.Format { id, text, errors }) => {
            assert id == "price"
            assert text == r"Price: {$amount}"
            assert errors[0u64] == .UnresolvedVariable("amount")
        }
        .Err(.Missing(_)) => assert false
    }
}
```

| `TranslateError` | Meaning |
|---|---|
| `Missing(str)` | No bundle in the [lookup chain](./translator.md#the-lookup-chain) defines `id`. |
| `Format { id, text, errors }` | Message formatted with fallbacks because of `errors`. |

### Logging errors while returning fallback text

```blood
pub fn tr_logged(tr: bi18n.Translator, id: str, a: bi18n.Args) -> str needs { bi18n.Normalizer, bi18n.CustomFunctions, bintl.CalendarSystem, std.sys.Stdio } {
    match (try tr.try_format(id, a)) {
        .Ok(text) => text
        .Err(.Format { id: bad_id, text, errors }) => {
            for e in errors {
                std.sys.Stdio.eprintln("translation `$bad_id`: ${e.to_str()}")
            }
            text
        }
        .Err(.Missing(_)) => tr.format(id, a)
    }
}
```

## What does not fail

- A message absent from the user's locale simply falls through to fallback locales and the default.
- Extra arguments in `Args` are ignored.
- Individual invalid entries inside `add_json` are skipped and reported at load time ([Bundles and JSON](./bundles.md#when-a-resource-is-wrong)).

Next: [Custom functions](./custom-functions.md), or [Testing and conformance](./testing.md).
