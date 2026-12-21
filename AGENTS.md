# MemoryTrainer

HarmonyOS smart watch app with three short brain games reached from a home menu: Simon Says (repeat a growing sequence of four colors), Number Recall (a digit sequence is shown for 2 seconds, then typed back, one digit longer per round) and Fast Math (pick the right answer to an addition or subtraction from three options). Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a `navDestination` builder in `Index.ets` |
| SDK | Compatible 5.0.2(14) (`build-profile.json5`); the README says 5.1.0(18) |
| Kits | ArkUI, Crypto Architecture Kit (`cryptoFramework.createRandom` for Simon Says and Number Recall), Ability Kit, Performance Analysis Kit |
| Permissions | None |
| Bundle name | `com.hmosdemos.wearable.memory_trainer` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | `Navigation` host; maps route names to page components and pushes `HomePage` |
| `entry/src/main/ets/pages/HomePage.ets` | Menu of the three games (`GameItem` title and route name) |
| `entry/src/main/ets/pages/SimonSaysPage.ets` | Four color buttons; `showSequence` flashes the sequence with `setInterval` |
| `entry/src/main/ets/pages/NumberRecallPage.ets` | Shows the sequence, hides it after 2 s, then a `TextInput` and Submit |
| `entry/src/main/ets/pages/FastMathPage.ets` | Question and three answer buttons |
| `entry/src/main/ets/viewmodel/` | Game state per game; `SecureRandom.randomInt` lives in `SimonSaysViewModel.ets` and is reused by Number Recall |
| `entry/src/main/ets/model/` | `GameItem`, `SimonColor` (enum of color strings) |
| `screenshots/` | README images |

## Game logic notes

- View models take `onSuccess`/`onFailure` callbacks; the pages pass closures that schedule the next round with `setTimeout`.
- Simon Says and Number Recall add items asynchronously (`await SecureRandom.randomInt`), so the new item lands after `nextRound`/`addDigit` returns.
- Fast Math uses its own linear congruential generator seeded with `Date.now()` and has no timer, despite the README's "under time pressure".
- `feedbackMessage` in `FastMathPage.ets` is a plain field, not `@State`, so setting it does not refresh the page.
- Pages register `setTimeout`/`setInterval` without clearing them on leave.

## Build and run

1. Open the repository root in DevEco Studio 5.0.2 or later (the README names 5.1.0.842); the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Runs on the wearable emulator or a watch. Setup: [Previewer and emulator](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#4-previewer-and-emulator), [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
