# Changelog

## [0.11.7](https://github.com/viztor/dsh-tinyfish/compare/v0.13.1...v0.11.7) (2026-12-07)


### ⚠ BREAKING CHANGES

* keep the bundle patch additive and declare DSH compatibility

### Features

* **config:** add standing defaults for search and fetch ([ddbdcfd](https://github.com/viztor/dsh-tinyfish/commit/ddbdcfd82d82cf9694fc72c758d3f50892b06ff6))
* keep the bundle patch additive and declare DSH compatibility ([d335629](https://github.com/viztor/dsh-tinyfish/commit/d3356294a572cf72a221588ba5ccee2eb964cf76))
* **readme:** ship Chinese and Japanese READMEs with a pairing guard ([7432ab6](https://github.com/viztor/dsh-tinyfish/commit/7432ab6782111a4e821eb30dae47ab03ccc17d9a))
* **settings:** point the card and the docs at the key sign-up ([8a8470b](https://github.com/viztor/dsh-tinyfish/commit/8a8470ba1e101a7f6eaa7aa7bfbc5189eaee3361))
* verify and pin DSH 0.2.1-rc.2, and align the toolchain that tests it ([004fba7](https://github.com/viztor/dsh-tinyfish/commit/004fba7f527193c49e365306bb7756f3a8d3fa53))
* widen the peer ranges so 0.2.1's prereleases are actually admitted ([f628b33](https://github.com/viztor/dsh-tinyfish/commit/f628b33a9c4e5134610a0b8a0b6be794de279a68))


### Bug Fixes

* **bundle:** select the web provider by id, without asserting a name ([aa4f75a](https://github.com/viztor/dsh-tinyfish/commit/aa4f75a3487ab503c2cefe8978ceba59f90a2495))
* **client:** name the Settings path in missing-credential errors ([0fadbf7](https://github.com/viztor/dsh-tinyfish/commit/0fadbf7d26c219761626fc82c630c7c3f3f511f1))
* correct the README and the missing-key errors against the current build ([08b6237](https://github.com/viztor/dsh-tinyfish/commit/08b62378a092970fe9c10ac6e8c403a804f6bf18))
* **deps:** support DSH 0.2.3-alpha.4 alongside 0.2.2-rc.5 ([b98dd97](https://github.com/viztor/dsh-tinyfish/commit/b98dd970a4670f270d656442a5f5df71a7ee1278))
* disable a credential field the Host cannot write ([194046c](https://github.com/viztor/dsh-tinyfish/commit/194046cdcc9865360d53ec3b748f413cc86ed2dc))
* five behavioural defects the audit turned up ([160f82c](https://github.com/viztor/dsh-tinyfish/commit/160f82c302b027791ba65495eb6ed6ca72dcb847))
* four gate checks that could not fail for the right reason ([cd45bc4](https://github.com/viztor/dsh-tinyfish/commit/cd45bc43a06dad5d01f87084704de445e245e903))
* let a blank endpoint setting fall through instead of disabling the provider ([c1b9b11](https://github.com/viztor/dsh-tinyfish/commit/c1b9b11465b601c41d5e16e53459a43353d05b74))
* make available() answer the way the request path does ([d1acc7e](https://github.com/viztor/dsh-tinyfish/commit/d1acc7e6d8770a5a44a87bea3eb12a27e33bc6c0))
* make the mirror's idempotency guard work, and stop lying in two messages ([19053fe](https://github.com/viztor/dsh-tinyfish/commit/19053fef5105a4f8bd9bf591336c3c5478391e7c))
* name the right config row in the missing-credential error ([d7c7c67](https://github.com/viztor/dsh-tinyfish/commit/d7c7c6759b57d62ab333d93810bf98cb373ad004))
* read a failure row whose status arrived as a string ([47bc534](https://github.com/viztor/dsh-tinyfish/commit/47bc534f4f95f30ee11883d03724e8778d0fcd11))
* read a fetched page whose unextractable fields arrived as null ([37b0779](https://github.com/viztor/dsh-tinyfish/commit/37b07792f89c5eb2ba938ea2e3f4112e6a42cac1))
* read a monid key written at column 0 ([1300dbd](https://github.com/viztor/dsh-tinyfish/commit/1300dbd35d787ef6352a293066408f79b2efd493))
* refuse a scoped patch that still names the bare package ([7c1720d](https://github.com/viztor/dsh-tinyfish/commit/7c1720d265d33e4aa9365c84f7b5745ee3db9ead))
* repair the release gate after the vite-plus 1.3.0 toolchain upgrade ([958cf06](https://github.com/viztor/dsh-tinyfish/commit/958cf06e732d20e493deff25a41d362e74021dec))
* report each retry once instead of twice ([56ddf93](https://github.com/viztor/dsh-tinyfish/commit/56ddf93b7b02731dc0e64a21d121db57053c0ae3))
* report the source url that was validated, not the string that was checked ([114db75](https://github.com/viztor/dsh-tinyfish/commit/114db75bf906184291873feb8f1469d7a9274557))
* scope the peer-range green line to its own section ([2396534](https://github.com/viztor/dsh-tinyfish/commit/2396534ab38db2ace8e87016eb00b5f361e356ca))
* **settings:** put the key sign-up link on the description line ([4d1043d](https://github.com/viztor/dsh-tinyfish/commit/4d1043d68a9122687ccd2d089025ecbe36a2b20c))
* stop reporting a slow npm index as an unregistered publisher ([b742ad2](https://github.com/viztor/dsh-tinyfish/commit/b742ad2d6918b4be85bfc9fd513e9ebbf8b3bac3))
* stop the live date test asserting that upstream sends dates ([4e5ad98](https://github.com/viztor/dsh-tinyfish/commit/4e5ad980b1957b80fca2100980ffc9fa684ccf9e))
* three latent script paths, and two workflow hazards ([72027e5](https://github.com/viztor/dsh-tinyfish/commit/72027e514e8986eb7001446e7cef8e22c50f7428))
* unwrap a SERP redirect instead of reporting it as a source URL ([71341ff](https://github.com/viztor/dsh-tinyfish/commit/71341ff64ec42f7a837328a841719d5ff289bb6f))


### Miscellaneous Chores

* release 0.11.7 ([c871de5](https://github.com/viztor/dsh-tinyfish/commit/c871de52da74f9fe62f7f2b0a44011c538c70250))

## [0.13.1](https://github.com/viztor/dsh-tinyfish/compare/v0.13.0...v0.13.1) (2026-12-07)


### Bug Fixes

* **deps:** support DSH 0.2.3-alpha.4 alongside 0.2.2-rc.5 ([b98dd97](https://github.com/viztor/dsh-tinyfish/commit/b98dd970a4670f270d656442a5f5df71a7ee1278))

## [0.13.0](https://github.com/viztor/dsh-tinyfish/compare/v0.12.1...v0.13.0) (2026-10-17)


### Features

* verify and pin DSH 0.2.1-rc.2, and align the toolchain that tests it ([004fba7](https://github.com/viztor/dsh-tinyfish/commit/004fba7f527193c49e365306bb7756f3a8d3fa53))


### Bug Fixes

* refuse a scoped patch that still names the bare package ([7c1720d](https://github.com/viztor/dsh-tinyfish/commit/7c1720d265d33e4aa9365c84f7b5745ee3db9ead))
* repair the release gate after the vite-plus 1.3.0 toolchain upgrade ([958cf06](https://github.com/viztor/dsh-tinyfish/commit/958cf06e732d20e493deff25a41d362e74021dec))

## [0.12.1](https://github.com/viztor/dsh-tinyfish/compare/v0.12.0...v0.12.1) (2026-10-10)


### Bug Fixes

* report the source url that was validated, not the string that was checked ([114db75](https://github.com/viztor/dsh-tinyfish/commit/114db75bf906184291873feb8f1469d7a9274557))

## [0.12.0](https://github.com/viztor/dsh-tinyfish/compare/v0.11.9...v0.12.0) (2026-10-09)


### Features

* widen the peer ranges so 0.2.1's prereleases are actually admitted ([f628b33](https://github.com/viztor/dsh-tinyfish/commit/f628b33a9c4e5134610a0b8a0b6be794de279a68))

## [0.11.9](https://github.com/viztor/dsh-tinyfish/compare/v0.11.8...v0.11.9) (2026-10-09)


### Bug Fixes

* unwrap a SERP redirect instead of reporting it as a source URL ([71341ff](https://github.com/viztor/dsh-tinyfish/commit/71341ff64ec42f7a837328a841719d5ff289bb6f))

## [0.11.8](https://github.com/viztor/dsh-tinyfish/compare/v0.11.7...v0.11.8) (2026-10-09)


### Bug Fixes

* stop the live date test asserting that upstream sends dates ([4e5ad98](https://github.com/viztor/dsh-tinyfish/commit/4e5ad980b1957b80fca2100980ffc9fa684ccf9e))

## [0.11.7](https://github.com/viztor/dsh-tinyfish/compare/v0.11.6...v0.11.7) (2026-10-08)


### Miscellaneous Chores

* release 0.11.7 ([c871de5](https://github.com/viztor/dsh-tinyfish/commit/c871de52da74f9fe62f7f2b0a44011c538c70250))

## [0.11.6](https://github.com/viztor/dsh-tinyfish/compare/v0.11.5...v0.11.6) (2026-10-08)


### Bug Fixes

* let a blank endpoint setting fall through instead of disabling the provider ([c1b9b11](https://github.com/viztor/dsh-tinyfish/commit/c1b9b11465b601c41d5e16e53459a43353d05b74))
* name the right config row in the missing-credential error ([d7c7c67](https://github.com/viztor/dsh-tinyfish/commit/d7c7c6759b57d62ab333d93810bf98cb373ad004))

## [0.11.5](https://github.com/viztor/dsh-tinyfish/compare/v0.11.4...v0.11.5) (2026-10-08)


### Bug Fixes

* disable a credential field the Host cannot write ([194046c](https://github.com/viztor/dsh-tinyfish/commit/194046cdcc9865360d53ec3b748f413cc86ed2dc))
* five behavioural defects the audit turned up ([160f82c](https://github.com/viztor/dsh-tinyfish/commit/160f82c302b027791ba65495eb6ed6ca72dcb847))
* four gate checks that could not fail for the right reason ([cd45bc4](https://github.com/viztor/dsh-tinyfish/commit/cd45bc43a06dad5d01f87084704de445e245e903))
* make the mirror's idempotency guard work, and stop lying in two messages ([19053fe](https://github.com/viztor/dsh-tinyfish/commit/19053fef5105a4f8bd9bf591336c3c5478391e7c))
* read a fetched page whose unextractable fields arrived as null ([37b0779](https://github.com/viztor/dsh-tinyfish/commit/37b07792f89c5eb2ba938ea2e3f4112e6a42cac1))
* scope the peer-range green line to its own section ([2396534](https://github.com/viztor/dsh-tinyfish/commit/2396534ab38db2ace8e87016eb00b5f361e356ca))
* three latent script paths, and two workflow hazards ([72027e5](https://github.com/viztor/dsh-tinyfish/commit/72027e514e8986eb7001446e7cef8e22c50f7428))

## [0.11.4](https://github.com/viztor/dsh-tinyfish/compare/v0.11.3...v0.11.4) (2026-10-08)


### Bug Fixes

* stop reporting a slow npm index as an unregistered publisher ([b742ad2](https://github.com/viztor/dsh-tinyfish/commit/b742ad2d6918b4be85bfc9fd513e9ebbf8b3bac3))

## [0.11.3](https://github.com/viztor/dsh-tinyfish/compare/v0.11.2...v0.11.3) (2026-10-07)


### Bug Fixes

* read a failure row whose status arrived as a string ([47bc534](https://github.com/viztor/dsh-tinyfish/commit/47bc534f4f95f30ee11883d03724e8778d0fcd11))

## [0.11.2](https://github.com/viztor/dsh-tinyfish/compare/v0.11.1...v0.11.2) (2026-10-07)


### Bug Fixes

* make available() answer the way the request path does ([d1acc7e](https://github.com/viztor/dsh-tinyfish/commit/d1acc7e6d8770a5a44a87bea3eb12a27e33bc6c0))
* read a monid key written at column 0 ([1300dbd](https://github.com/viztor/dsh-tinyfish/commit/1300dbd35d787ef6352a293066408f79b2efd493))
* report each retry once instead of twice ([56ddf93](https://github.com/viztor/dsh-tinyfish/commit/56ddf93b7b02731dc0e64a21d121db57053c0ae3))

## [0.11.1](https://github.com/viztor/dsh-tinyfish/compare/v0.11.0...v0.11.1) (2026-10-05)


### Bug Fixes

* correct the README and the missing-key errors against the current build ([08b6237](https://github.com/viztor/dsh-tinyfish/commit/08b62378a092970fe9c10ac6e8c403a804f6bf18))

## [0.11.0](https://github.com/viztor/dsh-tinyfish/compare/v0.10.1...v0.11.0) (2026-10-04)


### Features

* **readme:** ship Chinese and Japanese READMEs with a pairing guard ([7432ab6](https://github.com/viztor/dsh-tinyfish/commit/7432ab6782111a4e821eb30dae47ab03ccc17d9a))

## [0.10.1](https://github.com/viztor/dsh-tinyfish/compare/v0.10.0...v0.10.1) (2026-10-04)


### Bug Fixes

* **client:** name the Settings path in missing-credential errors ([0fadbf7](https://github.com/viztor/dsh-tinyfish/commit/0fadbf7d26c219761626fc82c630c7c3f3f511f1))

## [0.10.0](https://github.com/viztor/dsh-tinyfish/compare/v0.9.1...v0.10.0) (2026-10-04)


### Features

* **config:** add standing defaults for search and fetch ([ddbdcfd](https://github.com/viztor/dsh-tinyfish/commit/ddbdcfd82d82cf9694fc72c758d3f50892b06ff6))

## [0.9.1](https://github.com/viztor/dsh-tinyfish/compare/v0.9.0...v0.9.1) (2026-10-03)


### Bug Fixes

* **settings:** put the key sign-up link on the description line ([4d1043d](https://github.com/viztor/dsh-tinyfish/commit/4d1043d68a9122687ccd2d089025ecbe36a2b20c))

## [0.9.0](https://github.com/viztor/dsh-tinyfish/compare/v0.8.0...v0.9.0) (2026-10-03)


### Features

* **settings:** point the card and the docs at the key sign-up ([8a8470b](https://github.com/viztor/dsh-tinyfish/commit/8a8470ba1e101a7f6eaa7aa7bfbc5189eaee3361))

## 0.8.0 (2026-10-03)

The release that followed the history reset. Written by hand, so it describes
what the package does rather than which commit did it. Releases above it are
generated by release-please from conventional commits.

### Features

- **Self-selecting bundle patch** — the patch inserts the plugin's own row
  and points the web seam at it by row `id`, with no `name` assertion, so a
  fresh install is on the web path without anyone editing a profile. Point
  `searchProvider` / `fetchProvider` elsewhere in your own patch layer to
  override it; the plugin stays mounted and idle.
- **Plugin name** — the plugins interface shows **Tinyfish**, in both
  locale dictionaries and on the settings card itself.
- **Collapsible settings card** — channel, both credential fields, purpose
  and attempts hide when search and fetch are both off, leaving the two
  switches and the both-off notice as the way back on.
- **Explicit availability** — a switched-off kind stays registered and
  reports unavailable rather than unregistering, so a provider the profile
  still pins fails loudly instead of falling through, and auto-select skips
  the withdrawn provider rather than silently rerouting. _Unavailable_
  conflates three causes — switch, credential, endpoint — which the
  settings card is able to tell apart.

### Fixes

- `purpose` is offered only for fetch, the one request that sends it. It
  used to follow the search switch, which hid it in exactly the state that
  needed it (search off, fetch on). The seam's fetch request carries a URL
  and nothing else, so a single configured sentence applies to every fetch.
- Live-test fixtures realigned with upstream drift: `example.com` now
  extracts to an empty payload, and relative dates ("1 year ago") precede
  absolute ones in search results.
