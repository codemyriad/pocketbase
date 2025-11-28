# Extraction Checklist

This document provides a file-by-file guide for extracting PocketBase admin UI components for use with wa-sqlite.

## Legend

- **EXTRACT** - Copy file with modifications noted
- **REPLACE** - Create new implementation
- **SKIP** - Not needed for Core CRUD
- **MODIFY** - Significant changes required

---

## 1. Project Setup

### 1.1 Create New Svelte Project

```bash
npm create vite@latest rad-admin -- --template svelte
cd rad-admin
npm install

# Core dependencies
npm install sass luxon

# Optional (for full feature parity)
npm install codemirror @codemirror/lang-sql @codemirror/lang-json
npm install @codemirror/autocomplete @codemirror/search @codemirror/state
npm install svelte-flatpickr chart.js

# Do NOT install pocketbase SDK
```

### 1.2 Configure Vite

```javascript
// vite.config.js
import { defineConfig } from "vite";
import { svelte } from "@sveltejs/vite-plugin-svelte";
import path from "path";

export default defineConfig({
  plugins: [svelte()],
  resolve: {
    alias: {
      "@": path.resolve(__dirname, "./src"),
    },
  },
  css: {
    preprocessorOptions: {
      scss: {
        additionalData: `@import "@/scss/_vars.scss";`,
      },
    },
  },
});
```

### 1.3 Directory Structure

```
src/
├── main.js
├── App.svelte
├── routes.js
├── stores/
├── utils/
├── actions/
├── components/
│   ├── base/
│   ├── collections/
│   │   └── schema/
│   └── records/
│       └── fields/
└── scss/
```

---

## 2. Utility Files

### `src/utils/ApiClient.js`
**Action: REPLACE**

Replace with `SqliteClient.js` (see api-replacement.md)

### `src/utils/CommonHelper.js`
**Action: EXTRACT (partial)**

Source: `ui/src/utils/CommonHelper.js` (~1800 lines)

Extract these functions:
```
- isEmpty(value)
- isObject(value)
- clone(value) / structuredClone
- slugify(text)
- randomString(length)
- normalizeSearchFilter(filter, fallbackFields)
- getAllCollectionIdentifiers(collection)
- getCollectionTypeIcon(type)
- getFieldTypeIcon(type)
- pushOrReplaceByKey(arr, item, key)
- removeByKey(arr, key, value)
- removeByValue(arr, value)
- pushUnique(arr, value)
- sortCollections(collections)
- replaceHashQueryParams(params)
- getNestedVal(obj, path)
- parseIndex(indexStr)
- buildIndex(parsed)
- replaceIndexTableName(index, newName)
- yieldToMain()
- getExpandPresentableRelFields(field, collections, depth)
```

Skip these (auth/file related):
```
- getFileUrl
- thumb helpers
- OAuth helpers
- JWT helpers
```

---

## 3. Store Files

### `src/stores/app.js`
**Action: EXTRACT (as-is)**

```javascript
// Source: ui/src/stores/app.js
import { writable } from "svelte/store";

export const pageTitle = writable("");
export const appName = writable("RAD Admin");
export const hideControls = writable(false);
```

### `src/stores/collections.js`
**Action: EXTRACT + MODIFY**

Source: `ui/src/stores/collections.js`

Changes:
1. Import `SqliteClient` instead of `ApiClient`
2. Remove `protectedFilesCollectionsCache` (file handling)
3. Keep BroadcastChannel for cross-tab sync

### `src/stores/toasts.js`
**Action: EXTRACT (as-is)**

Source: `ui/src/stores/toasts.js`

### `src/stores/errors.js`
**Action: EXTRACT (as-is)**

Source: `ui/src/stores/errors.js`

### `src/stores/confirmation.js`
**Action: EXTRACT (as-is)**

Source: `ui/src/stores/confirmation.js`

### `src/stores/superuser.js`
**Action: SKIP**

Not needed for wa-sqlite (no admin auth)

---

## 4. Action Files

### `src/actions/tooltip.js`
**Action: EXTRACT (as-is)**

Source: `ui/src/actions/tooltip.js`

### `src/actions/scrollend.js`
**Action: EXTRACT (as-is)**

Source: `ui/src/actions/scrollend.js`

---

## 5. Base Components

### Essential (EXTRACT)

