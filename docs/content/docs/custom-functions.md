---
title: Custom functions
description: Define custom MessageFormat 2 functions in Blood via service CustomFunctions and the closed ResolvedValue enum - reading options, selecting variants, composing with built-ins, and reporting errors.
group: Guides
order: 130
---

When the nine built-in functions do not cover a format your app needs (money in cents, a file size, a bucketed selector), implement a `layer` for `service bi18n.CustomFunctions`. Instead of a heap-allocated `FunctionRegistry` or dynamic trait objects, `bi18n` uses Blood's lexical `provide` mechanism and a closed `ResolvedValue` enum.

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
        let .Some(.String(text)) = operand else {
            fail .BadOperand("`:my:shout` needs text")
        }
        // Use raw_text inside CustomFunctions layers to avoid re-entering CustomFunctions.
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
        if val.tag == "shout" {
            return val.payload.clone()
        }
        fail .Failed("unknown custom value `${val.tag}`")
    }

    pub fn select_custom(val: bi18n.CustomValue, keys: [str]) -> Option<Vec<u64>> {
        .None
    }
}

provide { bi18n.IdentityNormalizer, ShoutFunctions, bintl.GregorianCalendar } {
    let formatter: bi18n.MessageFormatter = bi18n.MessageFormatter.new(bintl.parse_locale("en")?)
    let message: bi18n.Message = bi18n.Message.parse(r"{$who :my:shout mark=|!|}")?
    let formatted: bi18n.Formatted<str> = formatter.format(message, bi18n.Args.new().with_str("who", "hey"))
    assert formatted.text == "HEY!"
    assert formatted.errors.is_empty()
}
```

Use a namespace prefix of your own (`my:`) so function names never collide with built-ins. The `u:` namespace is reserved for options. When `call` returns `.None`, `bi18n` records `FormatError.UnknownFunction` and renders the placeholder fallback.

## The service contract

`service bi18n.CustomFunctions default NoCustomFunctions` has three operations:

| Method | Role |
|---|---|
| `call(name, mut ctx, operand, options) -> Option<ResolvedValue> fails { FunctionError }` | Handles a non-builtin function name. Return `.None` if `name` is unknown to your layer. |
| `format_custom(val: CustomValue) -> str fails { FunctionError }` | Formats a `ResolvedValue.Custom(val)` to text. |
| `select_custom(val: CustomValue, keys: [str]) -> Option<Vec<u64>>` | Returns indices into `keys` matched by `val`, best first, or `.None` if it cannot select. |

`CustomValue` is a plain value struct carrying structured fields without boxing or `unsafe`:

```blood
pub struct CustomValue {
    pub tag: str
    pub payload: str
    pub extra: str
    pub code: u64
    pub flags: u32
}
```

Inside `CustomFunctions.call`, prefer `options.raw_text(name)` over `options.text(name)`: `raw_text` inspects plain strings, numbers, dates, and resolved built-in values directly without invoking `CustomFunctions`.

### `FunctionContext` and errors

| Item | Meaning |
|---|---|
| `ctx.locale()` | Active formatting locale (the message's locale, or `u:locale`). |
| `ctx.operand_is_fallback()` | `true` if the operand came from a failed variable or expression. |
| `ctx.report(move err)` | Records a non-fatal diagnostic while still returning a resolved value. |
| `fail .BadOperand(reason)` | Placeholder renders fallback; records `FormatError.BadOperand`. |
| `fail FunctionError.bad_option(opt, wanted)` | Placeholder renders fallback; records `FormatError.BadOption`. |
| `fail .Failed(reason)` | Placeholder renders fallback; records `FormatError.Function`. |

## Formatting with the locale

A custom function can call `bintl` formatters directly using `ctx.locale()` (for example, shifting integer cents by `e-2` with exact decimal parsing):

```blood
layer CentsFunctions: bi18n.CustomFunctions {
    pub fn call(
        name: str,
        mut ctx: bi18n.FunctionContext,
        operand: Option<bi18n.Value>,
        options: bi18n.Options,
    ) -> Option<bi18n.ResolvedValue> fails { bi18n.FunctionError } {
        if name != "my:cents" {
            return .None
        }
        let .Some(.Number(cents)) = operand else {
            fail .BadOperand("`:my:cents` needs a number of cents")
        }
        let .Some(currency) = options.raw_text("currency") else {
            fail bi18n.FunctionError.bad_option("currency", "an ISO 4217 code")
        }
        let amount: bintl.Number = match (try bintl.Number.parse("${cents.to_str()}e-2")) {
            .Ok(n) => n
            .Err(_) => fail .BadOperand("not a whole number of cents")
        }
        let formatter: bintl.NumberFormatter = match (try bintl.NumberFormatter.new(ctx.locale(), bintl.NumberOptions.currency(currency))) {
            .Ok(f) => f
            .Err(err) => fail .Failed(err.to_str())
        }
        .Some(.Text(formatter.format(amount)))
    }

    pub fn format_custom(val: bi18n.CustomValue) -> str fails { bi18n.FunctionError } {
        fail .Failed("unexpected custom value `${val.tag}`")
    }

    pub fn select_custom(val: bi18n.CustomValue, keys: [str]) -> Option<Vec<u64>> {
        .None
    }
}

