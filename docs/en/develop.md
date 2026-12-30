# Development and Packaging

[← Back to documentation index](../index.md)

For developers. Regular users should start at the [documentation index](../index.md).

## Layout

```text
.
├── src/                  # module sources (mapped to the ZIP root when packing)
│   ├── bin/              # AdGuardHome.yaml and other runtime files
│   ├── scripts/          # tool.sh / iptables.sh / inotify.sh / debug.sh / base.sh
│   ├── webroot/          # module web UI
│   ├── customize.sh      # installer (always keeps config, drops rules before stopping the core)
│   ├── service.sh        # boot service
│   ├── action.sh         # root manager action button
│   ├── uninstall.sh      # uninstaller (stops the core and drops rules before deleting data)
│   ├── settings.conf     # module configuration
│   ├── module.prop       # module metadata
│   └── META-INF/         # installer
├── docs/                 # user documentation (index.md is the entry, zh/ and en/ hold each language)
├── cache/                # packaging cache for build.sh (git-ignored)
├── output/               # packaging output (created by build.sh)
├── build/                # packaging cache and output for pack.sh (git-ignored)
├── build.sh              # this fork's release script (also downloads FAK-DNS.txt)
├── pack.sh               # upstream's generic packaging script (does not download FAK-DNS)
├── version.json          # arm64 version and update information
└── version-armv7.json    # armv7 version and update information (used by pack.sh)
```

## Local packaging

This fork's release script is `build.sh`:

```shell
./build.sh
```

It:

1. downloads the FAK-DNS rules to `src/bin/data/FAK-DNS.txt`;
2. downloads the latest AdGuardHome (arm64);
3. packs `output/AdGuardHomeForRoot_arm64.zip`;
4. writes `output/checksums.txt`.

Requires `curl`, `tar` and `zip`. Note that `src/bin/data/FAK-DNS.txt` is a build artifact and is not committed.

`pack.sh` (upstream) is used on Linux / macOS / CI: it downloads and caches the latest AdGuardHome, then packs it together with `src/` into a module ZIP.

Requires `curl` or `wget`, `tar`, and one of `zip`, `7z`/`7za`, `python3`:

```shell
./pack.sh          # pack arm64 + armv7
./pack.sh arm64    # pack arm64 only
./pack.sh armv7    # pack armv7 only
```

The script then automatically:

1. Creates the `build` directory if needed.
2. Downloads and caches the latest AdGuardHome (skipped when `build` already has it).
3. Packs AdGuardHome and the contents of `src/` into a ZIP (`build/AdGuardHomeForRoot_<arch>.zip`).

The resulting ZIP mirrors the layout of `src/`, with the AdGuardHome binary at `bin/AdGuardHome`. Because AdGuardHome is kept in `build`, repeated runs do not download it again.

`pack.sh` does **not** download FAK-DNS.txt; the resulting module's AGH will fail to start because `upstream_dns_file` is missing. Unless you put FAK-DNS into `src/bin/data/` yourself, use `build.sh`.

> Maintenance note: when adding a key to `settings.conf`, add a matching line to the `setting_default`
> list in `scripts/base.sh` so existing installs get the new default automatically.

## CI and releases

This fork's automated release is [`update.yml`](../../.github/workflows/update.yml):

1. every day at 23:00 UTC (07:00 Beijing time) it compares the SHA256 of FAK-DNS;
2. on change (or manual `workflow_dispatch`): `versionCode + 1`, `version=YYYYMMDD`;
3. calls `build.sh`, then commits `.upstream_hash` / `module.prop` / `version.json`;
4. creates a Release such as `20261023_v146` with the arm64 zip and `checksums.txt`.

Pushing a tag in the form `YYYYMMDD` triggers upstream's [`pack.yml`](../../.github/workflows/pack.yml), which only publishes releases:

1. Validates that the tag is an 8-digit date (`YYYYMMDD`)
2. Runs `pack.sh all` to build both architectures
3. Creates a GitHub Release with the two ZIPs in `build/`

The workflow can also be run manually, in which case it only verifies packaging and produces nothing downloadable. No build artifacts are uploaded to Actions: installable module ZIPs come only from Releases, use `pack.sh` for local builds. `pack.yml` is not this fork's release path.

Before releasing, update:

- `version.json`: arm64 update source; increment `versionCode`, set `version` to `YYYYMMDD`
- `version-armv7.json`: armv7 update source; keep its version fields in sync with `version.json`
- `src/module.prop`: `version` and `versionCode`; `pack.sh` points armv7 `updateJson` at `version-armv7.json` automatically

## Commit style

The repository uses [Conventional Commits](https://www.conventionalcommits.org/). Common prefixes: `feat`, `fix`, `docs`, `chore`, `ci`, `refactor`.
