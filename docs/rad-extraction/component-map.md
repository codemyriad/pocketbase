# Component Dependency Map

This document maps the dependencies and relationships between PocketBase UI components for extraction planning.

## Dependency Notation

```
ComponentA
├─ ComponentB (prop: value)     # Child component with props
├─ store/name.js                # Store dependency
└─ @event:eventName             # Emitted event
```

---

## Core Page Components

### PageRecords.svelte

**Purpose:** Main records management page

**Dependencies:**
```
PageRecords.svelte
├─ stores/collections.js
│   ├─ collections
│   ├─ activeCollection
│   ├─ isCollectionsLoading
│   ├─ loadCollections()
│   └─ changeActiveCollectionByIdOrName()
├─ stores/app.js
│   ├─ pageTitle
│   └─ hideControls
├─ utils/CommonHelper.js
│   ├─ getAllCollectionIdentifiers()
│   └─ replaceHashQueryParams()
│
├─ CollectionsSidebar.svelte
├─ PageWrapper.svelte
├─ Searchbar.svelte (collection prop for autocomplete)
├─ RecordsList.svelte
│   └─ @event:select, @event:delete, @event:new
├─ RecordsCount.svelte
├─ RecordUpsertPanel.svelte
│   └─ @event:save, @event:delete, @event:hide
├─ RecordPreviewPanel.svelte
│   └─ @event:hide
├─ CollectionUpsertPanel.svelte
│   └─ @event:truncate
└─ CollectionDocsPanel.svelte (SKIP - API docs)
```

**Props:** None (uses URL params)

**Events:** None (internal navigation)

---

### CollectionsSidebar.svelte

**Purpose:** Left navigation showing collection list

**Dependencies:**
```
CollectionsSidebar.svelte
├─ stores/collections.js
│   ├─ collections
│   ├─ activeCollection
│   └─ isCollectionsLoading
├─ stores/app.js
│   └─ hideControls
│
├─ PageSidebar.svelte
├─ CollectionSidebarItem.svelte
│   └─ @event:select
├─ Scroller.svelte
└─ RefreshButton.svelte
```

**Props:** None

**Events:** None (updates activeCollection store)

---

## Records Components

### RecordsList.svelte

**Purpose:** Paginated table of records

**Dependencies:**
```
RecordsList.svelte
├─ stores/collections.js
│   ├─ collections
│   └─ isCollectionsLoading
├─ stores/confirmation.js
│   └─ confirm()
├─ stores/toasts.js
│   └─ addSuccessToast()
├─ utils/ApiClient.js
│   └─ collection(id).getList(), .delete()
├─ utils/CommonHelper.js
│   ├─ normalizeSearchFilter()
│   ├─ getAllCollectionIdentifiers()
│   ├─ getExpandPresentableRelFields()
│   ├─ pushOrReplaceByKey()
│   └─ yieldToMain()
│
├─ Field.svelte
├─ Scroller.svelte
├─ SortHeader.svelte
├─ Toggler.svelte
└─ RecordFieldValue.svelte
```

**Props:**
- `collection: Collection` - Current collection
- `sort: string` - Sort expression
- `filter: string` - Filter expression

**Events:**
- `select` - Record row clicked
- `delete` - Records deleted
- `new` - New record requested
- `load` - Records loaded

**Exported Methods:**
- `load(page)` - Load records page
- `reloadLoadedPages()` - Refresh all loaded pages
- `hasRecord(id)` - Check if record is loaded

---

### RecordUpsertPanel.svelte

**Purpose:** Create/edit record modal

