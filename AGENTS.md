# Unit Calculator Application

HarmonyOS smart watch unit converter. One calculator screen with a keypad, a category picker and from/to unit pickers (swap, copy result to the clipboard); conversions are offline and cover 15 categories: Length, Weight, Temperature, Volume, Area, Speed, Time, Pressure, Energy, Power, Angle, Storage, Data Rate, Frequency and Fuel. Conversions are saved to a history (debounced), can be starred as favorites, and the last-used units are remembered per category. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a `navDestination` builder in `Index.ets` |
| SDK | HarmonyOS 5.1.0(18), target and compatible (`build-profile.json5`) |
| Kits | ArkUI, Basic Services Kit (`pasteboard`), Ability Kit, Performance Analysis Kit, Core File Kit (backup ability only) |
| Storage | `PersistentStorage`/`AppStorage` keys in `PrefKeys` (history and favorites as JSON strings, 20 entries each) |
| Permissions | None |
| Tested on | Huawei Watch 5 |

## Layout

Sources are under `entry/src/main/ets/`.

| Path | Role |
|---|---|
| `pages/Index.ets` | Entry page; `Navigation` around `CalculatorComponent`, maps `HistoryPage`, `FavoritesPage`, `MultiResultPage` |
| `components/CalculatorComponent.ets` | Main screen: input, pickers, swap, copy, history and favorites buttons, history save scheduling |
| `components/CalcButton.ets`, `UnitButton.ets`, `CalcResultComponent.ets` | Keypad key, unit selector button, result display |
| `components/UnitPickerDialog.ets` | `CustomDialog` list picker for categories and units |
| `components/RecordListItem.ets` | Row used by history and favorites |
| `pages/HistoryPage.ets`, `pages/FavoritesPage.ets` | `NavDestination` lists; a record can prefill the calculator (`PREFILL_RECORD`) |
| `pages/MultiResultPage.ets` | One value converted into every unit of its category; reads its param in `onReady`. Nothing pushes it yet |
| `services/ConversionService.ets` | Category lookup, `convert`, `formatResult` (4 decimals, exponent below 1e-4 or from 1e9, thousand separators) |
| `services/PreferencesService.ets` | Persistent keys, history/favorites limits, per-category last-used map |
| `services/FeedbackService.ets` | Clipboard copy |
| `utils/UnitEnums.ets`, `UnitConversion.ets`, `UnitUtils.ets` | Unit enums, conversion math, `converters` table (category, units, function) |
| `models/ConversionRecord.ets` | History/favorite record |

## Adding a unit or category

- Add the enum value in `UnitEnums.ets` and its unit list, the math in `UnitConversion.ets`, and an entry in `converters` in `UnitUtils.ets`.
- `PreferencesService.initPersistentStorage()` runs in `EntryAbility.onCreate`; new persisted keys go there.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later (README: 5.1.0.823); the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch or the wearable emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) 2026 Explore-In-HMOS`.
