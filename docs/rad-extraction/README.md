# PocketBase Admin UI Extraction Guide

> Documentation for extracting and adapting PocketBase's RAD admin UI for use with wa-sqlite or other SQLite-in-browser implementations.

## Overview

PocketBase provides a polished admin UI for managing SQLite-backed collections and records. This documentation captures the architecture, patterns, and implementation details needed to:

1. **Understand** the UI architecture and RAD patterns
2. **Extract** the Svelte components for reuse
3. **Adapt** the data layer from REST API to direct SQL

### What is a RAD UI?

PocketBase's admin interface is a **Rapid Application Development** tool that lets you:
- Define database schemas visually (collections with typed fields)
- Auto-generate CRUD interfaces for your data
- Query and filter records with a built-in expression language

This extraction focuses on **Core CRUD** functionality: schema management and record editing.

---

## Documentation Index

| Document | Description |
|----------|-------------|
| [architecture.md](./architecture.md) | Technology stack, data models, component hierarchy, state management |
| [api-replacement.md](./api-replacement.md) | How to replace PocketBase SDK with direct wa-sqlite calls |
| [extraction-checklist.md](./extraction-checklist.md) | File-by-file guide for extracting components |
| [field-types.md](./field-types.md) | All 14 field types with schema options and SQL mappings |
| [scaffolds.json](./scaffolds.json) | Default collection templates (base, auth, view) |
| [component-map.md](./component-map.md) | Component dependencies and simplification opportunities |
| [testing.md](./testing.md) | Testing strategy, unit tests, E2E tests |

---

## Architecture at a Glance

```
┌─────────────────────────────────────────────────────────────┐
│                        Svelte App                           │
├─────────────────────────────────────────────────────────────┤
│  Stores          │  Components              │  Utils        │
│  ─────────────   │  ────────────────────    │  ──────────   │
│  collections.js  │  PageRecords.svelte      │  ApiClient.js │
│  app.js          │  RecordsList.svelte      │  CommonHelper │
│  toasts.js       │  RecordsCount.svelte     │               │
│  errors.js       │  RecordUpsertPanel       │               │
│  confirmation.js │  CollectionUpsertPanel   │               │
│                  │  + 50 more components    │               │
├─────────────────────────────────────────────────────────────┤
│                     PocketBase JS SDK                       │
│                    (replace with SqliteClient)              │
├─────────────────────────────────────────────────────────────┤
│                     REST API / wa-sqlite                    │
└─────────────────────────────────────────────────────────────┘
```

### Key Technologies

- **Svelte 4** - Reactive UI framework
- **Vite 5** - Build tool
- **SCSS** - Styling with CSS variables
- **Svelte Stores** - State management
- **CodeMirror 6** - Code/filter editing
- **TinyMCE** - Rich text editor
- **Flatpickr** - Date picker
- **Leaflet** - Map display (geopoint)

---

## Core Data Model

### Collection (Schema Definition)

```typescript
interface Collection {
  id: string;
  name: string;
  type: "base" | "auth" | "view";
  fields: Field[];
  indexes: string[];
}
```

### Field (14 Types)

| Type | SQLite | Use Case |
|------|--------|----------|
| `text` | TEXT | Strings, IDs |
| `number` | REAL | Integers, floats |
| `bool` | INTEGER | True/false |
| `date` | TEXT | Dates, timestamps |
| `email` | TEXT | Email addresses |
| `url` | TEXT | URLs |
| `editor` | TEXT | Rich HTML content |
| `json` | TEXT | Structured data |
| `select` | TEXT | Enum values |
| `relation` | TEXT | Foreign keys |
| `file` | TEXT | File references |
| `autodate` | TEXT | Auto timestamps |
| `geopoint` | TEXT | Coordinates |
| `password` | TEXT | Hashed passwords |

### Record (Data Row)

```typescript
interface Record {
  id: string;
  [fieldName: string]: any;
  created: string;
  updated: string;
}
```

---

## Extraction Scope

### Included (~50 components)

- **Collections**: Schema editor, field type components
- **Records**: List, create, edit, preview
- **Base**: Modals, forms, tables, inputs
- **Stores**: State management
- **Styles**: SCSS with CSS variables

### Excluded

