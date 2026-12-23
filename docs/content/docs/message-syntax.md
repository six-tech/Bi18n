---
title: Message syntax
description: Write MessageFormat 2 messages - simple and complex messages, placeholders, literals, escapes, .input and .local declarations, options, attributes, and the parse errors you can get.
group: Messages
order: 20
---

A message is a string in the MessageFormat 2 language: text with `{placeholders}` for values that change. This page covers syntax and parsing; [Selecting variants](./matching.md) covers `.match`, and [Markup and parts](./markup-and-parts.md) covers `{#b}`.

## Simple messages

Most messages are text and placeholders. `bi18n.Message.parse` checks the text and validates the data model, and `format` renders it for a locale.

```blood
provide { bi18n.IdentityNormalizer, bi18n.NoCustomFunctions, bintl.GregorianCalendar } {
    let message: bi18n.Message = bi18n.Message.parse(r"Hello, {$name}! You have {$count} new messages.")?
    let args: bi18n.Args = bi18n.Args.new().with_str("name", "Ana").with_i64("count", 1200i64)
    assert message.format(bintl.parse_locale("en")?, args) == "Hello, Ana! You have 1,200 new messages."
    assert message.format(bintl.parse_locale("de")?, args) == "Hello, Ana! You have 1.200 new messages."
}
```

:::tip Escape `$` in Blood string literals
In Blood, regular strings interpolate `$name`. When writing MF2 messages inline, either use a raw string (`r"Hello, {$name}!"`) or double the dollar sign (`"Hello, {$$name}!"`).
:::

`1200` is a number, so it formats with the locale's digits and separators even without a function. `Message.format` uses no bidi isolation and never fails: anything that cannot resolve displays as a fallback. Use [`MessageFormatter`](./errors.md#reading-the-errors) when you need the errors.

### Placeholders

| Placeholder | Meaning |
|---|---|
| `{$name}` | The argument or declared variable `name`. |
| `{$n :number}` | A variable run through a function. |
| `{\|two words\|}` | A quoted literal. `\|` and `\\` escape inside it. |
| `{42}`, `{-1.5e3}`, `{name}` | An unquoted literal: a number or a name. |
| `{\|2026-10-27\| :date}` | A literal run through a function. |
| `{:my:clock}` | A function with no operand. |
| `{#b}`, `{/b}`, `{#img/}` | Markup. |

:::warning A name without $ is text
`Hello {name}` formats as `Hello name`: an unquoted `name` is a literal, not the variable. Variables always start with `$`.
:::

### Text and escapes

Everything outside `{ }` is text. Escape special characters with a backslash: `\{`, `\}` and `\\`. A bare `}` in text is a syntax error. A simple message preserves leading and trailing whitespace exactly.

A simple message cannot start with `.` or `{{`, because that starts a complex message. Wrap such text in a quoted pattern: `{{.hidden file}}` formats as `.hidden file`.

## Complex messages

A message starting with `.input`, `.local`, `.match`, or `{{` is complex. It has declarations followed by one body: a quoted pattern `{{ ... }}` or a `.match` matcher.

```blood
provide { bi18n.IdentityNormalizer, bi18n.NoCustomFunctions, bintl.GregorianCalendar } {
    let message: bi18n.Message = bi18n.Message.parse(
        ".input {$$when :datetime dateStyle=long}\n.local $$count = {$$items :integer}\n{{{$$count} items ship on {$$when}.}}",
    )?
    let args: bi18n.Args = bi18n.Args.new()
        .with_datetime("when", bintl.DateTime.date(2026i32, 10u8, 27u8)?)
        .with_f64("items", 2.6)
    assert message.format(bintl.parse_locale("en")?, args) == "3 items ship on October 27, 2026."
}
```

Whitespace between declarations, selectors, keys, and quoted patterns is free, so complex messages fit on one line in JSON resources (or with `\n` escapes). Inside `{{ }}` whitespace is exact.

### Declarations

| Declaration | Effect |
|---|---|
| `.input {$name :fn options}` | Re-declares argument `name` with a function. Later uses of `$name` format that way, and a matcher can select on it. The operand must be `$name` itself. |
| `.local $name = {...}` | Binds a new variable to an expression: a literal, a variable, or either run through a function. |

