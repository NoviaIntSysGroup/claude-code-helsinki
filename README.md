# Claude Code — Helsinki

A visit report from the *Claude Code for Developers* event in Helsinki, and a demonstration of Claude Code generating a Reveal.js presentation from a single prompt.

## Live presentation

**[View slides →](https://noviaintsysgroup.github.io/claude-code-helsinki/)**

The presentation below was generated entirely from the prompt in the next section — no manual HTML, no design decisions made by hand.

## The prompt

```
I want to create a slide deck summarizing my visit to an event. I have a text
summarizing (summary.md) my experience and a logo (logo.png) for the event.

Step 1: Plan 6 slides to capture my visit

Step 2: Define a consistent visual system:
  - typography
  - spacing
  - palette
  - motion
  - layout rules

Step 3: Generate a complete HTML presentation using Reveal.js.

Step 4: Refactor into reusable slide components.
```

Claude Code read `data/summary.md` and `assets/logo.png`, planned the slide structure, derived a colour palette from the logo, and produced a self-contained `index.html` — all in one go.

## Editing the slides

You can edit the slide text **directly on the slides** — no tools and no server.

1. **Open `index.html` in your browser** (just double-click it). Use **Chrome or Edge** to
   save changes straight back into the file.
2. Click **Edit** (top-left), then click any heading or paragraph and type over it. Edits
   autosave in your browser, so reopening the file always shows your latest text.
3. Click **Done** to save your changes into `index.html`. The very first time, you'll be
   asked to pick `index.html` once — the editor remembers it after that.
4. Commit and push — GitHub Pages updates the public deck:

   ```
   git add index.html && git commit -m "Update slide text" && git push
   ```

Notes:
- Saving in place uses the browser's File System Access API, which works in Chromium
  browsers (Chrome, Edge, Brave, Opera) — even when you open the file directly (`file://`).
- In **Firefox/Safari** (no File System Access API), **Done** instead downloads an updated
  `index.html`; drop it into the repo to replace the old file. Until you do, your edits live
  in the browser and reopening the file still shows them; once the file matches, the browser
  copy clears itself automatically.
- This edits existing text only. Adding or removing slides, list items, or chips is still
  done in the `SLIDES` array in `index.html` (between the `SLIDES:START`/`SLIDES:END` markers).

## Event summary

Read the full report in [data/summary.md](data/summary.md).

## Repo contents

| File | Description |
|------|-------------|
| `index.html` | The generated Reveal.js presentation + the inline text editor |
| `data/summary.md` | Source text given to Claude Code |
| `assets/logo.png` | Event logo given to Claude Code |
