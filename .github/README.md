# Ækeynox-ZMK: alpha releases

Unofficial fork of [OneDeadKey/zmk-config-aekeynox](https://github.com/OneDeadKey/zmk-config-aekeynox), running the release process proposed in [#180](https://github.com/OneDeadKey/zmk-config-aekeynox/issues/180) until upstream reviews it.
The keymap is upstream's `main`, synced daily. Once upstream adopts the process, this fork points to the official releases and is archived.

## Use it

- **Your own config**: create a repo from [zmk-config-aekeynox-template](https://github.com/bitxikeria/zmk-config-aekeynox-template), set the Ækeynox version with `revision:` in `config/west.yml` and your options in `config/settings.h`. GitHub Actions builds the firmware on each push.
- **Quacken firmware**: download it from the [Quacken releases](https://github.com/bitxikeria/zmk-keyboard-quacken/releases).

Available options and their defaults: [`include/aekeynox/settings.h`](../include/aekeynox/settings.h).

## Differences from the proposed process

| Proposed process | This fork | Why |
| --- | --- | --- |
| Releases from `OneDeadKey/zmk-config-aekeynox` and `Nuclear-Squid/zmk-keyboard-quacken` | Releases from `bitxikeria/*` | The release PRs await review upstream. |
| Releases built from `main` | Releases built from `release`: upstream `main` plus the release PRs | `main` stays identical to upstream. |
| Stable `vX.Y.Z` and beta `vX.Y.Z-beta.N` releases | Alpha pre-releases only, `v1.1.0-alpha.N` | The process is a draft; the keymap is upstream's. `v1.0.0` is left to upstream, for the Ækeynox commit Quacken `v1.0` was built from. |
| Dependencies pinned to protected tags | Dependencies follow their `aekeynox` branch | The tags must be created in the maintainers' repos. |

Consequence of the last point: Ækeynox depends on `zmk`, `zmk-behavior-dead-key`, `zmk-behavior-mod-hold` and `temper-zmk-config`, resolved when the firmware is built.
Building the same `revision:` later can produce a different firmware if one of them changed. Quacken release zips do not change.
To rebuild a release identically, use the commits listed in its `manifest.lock.yml`.

## Issues

- Keymap and firmware: [upstream issues](https://github.com/OneDeadKey/zmk-config-aekeynox/issues).
- Releases, template, versions: [this fork's issues](https://github.com/bitxikeria/zmk-config-aekeynox/issues).
