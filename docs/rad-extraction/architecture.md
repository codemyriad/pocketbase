# PocketBase Admin UI Architecture

This document describes the architecture of PocketBase's admin UI, designed for extraction and reimplementation with wa-sqlite.

## Technology Stack

| Layer | Technology | Version |
|-------|------------|---------|
| Framework | Svelte | 4.0.0 |
| Build Tool | Vite | 5.0.11 |
| Router | svelte-spa-router | 4.0.0 |
| State | Svelte stores | built-in |
| Styling | SCSS + CSS variables | sass 1.45.0 |
| Icons | RemixIcon | embedded |
| Date/Time | Luxon | 3.4.4 |
| Code Editor | CodeMirror | 6.x |
| Rich Text | TinyMCE | embedded |
| Date Picker | Flatpickr | via svelte-flatpickr 3.3.3 |
| HTTP Client | PocketBase JS SDK | 0.25.1 |

---

## Core Data Models

### Collection

A collection represents a database table with its schema definition.

```typescript
interface Collection {
  // Identity
  id: string;              // 15-char unique ID (e.g., "pbc_1234567890")
  name: string;            // Table name (e.g., "posts", "users")
  type: CollectionType;    // "base" | "auth" | "view"
  system: boolean;         // System collections can't be deleted/renamed

  // Schema
  fields: Field[];         // Column definitions
  indexes: string[];       // SQL index definitions

  // Access Rules (optional for wa-sqlite extraction)
  listRule?: string | null;
  viewRule?: string | null;
  createRule?: string | null;
  updateRule?: string | null;
  deleteRule?: string | null;

  // Timestamps
  created: string;         // ISO 8601 datetime
  updated: string;         // ISO 8601 datetime
}

type CollectionType = "base" | "auth" | "view";
```

**Collection Types:**
- `base` - Standard data table with CRUD operations
- `auth` - User collection with authentication features (email, password, OAuth)
- `view` - Read-only virtual table based on SQL query

### Field

A field represents a column in the collection/table.

```typescript
interface Field {
  // Identity
  id: string;              // 8-char unique ID (e.g., "abc12345")
  name: string;            // Column name (e.g., "title", "email")
  type: FieldType;         // One of 14 field types

  // Common Options
  required: boolean;       // NOT NULL constraint
  presentable: boolean;    // Show in relation dropdowns
  hidden: boolean;         // Hide from API responses
  system: boolean;         // System fields can't be deleted

  // Type-Specific Options (see field-types.md)
  // Each field type has its own options interface
}

type FieldType =
  | "text"      // String with optional pattern/length
  | "number"    // Integer or float
  | "bool"      // Boolean
  | "date"      // Date/datetime
  | "email"     // Email with validation
  | "url"       // URL with validation
  | "file"      // File upload reference
  | "editor"    // Rich text (HTML)
  | "json"      // Arbitrary JSON
  | "select"    // Single/multi select from values
  | "relation"  // Foreign key to another collection
  | "password"  // Hashed password (auth only)
  | "autodate"  // Auto-set timestamp
  | "geopoint"; // Geographic coordinates
```

### Record

A record represents a row in a collection.

```typescript
interface Record {
  id: string;              // 15-char unique ID
  collectionId: string;    // Parent collection ID
  collectionName: string;  // Parent collection name
  [fieldName: string]: any; // Dynamic fields based on schema

  // Always present for non-view collections
  created?: string;        // ISO 8601 datetime
  updated?: string;        // ISO 8601 datetime

  // Populated by expand queries
  expand?: {
    [relationField: string]: Record | Record[];
  };
}
```

---

## Directory Structure

