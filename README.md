# WieDuLisa — Habit + Gratitude, Markdown-first

**Motto:** *Track the habits. Treasure the moments.*

Open-source, cross-platform habit tracker + daily “one good thing,” stored as human-readable **Markdown**. Monthly files, import/export, charts, and reminders.

## Status

Early development. Contributions welcome.

## Why Markdown

* Portable and future-proof
* Git-friendly diffs and history
* Easy import/export and backups

## Demo targets

* Android and iOS first
* Desktop (Windows/macOS/Linux) later

## Tech stack

* **Framework:** Flutter (Dart)
* **UI:** `flutter/material`
* **Markdown:** `flutter_markdown` + custom parser utilities
* **Charts:** `fl_chart`
* **Storage:** Local filesystem (`path_provider`) with Markdown files
* **Import/Export:** File picker + share sheets
* **Notifications:** `flutter_local_notifications`
* **State:** `riverpod` or `flutter_riverpod` (unidirectional, testable)
* **Routing:** `go_router`
* **Formatting:** `intl`
* **Tests:** `flutter_test`, `mocktail`

## Data model (Markdown spec)

One file per month: `YYYY-MM-wiedulisa.md`

```markdown
---
version: 1
month: 2025-08
timezone: Europe/Berlin
habits:
  - DrinkWater
  - Read30m
  - Walk5k
created: 2025-08-01T07:45:00+02:00
modified: 2025-08-01T07:45:00+02:00
---

## 2025-08-01
- [x] DrinkWater
- [ ] Read30m
- [x] Walk5k

**GoodThing:** Called a friend and laughed.

## 2025-08-02
- [ ] DrinkWater
- [x] Read30m
- [ ] Walk5k

**GoodThing:** Watched sunset on the balcony.
```

### Parsing rules

1. YAML front-matter required. Unknown keys ignored.
2. Habits are case-sensitive tokens without spaces by default.
3. Each day section is an H2 `## YYYY-MM-DD`.
4. Habit states use GitHub checkboxes `- [x]` or `- [ ]`.
5. One gratitude line per day labeled `**GoodThing:** ...`.
6. App updates `modified` on write.
7. Missing days are allowed.

## Core features

* Create/read/update monthly Markdown
* Daily reminder to log habits and one good thing
* Weekly, monthly, yearly trend charts
* Import/export Markdown
* Light/dark theming
* Local-first, no account required

## Project structure

```
wiedulisa/
  lib/
    main.dart
    app.dart
    router.dart
    theme/
    features/
      editor/         # daily and monthly editors
      habits/         # habit CRUD for month
      gratitude/      # one good thing input
      charts/         # stats + trends
      files/          # IO, import/export
      notifications/  # scheduling
      settings/       # reminders, locale, theme
    data/
      models/         # Habit, DayEntry, MonthDoc
      parsing/        # Markdown <-> model
      repositories/   # File-backed repositories
    common/
      widgets/
      utils/
  test/
  assets/
  README.md
  LICENSE
```

## Getting started

1. Install Flutter ≥ 3.22.
2. `flutter pub get`
3. `flutter run -d <device>`
4. Enable notifications on device.

## Developer tasks (TODO)

### Foundation

* [ ] Scaffold Flutter app with `go_router`, `riverpod`
* [ ] Implement models: `Habit`, `DayEntry`, `MonthDoc`
* [ ] YAML front-matter serializer/deserializer
* [ ] Markdown parser: day sections, checkboxes, GoodThing line
* [ ] File repo: list/create/read/update `YYYY-MM-wiedulisa.md`
* [ ] Timezone handling via `intl`; default to device TZ

### Editor UX

* [ ] Monthly screen: calendar grid + habit checklist overlay
* [ ] Daily entry screen: quick toggles + single GoodThing field
* [ ] Habit manager: add/rename/remove for active month
* [ ] Undo/redo for last write

### Charts

* [ ] Weekly streaks by habit
* [ ] Monthly completion heatmap
* [ ] Yearly trend line and best streak
* [ ] Gratitude word frequency cloud (basic)

### Notifications

* [ ] Permission flow
* [ ] Daily reminder time (default 21:00 local)
* [ ] Tap action routes to today’s entry
* [ ] Missed-day summary on Sundays

### Import/Export

* [ ] Export current month to share sheet
* [ ] Import validate: schema check + conflict strategy
* [ ] Batch export/import

### Settings

* [ ] Theme, language, reminder time
* [ ] Habit token style: allow spaces or map display names

### Quality

* [ ] Unit tests for parsing and IO
* [ ] Golden tests for key widgets
* [ ] CI: format, analyze, test on PR
* [ ] Crash-safe writes: temp file + atomic rename

### Nice-to-have

* [ ] On-device encryption toggle
* [ ] iCloud/Google Drive folder linking
* [ ] Desktop build with file-system picker

## API contracts (Dart)

```dart
abstract class MonthRepository {
  Future<List<MonthRef>> listMonths();
  Future<MonthDoc?> readMonth(YearMonth ym);
  Future<void> writeMonth(MonthDoc doc);
  Future<MonthDoc> ensureMonth(YearMonth ym, {List<String> habits = const []});
}

class MonthDoc {
  final YearMonth ym;
  final List<String> habits;
  final Map<DateTime, DayEntry> days;
  final String timezone;
  final DateTime created;
  final DateTime modified;
}

class DayEntry {
  final DateTime date;
  final Map<String, bool> habitChecks; // habit -> done?
  final String? goodThing;             // single line
}
```

## UX flows

1. **First run**

   * Choose starter habits
   * Create current month file
   * Set reminder time

2. **Nightly**

   * Notification at configured time
   * Open today → toggle habits → write one GoodThing → save

3. **Monthly rollover**

   * On first open of new month, clone prior habits
   * Create new `YYYY-MM-wiedulisa.md`

## Roadmap

* **v0.1.0** MVP: edit month, today flow, export, single chart
* **v0.2.0** Notifications, multi-charts, import
* **v0.3.0** Desktop preview, streaks, word cloud
* **v1.0.0** Polished UX, localization, accessibility audits

## Contribution guide

1. Fork and create a feature branch.
2. Run `flutter format . && flutter analyze && flutter test`.
3. Open a PR with a clear scope and screenshots for UI changes.

Use labels:

* `good first issue`, `bug`, `enhancement`, `docs`, `ios`, `android`, `desktop`, `parser`, `charts`

## Coding standards

* Null-safe Dart, lint clean
* Pure functions for parsing
* No writes without atomic swap
* Deterministic charts for tests

## Privacy

Local-only by default. No tracking. Optional cloud sync will be opt-in and transparent.

## License

MIT. See `LICENSE`.

## Acknowledgments

Built with Flutter and the open-source ecosystem.

## Quick commands

```bash
# run
flutter run

# tests and static checks
flutter test
flutter analyze
flutter format --set-exit-if-changed .

# build release
flutter build apk --release
flutter build ios --release
```

## Screenshots

*Add later: list, daily entry, charts.*
