# Changelog

## [0.3.0](https://github.com/akimovdigital/doop/compare/ios-v0.2.0...ios-v0.3.0) (2026-12-22)


### Features

* **android:** add the native Doop app with shared Blitz rendering ([#556](https://github.com/akimovdigital/doop/issues/556)) ([81952f0](https://github.com/akimovdigital/doop/commit/81952f0119635067f130007b096c78a1d73615c2))
* **canvas:** add a mobile guest sheet and iOS app banner ([#701](https://github.com/akimovdigital/doop/issues/701)) ([f3be755](https://github.com/akimovdigital/doop/commit/f3be7558b558637042935e52bad4fc1bde02e80c))
* **canvas:** add optional actors and shared component editing ([0a0ba73](https://github.com/akimovdigital/doop/commit/0a0ba731178f94cd791ebab5781793b0e53d6b0e))
* **ios:** add a device-wide "Disable editing" switch to the Pages menu ([#829](https://github.com/akimovdigital/doop/issues/829)) ([04c0c69](https://github.com/akimovdigital/doop/commit/04c0c6940a8614816316a330d7c1e29005200d32))
* **ios:** comment pins, long-press to comment and threads on the canvas ([#732](https://github.com/akimovdigital/doop/issues/732)) ([919357e](https://github.com/akimovdigital/doop/commit/919357ec1dbd9339fcd16b7f229f2251ccaea128))
* **ios:** Maps-style zoom gestures and a pixel grid on the canvas ([#715](https://github.com/akimovdigital/doop/issues/715)) ([58d041a](https://github.com/akimovdigital/doop/commit/58d041a70aab6f139468ea55ee7c8c1acaceb2ee))
* **ios:** open comment threads in a card at their pin, apart from the composer ([#744](https://github.com/akimovdigital/doop/issues/744)) ([eb65782](https://github.com/akimovdigital/doop/commit/eb65782b5f7bfd3bccc047c28a0c1c744ed5e34d))
* **ios:** send product analytics to PostHog from the iOS app ([#583](https://github.com/akimovdigital/doop/issues/583)) ([5ded44a](https://github.com/akimovdigital/doop/commit/5ded44a5da2a111e59e2a9273cafda429315d783))
* **ios:** show agents at work as pills at the top of the canvas ([#646](https://github.com/akimovdigital/doop/issues/646)) ([e102a48](https://github.com/akimovdigital/doop/commit/e102a489046dd45502ed95dbf471c9c9118b423b))
* **ios:** with a side rail, put the canvas actions in a capsule by the camera ([#865](https://github.com/akimovdigital/doop/issues/865)) ([ae20413](https://github.com/akimovdigital/doop/commit/ae20413efb960ded9b44bc251428f751dab65434))


### Bug Fixes

* **ios:** compile the page list in the app target ([43c299f](https://github.com/akimovdigital/doop/commit/43c299f2aafe52e9b01b388854319b8f1f70c467))
* **ios:** extend the iPhone canvas behind floating controls ([#878](https://github.com/akimovdigital/doop/issues/878)) ([3fd99db](https://github.com/akimovdigital/doop/commit/3fd99db1b419452d40fc63a6d752be3dc6f40cdf))
* **ios:** fill the display on iPhone Duo ([#969](https://github.com/akimovdigital/doop/issues/969)) ([4820ad6](https://github.com/akimovdigital/doop/commit/4820ad696cbbe8c799f91c9a7b31f1d5c16a2130))
* **ios:** honour &lt;base href&gt; and prefers-reduced-motion in Blitz frames ([#555](https://github.com/akimovdigital/doop/issues/555)) ([a0fbb69](https://github.com/akimovdigital/doop/commit/a0fbb690f556478e3c8c11150611cb05764132ea))
* **ios:** keep the canvas name and agent pill visible, tap an agent to see its frame ([#735](https://github.com/akimovdigital/doop/issues/735)) ([7746a20](https://github.com/akimovdigital/doop/commit/7746a208faf713d240ea12773addc3719368d035))
* **ios:** make HTML read-only in Frame properties ([#900](https://github.com/akimovdigital/doop/issues/900)) ([d888ee5](https://github.com/akimovdigital/doop/commit/d888ee5802f7e373d8bc62915e34185e4d5bc1f5))
* **ios:** open the Live Activity's canvas, fix card tap targets and the model picker ([#574](https://github.com/akimovdigital/doop/issues/574)) ([2f85215](https://github.com/akimovdigital/doop/commit/2f85215ca0bd13caacc8f934e0123c5c381d98d1))
* **ios:** remove white seams around standalone canvas artwork ([#877](https://github.com/akimovdigital/doop/issues/877)) ([5edb928](https://github.com/akimovdigital/doop/commit/5edb928227ee238f03227a4e12645aa3e869c927))
* **ios:** sharp frames at every zoom, no jitter from scale-change transitions ([#576](https://github.com/akimovdigital/doop/issues/576)) ([70a1d33](https://github.com/akimovdigital/doop/commit/70a1d33a739b7408de2f5c8c87b30da1e1583814))
* **ios:** show GitHub sign-in when enabled by the server ([5a06c7c](https://github.com/akimovdigital/doop/commit/5a06c7c8b483c697ff2c9c9f572a5e1361c7c664))
* **ios:** take the Starting… pill down when its ten minutes end ([#587](https://github.com/akimovdigital/doop/issues/587)) ([35b6334](https://github.com/akimovdigital/doop/commit/35b63341bc8ddfd0d9431a9726f172fea1222dbd))
* **mobile:** render uploaded images after storage redirects ([#876](https://github.com/akimovdigital/doop/issues/876)) ([d286a9f](https://github.com/akimovdigital/doop/commit/d286a9faa6a8f5caec325bc25494be1753b438b6))
* **previews:** prefer screen-sized frames and fit wide banners on dashboard cards ([#884](https://github.com/akimovdigital/doop/issues/884)) ([6d3b239](https://github.com/akimovdigital/doop/commit/6d3b23941717fa8a127c8e84430c075dc735a47d))

## [0.2.0](https://github.com/doop-design/doop/compare/ios-v0.1.4...ios-v0.2.0) (2026-12-18)


### Features

* **canvas:** add optional actors and shared component editing ([0a0ba73](https://github.com/doop-design/doop/commit/0a0ba731178f94cd791ebab5781793b0e53d6b0e))
* **ios:** add a device-wide "Disable editing" switch to the Pages menu ([#829](https://github.com/doop-design/doop/issues/829)) ([04c0c69](https://github.com/doop-design/doop/commit/04c0c6940a8614816316a330d7c1e29005200d32))
* **ios:** open comment threads in a card at their pin, apart from the composer ([#744](https://github.com/doop-design/doop/issues/744)) ([eb65782](https://github.com/doop-design/doop/commit/eb65782b5f7bfd3bccc047c28a0c1c744ed5e34d))
* **ios:** with a side rail, put the canvas actions in a capsule by the camera ([#865](https://github.com/doop-design/doop/issues/865)) ([ae20413](https://github.com/doop-design/doop/commit/ae20413efb960ded9b44bc251428f751dab65434))


### Bug Fixes

* **ios:** compile the page list in the app target ([43c299f](https://github.com/doop-design/doop/commit/43c299f2aafe52e9b01b388854319b8f1f70c467))
* **ios:** extend the iPhone canvas behind floating controls ([#878](https://github.com/doop-design/doop/issues/878)) ([3fd99db](https://github.com/doop-design/doop/commit/3fd99db1b419452d40fc63a6d752be3dc6f40cdf))
* **ios:** fill the display on iPhone Duo ([#969](https://github.com/doop-design/doop/issues/969)) ([4820ad6](https://github.com/doop-design/doop/commit/4820ad696cbbe8c799f91c9a7b31f1d5c16a2130))
* **ios:** make HTML read-only in Frame properties ([#900](https://github.com/doop-design/doop/issues/900)) ([d888ee5](https://github.com/doop-design/doop/commit/d888ee5802f7e373d8bc62915e34185e4d5bc1f5))
* **ios:** remove white seams around standalone canvas artwork ([#877](https://github.com/doop-design/doop/issues/877)) ([5edb928](https://github.com/doop-design/doop/commit/5edb928227ee238f03227a4e12645aa3e869c927))
* **ios:** show GitHub sign-in when enabled by the server ([5a06c7c](https://github.com/doop-design/doop/commit/5a06c7c8b483c697ff2c9c9f572a5e1361c7c664))
* **mobile:** render uploaded images after storage redirects ([#876](https://github.com/doop-design/doop/issues/876)) ([d286a9f](https://github.com/doop-design/doop/commit/d286a9faa6a8f5caec325bc25494be1753b438b6))
* **previews:** prefer screen-sized frames and fit wide banners on dashboard cards ([#884](https://github.com/doop-design/doop/issues/884)) ([6d3b239](https://github.com/doop-design/doop/commit/6d3b23941717fa8a127c8e84430c075dc735a47d))
