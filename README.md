# Bi18n

[![CI](https://github.com/six-tech/Bi18n/actions/workflows/ci.yml/badge.svg)](https://github.com/six-tech/Bi18n/actions/workflows/ci.yml)

Pure-Blood Unicode MessageFormat 2 translation workspace, ported from `dXn.I18n v0.1.2` (`db88a11b`) on top of `BIntl` with zero `unsafe`.

Documentation: https://six-tech.github.io/Bi18n/

## Workspace Packages

| Package | Path | Role |
| --- | --- | --- |
| `bi18n` | `pkg/bi18n` | Core MF2 parser, validator, runtime, built-ins, `Bundle`, `Translator`, ergonomic API (`caps: []`) |
| `bi18n.nfc` | `pkg/bi18n_nfc` | Opt-in Unicode NFC normalization (`layer UnicodeNfc: bi18n.Normalizer`, `caps: []`) |
| `bi18n.check` | `pkg/bi18n_check` | Catalog validator & typed Blood `t_*` wrapper codegen (`caps: [.Fs]`, dep `toml`) |

## Cross-Repo Dependency

Standalone builds and releases resolve `bintl` via the pinned Git tag in `pkg/bi18n/package.blood`:

```blood
Dep {
    name: "bintl"
    source: .Git { url: "https://github.com/six-tech/BIntl.git", tag: "v0.1.2", path: "pkg/bintl" }
}
```

For offline co-development against a sibling `../BIntl` checkout, an untracked parent `../workspace.blood` can group `BIntl/pkg/*` and `Bi18n/pkg/*` with a local `.Path { path: "../../../BIntl/pkg/bintl" }` override (all member manifests omit `batches:` so default discovery works both standalone and under a parent workspace).

## Verification

```sh
blood check
blood lint
blood test --release --all-reaching
```