- Authentication (OAuth, MFA, tokens)
- Admin login/superuser management
- File upload/storage (server-side)
- API documentation panel
- Logs and settings pages
- Backup management

---

## Quick Start

### Approach A: Clean Project (Recommended for learning)

#### 1. Set Up New Project

```bash
npm create vite@latest my-rad-admin -- --template svelte
cd my-rad-admin
npm install sass luxon svelte-flatpickr svelte-spa-router
```

#### 2. Implement Data Layer

Replace `ApiClient.js` with `SqliteClient.js` that wraps wa-sqlite. See [api-replacement.md](./api-replacement.md) for the full implementation, including the Recursive Descent Filter Parser.

#### 3. Extract Components

Follow the checklist in [extraction-checklist.md](./extraction-checklist.md):

```bash
# Run the extraction script provided in the checklist
./extract.sh
```

#### 4. Update Imports & Remove Auth

Find and replace throughout:
`import ApiClient from "@/utils/ApiClient"` → `import ApiClient from "@/utils/SqliteClient"`

Delete superuser checks and auth-related imports from extracted components.

---

### Approach B: Fork & Prune (Recommended for strict parity)

Instead of copying files to a new project, you can fork the PocketBase repository and remove the Go backend.

1. **Clone** the repo: `git clone https://github.com/pocketbase/pocketbase.git`
2. **Move** UI to root: `mv ui/* . && rm -rf ui`
3. **Prune** backend files: `rm -rf .github cmd core examples tools`
4. **Install** dependencies: `npm install`
5. **Modify**: Follow the "Replacement" steps in [extraction-checklist.md](./extraction-checklist.md).

**Benefit:** This preserves git history for components and ensures exact dependency version matching (e.g. `sass` version).

---

## Component Hierarchy

```
App.svelte
├── Toasts.svelte (global notifications)
├── Confirmation.svelte (global dialogs)
└── PageRecords.svelte (main page)
    ├── CollectionsSidebar.svelte (left nav)
    ├── Searchbar.svelte (filter input)
    ├── RecordsList.svelte (data table)
    ├── RecordsCount.svelte (footer)
    ├── RecordUpsertPanel.svelte (create/edit modal)
    │   └── fields/*.svelte (14 field editors)
    └── CollectionUpsertPanel.svelte (schema modal)
        └── schema/*.svelte (14 field configs)
```

See [component-map.md](./component-map.md) for detailed dependencies.

---

## Field Type Components

Each field type has two components:

| Type | Schema Editor | Record Editor |
|------|---------------|---------------|
| text | `SchemaFieldText.svelte` | `TextField.svelte` |
| number | `SchemaFieldNumber.svelte` | `NumberField.svelte` |
| bool | `SchemaFieldBool.svelte` | `BoolField.svelte` |
| date | `SchemaFieldDate.svelte` | `DateField.svelte` |
| select | `SchemaFieldSelect.svelte` | `SelectField.svelte` |
| relation | `SchemaFieldRelation.svelte` | `RelationField.svelte` |
| ... | ... | ... |

See [field-types.md](./field-types.md) for schema options and SQL mappings.

---

## State Management

PocketBase uses Svelte stores for reactive state:

```javascript
// stores/collections.js
export const collections = writable([]);
export const activeCollection = writable({});
export const isCollectionsLoading = writable(false);

// Load collections
export async function loadCollections() {
  isCollectionsLoading.set(true);
  const list = await ApiClient.collections.getFullList();
  collections.set(list);
  isCollectionsLoading.set(false);
}
```

Cross-tab sync via `BroadcastChannel`:

```javascript
const channel = new BroadcastChannel("collections");
channel.onmessage = () => loadCollections();
```

---

## Styling

The UI uses SCSS with CSS variables for theming:

```scss
// _vars.scss (excerpt)
:root {
  --baseColor: #16161a;
  --txtPrimaryColor: #fff;
  --primaryColor: #e93cac;
  --successColor: #2cb67d;
  --dangerColor: #ff6b6b;
  // ...
}
```

Key SCSS files:
- `_vars.scss` - CSS variables
- `_base.scss` - Base styles
- `_form.scss` - Form elements
- `_table.scss` - Data tables
- `_overlay_panel.scss` - Modals

---

## Simplification Options

For a minimal implementation, consider removing:

| Feature | Components to Remove | Impact |
|---------|---------------------|--------|
| File uploads | `FileField`, `RecordFilePicker` | No file storage |
| Rich text | `EditorField`, `TinyMCE` | Plain text only |
| Maps | `GeoPointField`, `Leaflet` | No location data |
| Code editing | `CodeEditor`, `JsonField` | Text inputs only |
| Auth collections | `*Password*`, `*Auth*` | Base collections only |

See [component-map.md](./component-map.md) for dependency details.

---

## Testing

**Important:** The PocketBase admin UI has **no frontend tests**. The Go backend has comprehensive API tests that serve as the source of truth for expected behavior.

See [testing.md](./testing.md) for:
- Unit test examples for SqliteClient
- Filter parser test cases
- Component integration tests
- E2E test setup with Playwright
- API contract reference from Go tests

### Test Priority

| Area | Priority | Rationale |
|------|----------|-----------|
| SqliteClient | Critical | Novel code, data integrity |
| FilterParser | Critical | Complex parsing logic |
| Store actions | High | State management correctness |
| Components | Medium | Mostly unchanged from PocketBase |

---

## Important Notes & Caveats

### Things to Watch Out For

1. **No Undo/Redo** - Schema changes and record deletions are permanent. Consider adding confirmation dialogs or soft-delete.

2. **ID Generation** - PocketBase uses 15-character alphanumeric IDs. Your implementation should match this for compatibility.

3. **Date Format** - All dates are ISO 8601 strings with milliseconds: `2024-01-15T10:30:00.000Z`

4. **JSON Fields** - Stored as TEXT in SQLite. Parse on read, stringify on write.

5. **Relation Integrity** - PocketBase validates that relation targets exist. Your SqliteClient should too, or defer to SQLite foreign keys.

6. **Index Syntax** - Collection indexes use SQLite CREATE INDEX syntax with `{tableName}` placeholder that gets replaced.

7. **System Collections** - PocketBase has system collections (`_superusers`, `_mfas`, etc.) that can't be deleted. For wa-sqlite, you likely don't need these.

8. **Field IDs** - Each field has a stable `id` separate from `name`. This allows field renames without breaking references.

9. **BroadcastChannel** - The UI uses BroadcastChannel for cross-tab sync. This works in browsers but not in Node.js tests (mock it).

10. **CommonHelper.js** - This 68KB file contains many utilities. Extract only what you need to reduce bundle size.

### SQLite-Specific Considerations

1. **No ALTER TABLE DROP COLUMN** - SQLite requires table recreation to remove columns. The `migrateTable` function handles this.

2. **LIKE is Case-Sensitive** - Add `COLLATE NOCASE` for case-insensitive searches, or use `LOWER()`.

3. **No Native JSON Functions** - wa-sqlite may not have JSON1 extension. Store JSON as TEXT and parse in JavaScript.

4. **Transaction Handling** - Wrap multi-statement operations in transactions (collection create = metadata INSERT + CREATE TABLE).

5. **WAL Mode** - Consider enabling WAL mode for better concurrent read performance: `PRAGMA journal_mode=WAL`

### Bundle Size Concerns

The full UI is ~2.4MB bundled. To reduce:

| Remove | Savings |
|--------|---------|
| TinyMCE | ~800KB |
| Leaflet | ~150KB |
| Unused icons from `_icons.scss` | ~100KB |
| CodeMirror languages you don't need | ~50KB each |

### Browser Compatibility

- **wa-sqlite** requires WebAssembly and SharedArrayBuffer (or fallback)
- **BroadcastChannel** - Not in Safari < 15.4
- **structuredClone** - Not in older browsers (polyfill available)

---

## License

PocketBase is [MIT licensed](https://github.com/pocketbase/pocketbase/blob/master/LICENSE.md). This extraction documentation is provided for educational and development purposes.

---

## Related Resources

- [PocketBase Documentation](https://pocketbase.io/docs/)
- [PocketBase GitHub](https://github.com/pocketbase/pocketbase)
- [PocketBase JS SDK](https://github.com/pocketbase/js-sdk)
- [wa-sqlite](https://github.com/nicklockwood/nicklockwood)
- [Svelte Documentation](https://svelte.dev/docs)
- [Vitest](https://vitest.dev/) - Recommended test framework
- [Playwright](https://playwright.dev/) - E2E testing