```
ui/
├── src/
│   ├── main.js                    # App entry point
│   ├── App.svelte                 # Root component
│   ├── routes.js                  # Route definitions
│   │
│   ├── stores/                    # State management
│   │   ├── app.js                 # Page title, UI flags
│   │   ├── collections.js         # Collection list & active
│   │   ├── superuser.js           # Auth state (skip for wa-sqlite)
│   │   ├── toasts.js              # Toast notifications
│   │   ├── errors.js              # Form validation errors
│   │   └── confirmation.js        # Confirmation dialogs
│   │
│   ├── utils/
│   │   ├── ApiClient.js           # PocketBase SDK wrapper (REPLACE)
│   │   └── CommonHelper.js        # Utility functions (68KB)
│   │
│   ├── actions/                   # Svelte actions
│   │   ├── tooltip.js             # Tooltip directive
│   │   └── scrollend.js           # Scroll end detection
│   │
│   ├── components/
│   │   ├── base/                  # 38 reusable UI components
│   │   ├── collections/           # Schema management
│   │   │   ├── schema/            # Field type editors
│   │   │   ├── providers/         # OAuth config (skip)
│   │   │   └── docs/              # API docs (skip)
│   │   ├── records/               # Data management
│   │   │   └── fields/            # Field value displays
│   │   ├── settings/              # Admin settings (skip)
│   │   ├── logs/                  # Activity logs (skip)
│   │   └── superusers/            # Admin auth (skip)
│   │
│   └── scss/                      # 28 SCSS files (~9K lines)
│       ├── main.scss              # Entry point
│       ├── _vars.scss             # CSS variables
│       ├── _base.scss             # Base styles
│       ├── _form.scss             # Form styles
│       ├── _icons.scss            # RemixIcon definitions
│       └── ...
│
├── public/                        # Static assets
│   ├── fonts/                     # Web fonts
│   ├── images/                    # Logo, favicon
│   └── libs/                      # Embedded libraries
│       ├── tinymce/               # Rich text editor
│       └── prism/                 # Syntax highlighter
│
├── index.html                     # HTML template
├── vite.config.js                 # Build config
└── package.json                   # Dependencies
```

---

## Component Hierarchy

### Core CRUD Components (extract these)

```
App.svelte
│
├─ [Router]
│   │
│   └─ PageRecords.svelte ─────────────────────────── Main page
│       │
│       ├─ CollectionsSidebar.svelte ───────────────── Left nav
│       │   └─ (list of collection buttons)
│       │
│       ├─ PageWrapper.svelte ──────────────────────── Layout wrapper
│       │   │
│       │   ├─ Searchbar.svelte ────────────────────── Filter input
│       │   │   └─ CodeEditor.svelte (autocomplete)
│       │   │
│       │   ├─ RecordsList.svelte ──────────────────── Data table
│       │   │   ├─ Scroller.svelte
│       │   │   ├─ SortHeader.svelte (per column)
│       │   │   └─ RecordFieldValue.svelte (per cell)
│       │   │
│       │   └─ RecordsCount.svelte ─────────────────── Footer count
│       │
│       ├─ RecordUpsertPanel.svelte ────────────────── Create/edit modal
│       │   ├─ OverlayPanel.svelte
│       │   └─ fields/*.svelte (16 field components)
│       │       ├─ TextField.svelte
│       │       ├─ NumberField.svelte
│       │       ├─ BoolField.svelte
│       │       ├─ DateField.svelte
│       │       ├─ EmailField.svelte
│       │       ├─ UrlField.svelte
│       │       ├─ FileField.svelte
│       │       ├─ EditorField.svelte
│       │       ├─ JsonField.svelte
│       │       ├─ SelectField.svelte
│       │       ├─ RelationField.svelte
│       │       ├─ PasswordField.svelte
│       │       ├─ GeoPointField.svelte
│       │       ├─ AuthFields.svelte
│       │       ├─ FieldLabel.svelte
│       │       └─ GeoPointValue.svelte
│       │
│       ├─ RecordPreviewPanel.svelte ───────────────── Read-only view
│       │
│       └─ CollectionUpsertPanel.svelte ────────────── Schema editor modal
│           ├─ OverlayPanel.svelte
│           ├─ CollectionFieldsTab.svelte
│           │   └─ schema/*.svelte (15 field config components)
│           │       ├─ SchemaField.svelte (base)
│           │       ├─ SchemaFieldText.svelte
│           │       ├─ SchemaFieldNumber.svelte
│           │       ├─ SchemaFieldBool.svelte
│           │       ├─ SchemaFieldDate.svelte
│           │       ├─ SchemaFieldEmail.svelte
│           │       ├─ SchemaFieldUrl.svelte
│           │       ├─ SchemaFieldFile.svelte
│           │       ├─ SchemaFieldEditor.svelte
│           │       ├─ SchemaFieldJson.svelte
│           │       ├─ SchemaFieldSelect.svelte
│           │       ├─ SchemaFieldRelation.svelte
│           │       ├─ SchemaFieldPassword.svelte
│           │       ├─ SchemaFieldAutodate.svelte
│           │       └─ SchemaFieldGeoPoint.svelte
│           │
│           ├─ CollectionQueryTab.svelte (for view type)
│           └─ CollectionRulesTab.svelte (optional)
│
└─ [Global Components]
    ├─ Toasts.svelte ──────────────────────────────── Notifications
    └─ Confirmation.svelte ────────────────────────── Dialogs
```