| File | Notes |
|------|-------|
| `Accordion.svelte` | As-is |
| `AutoExpandTextarea.svelte` | As-is |
| `AutocompleteInput.svelte` | As-is |
| `BaseSelectOption.svelte` | As-is |
| `CodeBlock.svelte` | As-is (uses Prism) |
| `CodeEditor.svelte` | As-is (uses CodeMirror) |
| `Confirmation.svelte` | As-is |
| `CopyIcon.svelte` | As-is |
| `Draggable.svelte` | As-is |
| `Dragline.svelte` | As-is |
| `DynamicOptionsSelect.svelte` | As-is |
| `Field.svelte` | As-is |
| `FilterAutocompleteInput.svelte` | Remove PocketBase-specific completions |
| `FormattedDate.svelte` | As-is (uses Luxon) |
| `OverlayPanel.svelte` | As-is |
| `PageWrapper.svelte` | As-is |
| `PageSidebar.svelte` | As-is |
| `RefreshButton.svelte` | As-is |
| `Scroller.svelte` | As-is |
| `Searchbar.svelte` | As-is |
| `Select.svelte` | As-is |
| `SortHeader.svelte` | As-is |
| `Toasts.svelte` | As-is |
| `Toggler.svelte` | As-is |

### Optional (EXTRACT if using feature)

| File | Notes |
|------|-------|
| `FullPage.svelte` | For full-page layouts |
| `InitialsAvatar.svelte` | For user displays |
| `Leaflet.svelte` | For geopoint fields |
| `MimeTypeSelectOption.svelte` | For file type filtering |
| `MultipleValueInput.svelte` | For multi-select |
| `ObjectSelect.svelte` | For object dropdowns |
| `PreviewPopup.svelte` | For image previews |
| `TinyMCE.svelte` | For editor fields |
| `UploadedFilePreview.svelte` | For file previews |

### Skip

| File | Reason |
|------|--------|
| `PageInstaller.svelte` | Server setup |
| `RedactedPasswordInput.svelte` | Auth only |
| `SdkTabs.svelte` | API docs |
| `SecretGeneratorButton.svelte` | Auth only |

---

## 6. Collection Components

### Core (EXTRACT)

| File | Modifications |
|------|---------------|
| `CollectionsSidebar.svelte` | As-is |
| `CollectionSidebarItem.svelte` | As-is |
| `CollectionUpsertPanel.svelte` | Remove auth options tab for base type |
| `CollectionFieldsTab.svelte` | As-is |
| `CollectionQueryTab.svelte` | As-is (for view collections) |
| `CollectionRulesTab.svelte` | Optional - remove if not using rules |
| `CollectionUpdateConfirm.svelte` | As-is |
| `CollectionsDiffTable.svelte` | As-is |
| `IndexesList.svelte` | As-is |
| `IndexUpsertPanel.svelte` | As-is |
| `RuleField.svelte` | Optional |

### Schema Field Components (EXTRACT all)

| File | Notes |
|------|-------|
| `schema/SchemaField.svelte` | Base component |
| `schema/NewField.svelte` | Field type picker |
| `schema/SchemaFieldText.svelte` | Text options |
| `schema/SchemaFieldNumber.svelte` | Number options |
| `schema/SchemaFieldBool.svelte` | Bool options |
| `schema/SchemaFieldDate.svelte` | Date options |
| `schema/SchemaFieldEmail.svelte` | Email options |
| `schema/SchemaFieldEditor.svelte` | Editor options |
| `schema/SchemaFieldFile.svelte` | MODIFY - remove protected/thumbs for wa-sqlite |
| `schema/SchemaFieldJson.svelte` | JSON options |
| `schema/SchemaFieldSelect.svelte` | Select options |
| `schema/SchemaFieldRelation.svelte` | Relation options |
| `schema/SchemaFieldAutodate.svelte` | Autodate options |
| `schema/SchemaFieldGeoPoint.svelte` | GeoPoint options |
| `schema/SchemaFieldPassword.svelte` | SKIP or simplify (auth only) |

### Auth-related (SKIP)

| File | Reason |
|------|--------|
| `CollectionAuthOptionsTab.svelte` | Auth collections |
| `EmailTemplateAccordion.svelte` | Email sending |
| `MFAAccordion.svelte` | Multi-factor auth |
| `OAuth2*.svelte` | OAuth providers |
| `OTPAccordion.svelte` | One-time passwords |
| `PasswordAuthAccordion.svelte` | Password auth |
| `TokenField.svelte` | JWT tokens |
| `TokenOptionsAccordion.svelte` | Token config |
| `providers/*.svelte` | OAuth provider config |

### Docs (SKIP)

| File | Reason |
|------|--------|
| `CollectionDocsPanel.svelte` | API documentation |
| `docs/*.svelte` | All API doc components |

---

## 7. Record Components

### Core (EXTRACT)

| File | Modifications |
|------|---------------|
| `PageRecords.svelte` | Remove API Preview button, auth flows |
| `RecordsList.svelte` | Change `ApiClient` → `SqliteClient` |
| `RecordsCount.svelte` | Change `ApiClient` → `SqliteClient` |
| `RecordUpsertPanel.svelte` | Remove auth fields, file upload logic |
| `RecordPreviewPanel.svelte` | As-is |
| `RecordFieldValue.svelte` | Remove file URL handling |
| `RecordInfo.svelte` | As-is |
| `RecordInfoContent.svelte` | As-is |
| `RecordsPicker.svelte` | For relation field selection |
| `AutodateIcon.svelte` | As-is |

