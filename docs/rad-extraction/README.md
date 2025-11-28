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
│  toasts.js       │  RecordUpsertPanel       │               │
│  errors.js       │  CollectionUpsertPanel   │               │
│  confirmation.js │  + 50 more components    │               │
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

### 1. Set Up New Project

```bash
npm create vite@latest my-rad-admin -- --template svelte
cd my-rad-admin
npm install sass luxon svelte-flatpickr svelte-spa-router
```

### 2. Implement Data Layer

Replace `ApiClient.js` with `SqliteClient.js` that wraps wa-sqlite:

```javascript
// Key methods to implement
class SqliteClient {
  collections = {
    getScaffolds: () => SCAFFOLDS,
    getFullList: () => sql("SELECT * FROM _pb_collections"),
    create: (data) => createCollectionAndTable(data),
    update: (id, data) => updateCollectionAndTable(id, data),
    delete: (id) => deleteCollectionAndTable(id),
  };

  collection(name) {
    return {
      getList: (page, perPage, opts) => paginatedQuery(...),
      getOne: (id) => sql("SELECT * FROM ? WHERE id = ?", ...),
      create: (data) => sql("INSERT INTO ? ...", ...),
      update: (id, data) => sql("UPDATE ? SET ... WHERE id = ?", ...),
      delete: (id) => sql("DELETE FROM ? WHERE id = ?", ...),
    };
  }
}
```

See [api-replacement.md](./api-replacement.md) for full implementation.

### 3. Extract Components

Follow the checklist in [extraction-checklist.md](./extraction-checklist.md):

```bash
# Copy stores
cp pocketbase/ui/src/stores/{app,collections,toasts,errors,confirmation}.js src/stores/

# Copy base components
cp pocketbase/ui/src/components/base/*.svelte src/components/base/

# Copy collection components
cp -r pocketbase/ui/src/components/collections src/components/

# Copy record components
cp -r pocketbase/ui/src/components/records src/components/

# Copy styles
cp pocketbase/ui/src/scss/*.scss src/scss/
```

### 4. Update Imports

Find and replace throughout:

```javascript
// Before
import ApiClient from "@/utils/ApiClient";

// After
import ApiClient from "@/utils/SqliteClient";
```

### 5. Remove Auth Code

Delete superuser checks and auth-related imports from extracted components.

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

## License

PocketBase is [MIT licensed](https://github.com/pocketbase/pocketbase/blob/master/LICENSE.md). This extraction documentation is provided for educational and development purposes.

---

## Related Resources

- [PocketBase Documentation](https://pocketbase.io/docs/)
- [PocketBase GitHub](https://github.com/pocketbase/pocketbase)
- [PocketBase JS SDK](https://github.com/pocketbase/js-sdk)
- [wa-sqlite](https://github.com/nicklockwood/nicklockwood)
- [Svelte Documentation](https://svelte.dev/docs)
