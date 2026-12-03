# Decisions

Decisions that fill gaps in, or deviate from, `docs/SPEC.md`. Newest last. Evidence for Phase 0 decisions is in `docs/RESEARCH.md`.

## Phase 0

**D0.1 — How the plugin gets the PDF.js viewer.** `loadPdfJs()` only loads `pdfjsLib`; `pdfjsViewer` exists only after Obsidian's own PDF view has opened. The plugin loads Obsidian's own viewer build (`/lib/pdfjs/pdf.viewer.min.mjs`, a module script) when `window.pdfjsViewer` is missing, once, and waits for it. Reason: it matches Obsidian's `pdfjsLib` exactly and gives the `data-idx` text layer that Obsidian's selection links use; tested on Electron 40 with no built-in view opened. Bundling `pdfjs-dist` stays the fallback if that path ever disappears (check at load: missing `PDFViewer`, or `pdfjsLib.version` other than the one tested → clear notice).

**D0.2 — Page text and offsets.** Page text = `getTextContent()` items (default options) joined in order, with `"\n"` after each `hasEOL` item. Anchors store offsets into it. A DOM selection maps to (item index from `data-idx`, char offset), then to page-text offsets. Unicode normalisation is applied only for searching quotes (re-anchoring), never to the stored offsets, so offsets always match `data-idx` positions.

**D0.3 — Test PDFs are generated with Typst, protected copy with qpdf.** Both are in the flake dev shell. Reason: real text, outline, footnotes, internal and external links, two columns, a figure, a ~300-page book, and a "revised" version with shifted text, from small sources in git; no binaries from the internet. Generated PDFs are git-ignored.

**D0.4 — Harness port 9335.** Docs uses 9333; both harnesses can run at once. `OBSIDIAN_ELECTRON` runs the harness on another Electron (e.g. 40) to check the plugin where the built-in view is blank.

**D0.5 — Obsidian-compatible links.** `#page=N&selection=a,b,c,d` (item index, offset, item index, offset; verified in 1.15.1) opens in our view with that text flashed; "copy link to comment" writes `#page=N&selection=…&comment=ID` so the link also works in the built-in view (it ignores `comment`). Obsidian 1.8.0's off-by-one is ignored (minAppVersion can move past it if needed).

## Phase 1 (viewer)

**D1.1 — Obsidian's PDF classes for the look.** Our scroll container has `.pdf-viewer-container` inside a `.pdf-container`, pages in `.pdfViewer`, so pages, page gaps, text selection colour, find highlights and link hover look exactly like Obsidian's viewer and follow its theme variables. Our own additions use the `pdfc-` prefix.

**D1.2 — Same document options as Obsidian.** `getDocument` gets Obsidian's `cMapUrl`, `standardFontDataUrl`, `wasmUrl`, `iccUrl` (all under `/lib/pdfjs/`), `isEvalSupported: false`, `enableXfa: true`; the viewer gets `imageResourcesPath`, `enableHWA`, `maxCanvasPixels` as Obsidian sets them (read from its `AppOptions` in 1.15.1). Without the cMaps and standard fonts, some PDFs would render with wrong glyphs.

**D1.3 — Types from `pdfjs-dist` 5.3.31.** Obsidian ships PDF.js 5.3.34, which is not on npm (its own build). The nearest published version is used for type-checking only; nothing from it is bundled.

**D1.4 — Open-by-default by patching `WorkspaceLeaf.setViewState`** (with `monkey-around`, the technique the Kanban plugin uses for Markdown): a request for Obsidian's `pdf` view becomes ours, so every way of opening a PDF (explorer, links, quick switcher, restored tabs, deferred tabs when shown) is covered. A tab switched to Obsidian's viewer with the header button stays there for the session, also when it navigates to another PDF. Obsidian's PDF views get an "Open with comments" header button.

**D1.5 — Loading is not awaited in `onLoadFile`.** Otherwise a password prompt blocks Obsidian's `openFile()` until it is answered. Links that arrive while the PDF loads wait in `pendingSubpath`. A cancelled prompt shows "This PDF is protected by a password" with an *Enter password* button.

**D1.6 — Disabling the plugin hands tabs back to Obsidian's viewer**, at the same page, instead of leaving empty tabs. Obsidian runs a plugin's registered cleanups before `onunload()` and empties the tabs of an unregistered view type some time later, so the hand-back is a cleanup registered before the view, and each tab is reopened once Obsidian has emptied it (at most 1 s later). Deferred (not yet loaded) background tabs are found through `leaf.getViewState()`, not `leaf.view`.

**D1.7 — The comment margin is reserved only when it is shown.** SPEC §3.3 says fit width leaves room for the margin "so the margin is always visible". Until a PDF has comments there is nothing in the margin, and an empty 320 px strip looks like a layout bug, so `setMarginVisible()` exists but pages use the full width while there are no comments (as in Google Docs). Phase 3 turns the margin on when a PDF has threads or a comment is being written.

