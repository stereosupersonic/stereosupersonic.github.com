---
name: deimel.de
description: A station wall timetable for one writer.
colors:
  timetable-yellow: "#f2d11b"
  station-black: "#111110"
  paper-white: "#ffffff"
  signal-red: "#c42b24"
  slate-muted: "#4a4a44"
  hairline: "rgb(17 17 16 / 0.16)"
  code-paper: "#f3f3ef"
  night-ground: "#141412"
  night-sheet: "#0c0c0b"
  night-ink: "#ece8dc"
  night-muted: "#aaa699"
  night-hairline: "rgb(236 232 220 / 0.18)"
  night-code: "#1f1f1c"
typography:
  station-home:
    fontFamily: "Barlow Semi Condensed, Arial Narrow, sans-serif"
    fontSize: "6rem"
    fontWeight: 700
    lineHeight: 0.92
    letterSpacing: "-0.02em"
  station:
    fontFamily: "Barlow Semi Condensed, Arial Narrow, sans-serif"
    fontSize: "2.5rem"
    fontWeight: 700
    lineHeight: 1
    letterSpacing: "-0.01em"
  headline:
    fontFamily: "Barlow Semi Condensed, Arial Narrow, sans-serif"
    fontSize: "3.25rem"
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: "-0.01em"
  title:
    fontFamily: "Barlow Semi Condensed, Arial Narrow, sans-serif"
    fontSize: "1.625rem"
    fontWeight: 700
    lineHeight: 1.1
  entry:
    fontFamily: "Barlow Semi Condensed, Arial Narrow, sans-serif"
    fontSize: "1.3125rem"
    fontWeight: 500
    lineHeight: 1.3
  date:
    fontFamily: "Barlow Semi Condensed, Arial Narrow, sans-serif"
    fontSize: "1.125rem"
    fontWeight: 700
    fontFeature: "tnum"
  label:
    fontFamily: "Barlow Semi Condensed, Arial Narrow, sans-serif"
    fontSize: "0.9375rem"
    fontWeight: 700
    letterSpacing: "0.06em"
  frame:
    fontFamily: "Barlow Semi Condensed, Arial Narrow, sans-serif"
    fontSize: "1.25rem"
    fontWeight: 500
  body:
    fontFamily: "Source Serif 4, Georgia, serif"
    fontSize: "1.1875rem"
    fontWeight: 400
    lineHeight: 1.6
  intro:
    fontFamily: "Source Serif 4, Georgia, serif"
    fontSize: "1.375rem"
    fontWeight: 400
    lineHeight: 1.5
  code:
    fontFamily: "ui-monospace, SF Mono, Menlo, Consolas, Liberation Mono, monospace"
    fontSize: "0.85em"
    lineHeight: 1.5
rounded:
  code-inline: "3px"
spacing:
  cell: "0.75rem"
  col-kind: "3rem"
  col-date: "7.25rem"
  measure: "68ch"
  sheet-max: "74rem"
components:
  masthead:
    backgroundColor: "{colors.timetable-yellow}"
    textColor: "{colors.station-black}"
    typography: "{typography.station}"
  timetable-head:
    backgroundColor: "{colors.station-black}"
    textColor: "{colors.timetable-yellow}"
    typography: "{typography.label}"
    padding: "0.4rem 0.75rem"
  timetable-row:
    textColor: "{colors.station-black}"
    typography: "{typography.entry}"
    padding: "0.7rem 0.75rem"
  timetable-row-newest:
    backgroundColor: "{colors.signal-red}"
    textColor: "{colors.paper-white}"
  newest-label:
    textColor: "{colors.paper-white}"
    typography: "{typography.label}"
    padding: "0.05rem 0.4rem"
  kind-mark:
    size: "1.375rem"
  colophon:
    backgroundColor: "{colors.station-black}"
    textColor: "{colors.timetable-yellow}"
    typography: "{typography.frame}"
  code-block:
    backgroundColor: "{colors.code-paper}"
    typography: "{typography.code}"
    padding: "1rem 1.25rem"
  code-inline:
    backgroundColor: "{colors.code-paper}"
    rounded: "{rounded.code-inline}"
    padding: "0.1em 0.3em"
  skip-link:
    backgroundColor: "{colors.station-black}"
    textColor: "{colors.timetable-yellow}"
    padding: "0.5rem 0.75rem"
---

# Design System: deimel.de

## Overview

**Creative North Star: "The Station Timetable"**

