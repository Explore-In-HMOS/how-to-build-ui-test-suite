# How to Build UI Test Suite

HarmonyOS smart watch codelab about local unit tests and instrumented UI tests. The app under test, "BasketAnalyze", lists eight mock basketball analyzers in an `ArcList`; tapping one opens a details page (title, subtitle, score, status pill, add button), and the add button opens a stats page with a score ring, four seeded metrics with progress bars and a 7-point trend. Local tests cover the pure logic in `AnalyzerOptions.ets` and `Utils.ets`; instrumented tests drive the three pages with Test Kit (`Driver`, `ON`, `scrollSearch`, `UIEventObserver`, `UIElementInfo`) and a custom `TestRunner` with its own `TestAbility`. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` (app and `entry_test` module) |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with `@Provide('pageStack')`, `ArcList` from `@ohos.arkui.ArcList` |
| SDK | HarmonyOS 6.0.1(21), target and compatible (`build-profile.json5`) |
| Kits | ArkUI; tests: Test Kit (`Driver`, `ON`, `UIEventObserver`, `UIElementInfo`, `abilityDelegatorRegistry`, `TestRunner`), Ability Kit |
| Permissions | None |
| Third-party packages | None declared; the tests need `@ohos/hypium` (see below) |
| Tested on | Huawei Watch 5 (README) |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | `@Entry`; `ArcList` of analyzers, pushes `Details` with the selected `AnalyzerOption` |
| `entry/src/main/ets/pages/Details.ets` | Details page; ids `details*`; add button pushes `Statics` |
| `entry/src/main/ets/pages/Statics.ets` | Stats page; ids `statics*`, `refreshButton`, per-metric ids `staticsMetric*_<label>` |
| `entry/src/main/ets/common/AnalyzerOptions.ets` | `OPTIONS` mock data, `getOptionTitle`, `isValidOption`, `getStatusColor` |
| `entry/src/main/ets/utils/Utils.ets` | `hashString`, `seededVariance`, `buildMetrics`, `buildTrend` (deterministic per title) |
| `entry/src/test/` | Local unit tests: `AnalyzerOptions.test.ets`, `Utils.test.ets`, registered in `List.test.ets` |
| `entry/src/ohosTest/ets/test/` | Instrumented tests: `Index`, `Details`, `Statics`, `TestabilityPage`, registered in `List.test.ets` |
| `entry/src/ohosTest/ets/testrunner/OpenHarmonyTestRunner.ets` | Custom runner; starts `TestAbility` with `aa start` |
| `entry/src/ohosTest/ets/testability/` | `TestAbility` and its "Example Page" (`test_pages.json`) |

## Before it runs

- `@ohos/hypium` is not declared: root `oh-package.json5` has an empty `devDependencies` with a comment asking for `"@ohos/hypium": "1.0.25"`. Add it there before running any test; the app itself builds without it.
- Instrumented tests depend on the component ids and literal texts (`BasketAnalyze`, analyzer titles) in the pages. Change pages and tests together.
- `Utils.ets` values are deterministic (seeded by the analyzer title), so tests can assert exact metric values; keep it free of randomness and time.

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build the app: `hvigorw assembleHap --mode module -p product=default`.
4. Local tests: right-click `entry/src/test` > Run. Instrumented tests: right-click `entry/src/ohosTest` > Run on a connected watch or the wearable emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
