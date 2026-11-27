# SketchText

SketchText is a browser-based visual writing and thinking tool for drawing spatial layouts and turning them into live-updating ASCII/Unicode text for notes, messages, and LLM conversations.

## Run it

Open `index.html` in a modern browser. No build step, backend, account, or AI service is required.

## Draw a message

1. Choose **Message**, **Square**, **Large**, or **Custom** under **Canvas size**. The Draw tool is selected when SketchText opens, and narrow screens start with the Message canvas.
2. Draw and check the live text preview. **Compact** text fits within 32 columns and 16 lines. **Standard** fits within 72 columns and 28 lines.
3. Tap **Copy text** and paste into a message, or use **Share text** when the browser offers it. **Copy Markdown** wraps the text in a code block for apps that support Markdown.

Changing the canvas size keeps your sketch. If any part extends past the smaller canvas, it still contributes to the text output.

## Current prototype

- ASCIIFlow-inspired Draw brush stamps grid-aligned X marks; rectangles, movable grid-snapped horizontal/vertical lines and arrows, and text labels are also supported
- The visual preview is the live text output and updates as objects are drawn or edited; there is no separate text-output pane or Generate button
- Desktop drawing/output panes can be resized independently
- Select, move, and resize existing objects with visible handles
- Enter and edit text directly on the canvas in an inline text box
- Responsive drawing surface with presets for 576 × 360, 720 × 720, and 1200 × 1600 pixels, plus custom dimensions from 144 to 2400 pixels per side
- Eraser removes individual X marks and whole shapes or labels. Undo restores the last erase gesture.
- The live preview is selectable text and scrolls without wrapping
- Copy plain text or Markdown, or open the device share menu with plain text when supported
- Place consecutive text labels without switching tools
- ASCII generation uses content-based bounds and an adaptive character grid
- Text size is adjustable independently of the drawing canvas
- Tiny rectangles receive a minimum 2-by-2 character footprint; line segments that would collapse into one cell are extended to remain visible
- Rectangle and horizontal/vertical line intersections use Unicode box-drawing junctions
- Structural line/arrow drawing snaps to the visible 36-pixel grid and automatically routes with a 90-degree elbow; endpoint handles reroute the path while body-drag moves the whole route
- Optional descriptor; copy ASCII alone or the drawing plus descriptor
- Clear canvas and undo the last action

## Known limitations

- This is an early prototype, not an accepted release.
- Multi-select is not implemented yet.
- Message apps can wrap lines or use proportional fonts, which can change how the pasted drawing looks.
- Draw stamps X marks on grid points; diagonal intersections remain approximate.
- The output frame still has no drag-resize or exact numeric width/height controls; destination profiles are not implemented.
- Images are out of scope for the first version.
- Browser clipboard permissions vary by browser and how the file is opened; a manual-copy fallback is included.
- The canvas and drawing are held in memory. Persistence is not implemented.

## Current design and maintenance records

- [Design refinement v0.4.0](docs/Design-Refinement-v0.4.0.md)
- [Maintenance v0.9.0](docs/Maintenance-v0.9.0.md)

These are the current working documents. Update them in place according to the established development workflow; use Git history and `git diff` for comparisons rather than creating parallel copies.

- needs a clear button
- browser memory needs to stay
