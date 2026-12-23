---
title: Testing and conformance
description: How Bi18n is verified - all 462 Unicode MessageFormat Working Group conformance cases, per-package Blood tests, and CI - plus patterns for testing your own messages.
group: Reference
order: 150
---

Bi18n's correctness is anchored by the full Unicode MessageFormat Working Group conformance suite plus focused test files across all three workspace packages.

## The conformance suite (462/462)

`pkg/bi18n/tests/conformance/` contains the Working Group's 16 JSON test files copied byte-for-byte from [unicode-org/message-format-wg](https://github.com/unicode-org/message-format-wg) (`test/tests/`) at commit `16372a6a02f41728be472a5921ba7c91774edeac`, under the Unicode License.

| Files | Cases |
|---|---|
| `syntax.json`, `syntax-errors.json` | 247 |
| `data-model-errors.json` | 23 |
| `pattern-selection.json`, `fallback.json` | 30 |
| `bidi.json`, `u-options.json` | 37 |
| `functions/` (`number`, `integer`, `offset`, `percent`, `currency`, `date`, `time`, `datetime`, `string`) | 125 |

- **`bi18n` default runner** (`pkg/bi18n/tests/conformance_tests.blood`, `the_working_groups_suite_passes`) runs **450** non-NFC cases under `IdentityNormalizer` and `ConformanceFunctions`.
- **`bi18n.nfc` runner** (`pkg/bi18n_nfc/tests/nfc_tests.blood`, `nfc_working_group_cases_all_pass`) runs all **12** `NFC:`-prefixed cases under `provide { bi18n_nfc.UnicodeNfc }` and `NfcConformanceFunctions`.
- Combined: **462/462** cases pass with zero skips beyond routing `NFC:` cases to `bi18n.nfc`.

The runners verify both rendered strings and error categories (`unresolved-variable`, `bad-operand`, `syntax-error`, and so on).

## Test files and CI

| Package / file | Covers |
|---|---|
| `pkg/bi18n/tests/syntax_tests.blood` | Parsing, escapes, options, attributes, markup, data-model rules (8 tests) |
| `pkg/bi18n/tests/formatting_tests.blood` | Declarations, fallbacks, markup and parts, bidi isolation (8 tests) |
| `pkg/bi18n/tests/selection_tests.blood` | Plural, ordinal, exact, text, and multi-selector matching (7 tests) |
| `pkg/bi18n/tests/functions_tests.blood` | Built-in options and `CustomFunctions` layers (6 tests) |
| `pkg/bi18n/tests/arguments_tests.blood` | `MessageSyntax.arguments()`, `Args`, and `Value` conversions (7 tests) |
| `pkg/bi18n/tests/translator_tests.blood` | Nested JSON, load errors, lookup chain, user preferences (8 tests) |
| `pkg/bi18n/tests/macros_tests.blood` | `args`, `t0`, `t`, `t_args`, and service seams (7 tests) |
| `pkg/bi18n/tests/conformance_tests.blood` | 450 default WG conformance cases (1 test) |
| `pkg/bi18n_nfc/tests/nfc_tests.blood` | 12 `NFC:` WG cases, NFC keys/args, Hangul/CCC/exclusions unit tests (5 tests) |
| `pkg/bi18n_check/tests/check_tests.blood` | Catalog discovery, namespaces, typo distance, error checks (16 tests) |
| `pkg/bi18n_check/tests/codegen_tests.blood` | Deterministic `generate_blood`, drift check against checked-in `generated_messages.blood`, keyword escaping, cross-locale conflicts (5 tests) |

CI (`.github/workflows/ci.yml`) runs on Ubuntu 24.04 and macOS 15 with Blood `0.0.19`:

```bash
blood pkg fetch
blood check
blood lint
blood test --all-reaching
blood test --release --all-reaching
```

## Testing your own messages

Format with a known locale and assert `formatted.errors.is_empty()`, so a bad option or missing argument fails immediately rather than silently rendering a fallback:

```blood
priv fn render_clean(tag: str, source: str, a: bi18n.Args) -> str needs { bi18n.Normalizer, bi18n.CustomFunctions, bintl.CalendarSystem } fails { bintl.IntlError, bi18n.ParseError } {
    let msg: bi18n.Message = bi18n.Message.parse(source)?
    let formatted: bi18n.Formatted<str> = bi18n.MessageFormatter.new(bintl.parse_locale(tag)?).format(msg, a)
    assert formatted.errors.is_empty()
    formatted.text
}

test "greeting_renders_cleanly" {
    provide { bi18n.IdentityNormalizer, bi18n.NoCustomFunctions, bintl.GregorianCalendar } {
        assert render_clean("en", r"Hi {$name}", bi18n.Args.new().with_str("name", "Ana"))? == "Hi Ana"
    }
}
```

### Testing plural forms per language

```blood
test "croatian_cart_plurals" {
    provide { bi18n.IdentityNormalizer, bi18n.NoCustomFunctions, bintl.GregorianCalendar } {
        let artikli: bi18n.Message = bi18n.Message.parse(
            r".input {$n :number} .match $n 0 {{nema artikala}} one {{{$n} artikl}} few {{{$n} artikla}} * {{{$n} artikala}}",
        )?
        let hr: bintl.Locale = bintl.parse_locale("hr")?
        assert artikli.format(hr, bi18n.Args.new().with_i64("n", 0i64)) == "nema artikala"
        assert artikli.format(hr, bi18n.Args.new().with_i64("n", 1i64)) == "1 artikl"
        assert artikli.format(hr, bi18n.Args.new().with_i64("n", 3i64)) == "3 artikla"
        assert artikli.format(hr, bi18n.Args.new().with_i64("n", 5i64)) == "5 artikala"
        assert artikli.format(hr, bi18n.Args.new().with_i64("n", 21i64)) == "21 artikl"
        assert artikli.format(hr, bi18n.Args.new().with_i64("n", 22i64)) == "22 artikla"
    }
}
```

:::warning Expected strings depend on CLDR locale data
Dates, numbers, and currencies come from CLDR data compiled into `bintl`. Preserve exact spaces (`\u{a0}` before `€`, `\u{202f}` before `PM`), and re-run your tests whenever bumping the `bintl` tag.
:::

Next: [Limitations](./limitations.md).
