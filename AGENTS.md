# How To Monitor Device Storage

HarmonyOS smart watch codelab on storage APIs: device total, used and free space with `statfs` on the app's `filesDir`, the app's install, data and cache footprint with `storageStatistics.getCurrentBundleStats` (guarded by `canIUse`), a recursive size walk of the sandbox directories (files, cache, temp, preferences, database) with `fileIo.listFile`/`stat`, and human-readable byte formatting. The results are three cards in an `ArcSwiper` (device ring, app usage, sandbox) with `ArcList` rows and an `ArcButton` to refresh. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), round screen, `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page, MVVM-style folders |
| SDK | HarmonyOS 6.0.1(21), target and compatible (`build-profile.json5`); hvigor model 6.0.1 |
| Kits | Core File Kit (`statfs`, `storageStatistics`, `fileIo`), ArkUI (`ArcSwiper`, `ArcList`, `ArcButton`, `window` for safe area), Ability Kit, Basic Services Kit |
| Permissions | None |
| Tests | Host unit tests for `ByteFormatter` (`entry/src/test/LocalUnit.test.ets`), on-device tests for the storage pipeline (`entry/src/ohosTest/ets/test/Ability.test.ets`), both with `@ohos/hypium` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/common/DeviceStorage.ets` | `statfs.getTotalSize`/`getFreeSize` (async and sync); used = total - free |
| `entry/src/main/ets/common/BundleStorage.ets` | `storageStatistics.getCurrentBundleStats` behind `canIUse('SystemCapability.FileManagement.StorageService.SpatialStatistics')` |
| `entry/src/main/ets/common/DirectorySizer.ets` | Recursive per-directory walk and a flat recursive `listFile` alternative |
| `entry/src/main/ets/common/ByteFormatter.ets` | Byte and percentage formatting (pure, unit-tested) |
| `entry/src/main/ets/common/SafeAreaUtil.ets`, `WearTheme.ets` | Window insets and colors |
| `entry/src/main/ets/model/StorageModels.ets` | `DeviceSpace`, `AppSpace`, `DirUsage`, `StorageSnapshot`, `EmptyStorage` |
| `entry/src/main/ets/viewmodel/StorageViewModel.ets` | `sandboxRoots` and `refresh`, which runs all sources concurrently and never rejects |
| `entry/src/main/ets/pages/Index.ets` | The three arc-paged cards and the refresh button |
| `entry/src/main/ets/view/MetricRow.ets` | One label/value row |

## Gotchas

- A failed source comes back with `available: false` and a message; the UI shows `--`, never `0 B`. A sandbox root whose walk did not finish is marked with `*`. Keep that distinction.
- The `Arc*` components need their `*Attribute` classes imported too (see the comment in `Index.ets`).
- `ForEach` keys include the value so rows update after a refresh.
- The on-device tests write a 4096-byte probe into `filesDir` and assert invariants (`used + free == total`, both walks agree), not fixed numbers.

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a round watch or the wearable emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).
5. Tests need `@ohos/hypium` in the root `oh-package.json5` `devDependencies`, which is currently empty.

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