provide { bi18n.IdentityNormalizer, CentsFunctions, bintl.GregorianCalendar } {
    let formatter: bi18n.MessageFormatter = bi18n.MessageFormatter.new(bintl.parse_locale("de-DE")?)
    let message: bi18n.Message = bi18n.Message.parse(r"Gesamt: {$total :my:cents currency=EUR}")?
    assert formatter.format(message, bi18n.Args.new().with_i64("total", 1999i64)).text == "Gesamt: 19,99\u{a0}€"
}
```

## A function that selects

Implement `select_custom` to match keys in `.match`. Return `.Some(indices)` ordered best-first, `.Some([])` to match only `*` without an error, or `.None` to report `FormatError.BadSelector`:

```blood
layer BucketFunctions: bi18n.CustomFunctions {
    pub fn call(
        name: str,
        mut ctx: bi18n.FunctionContext,
        operand: Option<bi18n.Value>,
        options: bi18n.Options,
    ) -> Option<bi18n.ResolvedValue> fails { bi18n.FunctionError } {
        if name != "my:bucket" {
            return .None
        }
        let .Some(.Number(num)) = operand else {
            fail .BadOperand("`:my:bucket` needs a number")
        }
        let n: f64 = num.to_f64()
        let label: str = if n < 10.0 {
            "small"
        } else if n < 100.0 {
            "medium"
        } else {
            "large"
        }
        .Some(.Custom(bi18n.CustomValue {
            tag: "bucket"
            payload: num.to_str()
            extra: label
            code: 0u64
            flags: 0u32
        }))
    }

    pub fn format_custom(val: bi18n.CustomValue) -> str fails { bi18n.FunctionError } {
        if val.tag == "bucket" {
            return val.payload.clone()
        }
        fail .Failed("unknown custom value")
    }

    pub fn select_custom(val: bi18n.CustomValue, keys: [str]) -> Option<Vec<u64>> {
        if val.tag != "bucket" {
            return .None
        }
        let out: Vec<u64> = []
        for i in 0u64..keys.len() {
            if keys[i] == val.extra {
                out.push(i)
                break
            }
        }
        .Some(out)
    }
}

provide { bi18n.IdentityNormalizer, BucketFunctions, bintl.GregorianCalendar } {
    let fmt: bi18n.MessageFormatter = bi18n.MessageFormatter.new(bintl.parse_locale("en")?)
    let msg: bi18n.Message = bi18n.Message.parse(
        ".input {$$files :my:bucket}\n.match $$files\nsmall  {{A few files.}}\nmedium {{Some files.}}\n*      {{Many files.}}",
    )?
    assert fmt.format(msg, bi18n.Args.new().with_i64("files", 3i64)).text == "A few files."
    assert fmt.format(msg, bi18n.Args.new().with_i64("files", 42i64)).text == "Some files."
    assert fmt.format(msg, bi18n.Args.new().with_i64("files", 500i64)).text == "Many files."
}
```

## Composing with built-ins

Because `ResolvedValue` is a closed enum, match on it directly — no downcasting is required:

```blood
pub fn digits(value: bi18n.Value) -> Option<str> {
    match value {
        .Number(number) => .Some(number.to_str())
        .String(text) => .Some(text.clone())
        .Resolved(.Number(nv)) => .Some(nv.shown().to_str())
        .Resolved(.Text(text)) => .Some(text.clone())
        _ => .None
    }
}

assert digits(bi18n.Value.from_i64(7i64)) == .Some("7")
assert digits(.String("x")) == .Some("x")
```

With that, `.local $n = {$x :number minimumFractionDigits=2}` followed by `{$n :my:thing}` passes your function the rounded and padded `NumberValue`.

:::tip How the conformance suite uses `CustomFunctions`
The Unicode Working Group's test functions (`:test:function`, `:test:select`, `:test:format`) are implemented with `layer ConformanceFunctions: CustomFunctions` in `pkg/bi18n/tests/conformance_tests.blood` and `layer NfcConformanceFunctions` in `pkg/bi18n_nfc/tests/nfc_tests.blood`.
:::

Next: [Cookbook](./cookbook.md), or [Testing and conformance](./testing.md).
