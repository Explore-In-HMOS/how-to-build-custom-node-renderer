# How To Build Custom Node Renderer

HarmonyOS smart watch codelab that renders three watch complications (Steps, BPM, Weather) as imperative ArkUI nodes instead of declarative components. A `typeNode` `Row` is the compositor root, a `NodeAdapter` creates one `BuilderNode` per complication, and `NodeContent` with `ContentSlot` splices the node tree into the declarative page. Two buttons update a single node through `reloadItem`: "More Steps" adds 20 steps, "Swap HR" cycles the heart rate value. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, one `@Entry` page |
| SDK | Target HarmonyOS 6.1.1(24), compatible 6.0.1(21) (`build-profile.json5`) |
| Kits | ArkUI (`BuilderNode`, `NodeContent`, `NodeAdapter`, `NodeRenderType`, `typeNode`, `FrameNode`), Ability Kit, Performance Analysis Kit (template only) |
| Permissions | None |
| Third-party packages | None |
| Tested on | Huawei Watch 5, DevEco Studio emulator (README) |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Everything: `Complication` model, `complicationView` builder, `ComplicationAdapter`, the page |
| `entry/src/main/ets/entryability/EntryAbility.ets` | Template ability, loads `pages/Index` |
| `entry/src/main/resources/base/profile/main_pages.json` | Page list (`pages/Index` only) |

There are no test folders in this repo.

## How the node tree works

- `aboutToAppear` creates the root with `typeNode.createNode(context, 'Row')`, attaches the adapter with `NodeAdapter.attachNodeAdapter`, then adds the root to `NodeContent`; `build()` shows it through `ContentSlot(this.content)`. If `addFrameNode` throws, the page shows an error text instead.
- `ComplicationAdapter.onCreateChild` builds each node with `NodeRenderType.RENDER_TYPE_DISPLAY` and `wrapBuilder(complicationView)`; `totalNodeCount` is set from the item array.
- `swap` and `addNumberValue` mutate the item and call `reloadItem(index, 1)`, so only that node re-renders.
- Formatting lives in each `Complication`'s `special` function (thousand separators for steps, a degree sign for weather) and runs at render time; the stored value stays a plain number string.

## Build and run

1. Open the repository root in DevEco Studio 6.1 or later (hvigor `modelVersion` 6.1.1).
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) 2026 Explore-In-HMOS`.