**Dependencies:**
```
RecordUpsertPanel.svelte
├─ stores/errors.js
│   ├─ errors
│   └─ setErrors()
├─ stores/toasts.js
│   ├─ addSuccessToast()
│   └─ removeAllToasts()
├─ utils/ApiClient.js
│   └─ collection(id).getOne(), .create(), .update(), .delete()
├─ utils/CommonHelper.js
│
├─ OverlayPanel.svelte
├─ Field.svelte
├─ Accordion.svelte
├─ RecordInfo.svelte
├─ Confirmation.svelte
│
└─ fields/ (dynamic based on field.type)
    ├─ TextField.svelte
    ├─ NumberField.svelte
    ├─ BoolField.svelte
    ├─ DateField.svelte
    ├─ EmailField.svelte
    ├─ UrlField.svelte
    ├─ EditorField.svelte
    ├─ JsonField.svelte
    ├─ SelectField.svelte
    ├─ RelationField.svelte
    ├─ FileField.svelte
    ├─ GeoPointField.svelte
    └─ PasswordField.svelte (auth only)
```

**Props:**
- `collection: Collection` - Target collection

**Events:**
- `save` - Record saved (includes isNew flag)
- `delete` - Record deleted
- `hide` - Panel closed

**Exported Methods:**
- `show(recordIdOrData)` - Open panel
- `hide()` - Close panel

---

### RecordFieldValue.svelte

**Purpose:** Display field value in table cell

**Dependencies:**
```
RecordFieldValue.svelte
├─ utils/CommonHelper.js
│   ├─ getFileUrl()
│   └─ isEmpty()
│
├─ FormattedDate.svelte (for date/autodate)
├─ CopyIcon.svelte
└─ RecordFileThumb.svelte (for file)
```

**Props:**
- `record: Record`
- `field: Field`
- `short: boolean` - Truncate long values

---

## Collection Components

### CollectionUpsertPanel.svelte

**Purpose:** Create/edit collection schema

**Dependencies:**
```
CollectionUpsertPanel.svelte
├─ stores/collections.js
│   ├─ scaffolds
│   ├─ activeCollection
│   ├─ addCollection()
│   ├─ removeCollection()
│   └─ refreshScaffolds()
├─ stores/errors.js
│   ├─ errors
│   ├─ setErrors()
│   └─ removeError()
├─ stores/confirmation.js
│   └─ confirm()
├─ stores/toasts.js
├─ utils/ApiClient.js
│   └─ collections.create(), .update(), .delete(), .truncate()
├─ utils/CommonHelper.js
│
├─ OverlayPanel.svelte
├─ Field.svelte
├─ Toggler.svelte
├─ CollectionFieldsTab.svelte
├─ CollectionQueryTab.svelte (for view type)
├─ CollectionRulesTab.svelte (optional)
├─ CollectionAuthOptionsTab.svelte (SKIP - auth only)
└─ CollectionUpdateConfirm.svelte
```

**Props:** None

**Events:**
- `save` - Collection saved
- `delete` - Collection deleted
- `truncate` - Collection truncated
- `hide` - Panel closed

**Exported Methods:**
- `show(collection)` - Open panel (null = new)
- `hide()` - Close panel
- `forceHide()` - Close without confirmation
- `changeTab(tab)` - Switch tabs

---

### CollectionFieldsTab.svelte

**Purpose:** Schema field list editor

**Dependencies:**
```
CollectionFieldsTab.svelte
├─ stores/collections.js
│   └─ collections (for relations)
├─ stores/errors.js
│   └─ errors
├─ utils/CommonHelper.js
│
├─ Accordion.svelte
├─ Draggable.svelte
├─ Dragline.svelte
├─ IndexesList.svelte
│
└─ schema/ (dynamic based on field.type)
    ├─ SchemaField.svelte (base wrapper)
    ├─ NewField.svelte (type picker)
    ├─ SchemaFieldText.svelte
    ├─ SchemaFieldNumber.svelte
    ├─ SchemaFieldBool.svelte
    ├─ SchemaFieldDate.svelte
    ├─ SchemaFieldEmail.svelte
    ├─ SchemaFieldEditor.svelte
    ├─ SchemaFieldJson.svelte
    ├─ SchemaFieldSelect.svelte
    ├─ SchemaFieldRelation.svelte
    ├─ SchemaFieldFile.svelte
    ├─ SchemaFieldAutodate.svelte
    └─ SchemaFieldGeoPoint.svelte
```

