# Changelog

## [0.1.15](https://github.com/ppat/validate-kubernetes-manifests/compare/v0.1.14...v0.1.15) (2026-12-29)


### ✨ Features

* update mikefarah/yq (v4.54.3 -&gt; v4.55.1) ([#140](https://github.com/ppat/validate-kubernetes-manifests/issues/140)) ([efd88fe](https://github.com/ppat/validate-kubernetes-manifests/commit/efd88fe5787de7b2ee0b36becd6b70db5e6d253c))


### 🚀 Enhancements + Bug Fixes

* authenticate GitHub releases API lookups when installing tools ([#146](https://github.com/ppat/validate-kubernetes-manifests/issues/146)) ([69a39ef](https://github.com/ppat/validate-kubernetes-manifests/commit/69a39efebe9eb23c4792249257cf8816bdeab771))
* split documents from inside the temp dir so yq accepts the output paths ([#144](https://github.com/ppat/validate-kubernetes-manifests/issues/144)) ([66002df](https://github.com/ppat/validate-kubernetes-manifests/commit/66002df6843fb883374cdef409e9e31b416ec6ea))
* update fluxcd/flux2 (v2.10.1 -&gt; v2.10.2) ([#137](https://github.com/ppat/validate-kubernetes-manifests/issues/137)) ([aa23478](https://github.com/ppat/validate-kubernetes-manifests/commit/aa2347867483cd3c91944dfed43693b7d5788431))

## [0.1.14](https://github.com/ppat/validate-kubernetes-manifests/compare/v0.1.13...v0.1.14) (2026-11-24)


### ✨ Features

* update fluxcd/flux2 (v2.9.6 -&gt; v2.10.0) ([#129](https://github.com/ppat/validate-kubernetes-manifests/issues/129)) ([7818e7f](https://github.com/ppat/validate-kubernetes-manifests/commit/7818e7fb0404fbb3761a7ef8870230564b1ca4f7))
* update mikefarah/yq (v4.53.6 -&gt; v4.54.1) ([#124](https://github.com/ppat/validate-kubernetes-manifests/issues/124)) ([85e2841](https://github.com/ppat/validate-kubernetes-manifests/commit/85e284198f5e552d11012350e590d180f32aecf4))


### 🚀 Enhancements + Bug Fixes

* update fluxcd/flux2 (v2.10.0 -&gt; v2.10.1) ([#136](https://github.com/ppat/validate-kubernetes-manifests/issues/136)) ([643a6d6](https://github.com/ppat/validate-kubernetes-manifests/commit/643a6d6a473716cb228e880bd98de51e1b890cb1))
* update fluxcd/flux2 (v2.9.5 -&gt; v2.9.6) ([#122](https://github.com/ppat/validate-kubernetes-manifests/issues/122)) ([70710de](https://github.com/ppat/validate-kubernetes-manifests/commit/70710def4e56c9cd26bac4fa42be2b0e21fb62bc))
* update kubernetes-sigs/kustomize (v5.8.1 -&gt; v5.8.2) ([#121](https://github.com/ppat/validate-kubernetes-manifests/issues/121)) ([aa50557](https://github.com/ppat/validate-kubernetes-manifests/commit/aa50557b356c63f65740bcfbb09ab9413f630c10))
* update kubernetes-sigs/kustomize (v5.8.2 -&gt; v5.8.3) ([#125](https://github.com/ppat/validate-kubernetes-manifests/issues/125)) ([af60aee](https://github.com/ppat/validate-kubernetes-manifests/commit/af60aee8126ae3b78c231541631e25e3e9483e6b))
* update mikefarah/yq (v4.54.1 -&gt; v4.54.2) ([#131](https://github.com/ppat/validate-kubernetes-manifests/issues/131)) ([38c0433](https://github.com/ppat/validate-kubernetes-manifests/commit/38c043332f4e252fbeef0ddd580d6defe1532a5a))
* update mikefarah/yq (v4.54.2 -&gt; v4.54.3) ([#133](https://github.com/ppat/validate-kubernetes-manifests/issues/133)) ([d392be6](https://github.com/ppat/validate-kubernetes-manifests/commit/d392be60e298ea4e45950b9d7a6c334538a159cf))

## [0.1.13](https://github.com/ppat/validate-kubernetes-manifests/compare/v0.1.12...v0.1.13) (2026-09-11)


### ✨ Features

* update ppat/renovate-presets (v0.2.1 -&gt; v0.3.0) ([#110](https://github.com/ppat/validate-kubernetes-manifests/issues/110)) ([6c0006b](https://github.com/ppat/validate-kubernetes-manifests/commit/6c0006b9d63930cb969d101d59ec3b0188f4f790))


### 🚀 Enhancements + Bug Fixes

* **github-actions:** pass GitHub App client IDs ([#116](https://github.com/ppat/validate-kubernetes-manifests/issues/116)) ([bb72c33](https://github.com/ppat/validate-kubernetes-manifests/commit/bb72c33aa416812aa810ddaf438f1402c58d7839))
* update fluxcd/flux2 (v2.9.4 -&gt; v2.9.5) ([#111](https://github.com/ppat/validate-kubernetes-manifests/issues/111)) ([baa4f4d](https://github.com/ppat/validate-kubernetes-manifests/commit/baa4f4d4f3be5749cf68082fbfe1c6bf07dad703))
* update mikefarah/yq (v4.53.3 -&gt; v4.53.6) ([#107](https://github.com/ppat/validate-kubernetes-manifests/issues/107)) ([7a2a545](https://github.com/ppat/validate-kubernetes-manifests/commit/7a2a545345bea62cea6cfd4b86f309a17d056138))

## [0.1.12](https://github.com/ppat/validate-kubernetes-manifests/compare/v0.1.11...v0.1.12) (2026-08-08)


### 🚀 Enhancements + Bug Fixes

* update fluxcd/flux2 (v2.9.3 -&gt; v2.9.4) ([#101](https://github.com/ppat/validate-kubernetes-manifests/issues/101)) ([4890760](https://github.com/ppat/validate-kubernetes-manifests/commit/4890760e36fb676965eb533d3672c89afd91431c))

## [0.1.11](https://github.com/ppat/validate-kubernetes-manifests/compare/v0.1.10...v0.1.11) (2026-08-03)


### 🚀 Enhancements + Bug Fixes

* run flux envsubst per-document to avoid literal ${...} text breaking builds ([#100](https://github.com/ppat/validate-kubernetes-manifests/issues/100)) ([379181a](https://github.com/ppat/validate-kubernetes-manifests/commit/379181ad095c66c1b7c193262eb8c3d49e87f80a))
* update fluxcd/flux2 (v2.9.2 -&gt; v2.9.3) ([#96](https://github.com/ppat/validate-kubernetes-manifests/issues/96)) ([9fa7006](https://github.com/ppat/validate-kubernetes-manifests/commit/9fa70066c0e0ddd39a60ac284ccc33dc2b3c3767))

## [0.1.10](https://github.com/ppat/validate-kubernetes-manifests/compare/v0.1.9...v0.1.10) (2026-07-16)


### ✨ Features

* update fluxcd/flux2 (v2.8.8 -&gt; v2.9.0) ([#89](https://github.com/ppat/validate-kubernetes-manifests/issues/89)) ([0ae9bf0](https://github.com/ppat/validate-kubernetes-manifests/commit/0ae9bf0ba4461b9561c61c29fbd5cd6e5fe168d4))


### 🚀 Enhancements + Bug Fixes

* update fluxcd/flux2 (v2.9.0 -&gt; v2.9.1) ([#90](https://github.com/ppat/validate-kubernetes-manifests/issues/90)) ([ae83f84](https://github.com/ppat/validate-kubernetes-manifests/commit/ae83f8413d521ea82219f730f9ba76d916259f9e))
* update fluxcd/flux2 (v2.9.1 -&gt; v2.9.2) ([#92](https://github.com/ppat/validate-kubernetes-manifests/issues/92)) ([55f5fd0](https://github.com/ppat/validate-kubernetes-manifests/commit/55f5fd0d77fe8ee067f96c42c9c6c8bdb270b4ad))

## [0.1.9](https://github.com/ppat/validate-kubernetes-manifests/compare/v0.1.8...v0.1.9) (2026-07-06)


### ✨ Features

* update fluxcd/flux2 (v2.7.5 -&gt; v2.8.0) ([#71](https://github.com/ppat/validate-kubernetes-manifests/issues/71)) ([3c5b395](https://github.com/ppat/validate-kubernetes-manifests/commit/3c5b395fed6640e5e8287a99c2fe8ac689ebda55))
* update ppat/renovate-presets (v0.1.1 -&gt; v0.2.1) ([#87](https://github.com/ppat/validate-kubernetes-manifests/issues/87)) ([9598976](https://github.com/ppat/validate-kubernetes-manifests/commit/95989767debcaf7db070267369573c57d29ad926))
* update yannh/kubeconform (v0.7.0 -&gt; v0.8.0) ([#85](https://github.com/ppat/validate-kubernetes-manifests/issues/85)) ([a2123ca](https://github.com/ppat/validate-kubernetes-manifests/commit/a2123ca66e0213029e4962b117d6a1512c32b311))


### 🚀 Enhancements + Bug Fixes

* update fluxcd/flux2 (v2.8.0 -&gt; v2.8.1) ([#72](https://github.com/ppat/validate-kubernetes-manifests/issues/72)) ([7efe3c8](https://github.com/ppat/validate-kubernetes-manifests/commit/7efe3c8804f36d913bc4ec57a05d7f1bb0f30abd))
* update fluxcd/flux2 (v2.8.1 -&gt; v2.8.2) ([#73](https://github.com/ppat/validate-kubernetes-manifests/issues/73)) ([e9ccb4e](https://github.com/ppat/validate-kubernetes-manifests/commit/e9ccb4e6cd87d1817d046564503fbb28f0b94148))
* update fluxcd/flux2 (v2.8.2 -&gt; v2.8.3) ([#74](https://github.com/ppat/validate-kubernetes-manifests/issues/74)) ([450b184](https://github.com/ppat/validate-kubernetes-manifests/commit/450b1840c665ec7322057a5e1f16493679bd677c))
* update fluxcd/flux2 (v2.8.3 -&gt; v2.8.5) ([#77](https://github.com/ppat/validate-kubernetes-manifests/issues/77)) ([cbb5d74](https://github.com/ppat/validate-kubernetes-manifests/commit/cbb5d746dc3127ca0faf0c6b732d84c04b779110))
* update fluxcd/flux2 (v2.8.5 -&gt; v2.8.6) ([#78](https://github.com/ppat/validate-kubernetes-manifests/issues/78)) ([d2ba90e](https://github.com/ppat/validate-kubernetes-manifests/commit/d2ba90e1b4bbc0b0d67951de14eb70e0e7d6cba4))
* update fluxcd/flux2 (v2.8.6 -&gt; v2.8.7) ([#80](https://github.com/ppat/validate-kubernetes-manifests/issues/80)) ([056d7b5](https://github.com/ppat/validate-kubernetes-manifests/commit/056d7b59f71d2c79c4cae42c472082dd41cb5531))
* update fluxcd/flux2 (v2.8.7 -&gt; v2.8.8) ([#82](https://github.com/ppat/validate-kubernetes-manifests/issues/82)) ([39c2828](https://github.com/ppat/validate-kubernetes-manifests/commit/39c2828d8d2c4dfe0241347d1c10fe643fb122b3))
* update kubernetes-sigs/kustomize (v5.8.0 -&gt; v5.8.1) ([#67](https://github.com/ppat/validate-kubernetes-manifests/issues/67)) ([8bbfd9a](https://github.com/ppat/validate-kubernetes-manifests/commit/8bbfd9abcb482510352ab2746fe1f765d0f83a20))
* update ppat/renovate-presets (v0.1.0 -&gt; v0.1.1) ([#75](https://github.com/ppat/validate-kubernetes-manifests/issues/75)) ([7a69aee](https://github.com/ppat/validate-kubernetes-manifests/commit/7a69aee7806cbde852e8be2059115656cbc3a0da))

## [0.1.8](https://github.com/ppat/validate-kubernetes-manifests/compare/v0.1.7...v0.1.8) (2025-12-16)


### ✨ Features

* update kubernetes-sigs/kustomize (v5.7.1 -&gt; v5.8.0) ([#54](https://github.com/ppat/validate-kubernetes-manifests/issues/54)) ([e02bb9b](https://github.com/ppat/validate-kubernetes-manifests/commit/e02bb9b6b99005edcbe5a42192f8b6b26fd1531b))


### 🚀 Enhancements + Bug Fixes

* update fluxcd/flux2 (v2.7.3 -&gt; v2.7.4) ([#56](https://github.com/ppat/validate-kubernetes-manifests/issues/56)) ([424e623](https://github.com/ppat/validate-kubernetes-manifests/commit/424e623a4475db32186828b225412281d88619ad))
* update fluxcd/flux2 (v2.7.4 -&gt; v2.7.5) ([#57](https://github.com/ppat/validate-kubernetes-manifests/issues/57)) ([4586a0d](https://github.com/ppat/validate-kubernetes-manifests/commit/4586a0d605b072759c3a3622289d42d91254016d))

## [0.1.7](https://github.com/ppat/validate-kubernetes-manifests/compare/v0.1.6...v0.1.7) (2025-11-01)


### 🚀 Enhancements + Bug Fixes

* update fluxcd/flux2 (v2.7.2 -&gt; v2.7.3) ([#51](https://github.com/ppat/validate-kubernetes-manifests/issues/51)) ([1f98987](https://github.com/ppat/validate-kubernetes-manifests/commit/1f98987d94c9eb465cdf061ac22bacca5d9fa416))

## [0.1.6](https://github.com/ppat/validate-kubernetes-manifests/compare/v0.1.5...v0.1.6) (2025-10-21)


### ✨ Features

* update fluxcd/flux2 (v2.6.4 -&gt; v2.7.0) ([#45](https://github.com/ppat/validate-kubernetes-manifests/issues/45)) ([96a9654](https://github.com/ppat/validate-kubernetes-manifests/commit/96a96541b4a330e6af7a4e7ec84319ee42087a71))
* update ppat/renovate-presets (v0.0.4 -&gt; v0.1.0) ([#49](https://github.com/ppat/validate-kubernetes-manifests/issues/49)) ([688b3c7](https://github.com/ppat/validate-kubernetes-manifests/commit/688b3c7978cc643676d4aab6c2d752b672f9e26c))


### 🚀 Enhancements + Bug Fixes

* update fluxcd/flux2 (v2.7.0 -&gt; v2.7.2) ([#46](https://github.com/ppat/validate-kubernetes-manifests/issues/46)) ([ef41951](https://github.com/ppat/validate-kubernetes-manifests/commit/ef419510d1d9d6f135397770f7e0beff77027800))
* update ppat/renovate-presets (v0.0.3 -&gt; v0.0.4) ([#39](https://github.com/ppat/validate-kubernetes-manifests/issues/39)) ([79ee190](https://github.com/ppat/validate-kubernetes-manifests/commit/79ee1907d7ac0cb1ba545a500ec9ab244ff309b7))

## [0.1.5](https://github.com/ppat/validate-kubernetes-manifests/compare/v0.1.4...v0.1.5) (2025-08-05)


### 🚀 Enhancements + Bug Fixes

* remove missed remaining references to variables that are no longer used ([10db072](https://github.com/ppat/validate-kubernetes-manifests/commit/10db0721c7659666a12158a49b2c7cd8f644b783))

## [0.1.4](https://github.com/ppat/validate-kubernetes-manifests/compare/v0.1.3...v0.1.4) (2025-08-05)


### 🚀 Enhancements + Bug Fixes

* remove references to variables that are no longer used ([4472371](https://github.com/ppat/validate-kubernetes-manifests/commit/4472371120d2897387fe5686fca48560e6406626))

## [0.1.3](https://github.com/ppat/validate-kubernetes-manifests/compare/v0.1.2...v0.1.3) (2025-08-05)


### 🚀 Enhancements + Bug Fixes

* extract out validate-pre.sh, validate-post.sh, run-kubeconform.sh, fetch-schemas.sh, install-dependencies.sh into separate scripts ([#32](https://github.com/ppat/validate-kubernetes-manifests/issues/32)) ([990e032](https://github.com/ppat/validate-kubernetes-manifests/commit/990e032f8ee5875fbe6486330c70e3a5c0ffbe1e))

## [0.1.2](https://github.com/ppat/validate-kubernetes-manifests/compare/v0.1.1...v0.1.2) (2025-07-28)


### ✨ Features

* update kubernetes-sigs/kustomize (v5.6.0 -&gt; v5.7.0) ([#23](https://github.com/ppat/validate-kubernetes-manifests/issues/23)) ([6ff0d3c](https://github.com/ppat/validate-kubernetes-manifests/commit/6ff0d3c03cc51e39eca0610480b816e0312ad3e9))


### 🚀 Enhancements + Bug Fixes

* update fluxcd/flux2 (v2.6.3 -&gt; v2.6.4) ([#26](https://github.com/ppat/validate-kubernetes-manifests/issues/26)) ([bd5c8e4](https://github.com/ppat/validate-kubernetes-manifests/commit/bd5c8e432f2474e3840c92c45fdc9cc5d1866ba0))
* update kubernetes-sigs/kustomize (v5.7.0 -&gt; v5.7.1) ([#29](https://github.com/ppat/validate-kubernetes-manifests/issues/29)) ([ad3897e](https://github.com/ppat/validate-kubernetes-manifests/commit/ad3897ee7de13ac976ba6688146e1189f4259e08))

## [0.1.1](https://github.com/ppat/validate-kubernetes-manifests/compare/v0.1.0...v0.1.1) (2025-07-01)


### 🚀 Enhancements + Bug Fixes

* validation should run on all files and error out afterwards if validation failed in aggregate ([#21](https://github.com/ppat/validate-kubernetes-manifests/issues/21)) ([3c6da45](https://github.com/ppat/validate-kubernetes-manifests/commit/3c6da452a8ad3167e912f025078e4584cd6305db))

## [0.1.0](https://github.com/ppat/validate-kubernetes-manifests/compare/v0.0.2...v0.1.0) (2025-06-30)


### ⚠ BREAKING CHANGES

* given a list of input files discover affected kustomizations to validate ([#16](https://github.com/ppat/validate-kubernetes-manifests/issues/16))

### 🛠 Improvements

* minor updates to docs ([#18](https://github.com/ppat/validate-kubernetes-manifests/issues/18)) ([d5cc3f3](https://github.com/ppat/validate-kubernetes-manifests/commit/d5cc3f383f7bde0975eda5a587294b86ca522fbb))


### ✨ Features

* given a list of input files discover affected kustomizations to validate ([#16](https://github.com/ppat/validate-kubernetes-manifests/issues/16)) ([aa53b01](https://github.com/ppat/validate-kubernetes-manifests/commit/aa53b01bf89f5d3881395bb73b0a7a6077a3a596))

## [0.0.2](https://github.com/ppat/validate-kubernetes-manifests/compare/v0.0.1...v0.0.2) (2025-06-29)


### 🚀 Enhancements + Bug Fixes

* update fluxcd/flux2 (v2.6.2 -&gt; v2.6.3) ([#12](https://github.com/ppat/validate-kubernetes-manifests/issues/12)) ([e1949e9](https://github.com/ppat/validate-kubernetes-manifests/commit/e1949e9e9045a8db87941095915bfb8979f3f4f9))

## 0.0.1 (2025-06-26)


### ✨ Features

* github action + pre-commit hook for validating kubernetes manifests ([#1](https://github.com/ppat/validate-kubernetes-manifests/issues/1)) ([8e3a7a5](https://github.com/ppat/validate-kubernetes-manifests/commit/8e3a7a5d0452b5bca6b71ee0f82f433411d95cdd))


### 🚀 Enhancements + Bug Fixes

* cache all schemas (i.e. default kubeconform schemas, datree crd-catalog schemas), not just flux crd schemas ([#11](https://github.com/ppat/validate-kubernetes-manifests/issues/11)) ([13d3442](https://github.com/ppat/validate-kubernetes-manifests/commit/13d3442989c884bc977ba3cf0f93e156625d404a))
* fix pre-commit hook definition ([#7](https://github.com/ppat/validate-kubernetes-manifests/issues/7)) ([45802fb](https://github.com/ppat/validate-kubernetes-manifests/commit/45802fbfc42e59c9d0d0f5f8a0f377dfb4b6521b))
* pre-commit hook needs to have language set to script, not system ([#10](https://github.com/ppat/validate-kubernetes-manifests/issues/10)) ([d42d80c](https://github.com/ppat/validate-kubernetes-manifests/commit/d42d80c68660128d4aa51acd0b0c31aa8c8547b5))
* relocate script used by pre-commit hook to root ([#9](https://github.com/ppat/validate-kubernetes-manifests/issues/9)) ([75d2c29](https://github.com/ppat/validate-kubernetes-manifests/commit/75d2c2936e0de188c64f37ed25fd8bc9ee1a7e85))
* update released version in README usage examples ([#8](https://github.com/ppat/validate-kubernetes-manifests/issues/8)) ([b1f2e38](https://github.com/ppat/validate-kubernetes-manifests/commit/b1f2e38df0a9ddde72315202b3927d2cc892f476))
