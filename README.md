# search

**Basic full-text search across your [Solid](https://solidproject.org) pod.**
One self-contained HTML file, no build, no external libraries.

It **invents no data model** — it reads what your other apps already wrote:

- discovers where your data lives via your **TypeIndex** (public + private) — the
  same canonical pattern `hub`/`pilot` use;
- for each registration, lists the container (or fetches the instance) and indexes
  every resource;
- matches your query as a case-insensitive substring against each resource, and
  shows a best-guess **title**, a **type** chip (Note, Contact, Bookmark, Tasks,
  Event, Photos, Wiki, …), a snippet, and a link to open it.

So everything you create in `notes`, `contacts`, `bookmarks`, `tasks`, `calendar`,
`datawiki`, etc. becomes findable in one place.

## Notes / scope (v1)

- Sign-in required (it reads your pod, including `/private/`).
- Indexes on load, in memory — fine for a normal pod; very large pods will be
  heavier (no incremental/stored index yet).
- Matches against the whole resource JSON, so any field hits; ranking is simple
  (insertion order). Results link to the raw resource — "open in the right app"
  (via the intent bus / `hub`) is a natural follow-up.

## Run

Static — open `index.html`, or install via the **store** to
`/public/apps/search/`.

AGPL-3.0-only.
