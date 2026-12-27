---
name: web-design-guidelines
description: >-
  Stage 3 frontend UI/UX and accessibility audit skill for HTML, Bootstrap,
  CSS, and JS views. Use when authoring or modifying templates in api/*.php or
  assets to check responsive layout, semantics, keyboard navigation, ARIA, and
  form UX against the locally pinned checklist (never fetch live external rules).
---

# Web Design Guidelines (Locally Pinned Snapshot)

**Iron Law:** *Audit UI components strictly against this locally pinned checklist — NEVER fetch live external guidelines over the network at runtime.*

## Locally Pinned Audit Checklist

1. **Semantic HTML & Document Validity:**
   - Proper `<!DOCTYPE html>`, `<html lang="id">`, `<meta charset="utf-8">`, responsive `<meta name="viewport">`, and valid matching open/close tags (no mismatched `<h4>...</h1>` or orphaned `</form>`).
   - Use `<main>`, `<header>`, `<nav>`, `<table>` with `<thead>`/`<tbody>`/`<th scope="col">`, and `<button>` for actions vs. `<a>` for navigation.
2. **Accessibility (a11y — Never-Cut Guardrail):**
   - Every form input (`input`, `select`, `textarea`) has an explicit `<label for="...">` and matching `id`.
   - Every `<img>` has meaningful `alt` text (and decorative icons use `aria-hidden="true"`, icon-only buttons/links have `aria-label`).
   - Full keyboard navigation (`Tab`/`Shift+Tab`/`Enter`/`Esc`) with visible `:focus-visible` states; sufficient color contrast (>= 4.5:1 normal text, >= 3:1 large text/UI components).
3. **Responsive Layout & Visual Hierarchy:**
   - Wrap data tables in `.table-responsive` so mobile screens do not break layout.
   - Clear heading hierarchy (`h1` -> `h2` -> `h3`, never skipping levels arbitrarily) and consistent spacing/button hierarchy.
4. **Form Ergonomics & UX States:**
   - Inline validation feedback, clear required field markers, preserved form input on recoverable error, confirmation dialog before destructive actions (e.g., delete).
   - Explicit empty states (when zero complaints exist), loading/disabled submit state preventing double submissions, and clear error banners (prefer non-blocking UI alerts over raw `alert()` popups where appropriate).

## Expected Output Format
Report findings tersely as `file:line — <rule>: <concise fix>`, followed by the applied accessible/responsive changes.
