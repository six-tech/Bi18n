# Bi18n

Pure-Blood Unicode MessageFormat 2 translation workspace, ported from `dXn.I18n v0.1.2` (`db88a11b`) on top of `BIntl` with zero `unsafe`.

## Workspace Packages

| Package | Path | Role |
| --- | --- | --- |
| `bi18n` | `pkg/bi18n` | Core MF2 parser, validator, runtime, built-ins, `Bundle`, `Translator`, ergonomic API (`caps: []`) |
| `bi18n.nfc` | `pkg/bi18n_nfc` | Opt-in Unicode NFC normalization (`layer UnicodeNfc: bi18n.Normalizer`, `caps: []`) |
| `bi18n.check` | `pkg/bi18n_check` | Catalog validator & typed Blood `t_*` wrapper codegen (`caps: [.Fs]`, dep `toml`) |

## Cross-Repo Dependency

During offline development, an untracked dev-only parent `../workspace.blood` groups `BIntl/pkg/*` and `Bi18n/pkg/*` so `pkg/bi18n/package.blood` resolves `bintl` via strictly relative `.Path { path: "../../../BIntl/pkg/bintl" }`. Run workspace commands from `..` (`Six/`) with `blood --db .blood/worker-<name> ...` (all member manifests omit `batches:` so default discovery works both under `../workspace.blood` and standalone). For standalone releases, switch `pkg/bi18n/package.blood` to a pinned `https://` `.Git` dependency:

```blood
Dep {
    name: "bintl"
    source: .Git { url: "https://github.com/dXnSix/BIntl", tag: "v0.1.2", path: "pkg/bintl" }
}
```

## Verification

```sh
blood check
blood lint
blood test --release --all-reaching
```
