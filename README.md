https://github.com/renovatebot/renovate/discussions/48596


# Renovate proposes a Temurin hotfix version that mise cannot install

Minimal reproduction for the `mise` manager with `java = "temurin-..."`.

## Current behavior

`mise.toml` pins a regular Temurin release:

```toml
[tools]
java = "temurin-21.0.12+8.0.LTS"
```

Renovate proposes an update to `21.0.13+100000002.0.LTS`:

```
"datasource": "java-version",
"packageName": "java-jdk",
"depName": "java",
"updates": [
  {
    "newVersion": "21.0.13+100000002.0.LTS",
    "newValue": "21.0.13+100000002.0.LTS",
    "updateType": "patch",
    "branchName": "renovate/java"
  },
  {
    "newVersion": "25.0.5+100000002.0.LTS",
    "newValue": "25.0.5+100000002.0.LTS",
    "updateType": "major",
    "branchName": "renovate/major-java"
  }
]
```

See [#1](https://github.com/ntsk/reproduce-mise-jdk/pull/1).

mise does not know that version, so `mise install` fails on the Renovate branch ([failing run](https://github.com/ntsk/reproduce-mise-jdk/actions/runs/47062778251/job/144102119849), mise 2026.12.0), while it passes on `main`:

```
mise ERROR Failed to install core:java@temurin-21.0.13+100000002.0.LTS:
  no metadata found for version temurin-21.0.13+100000002.0.LTS on linux-x64
```

## Expected behavior

Renovate proposes the name mise uses for the same release:

```toml
[tools]
java = "temurin-21.0.13.1+2.0.LTS"
```

## Why it happens

The release is Temurin `21.0.13.1+2` (a hotfix release with a fourth version component).

| Source | Name of that release |
|---|---|
| Adoptium API `semver` (used by the `java-version` datasource) | `21.0.13+100000002.0.LTS` |
| Adoptium API `openjdk_version` | `21.0.13.1+2-LTS` |
| mise catalog (`mise ls-remote java`) | `temurin-21.0.13.1+2.0.LTS` |

- Adoptium folds the hotfix number into the semver build number (`patch * 100000000 + build`).
- Since [jdx/mise-java#647](https://github.com/jdx/mise-java/pull/647) (2026-11-20), mise publishes Temurin hotfix releases under their canonical Java version instead of the Adoptium `semver`. Regular releases are unchanged.
- The `mise` manager still maps `temurin-*` to the `java-version` datasource, which returns the Adoptium `semver` as is.

Regular releases such as `21.0.13+9.0.LTS` have the same name in both places and are not affected.

## Reproduce

Verified with Renovate 45.12.0 (the hosted Mend Renovate app and a local run).

```sh
LOG_LEVEL=debug npx renovate@45.12.0 --platform=local --dry-run=lookup
```

Then look for `"depName": "java"` in the output.
