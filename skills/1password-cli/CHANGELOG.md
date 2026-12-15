# Changelog

## [1.1.11](https://github.com/zot24/skills/compare/1password-cli-v1.1.10...1password-cli-v1.1.11) (2026-12-15)


### Bug Fixes

* **docs:** sync documentation from upstream ([#382](https://github.com/zot24/skills/issues/382)) ([e12f59c](https://github.com/zot24/skills/commit/e12f59c6321f3848b77202085499751cc730f156))

## [1.1.10](https://github.com/zot24/skills/compare/1password-cli-v1.1.9...1password-cli-v1.1.10) (2026-11-15)


### Bug Fixes

* **docs:** sync documentation from upstream ([#343](https://github.com/zot24/skills/issues/343)) ([4c3a766](https://github.com/zot24/skills/commit/4c3a766e25182e2201f43472aeb50cfcb147c63a))

## [1.1.9](https://github.com/zot24/skills/compare/1password-cli-v1.1.8...1password-cli-v1.1.9) (2026-11-01)


### Bug Fixes

* **docs:** sync documentation from upstream ([#327](https://github.com/zot24/skills/issues/327)) ([634c592](https://github.com/zot24/skills/commit/634c592828b07a03f199981fb73ab71a61313de5))

## [1.1.8](https://github.com/zot24/skills/compare/1password-cli-v1.1.7...1password-cli-v1.1.8) (2026-10-15)


### Bug Fixes

* **docs:** sync documentation from upstream ([#313](https://github.com/zot24/skills/issues/313)) ([1e30af8](https://github.com/zot24/skills/commit/1e30af85904296dbb6a05e6339dfc7ded5ee0fdc))

## [1.1.7](https://github.com/zot24/skills/compare/1password-cli-v1.1.6...1password-cli-v1.1.7) (2026-10-01)


### Bug Fixes

* **docs:** sync documentation from upstream ([#269](https://github.com/zot24/skills/issues/269)) ([0667ed7](https://github.com/zot24/skills/commit/0667ed7f768aaa36ac15cd3fc16016fe01078efd))

## [1.1.6](https://github.com/zot24/skills/compare/1password-cli-v1.1.5...1password-cli-v1.1.6) (2026-09-15)


### Bug Fixes

* **docs:** sync documentation from upstream ([#247](https://github.com/zot24/skills/issues/247)) ([1c79a15](https://github.com/zot24/skills/commit/1c79a158abd4e3d6fa297f5067e35f7e07089484))

## [1.1.5](https://github.com/zot24/skills/compare/1password-cli-v1.1.4...1password-cli-v1.1.5) (2026-09-01)


### Bug Fixes

* **docs:** sync documentation from upstream ([#236](https://github.com/zot24/skills/issues/236)) ([6a33a8e](https://github.com/zot24/skills/commit/6a33a8ef1c9b951c4734e99acebf38944675165a))

## [1.1.4](https://github.com/zot24/skills/compare/1password-cli-v1.1.3...1password-cli-v1.1.4) (2026-08-15)


### Bug Fixes

* **docs:** sync documentation from upstream ([#156](https://github.com/zot24/skills/issues/156)) ([7c9ecd2](https://github.com/zot24/skills/commit/7c9ecd2f4fdd8e91229fc49f66228bcf556e45bd))

## [1.1.3](https://github.com/zot24/skills/compare/1password-cli-v1.1.2...1password-cli-v1.1.3) (2026-08-01)


### Bug Fixes

* **docs:** sync documentation from upstream ([#145](https://github.com/zot24/skills/issues/145)) ([8421efd](https://github.com/zot24/skills/commit/8421efd07bbcdf854c52a1d6f27ce482b44e8a88))

## [1.1.2](https://github.com/zot24/skills/compare/1password-cli-v1.1.1...1password-cli-v1.1.2) (2026-07-07)


### Bug Fixes

* **docs:** sync documentation from upstream ([#133](https://github.com/zot24/skills/issues/133)) ([8ef3d4d](https://github.com/zot24/skills/commit/8ef3d4decb17e4808465c9928b923fa7ac50deb4))

## [1.1.1](https://github.com/zot24/skills/compare/1password-cli-v1.1.0...1password-cli-v1.1.1) (2026-07-07)


### Bug Fixes

* **1password-cli:** sync newly discovered pages with redaction ([58ef712](https://github.com/zot24/skills/commit/58ef712f7381e4a7f4589b318245dfce981dffdf))
* **ci:** redact secret-shaped strings from synced docs ([c4b1ce3](https://github.com/zot24/skills/commit/c4b1ce3ffab059b58820c65c07ecf7d896bcb283))

## [1.1.0](https://github.com/zot24/skills/compare/1password-cli-v1.0.0...1password-cli-v1.1.0) (2026-07-07)


### Features

* add 1password-cli and portainerctl CLI skills ([#122](https://github.com/zot24/skills/issues/122)) ([61a50bb](https://github.com/zot24/skills/commit/61a50bbc66dab8829e0973e1a73df8104f9b530c))


### Bug Fixes

* **commands:** use ${CLAUDE_PLUGIN_ROOT} paths in all command files, correct CLAUDE.md ([62c0feb](https://github.com/zot24/skills/commit/62c0feb31364c1be05c7b42edb8f9751b9f3567c))
* repair sync script, rebuild agent-skills with official Anthropic docs, fix command paths, sync hygiene ([61449aa](https://github.com/zot24/skills/commit/61449aa775d0b59ce99ccd78a5fa2967f9d9b76d))

## 1.0.0

### Features

* **1password-cli:** initial skill — the 1Password CLI (`op` command) for managing 1Password from the terminal and securely loading secrets into scripts and CI
* **docs:** cache 21 upstream pages from 1password.dev/cli (get-started/auth, secret references, op run/inject, items, vaults, service accounts, Connect, shell plugins, SSH, and the command reference), mirroring the upstream URL structure
