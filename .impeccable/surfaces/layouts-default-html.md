---
version: 1
slug: "layouts-default-html"
primary_target: "_layouts/default.html"
related_targets: ["index.html","blog.html","_layouts/post.html"]
---

# Surface brief: deimel.de (whole site)

Scope: shared layout, one CSS file, home, /blog, post page, /about, /now, /uses. Mode: Read.
Audience and job: see PRODUCT.md. A reader arrives mostly on a post via a link, reads it, sees what else there is and who wrote it.
Constraints: Jekyll on GitHub Pages, no JavaScript, published post URLs never change, light and dark from the device setting.
Open decisions: home page projects (draft: Podi, Today I Learned, Chickenhouse), page texts by Michael, atom.xml.

## Direction contract

- THESIS: The site is a station wall timetable for one writer: every entry is a departure with a date, a kind and a title. It refuses the category default of a centred column of post cards under a name.
- OWN-WORLD: Timetable yellow sheet in the frame, black ink, white reading paper; one signal red reserved for the single highlighted newest row. Semi-condensed grotesk with tabular figures for frame, dates and headings; a calm serif reading face for running text. Hairline rules between rows, heavy rule under the masthead, authored SVG footnote marks for the four kinds, explained in a legend. Night sheet: near-black ground, yellow ink in the frame, warm white text in the column.
- STORY: The reader sees whose timetable this is, finds the newest entry at once, reads a post in a plain column, and can see all entries on /blog: the latest year in full, older years under Old.
- FIRST VIEWPORT: Yellow masthead band across the full width: "Michael Deimel" set large as the station name, a short line under it, nav (Blog, Now, Uses, About) at the right edge. Below on white: a timetable table with a heavy header row (Date, Kind, Entry), the newest row highlighted in red, a fixed number of rows, and a link to the full timetable.
- FORM: wall timetable, position 4 of 7 in the grounded list, seed:b892e76ad281c51f
- FINISH: "unreviewed and undocumented is unfinished; this build ends with the finish review, the verdict, DESIGN.md, and every shipping raster carrying its provenance"

Adaptations in the build:
- The masthead band holds only the station name. The contract's "short line under it" has no approved copy; Michael's intro sentence is reading text, so it opens the white reading column under the band instead of sitting in the frame.
- The nav lists only pages that exist. /now, /uses and /about join it (via nav_order) once Michael has written them.
- The kind legend sits at the foot of the home articles timetable, next to the link to all entries, and at the top of /blog.

Raises (from declined challengers): day and night as complete named sheets, state never by colour alone (stage horizon); one column grid rules every block (folded sheet); sections in a fixed order (mid-century magazine); home has a hard row budget (mixtape card); one highlight only, the newest row (hand-drawn zine); kind is a mark, not a hue (film bench).
