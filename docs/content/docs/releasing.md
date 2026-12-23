---
title: Releases
description: How Bi18n is versioned and released via Git tags (vX.Y.Z), package.blood manifests, and GitHub Releases.
group: Project
order: 170
---

`Bi18n` is released as annotated Git tags `vX.Y.Z`, each published as a GitHub Release with a source archive and `SHA256SUMS.txt`. Consumers depend on the tag directly from `package.blood` or via `blood pkg add`.

## Depend on a release

```bash
blood pkg add github:six-tech/Bi18n@v0.1.2 --path pkg/bi18n
```

Or in `package.blood`:

```blood
Dep {
    name: "bi18n"
    source: .Git { url: "https://github.com/six-tech/Bi18n.git", tag: "v0.1.2", path: "pkg/bi18n" }
}
```

Use `path: "pkg/bi18n_nfc"` for `bi18n.nfc` and `path: "pkg/bi18n_check"` for `bi18n.check`. Keep any direct `bintl` dependency on the same version tag referenced by `pkg/bi18n/package.blood` (`v0.1.2`). To upgrade, update the tag to a newer release from the [Releases page](https://github.com/six-tech/Bi18n/releases).

## Versioning

While on `0.x`:

| Change | Version bump |
|---|---|
| Bug fixes, performance improvements, additive features | patch (`0.1.2` -> `0.1.3`) |
| Breaking API changes | minor (`0.1.x` -> `0.2.0`) |
| Docs, tests, CI, internal refactors | No standalone release required |

All three workspace manifests (`pkg/bi18n/package.blood`, `pkg/bi18n_nfc/package.blood`, and `pkg/bi18n_check/package.blood`) share the same `version` string, and the release workflow enforces that all three match the tag.

## How a release happens

`.github/workflows/release.yml` runs on every pushed `v*.*.*` tag (or manual `workflow_dispatch` with an existing tag):

1. Validates the tag format (`vX.Y.Z`) and checks out that tag.
2. Verifies that `version:` in `pkg/bi18n/package.blood`, `pkg/bi18n_nfc/package.blood`, and `pkg/bi18n_check/package.blood` all equal `X.Y.Z`.
3. Installs Blood `0.0.19` and runs the full release gate:
   - `blood pkg fetch`
   - `blood check`
   - `blood lint`
   - `blood test --release --all-reaching`
4. Builds `dist/bi18n-X.Y.Z.tar.gz` via `git archive` and generates `dist/SHA256SUMS.txt`.
5. Creates or updates the GitHub Release with install instructions, checksums, and generated release notes.

To cut a new release:

```bash
# 1. Update `version` in pkg/bi18n/package.blood, pkg/bi18n_nfc/package.blood, pkg/bi18n_check/package.blood
# 2. Verify locally: blood check && blood lint && blood test --release --all-reaching
git commit -am "chore: release vX.Y.Z"
git tag -a vX.Y.Z -m "Bi18n vX.Y.Z"
git push origin main vX.Y.Z
```

Next: back to [Get started](./getting-started.md), or the [Cookbook](./cookbook.md).
