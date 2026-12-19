# EventCountdownApp

HarmonyOS smart watch app that shows progress bars toward dates. An `ArcList` home screen shows how much of the current year, month and day has passed, followed by one progress item per event from the device calendar (Calendar Kit). Tapping an item opens a detail view; the header button opens a form (title and `DatePicker`) that adds an event to the default calendar. A service widget shows the yearly and monthly progress cards and opens the app on tap. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a `navDestination` builder; the `NavPathStack` is shared through `AppStorage` key `PathStack` |
| SDK | HarmonyOS 5.1.1(19), target and compatible (`build-profile.json5`) |
| Kits | Calendar Kit (`calendarManager`: `getCalendar`, `getEvents`, `addEvent`), ArkUI (`ArcList`), Form Kit (widget), Ability Kit (runtime permission request), Image Kit |
| Permissions | `ohos.permission.READ_CALENDAR`, `ohos.permission.WRITE_CALENDAR` (requested in `EntryAbility.onWindowStageCreate`), `ohos.permission.READ_WHOLE_CALENDAR`, `ohos.permission.WRITE_WHOLE_CALENDAR` |
| Third-party packages | `dayjs` ^1.11.13 (`entry/oh-package.json5`) |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/entryability/EntryAbility.ets` | Loads `pages/Index`, saves the context in `GlobalContext`, requests calendar permissions |
| `entry/src/main/ets/pages/Index.ets` | `Navigation` host; reloads events on appear and when the nav bar state changes; routes `AddEventPage`, `EventPage`, `ConstantEventPage` |
| `entry/src/main/ets/views/HomeView.ets` | `ArcList` with yearly, monthly, daily progress and the calendar events |
| `entry/src/main/ets/views/AddEventView.ets` | New event form (title of 3+ characters, date), adds a one-hour event |
| `entry/src/main/ets/views/EventView.ets`, `CalendarEventView.ets` | Detail views for built-in progress items and calendar events |
| `entry/src/main/ets/components/` | Progress list items, header with the add button, icon |
| `entry/src/main/ets/lib/utils.ts` | Day, month, year and event progress math, date formatting |
| `entry/src/main/ets/models/CalendarManager.ets` | Calendar Kit wrapper for the default calendar |
| `entry/src/main/ets/entryformability/EntryFormAbility.ets`, `widget/` | Form ability (template, no data binding) and the widget card (`form_config.json`) |

## Before it runs

- Grant calendar access on first launch; without it only the year, month and day progress items appear.
- Events come from the watch's default calendar.

## Build and run

1. Open the repository root in DevEco Studio 5.1.1 or later (the README names 6.0.0.841); the first sync runs `ohpm install` for `dayjs`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