### Field Display/Edit Components (EXTRACT)

| File | Modifications |
|------|---------------|
| `fields/TextField.svelte` | As-is |
| `fields/NumberField.svelte` | As-is |
| `fields/BoolField.svelte` | As-is |
| `fields/DateField.svelte` | As-is (uses Flatpickr) |
| `fields/EmailField.svelte` | As-is |
| `fields/UrlField.svelte` | As-is |
| `fields/EditorField.svelte` | As-is (uses TinyMCE) |
| `fields/JsonField.svelte` | As-is (uses CodeMirror) |
| `fields/SelectField.svelte` | As-is |
| `fields/RelationField.svelte` | Change API calls |
| `fields/GeoPointField.svelte` | As-is (uses Leaflet) |
| `fields/GeoPointValue.svelte` | As-is |
| `fields/FieldLabel.svelte` | As-is |
| `fields/PasswordField.svelte` | SKIP or simplify |
| `fields/FileField.svelte` | MODIFY heavily for wa-sqlite |
| `fields/AuthFields.svelte` | SKIP (auth only) |

### File Handling (SKIP or MODIFY)

| File | Notes |
|------|-------|
| `RecordFilePicker.svelte` | MODIFY for browser File API |
| `RecordFileThumb.svelte` | MODIFY for local files |

### Auth Flow Pages (SKIP)

| File | Reason |
|------|--------|
| `PageRecordConfirmEmailChange.svelte` | Email confirmation |
| `PageRecordConfirmPasswordReset.svelte` | Password reset |
| `PageRecordConfirmVerification.svelte` | Email verification |
| `PageOAuth2RedirectSuccess.svelte` | OAuth callback |
| `PageOAuth2RedirectFailure.svelte` | OAuth callback |
| `ExternalAuthsList.svelte` | OAuth accounts |
| `ImpersonatePopup.svelte` | User impersonation |

---

## 8. SCSS Files

### Required (EXTRACT)

| File | Notes |
|------|-------|
| `main.scss` | Entry point - remove unused imports |
| `_vars.scss` | CSS variables - customize colors |
| `_reset.scss` | CSS reset |
| `_base.scss` | Base styles |
| `_form.scss` | Form styles |
| `_table.scss` | Table styles |
| `_layout.scss` | Layout styles |
| `_grid.scss` | Grid system |
| `_accordion.scss` | Accordion component |
| `_dropdown.scss` | Dropdown menus |
| `_overlay_panel.scss` | Modal/overlay styles |
| `_tabs.scss` | Tab component |
| `_tooltip.scss` | Tooltip styles |
| `_searchbar.scss` | Search bar styles |
| `_schema_field.scss` | Schema field styles |
| `_bulkbar.scss` | Bulk action bar |
| `_animations.scss` | Animations |
| `_mixins.scss` | SCSS mixins |
| `_icons.scss` | RemixIcon definitions (LARGE - extract used only) |
| `_fonts.scss` | Web fonts |

### Optional

| File | Notes |
|------|-------|
| `_flatpickr.scss` | Date picker styling |
| `_file_picker.scss` | File picker styling |
| `_alert.scss` | Alert component |
| `prism_light.scss` | Code highlighting |
| `_rate_limit.scss` | Rate limit UI (skip) |
| `_collections_export.scss` | Export UI |
| `_docs_panel.scss` | API docs (skip) |

---

## 9. Static Assets

### Copy from `ui/public/`

```
public/
├── fonts/
│   ├── Inter-*.woff2          # Inter font family
│   └── SpaceMono-*.woff2      # Monospace font
├── images/
│   ├── logo.svg               # Replace with your logo
│   └── favicon.png            # Replace with your favicon
└── libs/
    ├── tinymce/               # Rich text editor (if using EditorField)
    └── prism/                 # Syntax highlighting (if using CodeBlock)
```

---

## 10. Entry Files

### `src/main.js`
**Action: REPLACE**

```javascript
import App from "./App.svelte";
import { initSqliteClient } from "./utils/SqliteClient";
import initWaSqlite from "./utils/initWaSqlite"; // Your wa-sqlite init

async function init() {
  // Initialize wa-sqlite
  const db = await initWaSqlite();

  // Initialize our API client
  initSqliteClient(db);

  // Mount app
  new App({
    target: document.getElementById("app"),
  });
}

init();
```

### `src/App.svelte`
**Action: EXTRACT + MODIFY**

Source: `ui/src/App.svelte`

