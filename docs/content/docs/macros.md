---
title: Helpers and codegen
description: Ergonomic call-site helpers (args, t, t0, t_args, arg_*) in bi18n, service seams for frameworks, and bi18n.check for catalog validation and typed Blood t_* wrapper generation.
group: Translating
order: 105
---

Instead of Rust procedural macros, Bi18n separates call-site ergonomics from catalog validation:

1. `bi18n` (`pkg/bi18n/src/ergonomics.blood`, `caps: []`) provides compact Blood helper functions: `args`, `t0`, `t`, `t_args`, `arg_str`, `arg_i64`, `arg_f64`, `arg_num`, `arg_dt`, and `arg_resolved`.
2. `bi18n.check` (`pkg/bi18n_check`, `caps: [.Fs]`, dep `toml`) validates locale JSON catalogs against a default locale with typo suggestions and emits deterministic, typed Blood `t_*` wrapper functions.

## Call-site helpers in `bi18n`

```blood
provide { bi18n.IdentityNormalizer, bi18n.NoCustomFunctions, bintl.GregorianCalendar } {
    let en: bi18n.Bundle = bi18n.Bundle.new(bintl.parse_locale("en")?)
    en.add_json(r#"{
      "hello": "Hello, {$name}!",
      "items": ".input {$count :number}\n.match $count\none {{One item}}\n* {{{$count} items}}",
      "welcome": "Welcome!"
    }"#)?
    let tr: bi18n.Translator = bi18n.Translator.new(bintl.parse_locale("en")?)
    tr.add_bundle(en)

    assert bi18n.t0(tr, "welcome") == "Welcome!"
    assert bi18n.t(tr, "hello", [bi18n.arg_str("name", "Ana")]) == "Hello, Ana!"
    assert bi18n.t(tr, "items", [bi18n.arg_i64("count", 1200i64)]) == "1,200 items"

    let a: bi18n.Args = bi18n.args([
        bi18n.arg_str("name", "Ana"),
        bi18n.arg_i64("count", 3i64),
        ("user-id", bi18n.Value.from_u64(42u64)),
        bi18n.arg_str("type", "admin"),
    ])
    assert a.len() == 4u64
}
```

| Helper | Signature summary |
|---|---|
| `args(pairs: [(str, Value)]) -> Args` | Builds `Args`, normalizing keys via `Normalizer`. Later entries replace earlier ones. |
| `t0(tr, id) -> str` | Formats `id` with empty `Args`. |
| `t(tr, id, pairs) -> str` | Formats `id` with `args(pairs)`. |
| `t_args(tr, id, a) -> str` | Formats `id` with pre-built `Args`. |
| `arg_str(name, value)` | `(name, Value.String(value))` |
| `arg_i64(name, value)` | `(name, Value.from_i64(value))` |
| `arg_f64(name, value)` | `(name, Value.from_f64(value))` |
| `arg_num(name, move value)` | `(name, Value.Number(value))` |
| `arg_dt(name, value)` | `(name, Value.DateTime(value))` |
| `arg_resolved(name, move value)` | `(name, Value.Resolved(value))` |

All `t*` helpers delegate to `Translator.format`, so missing messages and formatting errors follow your `MissingMessage` setting without aborting.

### Framework service seam

Apps and UI frameworks can wrap `Translator` in a Blood `service` so call sites do not pass `tr` explicitly:

```blood
priv service I18nService {
    fn translate(id: str, a: bi18n.Args) -> str
}

priv layer AppI18n(tr: bi18n.Translator): I18nService needs { bi18n.Normalizer, bi18n.CustomFunctions, bintl.CalendarSystem } {
    pub fn translate(id: str, a: bi18n.Args) -> str {
        tr.format(id, a)
    }
}

priv fn greet() -> str needs { I18nService, bi18n.Normalizer } {
    I18nService.translate("hello", bi18n.args([bi18n.arg_str("name", "Iva")]))
}
```

## Catalog validation with `bi18n.check`

Add `bi18n.check` as a dependency (or test/build helper) for packages that validate locale JSON files on disk (`caps: [.Fs]`):

```blood
Dep { name: "bi18n.check", source: .Git { url: "https://github.com/six-tech/Bi18n.git", tag: "v0.1.2", path: "pkg/bi18n_check" } }
```

Configure catalog settings in `bi18n.toml` beside your package manifest:

