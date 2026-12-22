# Streakly Android starter

A beginner-friendly Kotlin + Jetpack Compose starter for a personal daily streak tracker.

## Open and run
1. Install Android Studio.
2. Extract this ZIP.
3. In Android Studio choose **Open** and select the `StreaklyAndroid` folder.
4. Let Gradle sync. If prompted, install Android SDK 35.
5. Connect an Android phone with USB debugging enabled, or create an emulator.
6. Press **Run**.

## Included in this first MVP
- Create, edit and delete custom daily streaks.
- Local persistence on the phone using SharedPreferences.
- Current streak, longest streak and total counted days.
- Per-streak monthly calendar.
- Reset confirmation dialog.
- Reset history remains visible on the calendar.
- Per-streak rank badges and progress to the next rank.
- Days are counted by date even if the app is not opened.

## Important product rule in this starter
A day is counted by default from the creation date, unless the user records a reset for that date. Reset is available for the current date. A reset day is shown in red; counted days are shown in green.

## Rank ladder

Each streak has its own rank based on its current streak length:

| Rank | Days |
| --- | ---: |
| Bronze | 7 |
| Silver | 15 |
| Platinum | 30 |
| Diamond | 60 |
| Heroic | 100 |
| Master | 150 |
| Grand Master | 200 |
| Sovereign | 275 |
| Emperor | 365 |

The app uses minimal geometric symbols and restrained rank colours. Resetting a streak changes its current rank, while the calendar and longest streak history remain intact.

## Not included yet
Notifications, local export/import backup, icon picker, accessibility polish, automated tests, and Play Store release setup. These are planned next steps.