Remove:
- Superuser auth checks
- Login redirect logic
- Settings/logs routes

Keep:
- Router setup
- Toasts component
- Confirmation component
- Collections route

### `src/routes.js`
**Action: REPLACE**

```javascript
import PageRecords from "./components/records/PageRecords.svelte";

export default {
  "/": PageRecords,
  "/collections": PageRecords,
  "*": PageRecords, // Fallback
};
```

---

## 11. Modification Summary by File

### High-Impact Changes

| File | Changes Required |
|------|-----------------|
| `ApiClient.js` | Complete replacement with SqliteClient |
| `collections.js` (store) | Remove file cache, change imports |
| `PageRecords.svelte` | Remove auth checks, API preview |
| `RecordsList.svelte` | Change API calls |
| `RecordUpsertPanel.svelte` | Remove auth fields, file handling |
| `CollectionUpsertPanel.svelte` | Remove auth options |

### Import Updates (all extracted files)

Find and replace:
```javascript
// Before
import ApiClient from "@/utils/ApiClient";

// After
import ApiClient from "@/utils/SqliteClient";
```

### Remove Auth Guards

In any component with:
```javascript
import { superuser } from "@/stores/superuser";
// or
if (!$superuser) { redirect("/login"); }
```

Remove these checks or replace with `true`.

---

## 12. Quick Start Extraction Script

```bash
#!/bin/bash
# Run from new project root

PB_UI="/tmp/pocketbase/ui/src"
TARGET="./src"

# Stores
mkdir -p $TARGET/stores
cp $PB_UI/stores/app.js $TARGET/stores/
cp $PB_UI/stores/collections.js $TARGET/stores/
cp $PB_UI/stores/toasts.js $TARGET/stores/
cp $PB_UI/stores/errors.js $TARGET/stores/
cp $PB_UI/stores/confirmation.js $TARGET/stores/

# Actions
mkdir -p $TARGET/actions
cp $PB_UI/actions/*.js $TARGET/actions/

# Utils (partial)
mkdir -p $TARGET/utils
cp $PB_UI/utils/CommonHelper.js $TARGET/utils/

# Base components
mkdir -p $TARGET/components/base
cp $PB_UI/components/base/{Accordion,CodeEditor,Confirmation,Field,OverlayPanel,PageWrapper,PageSidebar,RefreshButton,Scroller,Searchbar,Select,SortHeader,Toasts,Toggler,Draggable,Dragline,FormattedDate,CopyIcon,AutoExpandTextarea,FilterAutocompleteInput,DynamicOptionsSelect}.svelte $TARGET/components/base/

# Collection components
mkdir -p $TARGET/components/collections/schema
cp $PB_UI/components/collections/{CollectionsSidebar,CollectionSidebarItem,CollectionUpsertPanel,CollectionFieldsTab,CollectionQueryTab,CollectionRulesTab,CollectionUpdateConfirm,CollectionsDiffTable,IndexesList,IndexUpsertPanel,RuleField}.svelte $TARGET/components/collections/
cp $PB_UI/components/collections/schema/*.svelte $TARGET/components/collections/schema/

# Record components
mkdir -p $TARGET/components/records/fields
cp $PB_UI/components/records/{PageRecords,RecordsList,RecordsCount,RecordUpsertPanel,RecordPreviewPanel,RecordFieldValue,RecordInfo,RecordInfoContent,RecordsPicker,AutodateIcon}.svelte $TARGET/components/records/
cp $PB_UI/components/records/fields/{TextField,NumberField,BoolField,DateField,EmailField,UrlField,EditorField,JsonField,SelectField,RelationField,GeoPointField,GeoPointValue,FieldLabel}.svelte $TARGET/components/records/fields/

# SCSS
mkdir -p $TARGET/scss
cp $PB_UI/scss/{main,_vars,_reset,_base,_form,_table,_layout,_grid,_accordion,_dropdown,_overlay_panel,_tabs,_tooltip,_searchbar,_schema_field,_bulkbar,_animations,_mixins,_icons,_fonts,_flatpickr}.scss $TARGET/scss/

# Static assets
mkdir -p public/{fonts,images,libs}
cp -r $PB_UI/../public/fonts/* public/fonts/
cp -r $PB_UI/../public/images/* public/images/
cp -r $PB_UI/../public/libs/* public/libs/

echo "Extraction complete. Now run the modification steps."
```

---

## 13. Post-Extraction Steps

1. **Create SqliteClient.js** - See api-replacement.md
2. **Create scaffolds.js** - See scaffolds.json
3. **Update imports** - Replace all `ApiClient` imports
4. **Remove auth code** - Delete superuser checks
5. **Simplify file handling** - Adapt for browser storage
6. **Test each component** - Start with collections, then records
7. **Trim unused SCSS** - Remove icons/styles not needed