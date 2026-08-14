# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

A small static todo application built with vanilla HTML/CSS/JavaScript — no build step, no framework, no package manager. Everything runs directly in the browser.

## Running the app

Open `index.html` directly in a browser, or serve the directory with any static server, e.g.:

```
python -m http.server 8000
```

Then visit `http://localhost:8000`.

There are no build, lint, or test commands — the project has no tooling configured.

## Architecture

Three files, loaded in this order by `index.html`:

- `index.html` — markup and element IDs that `app.js` binds to (`todo-form`, `todo-input`, `todo-list`, `todo-count`, `clear-completed`).
- `styles.css` — all styling.
- `app.js` — application logic. State lives in the module-scope `todos` array; every mutating operation (`addTodo`, `toggleTodo`, `deleteTodo`, `clearCompleted`) updates that array, calls `saveTodos()` to persist to `localStorage` under the key `todo-app.todos`, and then calls `render()` to rebuild the list DOM.

Persistence is client-side only via `localStorage` — clearing browser storage wipes the todos. IDs are generated inline from `Date.now()` + a short random suffix.

The render loop is a full re-render on every state change rather than incremental DOM diffing; this is fine for the small list sizes expected here.