---

## State Management

PocketBase uses Svelte's built-in stores for state management. Each store is a separate module exporting writable/derived stores and helper functions.

### stores/collections.js

```javascript
import { writable } from "svelte/store";

// Core stores
export const collections = writable([]);           // All collections
export const activeCollection = writable({});      // Currently selected
export const isCollectionsLoading = writable(false);
export const scaffolds = writable({});             // Field type templates

// Cross-tab sync via BroadcastChannel
const notifyChannel = new BroadcastChannel("collections");

// Actions
export async function loadCollections(activeIdOrName) {
  isCollectionsLoading.set(true);
  try {
    const [resultScaffolds, resultCollections] = await Promise.all([
      ApiClient.collections.getScaffolds(),
      ApiClient.collections.getFullList(),
    ]);
    scaffolds.set(resultScaffolds);
    collections.set(sortCollections(resultCollections));
    // Set active collection...
  } finally {
    isCollectionsLoading.set(false);
  }
}

export function addCollection(collection) { /* update stores */ }
export function removeCollection(collection) { /* update stores */ }
```

### stores/toasts.js

```javascript
import { writable } from "svelte/store";

export const toasts = writable([]);

export function addToast(message, type = "info", duration = 4000) {
  const id = Date.now();
  toasts.update(t => [...t, { id, message, type }]);
  setTimeout(() => removeToast(id), duration);
}

export function addSuccessToast(message) { addToast(message, "success"); }
export function addErrorToast(message) { addToast(message, "error"); }
export function removeToast(id) { /* filter out by id */ }
```

### stores/errors.js

```javascript
import { writable } from "svelte/store";

export const errors = writable({});

export function setErrors(errs) { errors.set(errs); }
export function removeError(key) { /* delete key from errors */ }
```

### stores/confirmation.js

```javascript
import { writable } from "svelte/store";

// Store for confirmation dialog state
export const confirmationStore = writable({
  isActive: false,
  message: "",
  onConfirm: null,
});

export function confirm(message, onConfirm) {
  confirmationStore.set({ isActive: true, message, onConfirm });
}
```

---

## Data Flow

### Loading Collections

```
┌─────────────────────────────────────────────────────────────────┐
│ App.svelte mounts                                               │
│     │                                                           │
│     ▼                                                           │
│ PageRecords.svelte                                              │
│     │                                                           │
│     │  loadCollections(selectedId)                              │
│     ▼                                                           │
│ stores/collections.js                                           │
│     │                                                           │
│     ├──► ApiClient.collections.getScaffolds()                   │
│     │         │                                                 │
│     │         ▼                                                 │
│     │    scaffolds.set(result)                                  │
│     │                                                           │
│     └──► ApiClient.collections.getFullList()                    │
│               │                                                 │
│               ▼                                                 │
│          collections.set(sortedList)                            │
│          activeCollection.set(found || first)                   │
│               │                                                 │
│               ▼                                                 │
│ CollectionsSidebar reacts to $collections                       │
│ PageRecords reacts to $activeCollection                         │
│     │                                                           │
│     ▼                                                           │
│ RecordsList.load() triggered                                    │
└─────────────────────────────────────────────────────────────────┘
```

