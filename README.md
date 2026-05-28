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

## Event summary

Read the full report in [data/summary.md](data/summary.md).

## Repo contents

| File | Description |
|------|-------------|
| `index.html` | The generated Reveal.js presentation |
| `data/summary.md` | Source text given to Claude Code |
| `assets/logo.png` | Event logo given to Claude Code |
