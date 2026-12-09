# Guildmas Elf Morning Report

A daily scheduled [Factory](https://factory.ai) automation built for Factory's **12 Days of Guildmas**, for the **'Twas the Night** stop.

Every morning the Guildmas Elf writes a short festive report for one developer at their terminal:

- **Christmas countdown** — whole days left until December 25, counted from the current date.
- **Tip of the day** — one practical developer tip with a single tiny example, rotating across git and branch hygiene, testing, CI and pipelines, and code review.
- **Nice list task** — one concrete task that fits in 15 minutes, with the exact command or file named where possible.
- **Holiday rhyme** — a fresh two-line rhyme about shipping code.

The whole report stays under 200 words. No emoji: the words carry the cheer.

## Repository layout

| Path | What it is |
| --- | --- |
| `HEARTBEAT.md` | The automation prompt: schedule, rules, and steps the elf follows each run. |
| `VISUAL.html` | Self-contained dashboard showing today's countdown, tip, task, and run count. |
| `memory/state.json` | Read-only run state (`runCount`). |
| `memory/elf-log.json` | The elf's notebook: last tip domain, recent tips, tasks, rhymes, and countdown history. |
| `reports/` | Daily reports, one per run, named `elf-report-YYYY-MM-DD.md`. |
| `gingerbread-village/` | Stop O: a self-contained interactive Gingerbread Village page. |

## How it runs

The automation runs on a cron schedule of `0 6 * * *` (06:00 every day). Each run:

1. Reads `memory/state.json` and `memory/elf-log.json`.
2. Gets today's date from the shell and computes the countdown.
3. Picks the least recently used tip domain and writes the tip, task, and rhyme.
4. Writes `reports/elf-report-YYYY-MM-DD.md` and an identical copy at the repository root.
5. Appends the run to `memory/elf-log.json` and refreshes `VISUAL.html`.

The memory log is what keeps the report written for one person instead of generated for a crowd: it stops the elf from repeating a domain, a task, or a rhyme.

## Sample report

See [`reports/elf-report-2026-12-09.md`](reports/elf-report-2026-12-09.md) for a report generated on 2026-12-09, 16 days before Christmas.

## Gingerbread Village (Stop O)

The repository also holds the [Gingerbread Village](gingerbread-village/), an interactive page built with Factory Droid for Stop O. Click the six gingerbread houses to light their windows and collect candy canes; light them all for a small celebration, backed by falling snow, twinkling string lights, and a Droid guide.

It is a single self-contained `index.html` with inline CSS and vanilla JavaScript, so you can [open it directly](gingerbread-village/index.html) in a browser.

## Secrets

This repository contains no tokens or credentials. The automation's actual runs stay on the machine that hosts them; this is a clean copy of the prompt, dashboard, memory, and reports.
