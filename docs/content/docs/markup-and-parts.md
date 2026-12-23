---
title: Markup and parts
description: Put bold text and links in translations with MessageFormat 2 markup, and render them with format_to_parts, which returns text, values, fallbacks, and markup separately.
group: Messages
order: 40
---

Translators decide where emphasis and links belong inside a sentence, and word order varies by language. MF2 markup marks those spans, and `format_to_parts` returns structured `Part` values so your UI renders them cleanly without string parsing.

## Markup in a message

```blood
provide { bi18n.IdentityNormalizer, bi18n.NoCustomFunctions, bintl.GregorianCalendar } {
    let bundle: bi18n.Bundle = bi18n.Bundle.new(bintl.parse_locale("en")?)
    bundle.add_json(r#"{ "terms": "Read the {#link href=$url}terms{/link} first." }"#)?
    let tr: bi18n.Translator = bi18n.Translator.new(bintl.parse_locale("en")?)
    tr.add_bundle(bundle)

    let a: bi18n.Args = bi18n.Args.new().with_str("url", "https://example.com/terms")
    // As plain text, markup is omitted.
    assert tr.format("terms", a) == "Read the terms first."
}
```

| Markup | Kind | Meaning |
|---|---|---|
| `{#name}` | `MarkupKind.Open` | Starts a span: `{#b}`. |
| `{/name}` | `MarkupKind.Close` | Ends it: `{/b}`. |
| `{#name/}` | `MarkupKind.Standalone` | Stands alone: `{#img src=\|a.png\| /}`. |

Names can be bare (`b`, `link`) or namespaced (`html:img`). Options are `name=value` with a literal or `$variable`. Bi18n does not validate nesting or matching open/close tags; that belongs to your renderer. Attributes (`@name`) are parsed on the AST and omitted from `Part`.

## Format to parts

`Translator.format_to_parts(id, args)` returns `Option<Formatted<Vec<Part>>>`: `.None` when no bundle contains the message, otherwise the parts and any `FormatError` entries. For a single message, call `MessageFormatter.format_to_parts(msg, args)`.

```blood
provide { bi18n.IdentityNormalizer, bi18n.NoCustomFunctions, bintl.GregorianCalendar } {
    let bundle: bi18n.Bundle = bi18n.Bundle.new(bintl.parse_locale("en")?)
    bundle.add_json(r#"{ "terms": "Read the {#link href=$url}terms{/link} first." }"#)?
    let tr: bi18n.Translator = bi18n.Translator.new(bintl.parse_locale("en")?)
    tr.add_bundle(bundle)

    let a: bi18n.Args = bi18n.Args.new().with_str("url", "https://example.com/terms")
    let .Some(formatted) = tr.format_to_parts("terms", a) else { return () }
    assert formatted.errors.is_empty()
    assert formatted.text[0u64] == .Text("Read the ")
    let expected_opts: Vec<(str, bi18n.Value)> = [("href", .String("https://example.com/terms"))]
    assert formatted.text[1u64] == .Markup {
        kind: .Open
        name: "link"
        options: expected_opts
    }
    assert formatted.text[2u64] == .Text("terms")
    assert formatted.text[3u64] is .Markup { kind: .Close, .. }
}
```

### The four `Part` variants

| `Part` | Payload | Produced for |
|---|---|---|
| `Text(str)` | Literal pattern text with escapes resolved. | Text between placeholders. |
| `Value { function: Option<str>, text: str }` | Formatted (and possibly bidi-isolated) text plus function name if annotated. | `{$n :number}`, `{$name}`. |
| `Fallback(str)` | Fallback text without outer braces (e.g. `"$name"`). | Failed placeholders. |
| `Markup { kind, name, options }` | Markup kind, name, and resolved non-`u:` options in source order. | `{#b}`, `{/b}`, `{#img/}`. |

`Value.function` lets a UI style numbers or money distinctly from plain text. `MessageFormatter.format` wraps `Fallback` entries in `{...}`.

## Rendering parts yourself

Match only known markup names, ignore unknown ones, and escape text and attribute values. Here is a minimal HTML renderer:

```blood
priv fn escape_html(text: str) -> str {
    let out: std.bytes.Bytes = std.bytes.Bytes.new()
    for i in 0u64..text.len() {
        let b: u8 = text.byte(i)
        if b == '&' {
            out.push_str("&amp;")
        } else if b == '<' {
            out.push_str("&lt;")
        } else if b == '>' {
            out.push_str("&gt;")
        } else if b == '"' {
            out.push_str("&quot;")
        } else {
            out.push_byte(b)
        }
    }
    out.into_str_lossy()
}

priv fn find_href(options: [(str, bi18n.Value)]) -> str {
    for opt in options {
        if opt.0 == "href" {
            if opt.1.as_str() is .Some(url) && url.starts_with("https://") {
                return url
            }
        }
    }
    "#"
}

pub fn to_html(parts: [bi18n.Part]) -> str {
    let out: std.bytes.Bytes = std.bytes.Bytes.new()
    for part in parts {
        match part {
            .Text(text) => out.push_str(escape_html(text))
            .Value { text, .. } => out.push_str(escape_html(text))
            .Fallback(name) => out.push_str(escape_html("{$name}"))
            .Markup { kind, name, options } => match (kind, name) {
                (.Open, "b") => out.push_str("<strong>")
                (.Close, "b") => out.push_str("</strong>")
                (.Open, "link") => {
                    out.push_str("<a href=\"")
                    out.push_str(escape_html(find_href(options.view_of())))
                    out.push_str("\">")
                }
                (.Close, "link") => out.push_str("</a>")
                _ => ()
            }
        }
    }
    out.into_str_lossy()
}
```

:::warning Markup is translator-controlled
Translation files control which markup names and option values arrive at your renderer. Allow-list markup names explicitly and validate URLs (for instance, `https://` only) before emitting links.
:::

## Standalone markup and option types

`{#img src=|logo.png| alt=$alt /}` produces a single `Part.Markup` with `kind: .Standalone`. Variable options preserve their original `bi18n.Value` variant (`Number`, `String`, `DateTime`, or `Resolved`). Unresolved option variables are omitted and reported as `FormatError.UnresolvedVariable`.

Next: [Text direction](./bidi.md) for mixed-direction text, or [Errors and fallbacks](./errors.md).
