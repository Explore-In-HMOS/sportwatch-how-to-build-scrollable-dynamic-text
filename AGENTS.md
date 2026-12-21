# How to Build Scrollable Dynamic Text

SportWatch codelab that shows text of unknown length in a scrollable area. The page reads the screen width with `@system.device`, splits the text into lines word by word and renders each line as a `list-item`, so no fixed text height is needed. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | SportWatch, `deviceType: ["liteWearable"]` in `entry/src/main/config.json` |
| Language | JavaScript with HML and CSS (lite JS framework, `apiType: "faMode"`). Not ArkTS: there is no `.ets` code and no `module.json5` |
| SDK | compatible and target 6.1.1(24) (`build-profile.json5`) |
| System modules | `@system.device` (`getInfo`) |
| Permissions | None |
| Tested on | Huawei SportWatch devices (README, no models named) |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/config.json` | Bundle name, device type, ability, page list, permissions |
| `entry/src/main/js/MainAbility/pages/index/index.js` | Text wrapping functions, sample text and page data |
| `entry/src/main/js/MainAbility/pages/index/index.hml`, `index.css` | Title and line list; font size 20 px, row height 28 px, list width 70% |

## How the wrapping works

- `buildItems()` runs once with `DEFAULT_WIDTH` (454), then again with `windowWidth` when `device.getInfo` succeeds.
- Characters per line = `width * WIDTH_PERCENT / (fontSize * AVG_CHAR_RATIO)`. This is an estimate (0.6 of the font size per character), not a text measurement.
- `fontSizePx` in `index.js` must match `.description` in `index.css`, and `WIDTH_PERCENT` should match the `.descriptionList` width. They currently differ: 0.9 in the code, 70% in the CSS.
- Words longer than one line are cut into pieces. Line breaks in the source text are not handled; only spaces split words.
- Two empty items are added at the end so the last line can scroll clear of the round edge.

## Build and run

1. Open the repository root in DevEco Studio 6.1.1 or later (`modelVersion` in `hvigor/hvigor-config.json5`) and let it sync.
2. The Previewer is enough for UI work; run on the SportWatch emulator or a watch for the full behavior.
3. `signingConfigs` in `build-profile.json5` is empty. Configure signing locally before installing on a watch: [Run on a SportWatch](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#6-run-on-a-sportwatch).
4. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools. The repo has no automated tests.

## Conventions

- Lite JS only: `@system.*` modules, no `@kit.*` or `@ohos.*` imports, no ArkUI components.
- The wrapping helpers are plain functions outside the page object; keep them free of page state.
- Write "SportWatch" in this repo. Keep `liteWearable` in `config.json` and the bundle name as they are: they are identifiers.
- Write "HarmonyOS" with no suffix or other spelling.
- The first line of `README.md` is the catalog index note; keep it first.
- How-to titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
