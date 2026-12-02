# Working with Claude artifacts

Rules for pages published as Claude artifacts. The two scripts named below are in the `scripts/` folder beside this file. Run each by its full path, which is this file's folder followed by `scripts/`.

## Every artifact carries a footer

Every artifact published for me ends with a small footer: "Created by <author> at <time>, last updated <time>".

- **Run `scripts/artifact-footer <page.html>` right before every publish,** the first one and each later one. It adds the footer as the last element of the page, or updates the one already there. `--help` lists its options. The author is the global git `user.name`, or else the signed-in Claude account's name.
- **"Created" describes the link:** the time of its first publish. Later runs keep it and move only "last updated".
- **The live page is the record of the created time, not the local file.** When you update an artifact from a file that has no footer yet, read the live page first, save it, and pass the saved copy with `--live <saved copy>`. For an artifact first published without a footer, pass `--created "<time>"` if its first publish time is known, and otherwise let it start from now.
- **A copy published to a new link starts again:** pass `--new`.
- **After the first publish with a footer, look at the rendered page once.** If the page's layout places the footer badly, move the `<footer id="artifact-provenance">` element inside the page's own container.
- **An artifact made from a type, such as a Dashboard or Slides, has a fixed page.** Put the text from `artifact-footer --line` at the end of its content, where the type allows. If it has no place for it, leave it out and tell me.
- **A page that a script regenerates keeps its footer** as long as the script rewrites parts of the file in place. If a script writes the whole file from a template, add the `artifact-footer` call to the script.

## Mermaid diagrams: write each label as one line

**claude.ai draws an artifact's `<pre class="mermaid">` blocks itself, and it drops `<br/>` inside node labels and notes without leaving a space.** `A["Load every task<br/>one SELECT"]` renders as "Load every taskone SELECT". Seen on 2026-11-19, in flowchart boxes and sequence-diagram notes.

- **Write each label and `Note` as one line of plain prose,** joining its parts with a colon, a comma, or a full stop, so it reads correctly with or without a break. Don't use `<br/>`, `<br>`, or `\n` in a label.
- **Before publishing, run `grep -i '<br' <page>`** and rewrite any label it finds.
- **Untested:** whether Mermaid's Markdown-string labels, which allow real newlines, survive this renderer.

## Tables: they fit the page, and their header rows stick

**A table I have to scroll sideways to read is a bug. Every table also gets a sticky header row, so that its column names stay in view while I scroll through it.** Both rules switch at one width, 900 pixels on most pages. At that width and wider, each table fits the page, and its header row sticks to the top of the window. Narrower, such as on a phone, the table scrolls inside its own box, and its header row sticks to the top of that box.

- **Check every table before each publish of a page that has one:** run `scripts/artifact-table-check <page.html>`.
  - It loads the local file in headless Chrome at 1440, 1100, 900, and 400 pixels wide, prints how far the page and each table scroll sideways, and saves a screenshot of each table at the widest width. At 900 pixels and wider, every number must be 0. At 400 pixels a table may scroll inside its own box, but the page itself never does.
  - It loads `playwright-core` from `~/.local/share/artifact-table-check/`, outside every repo, and drives the installed Google Chrome, so it downloads no browser. When the module is missing, the script prints the install command.
- **Look at the screenshots too,** because a table that fits can still read badly: an identifier broken in the middle of a word, or a number split from its unit.
- **How to fix a table that's too wide:**
  - Give it `table-layout: fixed`, with a `<colgroup>` of percentage widths that add up to 100.
  - Drop `white-space: nowrap` from its cells and headers.
  - Let long identifiers break only at a boundary: `overflow-wrap: break-word` on the cell, with `<wbr>` after each `.` and at camelCase boundaries. `overflow-wrap: anywhere` breaks mid-word.
  - Set prose-like number cells, such as "4 to duplicate (2 people)", in the body typeface, which is narrower than a monospace one.
  - Below the switch width, go back to `table-layout: auto` with a `min-width`, so the table scrolls inside its box instead of squeezing into slivers.
- **A sticky cell sticks to its nearest scrolling box, not to the window.** A table wrapper with `overflow-x: auto` counts as a scrolling box in both directions, so a header row inside it doesn't stick when the page scrolls. That's why the wrapper scrolls only below the switch width.
- **Measure the width at which each table starts to fit, and switch a little above it.** If the switch is below that width, the table spills over the page's edge, and the whole page scrolls sideways.
- **Give the header cells the page's background,** so that rows don't show through them. Draw the line under them with an inset `box-shadow`, because a collapsed table border doesn't move with a sticky cell.
- **Make only the column headers sticky.** Group or section rows inside the table body scroll normally.
- **Check the sticky header by hand too:** at a desktop width and at a phone width, scroll partway into each table. Its header row should stay at the top.
- **Sticky headers were confirmed on 2026-11-27,** in the claude.ai artifact viewer, and in headless Chrome at widths from 400 to 1,440 pixels.
- **One switch width for both rules was tested on 2026-12-02,** in headless Chrome only, on a page with two wide tables. At 900 pixels and wider nothing scrolled sideways. At 400 pixels the tables scrolled inside their boxes, and the page didn't.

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
