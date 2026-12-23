---
title: Cookbook
description: Practical Blood recipes for Bi18n - loading JSON resources, passing platform locales, comparing catalogs in tests, codegen drift tests, and enum message ids.
group: Guides
order: 140
---

Short, idiomatic Blood recipes for common translation tasks.

## Load translations from disk or embedded JSON

Keep `bi18n` pure (`caps: []`) and load JSON strings at your app boundary where `std.sys.Fs` is available:

```blood
pub fn build_translator(dir: str, user_tag: str) -> bi18n.Translator needs { std.sys.Fs, bi18n.Normalizer } fails { std.sys.IoError, std.Malformed, bintl.IntlError, bi18n.LoadError } {
    let tr: bi18n.Translator = bi18n.Translator.new(bintl.parse_locale("en")?)
    for tag in ["en", "hr"] {
        let b: bi18n.Bundle = bi18n.Bundle.new(bintl.parse_locale(tag)?)
        let json: str = std.sys.Fs.read_text("$dir/$tag.json")?
        b.add_json(json)?
        tr.add_bundle(b)
    }
    tr.set_locale(bintl.parse_locale(user_tag)?)
    tr
}
```

For zero-I/O targets, store JSON literals directly in a `.blood` module and pass them to `bundle.add_json(...)`.

## Use a platform language tag safely

`bi18n` reads no OS settings. Parse whatever BCP 47 or POSIX tag (e.g. `pt_BR.UTF-8`) your host reports, and fall back to `"und"` when missing or invalid so lookup proceeds directly to fallbacks and the default locale:

```blood
pub fn follow_system(mut tr: bi18n.Translator, platform_tag: Option<str>) {
    let fallback_und: bintl.Locale = bintl.Locale {
        language: "und"
        script: .None
        territory: .None
        u_extensions: []
    }
    let locale: bintl.Locale = match platform_tag {
        .Some(tag) => match (try bintl.parse_locale(tag)) {
            .Ok(parsed) => parsed
            .Err(_) => fallback_und
        }
        .None => fallback_und
    }
    tr.set_locale(move locale)
}
```

## Compare translations against the default locale

Using `Message.arguments()`, a unit test can verify that every key in the default locale exists in every translation and that no translation references an unexpected variable:

```blood
pub fn compare_bundles(default_b: bi18n.Bundle, translated: bi18n.Bundle) -> Vec<str> needs { bi18n.Normalizer } {
    let problems: Vec<str> = []
    let ids: Vec<str> = default_b.ids()
    ids.sort()
    for id in ids {
        let (.Some(orig), .Some(msg)) = (default_b.get(id), translated.get(id)) else {
            problems.push("$id: not translated")
            continue
        }
        let known: Vec<str> = orig.arguments()
        for arg in msg.arguments() {
            if !known.contains(arg) {
                problems.push("$id: uses $$$arg, which the default does not pass")
            }
        }
    }
    problems
}
```

For full multi-file catalog validation with typo suggestions and typed wrapper generation, use [`bi18n.check`](./macros.md#catalog-validation-with-bi18ncheck).

## Keep generated typed wrappers in sync (drift test)

In a test inside your package, regenerate wrappers with `bi18n_check.generate_blood` and assert byte-for-byte equality with your checked-in module (the exact pattern used in `pkg/bi18n_check/tests/codegen_tests.blood`):

```blood
test "generated_messages_stay_in_sync" {
    provide { std.sys.SystemFs, bi18n_nfc.UnicodeNfc } {
        let settings: bi18n_check.Settings = bi18n_check.Settings.default()
        let cat: bi18n_check.Catalog = bi18n_check.load_catalog(".", settings)?
        let emitted: str = bi18n_check.generate_blood(cat, settings, bi18n_check.CodegenOptions.default())?
        let checked_in: str = std.sys.Fs.read_text("src/messages.blood")?
        assert emitted == checked_in
    }
}
```

## Map an enum to stable message ids

```blood
enum Status {
    Draft
    Published
}

pub fn Status.message_id(s: Status) -> str {
    match s {
        .Draft => "status.draft"
        .Published => "status.published"
    }
}

provide { bi18n.IdentityNormalizer, bi18n.NoCustomFunctions, bintl.GregorianCalendar } {
    let en: bi18n.Bundle = bi18n.Bundle.new(bintl.parse_locale("en")?)
    en.add_json(r#"{ "status": { "draft": "Draft", "published": "Published" } }"#)?
    let tr: bi18n.Translator = bi18n.Translator.new(bintl.parse_locale("en")?)
    tr.add_bundle(en)

    assert bi18n.t0(tr, Status.Published.message_id()) == "Published"
    assert bi18n.t0(tr, Status.Draft.message_id()) == "Draft"
}
```

## Other tasks

| Task | Page |
|---|---|
| Bold text and links in a sentence | [Markup and parts](./markup-and-parts.md) |
| Convert a Unix timestamp to local time | [Dates and times](./dates-and-times.md#there-is-no-time-zone) |
| "Ana and 4 others" | [Selecting variants](./matching.md#plurals-with-an-offset) |
| Prices without floating-point rounding | [Numbers and money](./numbers.md#arguments-and-exact-decimals) |
| Custom formatting or selection function | [Custom functions](./custom-functions.md) |
| Right-to-left text | [Text direction](./bidi.md) |