**Props:**
- `collection: Collection` (bind)

---

## Base Components

### OverlayPanel.svelte

**Purpose:** Modal/slide-out panel container

**Dependencies:**
```
OverlayPanel.svelte
├─ actions/tooltip.js
└─ (no component dependencies)
```

**Props:**
- `class: string`
- `popup: boolean` - Centered popup vs slide-out
- `escClose: boolean` - Close on Escape
- `overlayClose: boolean` - Close on backdrop click
- `beforeHide: () => boolean` - Confirm before close

**Slots:**
- `header` - Panel header
- `default` - Panel content
- `footer` - Panel footer

**Events:**
- `show` - Panel opened
- `hide` - Panel closed

**Exported Methods:**
- `show()` - Open panel
- `hide()` - Close panel
- `isActive()` - Check if open

---

### Field.svelte

**Purpose:** Form field wrapper with validation

**Dependencies:**
```
Field.svelte
├─ stores/errors.js
│   └─ errors
└─ (no component dependencies)
```

**Props:**
- `class: string`
- `name: string` - Field name for error lookup
- `inlineError: boolean`

**Slots:**
- `default` - Field input (receives `uniqueId`)

---

### Searchbar.svelte

**Purpose:** Filter input with autocomplete

**Dependencies:**
```
Searchbar.svelte
├─ utils/CommonHelper.js
│
├─ FilterAutocompleteInput.svelte
│   └─ CodeEditor.svelte
└─ RefreshButton.svelte
```

**Props:**
- `value: string` - Current filter
- `autocompleteCollection: Collection` - For field suggestions

**Events:**
- `submit` - Filter submitted

---

### CodeEditor.svelte

**Purpose:** CodeMirror-based code editor

**Dependencies:**
```
CodeEditor.svelte
├─ @codemirror/state
├─ @codemirror/view
├─ @codemirror/autocomplete
├─ @codemirror/search
├─ @codemirror/lang-sql
├─ @codemirror/lang-json
├─ @codemirror/lang-javascript
├─ @codemirror/lang-html
└─ autocomplete.worker.js (web worker)
```

**Props:**
- `value: string`
- `language: string` - "sql", "json", "javascript", "html", "filter"
- `disabled: boolean`
- `placeholder: string`
- `minHeight: string`

**Events:**
- `change` - Value changed

---

## Record Field Components

### Common Interface

All field components in `components/records/fields/` share:

**Props:**
- `field: Field` - Field schema
- `value: any` (bind) - Current value
- `record: Record` - Parent record (for context)
- `disabled: boolean`

**Events:**
- `change` - Value changed

---

### TextField.svelte

```
TextField.svelte
├─ Field.svelte
├─ AutoExpandTextarea.svelte (if multiline)
└─ SecretGeneratorButton.svelte (if autogenerate)
```

### NumberField.svelte

```
NumberField.svelte
└─ Field.svelte
```

### BoolField.svelte

```
BoolField.svelte
└─ Field.svelte (toggle checkbox)
```

### DateField.svelte

```
DateField.svelte
├─ Field.svelte
└─ svelte-flatpickr (Flatpickr wrapper)
```

### SelectField.svelte

```
SelectField.svelte
├─ Field.svelte
├─ Select.svelte (single)
└─ MultipleValueInput.svelte (multi)
```

### RelationField.svelte

```
RelationField.svelte
├─ Field.svelte
├─ RecordsPicker.svelte
│   ├─ OverlayPanel.svelte
│   └─ RecordsList.svelte (simplified)
└─ utils/ApiClient.js
    └─ collection(id).getList(), .getOne()
```

### EditorField.svelte