### Loading Records

```
┌─────────────────────────────────────────────────────────────────┐
│ RecordsList.svelte                                              │
│     │                                                           │
│     │  $: if (collection?.id && sort && filter) load(1)         │
│     ▼                                                           │
│ load(page)                                                      │
│     │                                                           │
│     │  ApiClient.collection(id).getList(page, perPage, {        │
│     │    sort: listSort,                                        │
│     │    filter: normalizedFilter,                              │
│     │    expand: relationFields,                                │
│     │    fields: excerptFields,                                 │
│     │  })                                                       │
│     ▼                                                           │
│ Response: { items: Record[], page, totalPages }                 │
│     │                                                           │
│     ▼                                                           │
│ records = records.concat(result.items)                          │
│     │                                                           │
│     ▼                                                           │
│ {#each records as record} renders table rows                    │
│     │                                                           │
│     ▼                                                           │
│ RecordFieldValue.svelte renders each cell                       │
└─────────────────────────────────────────────────────────────────┘
```

### Creating/Editing Records

```
┌─────────────────────────────────────────────────────────────────┐
│ User clicks "New record" or row                                 │
│     │                                                           │
│     ▼                                                           │
│ RecordUpsertPanel.show(recordIdOrData)                          │
│     │                                                           │
│     │  if (id) ApiClient.collection(id).getOne(recordId)        │
│     ▼                                                           │
│ Panel renders form with field components                        │
│     │                                                           │
│     │  {#each collection.fields as field}                       │
│     │    <svelte:component this={fieldComponents[field.type]}   │
│     │      {field} bind:value={record[field.name]} />           │
│     ▼                                                           │
│ User edits fields, clicks Save                                  │
│     │                                                           │
│     │  if (isNew) ApiClient.collection(id).create(data)         │
│     │  else ApiClient.collection(id).update(recordId, data)     │
│     ▼                                                           │
│ Success: dispatch("save"), close panel                          │
│ Error: setErrors(response.data), show toast                     │
└─────────────────────────────────────────────────────────────────┘
```

---

## Key Patterns

### 1. Dynamic Component Mapping

Fields are rendered dynamically based on their type:

```svelte
<script>
  const fieldComponents = {
    text: TextField,
    number: NumberField,
    bool: BoolField,
    // ... 14 types
  };
</script>

{#each collection.fields as field}
  <svelte:component
    this={fieldComponents[field.type]}
    {field}
    bind:value={record[field.name]}
  />
{/each}
```

### 2. Overlay Panel Pattern

Modals use a shared OverlayPanel component:

```svelte
<script>
  let panel;
  export function show(data) { panel.show(); load(data); }
  export function hide() { panel.hide(); }
</script>

<OverlayPanel bind:this={panel} on:hide on:show>
  <slot name="header" slot="header" />
  <!-- content -->
  <slot name="footer" slot="footer" />
</OverlayPanel>
```

### 3. Reactive URL Params

Collection and filter state syncs with URL hash params:

```javascript
$: if ($activeCollection?.id) {
  CommonHelper.replaceHashQueryParams({
    collection: $activeCollection.id,
    filter: filter,
    sort: sort,
  });
}
```

### 4. Form Validation Pattern

Errors are set globally and consumed by Field components:

```svelte
<!-- Field.svelte -->
<script>
  import { errors } from "@/stores/errors";
  export let name;
  $: error = $errors[name]?.message;
</script>

<div class="form-field" class:error>
  <slot />
  {#if error}<div class="help-block txt-danger">{error}</div>{/if}
</div>
```

---

## Next Steps

1. **Read api-replacement.md** - Learn how to replace PocketBase SDK with wa-sqlite
2. **Read field-types.md** - Understand each field type's schema and SQL mapping
3. **Read extraction-checklist.md** - Step-by-step guide to extract components
4. **Read component-map.md** - Detailed component dependencies