```toml
[bi18n]
messages = "locales"              # directory relative to manifest_dir (default)
default-locale = "en"             # locale every id must exist in (default)
default-namespace = "translation" # namespace whose ids omit `<ns>.` (optional)
```

Catalog layout supports both flat `<locale>.json` files and namespaced `<locale>/<namespace>.json` files. Files in the default namespace omit the prefix; all other namespaces prefix ids with `<namespace>.`.

Validation checks:

- `check_id_literal(is_literal, id)` verifies static literal message ids.
- `check_call(catalog, settings, id, args)` checks that `id` exists in the default locale (suggesting the closest match via Unicode scalar Levenshtein distance `closest`), checks every locale's message parses cleanly under `bi18n_nfc.UnicodeNfc`, rejects duplicate arguments, rejects unknown arguments, and reports arguments read by any translation that the call omitted.
- `check_t(manifest_dir, id, args)` and `check_with_defaults(manifest_dir, id, args, defaults)` load settings and catalog files from disk (`needs { std.sys.Fs }`) and return `CheckResult { files, errors }`.

Typical diagnostics:

```text
no message `cart.itmes` in the default locale `en` (`locales`); did you mean `cart.items`?
message `cart.items` has no argument `$cuont`; it takes `$count`
message `greeting` needs the argument `$gender`, which its `hr` translation reads
```

## Typed Blood wrapper codegen (`generate_blood`)

`bi18n_check.generate_blood(catalog, settings, options)` emits deterministic, lint-clean Blood source containing one `pub fn <prefix><id>(...)` wrapper per message in the default locale:

```blood
provide { std.sys.SystemFs } {
    let settings: bi18n_check.Settings = bi18n_check.Settings {
        messages: "locales"
        default_locale: "en"
        default_namespace: .Some("translation")
    }
    let catalog: bi18n_check.Catalog = bi18n_check.load_catalog("my_app", settings)?
    let options: bi18n_check.CodegenOptions = bi18n_check.CodegenOptions.default() // namespace messages, prefix t_
    let blood_source: str = bi18n_check.generate_blood(catalog, settings, options)?
    std.sys.Fs.write_text("my_app/src/messages_gen.blood", blood_source)?
}
```

How parameter types are inferred across all locales (`infer_param_types` / `merge_message_params`):

| MF2 annotation | Emitted Blood type |
|---|---|
| `:string` | `str` |
| `:number`, `:integer`, `:offset`, `:percent`, `:currency` | `bintl.Number` |
| `:date`, `:time`, `:datetime` | `bintl.DateTime` |
| Unannotated or conflicting across locales | `bi18n.Value` |

Identifiers are sanitized deterministically (`user-id` -> `user_id`, `cart.items` -> `cart_items`, Blood keywords and `tr` get a trailing `_`, leading digits get `_`, collisions get `_2`, `_3`, ...). Literal `$` characters inside message ids are escaped as `$$`.

For example, given `cart.items`, `checkout.title`, `checkout.total`, `greeting`, and `profile`, `generate_blood` emits functions like:

```blood
// GENERATED by bi18n.check - DO NOT EDIT BY HAND.
namespace messages

/// Formats message `cart.items`.
pub fn t_cart_items(tr: bi18n.Translator, count: bintl.Number) -> str needs { bi18n.Normalizer, bi18n.CustomFunctions, bintl.CalendarSystem } {
    bi18n.t(tr, "cart.items", [
        bi18n.arg_num("count", count.clone())
    ])
}

/// Formats message `checkout.title`.
pub fn t_checkout_title(tr: bi18n.Translator) -> str needs { bi18n.Normalizer, bi18n.CustomFunctions, bintl.CalendarSystem } {
    bi18n.t0(tr, "checkout.title")
}

/// Formats message `greeting`.
pub fn t_greeting(tr: bi18n.Translator, gender: str, name: bi18n.Value) -> str needs { bi18n.Normalizer, bi18n.CustomFunctions, bintl.CalendarSystem } {
    bi18n.t(tr, "greeting", [
        bi18n.arg_str("gender", gender)
        ("name", name.clone())
    ])
}
```

Checking generated wrappers into source control lets `blood check`, `blood lint`, and a drift test (see `pkg/bi18n_check/tests/codegen_tests.blood` and `generated_messages.blood`) catch missing ids, renamed arguments, or type mismatches at compile time.

Next: [Arguments and values](./arguments.md).