```
EditorField.svelte
├─ Field.svelte
└─ TinyMCE.svelte
    └─ /public/libs/tinymce/
```

### JsonField.svelte

```
JsonField.svelte
├─ Field.svelte
└─ CodeEditor.svelte (language: "json")
```

### FileField.svelte

```
FileField.svelte
├─ Field.svelte
├─ RecordFilePicker.svelte
├─ UploadedFilePreview.svelte
├─ RecordFileThumb.svelte
└─ utils/ApiClient.js
    └─ getSuperuserFileToken(), files.getURL()
```

### GeoPointField.svelte

```
GeoPointField.svelte
├─ Field.svelte
├─ Leaflet.svelte
│   └─ leaflet library
└─ GeoPointValue.svelte
```

---

## Schema Field Components

### Common Interface

All schema components in `components/collections/schema/` share:

**Props:**
- `field: Field` (bind) - Field configuration

---

### SchemaField.svelte (Base Wrapper)

```
SchemaField.svelte
├─ stores/errors.js
├─ Accordion.svelte
├─ Field.svelte
├─ Toggler.svelte
└─ (slot for type-specific options)
```

### Type-Specific Components

Each `SchemaField{Type}.svelte` contains options UI for that field type.
They are rendered inside `SchemaField.svelte` via slot.

Example structure:
```
SchemaFieldText.svelte
└─ Field.svelte (for each option input)
    ├─ min input
    ├─ max input
    ├─ pattern input
    └─ autogenerate input
```

---

## Simplification Opportunities

### 1. Remove File Handling

For wa-sqlite without server storage:

- Remove `FileField.svelte` or simplify to base64/IndexedDB
- Remove `RecordFilePicker.svelte`
- Remove `RecordFileThumb.svelte`
- Remove `UploadedFilePreview.svelte`
- Remove `SchemaFieldFile.svelte` thumbnail options

### 2. Remove Auth Features

For base collections only:

- Remove `CollectionAuthOptionsTab.svelte`
- Remove `PasswordField.svelte`
- Remove `AuthFields.svelte`
- Remove `SchemaFieldPassword.svelte`
- Remove OAuth/MFA components
- Simplify `CollectionUpsertPanel.svelte` (no auth tab)

### 3. Remove API Documentation

- Remove `CollectionDocsPanel.svelte`
- Remove all `docs/*.svelte` components

### 4. Simplify Base Components

Optional removals if not using features:
- `Leaflet.svelte` - if not using geopoint
- `TinyMCE.svelte` - if not using editor
- `CodeEditor.svelte` - if not using JSON/filter editing

---

## Import Dependency Graph

```
main.js
└─ App.svelte
    ├─ svelte-spa-router
    ├─ stores/*
    ├─ Toasts.svelte
    ├─ Confirmation.svelte
    └─ [Router] → PageRecords.svelte
                    ├─ CollectionsSidebar
                    ├─ PageWrapper
                    ├─ Searchbar
                    ├─ RecordsList
                    │   └─ RecordFieldValue
                    ├─ RecordsCount
                    ├─ RecordUpsertPanel
                    │   └─ fields/*
                    ├─ RecordPreviewPanel
                    └─ CollectionUpsertPanel
                        ├─ CollectionFieldsTab
                        │   └─ schema/*
                        └─ CollectionRulesTab
```

---

## CSS Dependencies

Components rely on these SCSS files:

| Component | SCSS File |
|-----------|-----------|
| OverlayPanel | `_overlay_panel.scss` |
| Field | `_form.scss` |
| Accordion | `_accordion.scss` |
| Select/Toggler | `_dropdown.scss` |
| RecordsList | `_table.scss` |
| Searchbar | `_searchbar.scss` |
| SchemaField* | `_schema_field.scss` |
| Toasts | `_base.scss` (toast classes) |
| All | `_vars.scss`, `_base.scss` |
