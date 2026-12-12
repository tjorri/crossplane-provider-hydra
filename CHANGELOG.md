# Changelog

## [1.1.1](https://github.com/tjorri/crossplane-provider-hydra/compare/v1.1.0...v1.1.1) (2026-12-12)


### Bug Fixes

* **deps:** bump github.com/klauspost/compress from 1.19.0 to 1.20.2 ([#51](https://github.com/tjorri/crossplane-provider-hydra/issues/51)) ([ce113d9](https://github.com/tjorri/crossplane-provider-hydra/commit/ce113d9f970ef4ec9b8cb012c3306622ffb423e9))
* **deps:** bump github.com/testcontainers/testcontainers-go ([#47](https://github.com/tjorri/crossplane-provider-hydra/issues/47)) ([81681de](https://github.com/tjorri/crossplane-provider-hydra/commit/81681dec49cb1661d96539548feb3f3889378b34))
* **deps:** bump go.opentelemetry.io/otel/trace from 1.44.0 to 1.47.0 ([#46](https://github.com/tjorri/crossplane-provider-hydra/issues/46)) ([c1b49bc](https://github.com/tjorri/crossplane-provider-hydra/commit/c1b49bc172b983bfa7dd2f07489ce1405eb0fce7))
* **deps:** bump the base-images group across 1 directory with 2 updates ([#48](https://github.com/tjorri/crossplane-provider-hydra/issues/48)) ([1760aff](https://github.com/tjorri/crossplane-provider-hydra/commit/1760aff295da447020b95aa14145a15bca92e843))
* **deps:** bump the kubernetes group across 1 directory with 3 updates ([#49](https://github.com/tjorri/crossplane-provider-hydra/issues/49)) ([8b2b449](https://github.com/tjorri/crossplane-provider-hydra/commit/8b2b4498bba6dee6718e2dfc51d8beebc1ca302f))

## [1.1.0](https://github.com/tjorri/crossplane-provider-hydra/compare/v1.0.6...v1.1.0) (2026-10-30)


### Features

* publish multi-arch (amd64/arm64) provider package ([88d48cf](https://github.com/tjorri/crossplane-provider-hydra/commit/88d48cf01c2ba0cb4c1d3eaf086e665031b85fac))


### Bug Fixes

* build from maintained, digest-pinned base images ([3706151](https://github.com/tjorri/crossplane-provider-hydra/commit/37061517dcd2dacfb407c2afff739bfc29fc8a69))
* **deps:** bump golang ([e684ada](https://github.com/tjorri/crossplane-provider-hydra/commit/e684ada80f4d9a83ff58b2b3016347e85ef2c672))
* **deps:** bump k8s.io/api from 0.37.0 to 0.37.1 in the kubernetes group ([82ec98b](https://github.com/tjorri/crossplane-provider-hydra/commit/82ec98b27ddd7d6af2c66863428c03e6f5a3e3f2))

## [1.0.6](https://github.com/tjorri/crossplane-provider-hydra/compare/v1.0.5...v1.0.6) (2026-08-06)


### Bug Fixes

* surface Hydra API error detail and persist late-initialized fields ([#31](https://github.com/tjorri/crossplane-provider-hydra/issues/31)) ([0e2932f](https://github.com/tjorri/crossplane-provider-hydra/commit/0e2932f408ca162055f2e970616f78ca071494b8))

## [1.0.5](https://github.com/tjorri/crossplane-provider-hydra/compare/v1.0.4...v1.0.5) (2026-05-12)


### Bug Fixes

* stop OAuth2Client reconcile loop from Hydra server-side defaults ([#16](https://github.com/tjorri/crossplane-provider-hydra/issues/16)) ([736605b](https://github.com/tjorri/crossplane-provider-hydra/commit/736605bcd302b5352ce15e395d7782ede8b8ca93))

## [1.0.4](https://github.com/tjorri/crossplane-provider-hydra/compare/v1.0.3...v1.0.4) (2026-04-20)


### Performance Improvements

* cross-compile controller binary instead of emulating arm64 ([02d6eb8](https://github.com/tjorri/crossplane-provider-hydra/commit/02d6eb8d4888bc7aaece69281e4afebf61e604fc))

## [1.0.3](https://github.com/tjorri/crossplane-provider-hydra/compare/v1.0.2...v1.0.3) (2026-04-20)


### Bug Fixes

* pull controller image before xpkg build ([6b04939](https://github.com/tjorri/crossplane-provider-hydra/commit/6b049394e8765f6eb58393512f6b898ee0f5600d))

## [1.0.2](https://github.com/tjorri/crossplane-provider-hydra/compare/v1.0.1...v1.0.2) (2026-04-20)


### Bug Fixes

* embed controller image into the xpkg as a runtime layer ([#8](https://github.com/tjorri/crossplane-provider-hydra/issues/8)) ([fa7aa08](https://github.com/tjorri/crossplane-provider-hydra/commit/fa7aa087d8d2faa01ff101651f1c793d7865be11))

## [1.0.1](https://github.com/tjorri/crossplane-provider-hydra/compare/v1.0.0...v1.0.1) (2026-04-18)


### Miscellaneous Chores

* release 1.0.1 ([803673f](https://github.com/tjorri/crossplane-provider-hydra/commit/803673fc934b73ebe32cbd8aefb148121f17a7fc))

## 1.0.0 (2026-04-18)


### Features

* initial crossplane provider for ory hydra ([852c9b2](https://github.com/tjorri/crossplane-provider-hydra/commit/852c9b269c5fed35bea99e56135911607bde190e))
