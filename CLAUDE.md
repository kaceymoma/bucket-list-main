# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running the App

No build step or package manager. Open `index.html` directly in a browser, or serve with:

```bash
python -m http.server 8000
```

There are no tests, no linter, and no CI configuration.

## Architecture

The app is split into two JS modules loaded via `<script>` tags in `index.html`:

- **`js/storage.js`** — Data layer. Exposes a global `BucketStorage` object with methods for LocalStorage CRUD (`addItem`, `updateItem`, `deleteItem`, `toggleComplete`, `getStats`, `getFilteredList`). Every method calls `load()` and `save()` directly — there is no in-memory cache.

- **`js/app.js`** — UI layer. `BucketListApp` class handles DOM, events, and rendering. It calls `BucketStorage` for all data operations, then calls `this.render()` to rebuild the entire list on every change. A global `app` instance is created on `DOMContentLoaded` and referenced via inline `onclick` handlers in dynamically generated HTML.

Tailwind CSS is loaded from CDN. `css/styles.css` adds only what Tailwind cannot cover: filter button active state, slide-in/fade-in animations, mobile responsive overrides, and basic dark mode via `prefers-color-scheme`.

## Data Model

Items stored under `localStorage.bucketList` as a JSON array:

```javascript
{
  id: "1730880000000",   // Date.now().toString()
  title: string,
  completed: boolean,
  createdAt: ISO string,
  completedAt: ISO string | null
}
```

New items are prepended (`unshift`), so the list is newest-first.
