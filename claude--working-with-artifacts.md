# Working with Claude artifacts

Rules for pages published with the `Artifact` tool.

## Tables: sticky header rows

**Every table in an artifact gets a sticky header row, so that its column names stay in view while I scroll through it.**

- **A sticky cell sticks to its nearest scrolling box, not to the window.** A table wrapper with `overflow-x: auto` counts as a scrolling box in both directions. So a header row inside it doesn't stick when the page scrolls.
- **At widths where the table fits the page, don't let its wrapper scroll.** Set the wrapper to `overflow: visible`, and the header row sticks to the top of the window.
- **At widths where it doesn't fit, such as on a phone, keep the wrapper scrolling, and cap its height,** for example at `max-height: 80vh`. The header row then sticks to the top of that box, and the table scrolls inside the box in both directions.
- **Measure the width at which the table starts to fit, and switch a little above it.** If the switch is below that width, the table spills over the page's edge, and the whole page scrolls sideways. 900 pixels suits most pages.
- **Give the header cells the page's background,** so that rows don't show through them. Draw the line under them with an inset `box-shadow`, because a collapsed table border doesn't move with a sticky cell.
- **Make only the column headers sticky.** Group or section rows inside the table body scroll normally.
- **Check it before publishing.** At a desktop width and at a phone width, scroll partway into each table. Its header row should stay at the top, and the page shouldn't scroll sideways.
- **Confirmed on 2026-11-27,** in the claude.ai artifact viewer, and in headless Chrome at widths from 400 to 1,440 pixels.

A starting point, for a table inside `<div class="table-wrap">`:

```css
thead th {
  position: sticky; top: 0; z-index: 2;
  background: var(--bg); border-bottom: 0;
  box-shadow: inset 0 -1px 0 var(--line);
}
@media (min-width: 900px) {
  .table-wrap { overflow: visible; }
}
@media (max-width: 899.98px) {
  .table-wrap { overflow: auto; max-height: 80vh; }
}
```
