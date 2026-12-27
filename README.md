# realtime_task

A Flutter UI prototype for a personal planner, built with GetX. The project is named `mevolve_hashtag` in the source.

## Features

- Bottom navigation with Insights, Past, Today, Future, and Ideas tabs
- A Today screen that lists selected hashtags, with a quote shown when the list is empty
- A quick-action menu that opens the hashtag screen
- Adding hashtags and swiping left to delete them

## Structure

- `lib/base/controllers/hashtag_controller.dart` holds the GetX state
- `lib/views/` contains the screens
- `lib/extensions/` contains small UI helpers

## Packages

`get`, `get_it`, `persistent_bottom_nav_bar`, `flutter_speed_dial`, `keyboard_actions`, and `intl`

## Run

```bash
flutter pub get
flutter run
```