A declared variable carries its options forward. In `.local $n = {$x :number minimumFractionDigits=2}`, every `{$n}` shows two fraction digits, and `{$n :offset add=1}` preserves them.

Declarations run in order, and each variable can be declared once. A duplicate declaration, a `.local` referencing itself (`.local $x = {$x :number}`), or a declaration appearing after an earlier declaration already read that variable all fail with `DataModelError.DuplicateDeclaration`. If a `.local` fails at format time, placeholders referencing it fall back to `{$x}`.

## Options and attributes

Options follow the function name as `name=value`, where `value` is a literal or a variable (`maximumFractionDigits=$digits`). Spaces around `=` are allowed, option names are case-sensitive, and repeating an option name is a data-model error. See [Built-in functions](./functions.md) for supported options.

Attributes (`@name` or `@name=value`) never affect formatted output. They carry metadata for tools, such as `{$brand @translate=no}`, and are preserved in the parsed syntax tree.

Function names may be namespaced (`:my:money`). Put custom functions in your own namespace so they never clash with future built-ins ([Custom functions](./custom-functions.md)). The `u:` option namespace is reserved for `u:locale`, `u:dir`, and `u:id`.

## Parse errors

`Message.parse` and `Bundle.add` fail with `ParseError` (`Bundle.add_json` collects them in [`LoadError`](./bundles.md#when-a-resource-is-wrong)). A `.Syntax` error carries the UTF-8 byte offset and what was expected:

```blood
provide { bi18n.IdentityNormalizer } {
    let err1: bi18n.ParseError = match (try bi18n.Message.parse(r"Hello {$name")) {
        .Err(e) => e
        .Ok(_) => fail .Syntax { offset: 0u64, expected: "unreachable" }
    }
    assert err1 is .Syntax { offset: 12u64, .. }
    assert err1.to_str() == "syntax error at byte 12: expected `}`"

    let err2: bi18n.ParseError = match (try bi18n.Message.parse(r".input {$n :number} .match $n one {{One}}")) {
        .Err(e) => e
        .Ok(_) => fail .Syntax { offset: 0u64, expected: "unreachable" }
    }
    assert err2 == .DataModel(.MissingFallbackVariant)
}
```

A `.DataModel` error means the message parsed syntactically but violated a MessageFormat 2 data-model rule:

| `DataModelError` | Cause |
|---|---|
| `VariantKeyMismatch` | A variant has more or fewer keys than the matcher has selectors. |
| `MissingFallbackVariant` | No variant has only `*` keys. |
| `MissingSelectorAnnotation(str)` | A selector has no function, directly or through its declarations. |
| `DuplicateDeclaration(str)` | A variable is declared twice, or after an earlier declaration used it. |
| `DuplicateOptionName(str)` | A function or markup gives an option twice. |
| `DuplicateVariant` | Two variants have the same normalized keys (NFC when `bi18n_nfc.UnicodeNfc` is provided). |

Parsing is the only stage where these errors occur. Once a `Message` exists, formatting it cannot produce a syntax or data-model error.

## The parsed form

`Message.syntax()` returns the parsed `MessageSyntax { declarations, body }`, where `body` is `Body.Pattern(Vec<PatternPart>)` or `Body.Matcher(Matcher)`. Use it for tooling such as extracting referenced variables:

```blood
provide { bi18n.IdentityNormalizer } {
    let message: bi18n.Message = bi18n.Message.parse(r"Hi {$name}, you have {$count :number} items.")?
    let .Pattern(pattern) = message.syntax().body else {
        return ()
    }
    let names: Vec<str> = []
    for part in pattern {
        if part is .Expression(expr) {
            if expr.operand is .Some(.Variable(name)) {
                names.push(name)
            }
        }
    }
    assert names == ["name", "count"]
    assert message.source() == r"Hi {$name}, you have {$count :number} items."
}
```

You can also call `bi18n.parse_syntax(source)` directly to obtain a `MessageSyntax` without wrapping it in a `Message`, and `msg.arguments()` to get sorted unique external argument names (excluding `.local` declarations).

Next: [Selecting variants](./matching.md) for plurals and `.match`, or [Built-in functions](./functions.md) for what goes after the colon.
