# <project-name> design

## Purpose

<Who uses the UI, on what devices, in what setting, and what they need to do fast.>

## Direction

<Three to five principles, for example: dense but calm, data before decoration, one primary action per screen.>

## Color

Define every color as a token, with a light and a dark value.

| Token | Light | Dark | Used for |
| --- | --- | --- | --- |
| `--bg` | <value> | <value> | Page background |
| `--surface` | <value> | <value> | Cards, tables |
| `--text` | <value> | <value> | Body text |
| `--muted` | <value> | <value> | Secondary text |
| `--accent` | <value> | <value> | Primary actions, focus |
| `--ok` / `--warn` / `--bad` | <values> | <values> | Status |

Status colors always come with a text label or icon, never color alone.

## Typography and layout

- Font: <family>, sizes <scale>.
- Spacing scale: <for example 4, 8, 12, 16, 24, 32>.
- Navigation: <sidebar, top bar, drawer on narrow screens>.
- Breakpoints checked: <for example 1440, 1280, 1024, 390>.
- Longest supported language: <language>; check that no label clips.

## Screen patterns

- **Lists:** <table behavior, filters, empty state>.
- **Records:** <header, tabs, history>.
- **Forms:** <validation, save, cancel>.
- **States:** every screen has loading (skeleton), empty (short message) and error (message and retry).
- **Formats:** <date, time, duration and number formats>.

## Acceptance

- Every screen checked in a real browser, in every language, at every breakpoint above, in light and dark.
- No clipped text, misaligned columns, inconsistent spacing or untranslated strings.

## Decisions

1. **<date>:** <design decision> (<who>).
