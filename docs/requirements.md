# Requirements: Noted — Personal Knowledge Base

## Overview
A local-first web app for capturing and retrieving personal notes, snippets,
and references. Notes support tags for organisation and full-text search for
retrieval. Runs entirely on localhost with no external services.

## Tech Stack
| Layer      | Technology                        | Version  |
|------------|-----------------------------------|----------|
| Framework  | Astro (SSR mode)                  | ^5.0     |
| UI Runtime | React (Astro island)              | ^19.0    |
| Styling    | TailwindCSS                       | ^4.0     |
| Components | shadcn/ui                         | latest   |
| Database   | SQLite via better-sqlite3         | ^11.0    |
| Language   | TypeScript                        | strict   |

Astro output mode: `server`. All pages are server-rendered. React is used
only for interactive islands (search input, note editor, tag input).

## Core Features (MVP)
1. **List notes** — view all notes sorted by `updated_at` descending
2. **Create note** — title (required), content (required), tags (optional)
3. **View note** — read a single note with its tags
4. **Edit note** — update title, content, or tags in place
5. **Delete note** — with confirmation dialog
6. **Search** — filter notes by keyword (title + content) or by tag

## Out of Scope
- User authentication
- File attachments
- Markdown rendering
- Export / import
- Multiple notebooks

---

## Database Schema

File: `data/notes.db` (created on first run, gitignored)

```sql
CREATE TABLE IF NOT EXISTS notes (
  id         INTEGER PRIMARY KEY AUTOINCREMENT,
  title      TEXT    NOT NULL,
  content    TEXT    NOT NULL DEFAULT '',
  created_at TEXT    NOT NULL DEFAULT (datetime('now')),
  updated_at TEXT    NOT NULL DEFAULT (datetime('now'))
);

CREATE TABLE IF NOT EXISTS tags (
  id   INTEGER PRIMARY KEY AUTOINCREMENT,
  name TEXT    NOT NULL UNIQUE COLLATE NOCASE
);

CREATE TABLE IF NOT EXISTS note_tags (
  note_id INTEGER NOT NULL REFERENCES notes(id) ON DELETE CASCADE,
  tag_id  INTEGER NOT NULL REFERENCES tags(id)  ON DELETE CASCADE,
  PRIMARY KEY (note_id, tag_id)
);

CREATE VIRTUAL TABLE IF NOT EXISTS notes_fts
  USING fts5(title, content, content=notes, content_rowid=id);
```

---

## File Structure

```
/
├── src/
│   ├── components/         # React islands
│   │   ├── NoteEditor.tsx  # Create/edit form
│   │   ├── NoteSearch.tsx  # Search + filter bar
│   │   └── TagInput.tsx    # Tag management input
│   ├── layouts/
│   │   └── Base.astro      # Shell: nav, page wrapper
│   ├── lib/
│   │   ├── db.ts           # DB connection singleton + queries
│   │   └── types.ts        # Shared TypeScript types
│   └── pages/
│       ├── index.astro          # Note list
│       ├── notes/
│       │   ├── new.astro        # Create note page
│       │   ├── [id].astro       # View note page
│       │   └── [id]/edit.astro  # Edit note page
│       └── api/
│           ├── notes/
│           │   ├── index.ts     # POST /api/notes (create)
│           │   └── [id].ts      # PUT, DELETE /api/notes/:id
│           └── search.ts        # GET /api/search?q=&tag=
├── data/                   # Runtime only, gitignored
│   └── notes.db
├── astro.config.mjs
├── tailwind.config.mjs
└── tsconfig.json
```

---

## Key Commands

```bash
# Install
npm install

# Dev server (http://localhost:4321)
npm run dev

# Type check
npx tsc --noEmit

# Build
npm run build

# Preview production build
npm run preview
```

---

## Data Layer Contract

`src/lib/db.ts` exports these functions. No SQL should appear outside this file.

```typescript
// Connection
getDb(): Database                  // Returns singleton better-sqlite3 instance
initDb(): void                     // Creates tables if not exist (called at startup)

// Notes
getNotes(search?: string, tag?: string): Note[]
getNoteById(id: number): NoteWithTags | null
createNote(data: CreateNoteInput): Note
updateNote(id: number, data: UpdateNoteInput): Note
deleteNote(id: number): void

// Tags
getAllTags(): Tag[]
getTagsForNote(noteId: number): Tag[]
setTagsForNote(noteId: number, tagNames: string[]): void
```

### Types (`src/lib/types.ts`)
```typescript
type Note = {
  id: number
  title: string
  content: string
  created_at: string
  updated_at: string
}

type Tag = {
  id: number
  name: string
}

type NoteWithTags = Note & { tags: Tag[] }

type CreateNoteInput = { title: string; content: string; tags?: string[] }
type UpdateNoteInput = Partial<CreateNoteInput>
```

---

## UI Components

Use shadcn/ui for all UI primitives. Do not build custom UI components
for things shadcn provides.

| Purpose            | shadcn Component         |
|--------------------|--------------------------|
| Note cards         | `Card`                   |
| Create/edit form   | `Input`, `Textarea`, `Button` |
| Tag display        | `Badge`                  |
| Delete confirm     | `AlertDialog`            |
| Search bar         | `Input`                  |
| Empty states       | `Card` with muted text   |

---

## Behaviour Rules

- `initDb()` must be called in `astro.config.mjs` middleware or on the first
  DB import — tables must exist before any page renders
- The DB singleton must be module-level; do not create a new connection
  per request
- API routes return JSON only; pages return HTML only
- React components receive initial data as props from Astro; they call
  `/api/*` endpoints for mutations
- All form submissions use `fetch` (no full-page reloads on create/edit)
- `updated_at` must be refreshed on every UPDATE via a trigger or explicit
  SQL — do not rely on the application layer to set it

---

## Definition of Done

A story is complete when:
- [ ] Feature works end-to-end on `npm run dev`
- [ ] `npx tsc --noEmit` exits with 0 errors
- [ ] No SQL appears outside `src/lib/db.ts`
- [ ] No new shadcn-equivalent UI is hand-rolled
- [ ] Page renders correctly with zero notes (empty state shown)
- [ ] Page renders correctly with 20+ notes (no layout breaks)

