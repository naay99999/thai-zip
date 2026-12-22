# Changelog

## [0.7.10](https://github.com/naay99999/thai-zip/compare/thaizip-v0.7.9...thaizip-v0.7.10) (2026-12-22)


### Bug Fixes

* correct Bueng Kan districts, zip codes and misspelled names ([29dd7c5](https://github.com/naay99999/thai-zip/commit/29dd7c52e95d55eb0c5fa1ae734b9f8c66956466))
* correct Bueng Kan districts, zip codes and misspelled names ([c6ecbc1](https://github.com/naay99999/thai-zip/commit/c6ecbc1efe2059bbb4cd722306534f67179349ac))

## [0.7.9](https://github.com/naay99999/thai-zip/compare/thaizip-v0.7.8...thaizip-v0.7.9) (2026-10-29)


### Documentation

* move docs links to thai-zip.vercel.app ([fb44e16](https://github.com/naay99999/thai-zip/commit/fb44e161438887e5e06556952ae1a379bea3f1b7))

## [0.7.8](https://github.com/naay99999/thai-zip/compare/thaizip-v0.7.7...thaizip-v0.7.8) (2026-10-16)


### Bug Fixes

* restore missing island districts and Galyani Vadhana to the bundled data ([37837a8](https://github.com/naay99999/thai-zip/commit/37837a834a2f1c35e16463c17e36ff2c92d24379))
* restore missing island districts and Galyani Vadhana to the bundled data ([be3fbfa](https://github.com/naay99999/thai-zip/commit/be3fbfa2febdbe23f27bbb5ba9c2e7d6f3040502))

## [0.7.7](https://github.com/naay99999/thai-zip/compare/thaizip-v0.7.6...thaizip-v0.7.7) (2026-10-15)


### Bug Fixes

* cap partial zip-prefix results and require integer ids ([a24c0ad](https://github.com/naay99999/thai-zip/commit/a24c0ad23b4d85f0513d2dd827558fee9f95b19c))
* pin raw address data checksums and drop dangling sourcemap refs ([8cb6020](https://github.com/naay99999/thai-zip/commit/8cb60209da3ce23e1e075504d9919e52b281241b))

## [0.7.6](https://github.com/naay99999/thai-zip/compare/thaizip-v0.7.5...thaizip-v0.7.6) (2026-10-02)


### Bug Fixes

* bound index construction and protect cached data ([e4519fa](https://github.com/naay99999/thai-zip/commit/e4519fa28402cfeda1e6d1f85d81b5d61560e935))

## [0.7.5](https://github.com/naay99999/thai-zip/compare/thaizip-v0.7.4...thaizip-v0.7.5) (2026-09-11)


### Features

* add getDefaultIndexIfLoaded for synchronous cache checks ([68a0213](https://github.com/naay99999/thai-zip/commit/68a02135ef8f6977dca70a51df64ab29f8fe4f63))


### Performance Improvements

* split defaultData into a separately emitted chunk ([9b680f4](https://github.com/naay99999/thai-zip/commit/9b680f4c9464cbb9827bb4ef2022ef3f21f665e0))

## [0.7.4](https://github.com/naay99999/thai-zip/compare/thaizip-v0.7.3...thaizip-v0.7.4) (2026-09-09)


### Bug Fixes

* stabilize search ranking and harden ZIP lookup and dependencies ([21bd91f](https://github.com/naay99999/thai-zip/commit/21bd91f06b9e66cab6f159458e4c44e63aa8cf15))

## [0.7.3](https://github.com/naay99999/thai-zip/compare/thaizip-v0.7.2...thaizip-v0.7.3) (2026-08-27)


### Bug Fixes

* harden core library against invalid input, duplicate IDs, and React StrictMode races ([152087c](https://github.com/naay99999/thai-zip/commit/152087c5f044684efdc03688d592cbed52601106))

## [0.7.2](https://github.com/naay99999/thai-zip/compare/thaizip-v0.7.1...thaizip-v0.7.2) (2026-08-04)


### Bug Fixes

* correct repository/homepage/bugs URLs to match GitHub repo ([c27b90c](https://github.com/naay99999/thai-zip/commit/c27b90cf6e8368cd220eca854c3741b745b47ffc))

## [0.7.1](https://github.com/naay99999/thai-zip/compare/thaizip-v0.7.0...thaizip-v0.7.1) (2026-08-04)


### Bug Fixes

* sync package-lock.json with package.json ([2dcdfc1](https://github.com/naay99999/thai-zip/commit/2dcdfc1043871c94e084ad66bff20a2ae6568def))

## [0.7.0](https://github.com/naay99999/thai-zip/compare/thaizip-v0.6.0...thaizip-v0.7.0) (2026-08-04)


### ⚠ BREAKING CHANGES

* selectSuggestion returns ResolvedThaiAddress | null instead of throwing on an unknown suggestion id. SearchOptions.zipLimit defaults to Infinity, so all-digit queries can now return more rows than `limit`. TrigramIndex gained required fields (normTambon, normTambonEn, byProvince, byAmphure) and ThaiAddressSuggestion gained labelTh/labelEn, which affects callers that construct either type by hand.

### Features

* rank exact matches first, unlimited zip lookup, English aliases, cascade API ([ac36212](https://github.com/naay99999/thai-zip/commit/ac3621210b79785b631ede13bf50a95b9e30b2c5))

## [0.6.0](https://github.com/naay99999/thai-zip/compare/thaizip-v0.5.1...thaizip-v0.6.0) (2026-06-30)


### ⚠ BREAKING CHANGES

* useThaiAddressAutocomplete moved from thaizip → thaizip/react clearDefaultIndex removed from thaizip main entry → thaizip/data

### Features

* v1.0.0 — thaizip/react subpath, loader reliability, search fixes ([f1432d8](https://github.com/naay99999/thai-zip/commit/f1432d8c1a5de44a2acc7ed5e04b5c648029fe63))

## [0.5.1](https://github.com/naay99999/thai-zip/compare/thaizip-v0.5.0...thaizip-v0.5.1) (2026-06-02)


### Features

* **data:** add clearDefaultIndex() to reset the singleton cache ([a83fd06](https://github.com/naay99999/thai-zip/commit/a83fd06acaeb5155593e23b23eed83c3b4dc9579))

## [0.5.0](https://github.com/naay99999/thai-zip/compare/thaizip-v0.4.0...thaizip-v0.5.0) (2026-05-04)


### ⚠ BREAKING CHANGES

* replace sync defaultIndex with async loadDefaultIndex (132KB gzip vs 630KB)
* add English name fields to ThaiAddressSuggestion and ResolvedThaiAddress

### Features

* add English name fields to ThaiAddressSuggestion and ResolvedThaiAddress ([4212981](https://github.com/naay99999/thai-zip/commit/4212981c7af34fe79f0c5682c0c415804202b3c9))
* add typecheck script ([a6a15c8](https://github.com/naay99999/thai-zip/commit/a6a15c81dc714eeecd01dde059f8f58b43d2dcd3))
* make geographies optional in RawData type ([a6a15c8](https://github.com/naay99999/thai-zip/commit/a6a15c81dc714eeecd01dde059f8f58b43d2dcd3))
* query length guard — queries &gt;300 chars return [] for server-side safety ([a6a15c8](https://github.com/naay99999/thai-zip/commit/a6a15c81dc714eeecd01dde059f8f58b43d2dcd3))
* replace sync defaultIndex with async loadDefaultIndex (132KB gzip vs 630KB) ([3032ae3](https://github.com/naay99999/thai-zip/commit/3032ae31ae50c5a5c04d51e34b7b2ce994781dca))
* secondary sort for equal-score results (province → amphure → tambon) ([a6a15c8](https://github.com/naay99999/thai-zip/commit/a6a15c81dc714eeecd01dde059f8f58b43d2dcd3))


### Bug Fixes

* emit console.warn on orphaned tambons instead of silently dropping ([a6a15c8](https://github.com/naay99999/thai-zip/commit/a6a15c81dc714eeecd01dde059f8f58b43d2dcd3))
* guard against null/undefined index in searchThaiAddress ([a6a15c8](https://github.com/naay99999/thai-zip/commit/a6a15c81dc714eeecd01dde059f8f58b43d2dcd3))
* trim whitespace after stripping Thai address prefix ([dc8579b](https://github.com/naay99999/thai-zip/commit/dc8579b9c5b36b69a409be6662d9d687122814a3))

## [0.4.0](https://github.com/naay99999/thai-zip/compare/thaizip-v0.3.0...thaizip-v0.4.0) (2026-05-05)

### Features

* make `geographies` optional in `RawData` — custom-index callers no longer need to supply the unused field ([#audit](https://github.com/naay99999/thai-zip))
* add secondary sort for equal-score results — deterministic ordering by province → amphure → tambon name when trigram scores tie ([#audit](https://github.com/naay99999/thai-zip))
* add query length guard (>300 chars) — `searchThaiAddress` returns `[]` for oversized inputs, safe for server-side use ([#audit](https://github.com/naay99999/thai-zip))
* add `typecheck` script to package.json ([#audit](https://github.com/naay99999/thai-zip))

### Bug Fixes

* guard against null/undefined index in `searchThaiAddress` — returns `[]` instead of throwing TypeError ([#audit](https://github.com/naay99999/thai-zip))
* emit `console.warn` when active tambons reference deleted amphures, rather than silently dropping them from the index ([#audit](https://github.com/naay99999/thai-zip))

## [0.3.0](https://github.com/naay99999/thai-zip/compare/thaizip-v0.2.1...thaizip-v0.3.0) (2026-04-21)


### ⚠ BREAKING CHANGES

* replace sync defaultIndex with async loadDefaultIndex (132KB gzip vs 630KB)
* add English name fields to ThaiAddressSuggestion and ResolvedThaiAddress

### Features

* add English name fields to ThaiAddressSuggestion and ResolvedThaiAddress ([4212981](https://github.com/naay99999/thai-zip/commit/4212981c7af34fe79f0c5682c0c415804202b3c9))
* replace sync defaultIndex with async loadDefaultIndex (132KB gzip vs 630KB) ([3032ae3](https://github.com/naay99999/thai-zip/commit/3032ae31ae50c5a5c04d51e34b7b2ce994781dca))

## [0.2.1](https://github.com/naay99999/thai-address-lib/compare/thaizip-v0.2.0...thaizip-v0.2.1) (2026-04-07)


### Bug Fixes

* trim whitespace after stripping Thai address prefix ([dc8579b](https://github.com/naay99999/thai-address-lib/commit/dc8579b9c5b36b69a409be6662d9d687122814a3))

## [0.2.0](https://github.com/naay99999/thai-address-lib/compare/v0.1.0...v0.2.0) (2026-04-07)

### ⚠ BREAKING CHANGES

* `geographyId` and `geographyNameTh` fields removed from `ThaiAddressRecord`

### Features

* add `zipIndex` to `TrigramIndex` for O(1) zip code prefix lookup ([#audit](https://github.com/naay99999/thai-address-lib))
* sort zip code results by exact match first, then ascending ([#audit](https://github.com/naay99999/thai-address-lib))

### Bug Fixes

* eliminate double normalisation on every search call ([#audit](https://github.com/naay99999/thai-address-lib))
* replace O(n) `findIndex` in React hook with O(1) Map lookup ([#audit](https://github.com/naay99999/thai-address-lib))

### Performance Improvements

* compact JSON in generated index — data bundle reduced by ~900 KB ([#audit](https://github.com/naay99999/thai-address-lib))
* remove `as const` on generated records array to avoid ~96k TS literal-type inferences ([#audit](https://github.com/naay99999/thai-address-lib))
* remove unused `geographyId`/`geographyNameTh` fields — saves ~8.6% from data bundle ([#audit](https://github.com/naay99999/thai-address-lib))

### Miscellaneous

* add raw JSON shape validation in build pipeline ([#audit](https://github.com/naay99999/thai-address-lib))
* remove raw `data/` directory from published npm package ([#audit](https://github.com/naay99999/thai-address-lib))

## 0.1.0 (2026-04-07)

### Features

* initial release — trigram-based Thai address autocomplete library (`thaizip`)
* headless vanilla-JS API: `buildThaiAddressIndex`, `searchThaiAddress`, `formatThaiAddressSuggestion`, `resolveThaiAddress`
* optional React hook: `useThaiAddressAutocomplete` with debounce support
* pre-built `defaultIndex` exported from `thaizip/data` for zero build-cost at runtime
* dual ESM + CJS build output via tsup
