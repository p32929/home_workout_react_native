# Changelog

All notable changes to My Workout Tracker, newest first. The app stayed at version 1.0.0 until 1.0.1, so the changes made in between are grouped by date.

## [1.0.1] - 2026-11-17

### Added
- Web version of the app, published on GitHub Pages.
- Backup export and import now work in the browser too (download and file picker).

### Changed
- Much smaller Android download (about 17 MB instead of 54 MB): one APK per phone type, with code shrinking and compressed files.
- Removed an unused update library from the app.

### Fixed
- Tab labels were cut off on phones without a home bar; the tab bar is now a little taller and follows the screen's safe area.
- The big + on the empty Exercises screen now opens the add sheet.
- The chart's Y axis shows whole numbers and the last X labels no longer overlap.
- The Android release build failed; it builds again.

## 2026-06-18

### Fixed
- The tick sound kept playing until the app was force-closed after turning it off.
- The tick sound is louder and keeps exact one-second timing.
- Editing an exercise no longer loses its past logs and progress charts.
- Drag to reorder stays inside its category.
- Best streak showed 0 for a single workout.
- Saving an existing day's log again kept its original date.
- The calendar's "today" stays right if the app is left open past midnight.
- The keyboard no longer covers inputs on Android.

### Added
- A "Log Today's Workout" button on the calendar.
- A warning before leaving the exercise editor with unsaved changes.

## 2026-05-06

### Added
- Settings tab with backup, import, export and reset, plus a new "Reset Workout Logs" option that keeps your exercises.
- Optional per-second tick sound while tracking.
- The screen stays on while you track a workout.
- Numbers turn green when they match or beat your last session and red when they are lower.
- Exercises you did last time but not today are marked in red.

### Changed
- Tabs are now Exercises, Track, Stats, Settings.
- Last-session stats are simplified to one total per unit.
- Leaving the log screen with unsaved changes asks first, and the first empty box is focused when it opens.

## 2026-04-28

### Added
- Drag to reorder exercises, with haptic feedback.
- Optional categories to group exercises.
- Last session's stats shown for each exercise on the log screen.

### Fixed
- The exercise list was hidden behind the tab bar.
- The keyboard hid inputs.
- Reset code digits were clipped on Android.

## [1.0.0] - 2026-04-24

### Added
- First version: a free, offline workout tracker with no account.
- Calendar with a dot on every training day; tap a day to log it.
- Daily log with as many sets per exercise as you like.
- Your own exercises with your own units.
- Stats: streaks, weekly average, last workout and charts per unit.
- JSON backup and restore, reset all data, light and dark mode.
- Android APK build (2026-04-25), with a fix for styles missing in the release APK.
