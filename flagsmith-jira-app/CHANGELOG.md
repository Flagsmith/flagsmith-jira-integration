# Changelog

## [1.3.1](https://github.com/Flagsmith/flagsmith-jira-integration/compare/v1.3.0...v1.3.1) (2026-12-03)


### Other

* **deps:** bump brace-expansion in /flagsmith-jira-app ([#94](https://github.com/Flagsmith/flagsmith-jira-integration/issues/94)) ([382b089](https://github.com/Flagsmith/flagsmith-jira-integration/commit/382b089a6840dfc74ca1415b53d7c50502f1ae99))

## [1.3.0](https://github.com/Flagsmith/flagsmith-jira-integration/compare/v1.2.1...v1.3.0) (2026-11-20)


### Features

* replace user with org API keys ([#89](https://github.com/Flagsmith/flagsmith-jira-integration/issues/89)) ([60645ee](https://github.com/Flagsmith/flagsmith-jira-integration/commit/60645ee6a19d98291d1da21c21a7d15dd4c21967))


### Bug Fixes

* when connected project(s) don't have any features a loading spinner pops up instead of warning ([#75](https://github.com/Flagsmith/flagsmith-jira-integration/issues/75)) ([74fa8ee](https://github.com/Flagsmith/flagsmith-jira-integration/commit/74fa8ee463705062791f0f46bad28cfc542f6a33))


### Other

* **deps:** bump fast-uri from 3.1.6 to 3.1.9 in /flagsmith-jira-app ([#90](https://github.com/Flagsmith/flagsmith-jira-integration/issues/90)) ([e6ac682](https://github.com/Flagsmith/flagsmith-jira-integration/commit/e6ac68227453c330ea67fcbf6561b033bf9c5c2a))
* **deps:** bump markdown-it from 14.3.0 to 14.3.3 in /flagsmith-jira-app ([#88](https://github.com/Flagsmith/flagsmith-jira-integration/issues/88)) ([43c67f8](https://github.com/Flagsmith/flagsmith-jira-integration/commit/43c67f838f4c48341e178271608fc94fd34f901e))
* **deps:** bump undici from 7.29.0 to 7.30.1 in /flagsmith-jira-app ([#91](https://github.com/Flagsmith/flagsmith-jira-integration/issues/91)) ([6a3a2ed](https://github.com/Flagsmith/flagsmith-jira-integration/commit/6a3a2edb9dfc82e7cb06e40dc09dbb93a88a4edd))

## [1.2.1](https://github.com/Flagsmith/flagsmith-jira-integration/compare/v1.2.0...v1.2.1) (2026-09-14)


### Bug Fixes

* wait for config before rendering feature tables ([#83](https://github.com/Flagsmith/flagsmith-jira-integration/issues/83)) ([d8c6322](https://github.com/Flagsmith/flagsmith-jira-integration/commit/d8c632223b8852b5d523a04d32b6113bfe561599))

## [1.2.0](https://github.com/Flagsmith/flagsmith-jira-integration/compare/v1.1.10...v1.2.0) (2026-08-26)


### Features

* removed hard-coded configuration parameters in preparation for automated client deployment ([#65](https://github.com/Flagsmith/flagsmith-jira-integration/issues/65)) ([d2ce350](https://github.com/Flagsmith/flagsmith-jira-integration/commit/d2ce35037ce6b3c4e1e489c04f476dd23321921b))


### Dependency Updates

* bump fast-uri from 3.1.2 to 3.1.5 in /flagsmith-jira-app ([#70](https://github.com/Flagsmith/flagsmith-jira-integration/issues/70)) ([3992916](https://github.com/Flagsmith/flagsmith-jira-integration/commit/3992916b72da78a17ea87603a125bcc39200a7fa))
* bump undici from 7.28.0 to 7.29.0 in /flagsmith-jira-app ([#69](https://github.com/Flagsmith/flagsmith-jira-integration/issues/69)) ([c556300](https://github.com/Flagsmith/flagsmith-jira-integration/commit/c556300327746c65170446db5f55d5f7ea5c9299))


### Other

* **deps:** bump brace-expansion from 2.1.1 to 2.1.4 in /flagsmith-jira-app ([#78](https://github.com/Flagsmith/flagsmith-jira-integration/issues/78)) ([680f173](https://github.com/Flagsmith/flagsmith-jira-integration/commit/680f173d2c90df174ac29a683b75629d3487b896))
* **deps:** bump linkify-it and @forge/react in /flagsmith-jira-app ([#77](https://github.com/Flagsmith/flagsmith-jira-integration/issues/77)) ([d58f662](https://github.com/Flagsmith/flagsmith-jira-integration/commit/d58f662a2f91c438e9007696057d7354b868f0a6))

## [1.1.10](https://github.com/Flagsmith/flagsmith-jira-integration/compare/v1.1.9...v1.1.10) (2026-06-30)


### Dependency Updates

* upgrade eslint to v9 to drop vulnerable minimatch 3.1.2 ([#63](https://github.com/Flagsmith/flagsmith-jira-integration/issues/63)) ([c47131c](https://github.com/Flagsmith/flagsmith-jira-integration/commit/c47131c033e8fdd43aef840ac97fb9560eff463a))

## [1.1.9](https://github.com/Flagsmith/flagsmith-jira-integration/compare/v1.1.8...v1.1.9) (2026-06-30)


### Bug Fixes

* **deps:** restore @forge/api as a direct dependency ([#62](https://github.com/Flagsmith/flagsmith-jira-integration/issues/62)) ([064eaf0](https://github.com/Flagsmith/flagsmith-jira-integration/commit/064eaf0cf55a606d7d77e5a6755f8a04be867f4a))


### Dependency Updates

* Bump brace-expansion from 2.0.2 to 2.1.1 in /flagsmith-jira-app ([#52](https://github.com/Flagsmith/flagsmith-jira-integration/issues/52)) ([397dc6a](https://github.com/Flagsmith/flagsmith-jira-integration/commit/397dc6a14f6fd3e3fec5567dc5d81b393f2f6681))
* Bump yaml from 1.10.2 to 1.10.3 in /flagsmith-jira-app ([#55](https://github.com/Flagsmith/flagsmith-jira-integration/issues/55)) ([22c5ecb](https://github.com/Flagsmith/flagsmith-jira-integration/commit/22c5ecb7e737e81f41bdd7b5553704177bace6d5))

## [1.1.8](https://github.com/Flagsmith/flagsmith-jira-integration/compare/v1.1.7...v1.1.8) (2026-06-25)


### CI

* Automate Forge app deployments ([#47](https://github.com/Flagsmith/flagsmith-jira-integration/issues/47)) ([f35c33f](https://github.com/Flagsmith/flagsmith-jira-integration/commit/f35c33f8cc8416aebe67547e386f97be83aa6409))
