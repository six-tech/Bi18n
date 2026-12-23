---
title: Arguments and values
description: Pass values to messages with Args and Value - text, exact decimal numbers, dates, booleans, and resolved values - and see how each function reads them.
group: Translating
order: 110
---

`Args` holds the named values passed when formatting a message. Keys are variable names without `$`, and each entry is a `bi18n.Value`.

```blood
provide { bi18n.IdentityNormalizer } {
    let price: bintl.Number = bintl.Number.parse("19.99")?
    let due: bintl.DateTime = bintl.DateTime.date(2026i32, 10u8, 27u8)?
    let a: bi18n.Args = bi18n.Args.new()
        .with_str("name", "Ana")
        .with_i64("count", 3i64)
        .with_f64("ratio", 0.256)
        .with_number("price", price)
        .with_datetime("due", due)

    assert a.get("name") == .Some(.String("Ana"))
    assert a.get("count") == .Some(bi18n.Value.from_i64(3i64))
    assert a.get("missing").is_none()
}
```

You can also construct `Args` with `bi18n.args([...])` and the typed pair helpers (`arg_str`, `arg_i64`, `arg_f64`, `arg_num`, `arg_dt`, `arg_resolved`) — see [Helpers and codegen](./macros.md).

## Building arguments

| Method | Does |
|---|---|
| `Args.new()` | Creates empty arguments. |
| `with(name, move value)` | Inserts a `Value` and returns `Args` for chaining. |
| `with_str(name, value)` | Inserts `Value.String(value)` and chains. |
| `with_i64(name, value)` | Inserts `Value.from_i64(value)` and chains. |
| `with_f64(name, value)` | Inserts `Value.from_f64(value)` and chains. |
| `with_number(name, move value)` | Inserts `Value.Number(value)` and chains. |
| `with_datetime(name, value)` | Inserts `Value.DateTime(value)` and chains. |
| `set(name, move value)` | Sets `name` in place, replacing any previous entry with the same normalized key. |
| `get(name)` | Returns `Option<Value>`, normalizing via `Normalizer` if needed. |
| `entries()` | Returns `Vec<(str, Value)>` in insertion order. |
| `len()`, `is_empty()` | Entry count helpers. |

Keys normalize through the active `bi18n.Normalizer` service. With `bi18n_nfc.UnicodeNfc` provided, decomposed and precomposed accents match the same variable name. Extra arguments are ignored; missing referenced arguments report `FormatError.UnresolvedVariable` and render `{$name}` ([Errors and fallbacks](./errors.md)).

## Value

`Value` is a closed enum with four variants:

| Variant | Constructors | How functions read it |
|---|---|---|
| `Value.String(str)` | `Value.from_str(s)` | Text. `:number` parses strict JSON number literals (`"42"`, `"1e3"`); `:date` parses ISO 8601 local text. |
| `Value.Number(bintl.Number)` | `Value.from_number`, `from_i64`, `from_i32`, `from_u64`, `from_u32`, `from_f64`, `from_f32` | An exact decimal number. |
| `Value.DateTime(bintl.DateTime)` | `Value.from_datetime(dt)` | A wall time on the ISO calendar. |
| `Value.Resolved(ResolvedValue)` | `Value.from_resolved(move rv)` | A pre-resolved value (`Text`, `FallbackText`, `Number`, `DateTime`, or `Custom`). |

`Value.as_str()` returns `.Some(text)` for `Value.String` and `.None` otherwise.

### Numbers

Integers preserve every digit. Finite floats convert via `bintl.Number.from_f64` / `from_f32`; non-finite floats (`NaN`, infinity) become `Value.String` (which numeric functions report as `BadOperand`). For money, always parse from text with `bintl.Number.parse("19.99")?` so floating-point rounding never enters the calculation.

A `Value.Number` formats with locale separators even without a function: `{$count}` with `1200i64` outputs `1,200` in English. A `Value.String("1200")` stays `"1200"`, so pass numbers as numbers.

### Dates

Pass `bintl.DateTime` or an ISO 8601 local date/time string and format with `:date`, `:time`, or `:datetime`. `DateTime` carries no time zone; convert instants to local wall time first ([Dates and times](./dates-and-times.md#there-is-no-time-zone)).

### Booleans

`Value.from_bool(flag)` converts `true` to `.String("true")` and `false` to `.String("false")`. For readable selectors, you can also pass explicit domain strings such as `"on"` / `"off"`:

```blood
provide { bi18n.IdentityNormalizer, bi18n.NoCustomFunctions, bintl.GregorianCalendar } {
    let message: bi18n.Message = bi18n.Message.parse(
        r".input {$state :string} .match $state on {{Notifications are on.}} * {{Notifications are off.}}",
    )?
    let enabled: bool = true
    let state: str = if enabled { "on" } else { "off" }
    assert message.format(bintl.parse_locale("en")?, bi18n.Args.new().with_str("state", state)) == "Notifications are on."
}
```

### Already resolved values

`Value.Resolved` wraps the closed `ResolvedValue` enum directly—no heap trait object or `Arc` is needed:

```blood
provide { bi18n.IdentityNormalizer, bi18n.NoCustomFunctions, bintl.GregorianCalendar } {
    let ready: bi18n.ResolvedValue = .Text("ready")
    let a: bi18n.Args = bi18n.Args.new().with("state", bi18n.Value.from_resolved(move ready))
    let message: bi18n.Message = bi18n.Message.parse(r"State: {$state}")?
    assert message.format(bintl.parse_locale("en")?, a) == "State: ready"
}
```

Because `ResolvedValue` derives `Eq`, two `Value.Resolved` values compare structurally by value.

Next: [Markup and parts](./markup-and-parts.md) for structured output, or [Errors and fallbacks](./errors.md).
