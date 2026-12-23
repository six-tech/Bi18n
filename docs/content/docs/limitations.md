---
title: Limitations
description: What Bi18n leaves out or does differently - ignored number options, currency digits, time zones, opt-in NFC, lookup rules, and draft MF2 functions.
group: Reference
order: 160
---

What `bi18n` omits or handles conservatively as of `v0.1.2`.

## Left out

- **Significant digits, notation, and compact numbers.** `minimumSignificantDigits`, `maximumSignificantDigits`, `notation`, `compactDisplay`, `currencyDisplay`, and `currencySign` are ignored without error on `:number`. Format compact numbers separately and pass them as text if needed.
- **Currency fraction digits and display names.** Currencies always use their ISO 4217 fraction digits (2 for `EUR`, 0 for `JPY`) and symbol. `minimumFractionDigits`, `maximumFractionDigits`, and `useGrouping` do not apply.
- **Time zones.** `bintl.DateTime` is a local wall time with no zone or offset. ISO 8601 strings ending in `Z` or an offset fail with `BadOperand`. Convert instants before formatting ([Dates and times](./dates-and-times.md#there-is-no-time-zone)).
- **Relative times, lists, units, and collation.** Not provided by `bi18n` or [BIntl](https://six-tech.github.io/BIntl/).
- **Other message formats.** Supports MessageFormat 2 only (no ICU MF1, gettext, or Fluent). Resources are RFC 8259 JSON objects.
- **File watching / live reload.** `bi18n` (`caps: []`) accepts JSON text in memory. File I/O lives in your app or `bi18n.check` (`caps: [.Fs]`).
- **`u:id` and AST attributes in `Part`.** `u:id` is accepted and ignored; `@name` attributes are parsed into `MessageSyntax` but not emitted in `Part`.

## Behavior with caveats

- **Unicode NFC is opt-in.** The default `bi18n.IdentityNormalizer` performs no normalization. Provide `bi18n_nfc.UnicodeNfc` when composed/decomposed equivalence is required for identifiers, variable lookup, variant keys, or `:string` matching.
- **Bidi isolation is off by default.** Pass `.Default` to `with_bidi_isolation` or `set_bidi_isolation` for mixed-direction text ([Text direction](./bidi.md)). `Message.format` never isolates.
- **`select` is literal-only.** `select=$mode` reports `BadOption` and disables selection.
- **Currency and dates do not select.** Matchers on `:currency`, `:date`, `:time`, or `:datetime` match only `*` and report `BadSelector`.
- **Values format in the matched bundle's language.** A fallback-language message formats numbers and dates in that language with the user's `-u-` preferences ([The Translator](./translator.md#which-locale-formats-values)).
- **Script matters during lookup.** `zh-TW` does not fall back to `zh-Hans`; register `zh-Hant` or add a fallback locale.
- **Parent lookup strips territory only.** `de-AT` falls back to `de`; deeper chains require `set_fallbacks`.
- **Strict JSON number text.** Text operands passed to `:number` reject leading `+`, leading `.`, whitespace, and underscores (`" 5"`, `"+5"`, `".5"`, `"1_000"`).
- **Plural categories follow formatted digits.** `minimumFractionDigits=1` turns `1` into `1.0`, which selects `other` rather than `one` in English.
- **Duplicate JSON ids overwrite.** `"a.b"` and nested `{"a": {"b": ...}}` share the same id; the later entry wins.
- **Draft MF2 functions.** `:offset`, `:percent`, `:currency`, `:date`, `:time`, and `:datetime` follow draft MF2 specifications and may evolve with the standard.
- **No external API registry.** Packages are consumed via Git tags; inspect signatures with `blood map --sig pkg/bi18n/src/` or read the source directly.

## Test scope

- Output depends on the CLDR data embedded in `bintl`.
- CI verifies Ubuntu 24.04 and macOS 15 under Blood `0.0.19` (`blood check`, `blood lint`, `blood test --all-reaching`, and `blood test --release --all-reaching`).

Next: [Releases](./releasing.md).