The site is a station wall timetable for one writer. Every entry is a departure with a date, a kind and a title, set in rows under a heavy header, and the one newest departure is lit red. The name sits large on a yellow sign band at the top of every page, the way a station names itself, and a black strip with yellow type closes the sheet at the foot.

The timetable is the frame, not the content. Yellow, the semi-condensed grotesk, tabular dates, uppercase header rows and rules all belong to the frame. The words sit in a plain white reading column set in a calm serif, aligned under the entry column of the timetable, so the page reads like the board and the notice pinned beside it. The site refuses the category default of a centred column of post cards under a name.

Day and night are two complete sheets, not one sheet dimmed. By night the ground goes near-black, the sign and header rows turn to yellow ink, and the reading column carries warm white text.

**Key Characteristics:**
- A yellow sign band with the station name, closed by a 6px rule.
- Every list of posts is a three-column timetable: Date, Kind, Entry.
- One signal-red row only: the site's newest entry, also labelled "Newest".
- Kinds are authored line marks explained by a legend, never colours.
- Flat: rules and solid fills, no shadows, square corners.

## Colors

A signal palette: timetable yellow and station black for the frame, white paper for reading, and one red held back for a single row.

### Primary
- **Timetable Yellow** (#f2d11b): The sign band (masthead) by day, the ink of the timetable header and colophon text, the colophon's top rule, and text selection. By night it becomes the frame's ink: station name, header-row fill, heavy rules.
- **Station Black** (#111110): Body text by day, the timetable header fill, the heavy rules, the colophon strip and the skip link.

### Secondary
- **Signal Red** (#c42b24): The newest row only, with Paper White text on it, in both sheets.

### Neutral
- **Paper White** (#ffffff): The day ground and the reading column; text on the signal row.
- **Slate Muted** (#4a4a44): Secondary frame text: empty-board notes, the Earlier/Later labels, blockquotes, code comments.
- **Hairline** (rgb(17 17 16 / 0.16)): The 1px rule between timetable rows, under prose tables, and around code blocks.
- **Code Paper** (#f3f3ef): The fill behind code blocks and inline code.
- **Night Ground** (#141412): The night reading ground.
- **Night Sheet** (#0c0c0b): The night masthead band and colophon strip, a step darker than the ground and separated from it by yellow rules.
- **Night Ink** (#ece8dc): Warm white body text by night.
- **Night Muted** (#aaa699): Secondary text by night.
- **Night Hairline** (rgb(236 232 220 / 0.18)): Row rules by night.
- **Night Code** (#1f1f1c): Code fill by night.

All roles are custom properties on `:root` in `assets/css/site.css` (`--ground`, `--text`, `--muted`, `--rule`, `--rule-strong`, `--sheet`, `--sheet-ink`, `--head`, `--head-ink`, `--signal-ink`, `--code`, `--foot`, `--foot-ink`). The night sheet reassigns them in one `prefers-color-scheme: dark` block; components read only the role properties, never a sheet's raw values.

### Named Rules
**The One Red Row Rule.** Signal red marks exactly one thing on the site: the newest entry's row, wherever that entry appears. It is never a link colour, hover state, heading colour or kind colour.

**The Two Sheets Rule.** Day and night are complete named sheets, swapped by reassigning role properties in one block. A new component gets both sheets by using roles; a raw hex inside a component rule is a bug.

**The Frame and Paper Rule.** Yellow belongs to the frame (sign band, header rows, colophon, heavy rules by night). The reading column is never tinted.

## Typography

**Frame Font:** Barlow Semi Condensed (500 and 700), fallback Arial Narrow, sans-serif. A semi-condensed grotesk in the spirit of station signage, with tabular figures for dates; it sets the station name, nav, headings, timetable rows, labels, legend and colophon.
**Reading Font:** Source Serif 4 (400 to 600, with italic, optical sizing on), fallback Georgia, serif. A calm text serif for running text and the home intro only.
**Code Font:** the platform monospace stack (ui-monospace, SF Mono, Menlo, Consolas, Liberation Mono), used for code only.

Both families are self-hosted from `assets/fonts` as woff2, split into latin and latin-ext subsets, under the SIL Open Font License (licence texts beside the files). The frame 700 and the reading regular are preloaded.

### Hierarchy
- **Station, home** (700, fluid clamp(3rem, 10vw, 6rem), line-height 0.92, -0.02em): The name on the home sign band.
- **Station** (700, fluid clamp(1.75rem, 4vw, 2.5rem), line-height 1, -0.01em): The name on every other page.
- **Headline** (700, fluid clamp(2rem, 4.5vw, 3.25rem), line-height 1.05, -0.01em, balanced): Post and page titles. The /blog page title uses clamp(2rem, 5vw, 3rem) at line-height 1.1.
- **Title** (700, 1.625rem, line-height 1.1): Board headings (Articles, Notes, Projects, the latest year and Old on /blog). Year headings inside Old are 1.25rem. Prose h2 1.75rem, h3 1.375rem, h4 1.1875rem, all 700 at line-height 1.15.
- **Entry** (500, 1.3125rem, line-height 1.3): Timetable entry titles; also the project list.
- **Date** (700, 1.125rem, tabular figures, ISO format YYYY-MM-DD): Timetable and entry dates.
- **Frame** (500, 1.25rem): Masthead nav, entry nav links; legend and colophon links at 1.125 to 1.1875rem.
- **Label** (700, 0.9375rem, 0.06em tracking, uppercase): Timetable header cells and the Earlier/Later labels. The Newest label uses 0.8125rem.
- **Body** (400, 1.1875rem, line-height 1.6, measure 68ch; 1.125rem under 40rem): Running text.
- **Intro** (400, 1.375rem, line-height 1.5; 1.25rem under 40rem): The home intro sentence.

### Named Rules
**The Frame Speaks Grotesk Rule.** Everything that belongs to the timetable is set in Barlow Semi Condensed; only running text and the intro are serif. A serif heading or a grotesk paragraph breaks the frame and paper split.

**The Uppercase Is for Headers Rule.** Uppercase with 0.06em tracking is reserved for the timetable header row and short inline labels (Newest, Earlier, Later). Headings and titles stay in sentence case.

## Layout

One centred sheet, `max-width: 74rem`, with fluid side padding clamp(1rem, 4vw, 3rem). The masthead and colophon bands run full width; their content sits on the same sheet.

The timetable's three columns are the grid of every page: Date (7.25rem), Kind (3rem), Entry (the rest), each cell padded 0.75rem on the sides. The home intro, the post title, the post body and the entry nav all start at the Entry column (`margin-left: calc(var(--col-date) + var(--col-kind))`), and reading text is capped at 68ch.

Vertical rhythm: main padding clamp(2rem, 5vw, 3.5rem) on top, clamp(3rem, 7vw, 5rem) at the bottom; boards are spaced clamp(2.5rem, 5vw, 3.5rem) apart; a heading sits 0.75rem above its rule or header row; timetable rows are padded 0.7rem; prose blocks are spaced 1.1em.

The home page has a hard row budget: each timetable shows `home_rows` rows (6, in `_config.yml`), and the full list lives on /blog. On /blog the most recent year with entries is shown in full; every earlier year sits under "Old", grouped by year.

One breakpoint, `max-width: 40rem`: the intro and body drop the column offset; each timetable row becomes a grid with date and kind on one line and the entry below; the header row is visually hidden but kept for screen readers; the post head puts date and kind on one line and the title below.

### Named Rules
**The Entry Column Rule.** Text that is not a date or a kind starts at the Entry column. A new block aligns to `--col-date + --col-kind`, never to an arbitrary indent.

**The Row Budget Rule.** The home page shows a fixed number of rows per board and links to /blog for the rest. Boards follow a fixed order: intro, Articles, Notes, Projects.

## Elevation & Depth

Flat. No `box-shadow` anywhere; depth comes from solid fills (sign band, header row, red row, colophon) and from rules of three weights.

**Rule Vocabulary:**
- **Band rule** (6px solid): under the masthead (`--rule-strong`) and over the colophon (Timetable Yellow).
- **Strong rule** (2px solid `--rule-strong`): opens a block without a header row: Notes when empty, Projects, the post head's foot, the entry nav, each year heading under Old.
- **Hairline** (1px solid `--rule`): between timetable rows, under prose tables, around code blocks, prose `hr`.

### Named Rules
**The Three Rules Rule.** Separation is a rule of 6px, 2px or 1px, never a shadow, card or tinted panel.

## Shapes

Square. Every edge is straight: bands, header rows, the red row, the Newest label (a 1.5px border in `currentColor`) and code blocks. The only radius is 3px on inline code.

Kind marks are authored 20x20 SVG line drawings (stroke 1.6, round caps and joins, `currentColor`), shown at 1.375rem: daily is a calendar leaf with a dot, book an open book, podcast a microphone, article a page with lines. They take the colour of the row, so they turn white on the red row.

## Components

### Masthead (the station sign)
The station sign: a full-width band in `--sheet` with `--sheet-ink` text and a 6px `--rule-strong` rule beneath. The name links home and is set as the Station role (Station, home on the home page, with taller padding clamp(2.5rem, 7vw, 5rem) above). Nav sits at the right edge, baseline-aligned, Frame role. Nav links carry no underline; hover and `aria-current="page"` show a 3px underline offset 0.25em. Nav lists only pages that exist, ordered by `nav_order`.

### Timetable
The signature component: a fixed-layout table (`.Timetable`) with a hidden caption, column widths set on its `colgroup`, and a header row Date, Kind, Entry. Header cells: `--head` fill, `--head-ink` text, Label role. Rows: date (Date role, nowrap), kind mark, entry link (Entry role, no underline, underline on hover). 1px hairline between rows.
- **Newest row** (`.Timetable-row.is-newest`): signal-red fill and white text, and the entry carries an uppercase "Newest" label with a 1.5px border, so the state never depends on colour alone. Only the site's newest post gets it.
- **Old variant** (`.Board.is-archive`): the earlier years on /blog. Each year gets a heading (`.Board-year`) over a 2px rule and its own table, whose header row is hidden visually (still read by screen readers), so the old entries read as a quiet list by year.

### Legend
A wrapped inline list of the four kind marks, each with its name (Frame, 500, 1.125rem). It sits at the foot of the home Articles board beside "All entries" and at the top of /blog. Any page that shows kind marks shows the legend.

### Board
A titled section: Title heading, then a timetable, an empty note, or a list. The empty note (`.Board-empty`) is Frame 500 in muted text between a 2px rule and a hairline. The board foot holds the legend and the bold "All entries" link (700, 1.25rem). Projects are an inline list at Entry size under a 2px rule.

### Entry head
Posts and pages open with the timetable's grid: date, kind mark and the Headline title on the three columns, aligned at the bottom, closed by a 2px rule. Pages with `updated` show "Updated YYYY-MM-DD" across the first two columns instead of a date and kind.

### Entry nav
Below a post: a 2px rule, then Earlier and Later links with uppercase muted labels (min-width 4.5rem), and a bold "All entries" link. Starts at the Entry column.

### Prose
The reading column: Body role, links underlined 1px at 0.2em offset (2px on hover), grotesk subheads, italic muted blockquotes, hairline tables. Code blocks: Code Paper fill, hairline border, 1rem 1.25rem padding, horizontal scroll. Syntax colouring stays quiet: comments muted italic, keywords bold, strings green (#1d6b3a by day, #8fd19e by night, scoped to `.highlight`), everything else in text colour.

### Colophon
The foot of the sheet: `--foot` strip with `--foot-ink` text, a 6px yellow rule on top, the name (700, 1.375rem) at left and contact links (500, 1.1875rem, underlined) at right.

### Focus and skip link
Every focusable element shows a 3px `currentColor` outline offset 3px. The skip link is a Station Black tab with yellow text that drops in from above on focus.

## Do's and Don'ts

### Do:
- **Do** list posts as a timetable with Date, Kind and Entry columns, via `_includes/timetable.html`.
- **Do** align new text blocks to the Entry column (`calc(var(--col-date) + var(--col-kind))`) and cap reading text at 68ch.
- **Do** colour components through the role properties (`--ground`, `--text`, `--sheet`, `--head`, `--rule-strong` and the rest) so both sheets follow.
- **Do** pair every state shown in colour with a second signal, as the red row pairs with the "Newest" label.
- **Do** show a new kind as an authored line mark in `currentColor` and add it to the legend.
- **Do** separate blocks with the 6px, 2px or 1px rule.
- **Do** name CSS classes in PascalCase BEM: `.Block`, `.Block-element`, `.Block.is-modifier`.
- **Do** self-host any font as woff2 under `assets/fonts` with its open licence beside it.

### Don't:
- **Don't** use signal red for anything but the newest row.
- **Don't** tell kinds apart by colour.
- **Don't** set post lists as cards, tiles or a centred column of excerpts.
- **Don't** tint the reading column or set running text in the grotesk.
- **Don't** add shadows, gradients or rounded corners (inline code's 3px is the only radius).
- **Don't** set headings in uppercase; uppercase is for the timetable header and short labels.
- **Don't** use `!important` or ID selectors in CSS.
- **Don't** add JavaScript, or fonts loaded from a third-party host.