**D1.8 — Zoom.** Presets 50–400 % (zoom in/out step through them); Ctrl+wheel and pinch zoom smoothly around the pointer, about 10 % per mouse notch, between 25 and 500 %. Fit width and fit page are computed by us (pane minus margin) with PDF.js's own paddings, and recomputed when the pane resizes.

**D1.9 — Position per PDF in plugin data.** Page, top-left point and zoom, keyed by path, at most 300 PDFs (least recently used dropped), following renames and deletes. A PDF changed on disk is reloaded at the same position.

**Known, not fixed:** PDF.js logs `#injectLinkAnnotations: … render method must be called before …` when pages are scrolled past while rendering (its link auto-detection; Obsidian's viewer has the same setting and the same message). Popout windows are untested. Thumbnails are not in v1.

## Phase 2 (anchor and storage core)

**D2.1 — Shared code is copied from Docs** into `src/core/shared/` (`model.ts`, `layout.ts`, `textFormat.ts` unchanged; `search.ts` with only the two helpers that don't need Markdown markers), each with a header naming the Docs file and commit `13957fe`, plus Docs' tests for them in `tests/shared/`. Docs' `threadStore.ts` was adapted into `sidecar.ts` (same JSON layout, escaping and "unknown fields are kept" rule) rather than copied, because the comment note is generated as a whole and has no inline markers.

**D2.2 — Re-anchoring ignores whitespace altogether.** Typst (and other producers) drop the hyphen of a word split at a line or page end ("The improve" / "ment was real"), so a quote and its re-laid-out text differ in where line breaks fall, not just in how many. The normalised form leaves out all whitespace (also drops line-end hyphens between letters and soft hyphens, unfolds ligatures with NFKC, folds typographic quotes and dashes). Repeated passages ("Lorem ipsum…" occurs twice) are told apart by up to 32 characters of prefix and suffix, then by the page nearest to the old one. Exact matches first; case is ignored only if there is none. No fuzzy matching in v1: a quote whose words changed becomes detached.

**D2.3 — Cross-page anchors are re-found part by part if needed.** A selection across a page break includes whatever the PDF has in between (footnotes, page numbers), so the whole quote is tried first, and if it isn't found, each page's part is found in order. The parts are cut from the quote using the stored offsets (the quote is always the segments' texts joined by a line break, so their lengths add up). A part that itself contains page furniture can still fail after a re-layout; such threads become detached.

**D2.4 — Rectangles after re-anchoring come from text-item geometry** (`rectsFromItems`: equal-width characters within an item, 0.2 of the font height below the baseline to 0.8 above). Rectangles of new comments come from the DOM selection (Phase 3), which is exact. Rectangles are stored rounded to 0.1 PDF unit.

**D2.5 — The comment note is written as a whole.** `buildSidecar` keeps every property line except `pdf` and `pdf-fingerprint` (and lines indented under them) exactly as written, then writes the digest and the block. This is one atomic `vault.process` in Phase 3 instead of `processFrontMatter` plus a body write. Values are written as JSON strings, which are valid YAML double-quoted scalars.

**D2.6 — Digest dates are UTC**, like Docs' export, so the digest is the same on every machine and an unchanged digest is recognised as unchanged (the "you edited the digest" notice must not fire because of a time zone).

**D2.7 — `detached` is stored.** When re-anchoring can't find a quote, the thread keeps its old anchor and gets `"detached": true`, so the digest lists it under "Detached" and the next re-anchoring can bring it back (which clears the mark). Area anchors on a changed PDF get `"pdfChanged": true` on the anchor.

**D2.8 — Fixtures from real PDF.js output.** `scripts/extract-text-fixture.mjs` writes the text items of three test PDFs to `tests/fixtures/*.json` (committed, ~200 kB) using `pdfjs-dist` 5.3.31 in Node. The test of Obsidian's `selection=5,2,11,5` against these items gives exactly the text Obsidian's own viewer selected, so the Node items match Obsidian's.

## Phase 3 (comments UI)

**D3.1 — Page colours: normal, sepia, dark (asked for by the user).** One setting for all PDF views (toolbar menu, settings, commands), replacing the dark-pages toggle (an old `darkPages: true` becomes `dark`). Only what PDF.js painted is recoloured, so highlights, the text layer and the cards keep their colours: sepia multiplies a warm paper tone (`--pdfc-sepia-paper`, #f3e7cf) over the canvas, so white becomes paper and black stays black; dark inverts the canvas to soft greys (`invert(0.88)`, `--pdfc-dark-invert`) with `hue-rotate(180deg)` so pictures keep their hues. Both variables can be changed with a CSS snippet. On dark pages highlights are plain translucent colour, since `multiply` would hide them.

**D3.2 — Which note is a PDF's comment note.** An index PDF path → note is kept from Obsidian's metadata cache (`pdf` property, resolved as a link). A note counts only if it also contains the data block: a note of the user's that merely has a `pdf` property (e.g. a literature note) is never read or written as a comment note; it is set aside and a comment note is created in the comments folder. If two comment notes point at one PDF, the one in the comments folder wins. The plugin recognises its own writes by their text, so other changes (sync, editing the note by hand) reload the comments in open views.

**D3.3 — Fingerprint = SHA-256 of the file** (first 16 hex digits), not `pdfDocument.fingerprints[0]` as SPEC §5.2 said. The PDF `/ID` is meant to stay the same across revisions of a document and is missing in some files, so it can't tell that a PDF was replaced. Hashing the bytes already read costs a few milliseconds.

**D3.4 — Renames and empty notes.** When a PDF is renamed, its note's `pdf` property is rewritten (harmless if Obsidian already updated the link) and, if the note is in the comments folder and the setting is on, the note is renamed with `fileManager.renameFile`, so links to it follow (Obsidian may ask whether to update links, following its own setting). A note whose last comment is deleted is kept, with an empty data block: the plugin never deletes files by itself.

**D3.5 — The margin** is a layer in the PDF's scroll area, right of the current page, cards placed with Docs' `layoutCards`. It takes room only while the PDF has visible comments or a comment is being written (D1.7), and only if at least 440 px remain for the pages; otherwise a "💬 N" button opens the comments sidebar and a new comment is written in a modal. When the pages are zoomed wider than the pane, the cards stay beside the page and the view scrolls sideways (as in Google Docs) rather than covering the text.

**D3.6 — Highlights** are an overlay per page, inserted below the text layer (so text stays selectable), with rectangles in percent of the page (zoom needs no work; PDF.js re-renders pages, and the layer is redrawn on `pagerendered`). Clicks and hovers are matched against the rectangles in code; clicking again where comments overlap goes to the next one.

**D3.7 — "Copy link to selection" is in Phase 3** (a side-agent note pointed out that taking over every PDF removed Obsidian's own command). Right-click a selection: *Add comment*, *Copy link to selection*, *Copy*; also commands. The link is Obsidian's `#page=N&selection=a,b,c,d` format, made with `fileManager.generateMarkdownLink` (so it follows the user's link settings), with the alias "Name, p.N" like Obsidian's. Obsidian's format covers one page, so for a selection across pages the link covers the first page's part.

**D3.8 — Reading order** (next/previous comment, the digest, the sidebar): by page, then text comments by their place in the page text, which follows the PDF's content order (the left column before the right one on a two-column page); areas by position.

**D3.9 — Copied from Docs:** cards, composer and menus (`src/obsidian/comments/`), and their CSS, with the prefix `folio-` renamed `pdfc-` so the two plugins' styles can't affect each other. The sidebar's comment search filters threads by quote and comment text; Docs' stepping through individual matches is not ported yet.

**Known, not fixed:** a comment whose selection includes a footnote or page number (across a page break) may become detached when the PDF is replaced by a re-laid-out version (D2.3). Area comments, links to comments in the card menu, and the settings layout are Phase 5.

## Feedback round 1 (after Phase 3)

**F1.1 — Card edges are visible on very dark (AMOLED) themes.** Every card has a 1px border in 28 % of the text colour (50 % on hover; `--pdfc-card-border` overrides it); the active card has a 2px ring in the highlight colour (an opaque amber in dark themes) instead of a faint one.

**F1.2 — The page colours can be adjusted**: settings for the sepia paper colour (colour picker, reset) and the strength of the dark colours (70–100 %, reset). They set `--pdfc-sepia-paper` and `--pdfc-dark-invert` on every PDF view.

**F1.3 — Ctrl+Alt+M adds a comment** while the PDF view has focus. It is a key of the view's own scope, not a default hotkey of the command (Obsidian's guidelines forbid those), so it can't clash with the Docs plugin's Ctrl+Alt+M in notes. The command *Add comment to the selected text* can still get any hotkey.

**F1.4 — No "Page N" tooltip.** PDF.js labels each page for screen readers (`aria-label`), and Obsidian shows every `aria-label` as a tooltip on hover. The labels are removed as soon as PDF.js sets them (a MutationObserver: it sets them again when its translations arrive). The pages keep their `role` and page numbers.

**F1.5 — The narrow-pane button says what it is:** "💬 3 comments", with the tooltip "Too narrow for the comment margin: open the comments in the sidebar".

**F1.6 — The note's properties are `commented-pdf` and `commented-pdf-fingerprint`** instead of `pdf` and `pdf-fingerprint`: `pdf` is a common property name (literature-note templates, other plugins), and a specific name can't be mistaken for theirs or make their tools treat a comment note as one of their own. Notes written with the old names are still read (only if they contain the data block, D3.2) and get the new names on their next save.

## Phase 4 (Copy for LLM)

**D4.1 — Default scope: the commented passages with context.** Each passage gets about 400 characters on each side, cut at sentence ends where possible, in `<passage page="N">` blocks ("…" where cut); overlapping windows on a page are merged. Other scopes: pages with comments, a page range, the whole document (`<page n="N">` blocks). Also, as in Docs: text and comments, comments only, text only; include resolved threads. The dialog remembers the last choices (in the settings). Docs' "current selection only" is not offered.

**D4.2 — Lines are joined.** PDF line breaks are layout, so the text of a passage or page is one paragraph: a hyphen at a line end between letters is removed, other line breaks become spaces. PDFs that drop such hyphens altogether ("Tempo\nribus") can't be repaired without a dictionary; the notation says hyphenation may not come out perfectly.

**D4.3 — Threads** use Docs' format plus `page="N"` or `pages="N-M"`; area threads have `anchor="[area on page N]"` and a `⟦cN: area on page N⟧` marker before the first line below the area's top. Detached threads keep their last known page. Long quotes (> 200 characters) go in an `<anchor>` element instead of the attribute. Thread rendering is written in `core/llmExport.ts` after Docs' `export.ts` rather than shared, since Docs' version is tied to its Markdown spans.

**D4.4 — Keys:** Ctrl+Alt+C in the PDF view (view scope, like F1.3), a toolbar button, and the command *Copy for LLM*.

## Phase 5 (areas and polish)

**D5.1 — Area comments** are drawn with the area button (one rectangle, then the mode ends) or Alt+drag at any time; a click without dragging (< 8 px) does nothing. While drawing, the text and link layers ignore the pointer. The card shows no picture of the area (the area is outlined on the page next to the card, and the sidebar says "[Area on page N]"): a stored picture would bloat the note, and a live crop needs the page rendered.

**D5.2 — Copy link to comment** (card ⋯ menu and comment menu) writes `#page=N&selection=…&comment=ID` for text comments, so the link selects the passage in Obsidian's own viewer too, and `#page=N&comment=ID` for areas; alias "Name, p.N".

**D5.3 — Settings** are in three groups: opening (open by default, default zoom), comments (folder, renaming, margin width, with the keys listed), page colours (colours, sepia paper colour, dark strength). Settings search (Obsidian 1.13's declarative settings) is not adopted, since `minAppVersion` is 1.8.

**D5.4 — The name is "PDF Comments"** (id `pdf-comments`), confirmed by the user.

## Highlights (user request, after Phase 5)

**H1.1 — A highlight is a thread without comments**, stored in the same note and block (`"comments": []`, `"color": "green"`). So it is anchored, re-anchored, renamed and linked like a comment, with no new storage. It has no card and isn't counted or visited as a comment (margin, "💬 N", next/previous, sidebar). Adding a comment to it turns it into a normal comment thread that keeps its colour; a comment's colour stays changeable only on highlights. SPEC §9 had "highlights without a comment" as a non-goal, with this very idea as the "maybe later".

**H1.2 — Colours:** yellow, green, blue, pink, purple (`--pdfc-color-*`, changeable in a CSS snippet); the last one used is remembered (settings) and used by Ctrl+Alt+H (view scope, like F1.3), the toolbar highlighter and the command; the right-click menu offers the others. Clicking a highlight opens its menu: colour, *Add comment*, *Copy link to this highlight*, *Copy text*, *Remove highlight*.

**H1.3 — Digest and export:** the digest lists a highlight like a thread, tagged "Highlight (colour)", without a comment list. Copy for LLM writes highlights as `==text==` (Docs' notation for highlights without comments), also in "text only" (they aren't comments) but not in "comments only"; the "commented passages with context" scope includes highlighted passages too.

**H2.1 — "Copy without line breaks"** (user request): right-click a selection, the menu of a highlight, Ctrl+Shift+C in the PDF view (view scope, like F1.3), or the command *Copy the selected text without line breaks*. It uses Copy for LLM's line joining (`unwrap`, D4.2): line breaks become spaces and a hyphen at a line end between letters is removed. A real hyphenated compound broken at a line end ("well-\nknown") is joined too ("wellknown"), and PDFs that drop such hyphens can't be repaired ("in cididunt").

**H2.2 — Comment notes are tagged `pdf-comments`** (user request: they scatter in the graph view). The tag is written when the note has no `tags` property, so notes made earlier get it on their next save. An existing `tags` property is never changed: your own tags stay, and emptying the property keeps the tag off.
