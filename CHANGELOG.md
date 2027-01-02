# Changelog

All notable changes to this package are listed here. The project follows [Semantic Versioning](https://semver.org/); before 1.0, breaking changes bump the minor version.

## [0.3.8](https://github.com/inurun/vite-plugin-hyperframes-jsx/compare/v0.3.7...v0.3.8) (2027-01-02)


### Compatibility

* checked with HyperFrames 0.10.85 ([aea0344](https://github.com/inurun/vite-plugin-hyperframes-jsx/commit/aea0344b5d31ced832a6d2da95220ed8ac9032f0))

## [0.3.7](https://github.com/inurun/vite-plugin-hyperframes-jsx/compare/v0.3.6...v0.3.7) (2026-12-26)


### Compatibility

* checked with HyperFrames 0.10.70 ([2120636](https://github.com/inurun/vite-plugin-hyperframes-jsx/commit/2120636b34266325e2e42ad8ec963a20efb65ef1))

## [0.3.6](https://github.com/inurun/vite-plugin-hyperframes-jsx/compare/v0.3.5...v0.3.6) (2026-12-19)


### Compatibility

* checked with HyperFrames 0.10.46 ([14a8d8d](https://github.com/inurun/vite-plugin-hyperframes-jsx/commit/14a8d8d9367a7ce9d8c59dddf88544466e1c4c28))

## [0.3.5](https://github.com/inurun/vite-plugin-hyperframes-jsx/compare/v0.3.4...v0.3.5) (2026-12-12)


### Compatibility

* checked with HyperFrames 0.10.33 ([0e84ef8](https://github.com/inurun/vite-plugin-hyperframes-jsx/commit/0e84ef882008a3d6abcd34a0b5105cb65da8bf1c))

## [0.3.4](https://github.com/inurun/vite-plugin-hyperframes-jsx/compare/v0.3.3...v0.3.4) (2026-12-05)


### Compatibility

* checked with HyperFrames 0.10.11 ([f0eaaf7](https://github.com/inurun/vite-plugin-hyperframes-jsx/commit/f0eaaf773a5a90a825d74901027e4da432b5dacf)), closes [#29](https://github.com/inurun/vite-plugin-hyperframes-jsx/issues/29)

## [0.3.3](https://github.com/inurun/vite-plugin-hyperframes-jsx/compare/v0.3.2...v0.3.3) (2026-11-29)


### Compatibility

* checked with HyperFrames 0.9.101 ([52b61d1](https://github.com/inurun/vite-plugin-hyperframes-jsx/commit/52b61d1cb0ad4bdadab7415fbf6a90366b84aa0b)), closes [#24](https://github.com/inurun/vite-plugin-hyperframes-jsx/issues/24)

## [0.3.2](https://github.com/inurun/vite-plugin-hyperframes-jsx/compare/v0.3.1...v0.3.2) (2026-11-21)


### Compatibility

* checked with HyperFrames 0.9.71 ([ffc7168](https://github.com/inurun/vite-plugin-hyperframes-jsx/commit/ffc7168e45d57d8b9861608b5d0725a60de8ea86)), closes [#19](https://github.com/inurun/vite-plugin-hyperframes-jsx/issues/19)

## [0.3.1](https://github.com/inurun/vite-plugin-hyperframes-jsx/compare/v0.3.0...v0.3.1) (2026-11-14)


### Compatibility

* checked with HyperFrames 0.9.41 ([d0cff12](https://github.com/inurun/vite-plugin-hyperframes-jsx/commit/d0cff12f46b9b9d3ee389540582f7c6feede77c8)), closes [#14](https://github.com/inurun/vite-plugin-hyperframes-jsx/issues/14)

## [0.3.0](https://github.com/inurun/vite-plugin-hyperframes-jsx/compare/v0.2.4...v0.3.0) (2026-11-07)


### ⚠ BREAKING CHANGES

* The package now requires Node.js 26 or newer. Node.js 20, 22 and 24 are no longer supported.

### Features

* require Node.js 26 or newer ([#12](https://github.com/inurun/vite-plugin-hyperframes-jsx/issues/12)) ([3d5d5ed](https://github.com/inurun/vite-plugin-hyperframes-jsx/commit/3d5d5edef475755474bbd09b9263e1b77d64c83c))


### Compatibility

* checked with HyperFrames 0.9.19 ([#9](https://github.com/inurun/vite-plugin-hyperframes-jsx/issues/9)) ([72cc622](https://github.com/inurun/vite-plugin-hyperframes-jsx/commit/72cc622ccba97c53c112e2354adc536ecdb0833c))

## [0.2.4](https://github.com/inurun/vite-plugin-hyperframes-jsx/compare/v0.2.3...v0.2.4) (2026-11-03)


### Bug Fixes

* find the composition root without a template-literal selector ([fe6a9de](https://github.com/inurun/vite-plugin-hyperframes-jsx/commit/fe6a9ded6dd1859cb33c18b6d8a184dc39e79672))


### Compatibility

* checked with HyperFrames 0.9.7 ([ebae698](https://github.com/inurun/vite-plugin-hyperframes-jsx/commit/ebae6987a9efc0a6829318a776887ed8e78aba5a))

## 0.2.3 - 2026-10-11

The runtime is unchanged.

### Changed

- Checked with HyperFrames 0.8.146 (`examples/basic` is rendered with it in CI).
- First release published from CI with npm trusted publishing and provenance.

## 0.2.2 - 2026-10-11

First release on npm. The runtime is unchanged from 0.2.1.

### Changed

- README: don't assign `window.gsap` when you bundle GSAP (HyperFrames' render shim then breaks nested timelines).
- Releases are published to npm (with provenance) and to GitHub Packages.

## 0.2.1 - 2026-10-10

### Added

- `MountedComposition.replace(tree)`: mounts a new tree hidden until it is ready, then shows it and disposes the current one (preview data updates, HMR). If it fails, the current tree stays.
- `CompositionTree` type.

### Changed

- A nested `Clip` snaps its own absolute time (the parent's exact start plus `start`) instead of offsetting the parent's snapped start, so it lands on the same frame as anything else placed at that absolute time (e.g. static audio). It can move by one frame.
- A zero-length `Clip` is not mounted instead of throwing; negative durations still throw.

### Fixed

- `mountComposition` removes the partly mounted tree when mounting fails.

## 0.2.0 - 2026-10-10

Published privately on GitHub Packages to try the new runtime in a real project; not on npm yet. The runtime is rebuilt around the HyperFrames contract: it builds the composition DOM and lets HyperFrames handle time, clip visibility and animations.

### Breaking changes

- **No clock, no GSAP.** `registerClock`, `requestRender` and `FRAME_EPSILON` are gone, and `gsap` is no longer a dependency. HyperFrames seeks the animations itself: use CSS animations, the Web Animations API, GSAP (registering your own timeline) or any other runtime HyperFrames supports.
- **Frame-driven DOM is gone:** `Frame`, `registerUpdater`, `TimeShift` and `applyStyle`. Animate with one of the runtimes above.
- **Timing is in seconds and backed by HyperFrames clips.** `Sequence` is replaced by `<Clip start duration>` (seconds), which renders `data-start` / `data-duration`. `Loop`, `TransitionSeries`, `linearTiming` and `slide` are gone: a transition is two overlapping clips whose contents animate.
- **`mountComposition(compositionId, tree)`** reads fps, size and duration from the root's `data-*` attributes (was `mountComposition(tree, container, config)` with frame counts), holds HyperFrames through `window.__hf.buildReady` until it is done, and accepts an async function for the tree. It resolves to `{ root, config, dispose }`.
- `useVideoConfig()` is `getVideoConfig()` and returns `{ fps, width, height, duration }` (seconds); `useSequenceTiming()` is `getClipTiming()` (`{ start, duration }`, absolute seconds); `useContext()` is `readContext()`; `Context.Consumer` is gone.
- `afterMounted` and `useElementSize` are gone: measure and build animations in `onMounted`.
- `AbsoluteFill` / `ABSOLUTE_FILL`, `Img` and `staticFile` (the `/static-file` entry) are gone. `<img>` elements are decoded automatically before rendering; public files are plain relative URLs.
- The Vite plugin is `hyperframesJsx()` (was `hyperframes()`).
- JSX props and `style` are typed: unknown attributes, unknown CSS properties and event handlers are type errors. Custom elements (`<my-element>`) still accept any attribute.
- `data-*` / `aria-*` booleans are written as `"true"` / `"false"` (as React does).

### Added

- `include` / `exclude` plugin options to scope the JSX runtime to some files.
- The root gets `data-no-timeline` when no timeline was registered, so HyperFrames does not wait for one.
- Clip ends snap to the frame grid, so adjacent clips meet on the same frame.
- `vite` is an optional peer dependency, so the runtime can be used without it.
- `examples/basic`, rendered with HyperFrames in CI.

### Fixed

- Vendor-prefixed unitless CSS properties (`WebkitLineClamp`) no longer get `px`.
- More SVG attributes keep their camelCase name (`pointsAtX`, `targetX`, `kernelUnitLength`...).
- Two copies of the runtime (e.g. one pre-bundled) share the build state.
- The global `Window` type is no longer augmented.

## 0.1.0

Initial version, published privately on GitHub Packages.
