# Daily Hanzi Translate

A clean, single-file daily Chinese-to-English translation practice web application with interactive date navigation, persistent day streaks, instant closeness evaluation, and a permanent completed-date snapshot archive.

## Features

- **One Paragraph Per Day**: Every calendar date deterministically maps to a single Chinese paragraph from a built-in 31-day bank (`PASSAGE_BANK`), complete with topic tags, difficulty indicators, and an optional **Show Pinyin Hint** toggle.
- **Interactive Date Navigation**: Browse nearby days on the 7-day strip, step backward/forward by a week, pick any date via the calendar picker, or jump straight back to **Today**.
- **Streak Tracker**: Tracks consecutive completed days and highlights when today's translation is finished.
- **Instant Evaluation & Original Translation**: Write your English translation in the text box and press **Enter** (or click **Check Translation**) to view:
  - Closeness percentage ring and feedback verdict
  - Matched vs. missed key meaning/vocabulary concepts
  - The original reference English translation for comparison
- **Permanent Completed-Date Snapshot Archive**: Completed dates are saved as frozen snapshots in browser `localStorage` (`dailyHanzi_archive_v1`). Even if `PASSAGE_BANK` is replaced later with a brand-new set of passages, previously completed dates keep their exact original Chinese passage, pinyin, reference translation, and attempt history.
- **Re-Practice & JSON Export**: Revisit any archived day, click **Practice Again (Update Attempt)** if you want to refine your translation while keeping the locked passage intact, or click **Export History (JSON)** in the footer to download a backup.
- **Warm Paper Default + Dark Mode Toggle**: Always opens in the **Warm Paper** light theme on landing, with a sun/moon toggle in the header to switch to dark mode anytime.

## How It Works

1. **Passage Resolution (`resolvePassageForDate`)**:
   - Checks `dailyHanzi_archive_v1` for the selected `YYYY-MM-DD` date first.
   - If completed, loads the frozen snapshot; otherwise, maps the date deterministically into `PASSAGE_BANK`.
2. **Scoring (`evaluateTranslation`)**:
   - Combines key concept/vocabulary coverage, normalized content-word overlap, and phrasal bigram similarity to compute a closeness percentage (`0%–100%`).
3. **Local Persistence**:
   - Completed snapshots and streak counts are stored locally in your browser via `localStorage` with no backend server required.

## Getting Started

1. Open `daily-hanzi-translate.html` directly in any modern web browser.
2. Select a date (defaults to today) and read the Chinese paragraph.
3. Type your English translation and press **Enter** to check your match score and see the original translation.
