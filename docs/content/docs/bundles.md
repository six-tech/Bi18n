---
title: Bundles and JSON
description: Load one language's messages into a Bundle from JSON resources with nested ids, prefixes, and merging, keeping valid messages even when siblings fail to parse.
group: Translating
order: 90
---

A `Bundle` holds one locale's compiled messages indexed by dotted id. Build one per locale from JSON text read by your application (`std.sys.Fs`, embedded strings, or HTTP), then register it on a [`Translator`](./translator.md). `bi18n` itself has `caps: []` and performs no I/O.

```blood
provide { bi18n.IdentityNormalizer } {
    let bundle: bi18n.Bundle = bi18n.Bundle.new(bintl.parse_locale("en")?)
    bundle.add_json(r#"{
      "app": { "title": "Shop" },
      "cart": {
        "title": "Your cart",
        "empty": "Nothing here yet.",
        "total": "Total: {$amount :currency currency=EUR}"
      }
    }"#)?

    assert bundle.contains("cart.title")
    assert bundle.len() == 4u64
    assert bundle.locale().to_str() == "en"
}
```

## The JSON format

A resource is a single RFC 8259 JSON object parsed via `std.json.Cursor`. Every string leaf is compiled as an MF2 message, and nested objects join keys with `.` (`{"cart": {"title": ...}}` becomes `cart.title`). A key may itself contain dots (`"cart.title"` produces the same id).

- Non-string, non-object leaves (numbers, arrays, booleans, `null`) report `MessageError.NotText`.
- Empty strings are valid empty messages.
- Invalid JSON, trailing content, or a non-object root (such as `[1]`) fails with `LoadError.Json(str)` before mutating the bundle.
- Duplicate ids overwrite earlier entries.

Complex messages fit on one line or use `\n` escapes inside JSON strings:

```json
{
  "cart": {
    "summary": ".input {$count :number} .match $count 0 {{Empty.}} one {{One item.}} * {{{$count} items.}}"
  }
}
```

In Blood source, raw strings (`r#"..."#`) avoid escaping double quotes and `$` interpolation.

## Adding messages

| Method | Does |
|---|---|
| `add(id, source)` | Parses one message and inserts under `id` (fails with `ParseError`). |
| `add_json(json)` | Validates and loads every message in a JSON object (fails with `LoadError`). |
| `add_json_with_prefix(prefix, json)` | Same as `add_json`, prefixing all ids with `<prefix>.` when `prefix` is non-empty. |
| `merge(move other)` | Moves all entries from `other` into this bundle, overwriting colliding ids. |

Prefixes let you organize one JSON file per feature namespace:

```blood
provide { bi18n.IdentityNormalizer } {
    let bundle: bi18n.Bundle = bi18n.Bundle.new(bintl.parse_locale("en")?)
    bundle.add_json_with_prefix("checkout", r#"{ "title": "Checkout", "pay": "Pay {$amount :currency currency=EUR}" }"#)?
    bundle.add_json_with_prefix("profile", r#"{ "title": "Your profile" }"#)?
    bundle.add("app.name", "Shop")?

    let ids: Vec<str> = bundle.ids()
    ids.sort()
    assert ids == ["app.name", "checkout.pay", "checkout.title", "profile.title"]
}
```

`get(id)` returns `Option<Message>`, which can also format standalone:

```blood
provide { bi18n.IdentityNormalizer, bi18n.NoCustomFunctions, bintl.GregorianCalendar } {
    let bundle: bi18n.Bundle = bi18n.Bundle.new(bintl.parse_locale("en")?)
    bundle.add("hello", r"Hello, {$name}!")?
    let .Some(message) = bundle.get("hello") else { return () }
    assert message.format(bundle.locale(), bi18n.Args.new().with_str("name", "Ana")) == "Hello, Ana!"
}
```

## When a resource is wrong

`add_json` validates the entire JSON document first. Once the document is valid JSON with an object root, it keeps every valid message even when siblings fail, then fails with `LoadError.Messages` listing the skipped entries:

```blood
provide { bi18n.IdentityNormalizer } {
    let bundle: bi18n.Bundle = bi18n.Bundle.new(bintl.parse_locale("en")?)
    let err: bi18n.LoadError = match (try bundle.add_json(r#"{ "ok": "Fine", "broken": "{$x", "count": 3 }"#)) {
        .Err(e) => e
        .Ok(_) => fail .Json("expected failures")
    }
    let .Messages(failures) = err else { return () }
    failures.sort_by { a, b => a.0.cmp(b.0) }
    assert failures[0u64].0 == "broken"
    assert failures[0u64].1 is .Parse(_)
    assert failures[1u64] == ("count", .NotText)
    assert bundle.contains("ok")
    assert !bundle.contains("broken")
    assert (try bundle.add_json("not json")) is .Err(.Json(_))
}
```

| `LoadError` | Meaning |
|---|---|
| `Json(str)` | Invalid JSON, trailing content, or non-object root. Bundle is unchanged. |
| `Messages(Vec<(str, MessageError)>)` | Valid siblings were added; listed entries were skipped (`NotText` or `Parse(ParseError)`). |

`LoadError.to_str()` formats a readable summary:

```text
messages left out: `broken` (syntax error at byte 3: expected `}`); `count` (not text);
```

## Reading bundles

| Method | Returns |
|---|---|
| `locale()` | `bintl.Locale` |
| `get(id)` | `Option<Message>` |
| `contains(id)` | `bool` |
| `ids()` | `Vec<str>` (call `.sort()` if order matters) |
| `len()`, `is_empty()` | Message count helpers |

Next: [The Translator](./translator.md) combines bundles into a lookup chain.
