# Field Types Reference

This document describes all 14 field types supported by PocketBase, their schema options, SQLite column mappings, and UI components.

## Common Field Properties

Every field type shares these base properties:

```typescript
interface BaseField {
  id: string;           // Unique stable identifier (auto-generated)
  name: string;         // Column name (required)
  type: string;         // Field type identifier
  system: boolean;      // Prevents renaming/removal
  hidden: boolean;      // Hide from API responses
  presentable: boolean; // Show in relation previews
  required: boolean;    // Non-empty validation (most types)
}
```

---

## 1. Text Field

**Type:** `text`

**Purpose:** Store any string value with optional validation.

### Schema Options

```typescript
interface TextField extends BaseField {
  type: "text";
  min: number;           // Min characters (0 = no limit)
  max: number;           // Max characters (0 = 5000 default)
  pattern: string;       // Regex validation pattern
  autogeneratePattern: string; // Auto-generate from regex on create
  primaryKey: boolean;   // Use as primary key (special)
}
```

### SQLite Column

```sql
"field_name" TEXT
-- With primary key:
"id" TEXT PRIMARY KEY
```

### UI Components

| Context | Component |
|---------|-----------|
| Schema editor | `SchemaFieldText.svelte` |
| Record form | `TextField.svelte` |
| Record list | Direct string display |

### Validation

- Length: `min <= value.length <= max`
- Pattern: `new RegExp(pattern).test(value)`
- Primary key: No special characters, not reserved names

---

## 2. Number Field

**Type:** `number`

**Purpose:** Store numeric values (float64).

### Schema Options

```typescript
interface NumberField extends BaseField {
  type: "number";
  min: number | null;    // Min value (null = no limit)
  max: number | null;    // Max value (null = no limit)
  onlyInt: boolean;      // Require integer values
}
```

### SQLite Column

```sql
"field_name" REAL
```

### UI Components

| Context | Component |
|---------|-----------|
| Schema editor | `SchemaFieldNumber.svelte` |
| Record form | `NumberField.svelte` |
| Record list | Formatted number display |

### Validation

- Range: `min <= value <= max`
- Integer: `Number.isInteger(value)` if `onlyInt`

### Special Setters

```javascript
record.set("total+", 5);  // Add to existing value
record.set("total-", 5);  // Subtract from existing value
```

---

## 3. Bool Field

**Type:** `bool`

**Purpose:** Store boolean true/false values.

### Schema Options

```typescript
interface BoolField extends BaseField {
  type: "bool";
  // No additional options
}
```

### SQLite Column

```sql
"field_name" INTEGER  -- 0 = false, 1 = true
```

### UI Components

| Context | Component |
|---------|-----------|
| Schema editor | `SchemaFieldBool.svelte` |
| Record form | `BoolField.svelte` (toggle) |
| Record list | Checkbox/icon display |

### Value Handling

```javascript
// JavaScript → SQLite
true  → 1
false → 0

// SQLite → JavaScript
1 → true
0 → false
```

---

## 4. Date Field

**Type:** `date`

**Purpose:** Store date/datetime values.

### Schema Options

```typescript
interface DateField extends BaseField {
  type: "date";
  min: string;           // Min date (ISO 8601)
  max: string;           // Max date (ISO 8601)
}
```

### SQLite Column

```sql
"field_name" TEXT  -- ISO 8601 format
```

### UI Components

| Context | Component |
|---------|-----------|
| Schema editor | `SchemaFieldDate.svelte` |
| Record form | `DateField.svelte` (Flatpickr) |
| Record list | `FormattedDate.svelte` |

### Value Format

```javascript
// Stored as ISO 8601
"2024-01-15T10:30:00.000Z"
"2024-01-15 10:30:00.000Z"
```

---

## 5. Email Field

**Type:** `email`

**Purpose:** Store email addresses with validation.

### Schema Options

```typescript
interface EmailField extends BaseField {
  type: "email";
  exceptDomains: string[];  // Blocked domains
  onlyDomains: string[];    // Allowed domains (if set, only these)
}
```

### SQLite Column

```sql
"field_name" TEXT
```

### UI Components

| Context | Component |
|---------|-----------|
| Schema editor | `SchemaFieldEmail.svelte` |
| Record form | `EmailField.svelte` |
| Record list | Clickable mailto link |

### Validation

- Valid email format
- Domain checks against `exceptDomains` / `onlyDomains`

---

## 6. URL Field

**Type:** `url`

**Purpose:** Store URLs with validation.

### Schema Options

```typescript
interface UrlField extends BaseField {
  type: "url";
  exceptDomains: string[];  // Blocked domains
  onlyDomains: string[];    // Allowed domains
}
```

### SQLite Column

```sql
"field_name" TEXT
```

### UI Components

| Context | Component |
|---------|-----------|
| Schema editor | `SchemaFieldUrl.svelte` |
| Record form | `UrlField.svelte` |
| Record list | Clickable link |

### Validation

- Valid URL format (http/https)
- Domain checks

---

## 7. Editor Field

**Type:** `editor`

**Purpose:** Store rich text content (HTML).

### Schema Options

```typescript
interface EditorField extends BaseField {
  type: "editor";
  convertUrls: boolean;  // Convert relative URLs to absolute
  maxSize: number;       // Max content size in bytes (0 = 256KB)
}
```

### SQLite Column

```sql
"field_name" TEXT  -- Stores HTML
```

### UI Components

| Context | Component |
|---------|-----------|
| Schema editor | `SchemaFieldEditor.svelte` |
| Record form | `EditorField.svelte` (TinyMCE) |
| Record list | Excerpt/stripped HTML |

### Dependencies

- TinyMCE library (embedded in `/public/libs/tinymce/`)

---

## 8. JSON Field

**Type:** `json`

**Purpose:** Store arbitrary JSON data.

### Schema Options

```typescript
interface JsonField extends BaseField {
  type: "json";
  maxSize: number;  // Max JSON size in bytes (0 = 2MB)
}
```

### SQLite Column

```sql
"field_name" TEXT  -- Stores JSON string
```

### UI Components

| Context | Component |
|---------|-----------|
| Schema editor | `SchemaFieldJson.svelte` |
| Record form | `JsonField.svelte` (CodeMirror) |
| Record list | Truncated JSON preview |

### Value Handling

```javascript
// Stored as JSON string
'{"key": "value", "array": [1, 2, 3]}'

// Parsed on read
{ key: "value", array: [1, 2, 3] }
```

---

## 9. Select Field

**Type:** `select`

**Purpose:** Store single or multiple values from predefined list.

### Schema Options

```typescript
interface SelectField extends BaseField {
  type: "select";
  values: string[];     // Allowed values (required)
  maxSelect: number;    // Max selections (1 = single, >1 = multiple)
}
```

### SQLite Column

```sql
"field_name" TEXT  -- Single value or JSON array
```

### UI Components

| Context | Component |
|---------|-----------|
| Schema editor | `SchemaFieldSelect.svelte` |
| Record form | `SelectField.svelte` |
| Record list | Badge/tag display |

### Value Format

```javascript
// Single select (maxSelect <= 1)
"value1"

// Multi select (maxSelect > 1)
["value1", "value2"]  // Stored as JSON string
```

### Special Setters

```javascript
record.set("tags+", ["new1"]);   // Append values
record.set("+tags", ["new1"]);   // Prepend values
record.set("tags-", "old1");     // Remove value
```

---

## 10. Relation Field

**Type:** `relation`

**Purpose:** Store references to records in another collection.

### Schema Options

```typescript
interface RelationField extends BaseField {
  type: "relation";
  collectionId: string;   // Target collection ID (required)
  cascadeDelete: boolean; // Delete this record if all related deleted
  minSelect: number;      // Min required relations (0 = no limit)
  maxSelect: number;      // Max relations (1 = single, >1 = multiple)
}
```

### SQLite Column

```sql
"field_name" TEXT  -- Record ID or JSON array of IDs
```

### UI Components

| Context | Component |
|---------|-----------|
| Schema editor | `SchemaFieldRelation.svelte` |
| Record form | `RelationField.svelte` + `RecordsPicker.svelte` |
| Record list | Related record preview |

### Value Format

```javascript
// Single relation (maxSelect <= 1)
"abc123def456"  // Record ID

// Multi relation (maxSelect > 1)
["abc123", "def456"]  // Array of record IDs
```

### Query Expansion

```javascript
// Request with expand
ApiClient.collection("posts").getList(1, 10, {
  expand: "author,tags"
});

// Response includes expanded records
{
  id: "...",
  author: "user123",
  expand: {
    author: { id: "user123", name: "John", ... }
  }
}
```

---

## 11. File Field

**Type:** `file`

**Purpose:** Store file references (filenames).

### Schema Options

```typescript
interface FileField extends BaseField {
  type: "file";
  maxSize: number;       // Max file size in bytes (0 = 5MB)
  maxSelect: number;     // Max files (1 = single, >1 = multiple)
  mimeTypes: string[];   // Allowed MIME types (empty = all)
  thumbs: string[];      // Thumbnail sizes ["100x100", "200x200"]
  protected: boolean;    // Require token for access
}
```

### SQLite Column

```sql
"field_name" TEXT  -- Filename or JSON array of filenames
```

### UI Components

| Context | Component |
|---------|-----------|
| Schema editor | `SchemaFieldFile.svelte` |
| Record form | `FileField.svelte` + `RecordFilePicker.svelte` |
| Record list | `RecordFileThumb.svelte` |

### wa-sqlite Adaptation

For browser-only storage, options include:

1. **Base64 in field**: Store small files as base64 strings
2. **IndexedDB**: Store files in IndexedDB, reference by key
3. **OPFS**: Use Origin Private File System API

```javascript
// Simplified schema for wa-sqlite
interface FileFieldSimplified extends BaseField {
  type: "file";
  maxSize: number;
  maxSelect: number;
  mimeTypes: string[];
  // Remove: thumbs, protected (server features)
}
```

---

## 12. Password Field

**Type:** `password`

**Purpose:** Store hashed passwords (auth collections only).

### Schema Options

```typescript
interface PasswordField extends BaseField {
  type: "password";
  min: number;           // Min length (default 8)
  max: number;           // Max length (default 72 for bcrypt)
  pattern: string;       // Regex validation
  cost: number;          // Bcrypt cost (default 12)
}
```

### SQLite Column

```sql
"password" TEXT  -- Stores bcrypt hash
```

### UI Components

| Context | Component |
|---------|-----------|
| Schema editor | `SchemaFieldPassword.svelte` |
| Record form | `PasswordField.svelte` |
| Record list | Not displayed |

### Security Note

For wa-sqlite, password hashing must be done client-side. Consider:
- `bcryptjs` library for bcrypt in browser
- Or simpler hashing for local-only use

---

## 13. Autodate Field

**Type:** `autodate`

**Purpose:** Auto-set datetime on create/update.

### Schema Options

```typescript
interface AutodateField extends BaseField {
  type: "autodate";
  onCreate: boolean;  // Set on record create
  onUpdate: boolean;  // Set on record update
}
```

### SQLite Column

```sql
"field_name" TEXT  -- ISO 8601 datetime
```

### UI Components

| Context | Component |
|---------|-----------|
| Schema editor | `SchemaFieldAutodate.svelte` |
| Record form | Read-only datetime display |
| Record list | `FormattedDate.svelte` |

### Behavior

```javascript
// Common fields
{ name: "created", onCreate: true, onUpdate: false }
{ name: "updated", onCreate: true, onUpdate: true }
```

---

## 14. GeoPoint Field

**Type:** `geopoint`

**Purpose:** Store geographic coordinates.

### Schema Options

```typescript
interface GeoPointField extends BaseField {
  type: "geopoint";
  // No additional options
}
```

### SQLite Column

```sql
"field_name" TEXT  -- JSON {"lat": number, "lon": number}
```

### UI Components

| Context | Component |
|---------|-----------|
| Schema editor | `SchemaFieldGeoPoint.svelte` |
| Record form | `GeoPointField.svelte` (Leaflet map) |
| Record list | `GeoPointValue.svelte` |

### Value Format

```javascript
{
  lat: 37.7749,
  lon: -122.4194
}
```

### Dependencies

- Leaflet library for map display

---

## Field Type → SQLite Column Mapping

| Field Type | SQLite Type | Storage Format |
|------------|-------------|----------------|
| `text` | TEXT | String |
| `number` | REAL | Float64 |
| `bool` | INTEGER | 0 or 1 |
| `date` | TEXT | ISO 8601 |
| `email` | TEXT | String |
| `url` | TEXT | String |
| `editor` | TEXT | HTML string |
| `json` | TEXT | JSON string |
| `select` | TEXT | String or JSON array |
| `relation` | TEXT | ID or JSON array of IDs |
| `file` | TEXT | Filename or JSON array |
| `password` | TEXT | Bcrypt hash |
| `autodate` | TEXT | ISO 8601 |
| `geopoint` | TEXT | JSON `{lat, lon}` |

---

## Field Type → Icon Mapping

Used by `CommonHelper.getFieldTypeIcon()`:

```javascript
const fieldTypeIcons = {
  text: "ri-text",
  number: "ri-hashtag",
  bool: "ri-toggle-line",
  date: "ri-calendar-event-line",
  email: "ri-mail-line",
  url: "ri-link",
  editor: "ri-edit-2-line",
  json: "ri-braces-line",
  select: "ri-list-check",
  relation: "ri-link-m",
  file: "ri-attachment-2",
  password: "ri-lock-password-line",
  autodate: "ri-calendar-check-line",
  geopoint: "ri-map-pin-line",
  // Special
  primary: "ri-key-2-line",
};
```

---

## Validation Summary

| Field Type | Validations |
|------------|-------------|
| text | min/max length, pattern regex |
| number | min/max value, integer check |
| bool | (none) |
| date | min/max date |
| email | format, domain whitelist/blacklist |
| url | format, domain whitelist/blacklist |
| editor | max size |
| json | valid JSON, max size |
| select | value in allowed list |
| relation | record exists, min/max count |
| file | size, count, MIME type |
| password | min/max length, pattern |
| autodate | (auto-set, no user validation) |
| geopoint | valid lat/lon range |

---

## Creating Tables from Collection Schema

```typescript
function createTableSQL(collection: Collection): string {
  const columns: string[] = [];

  // Always add id as primary key
  columns.push('"id" TEXT PRIMARY KEY');

  for (const field of collection.fields) {
    if (field.name === 'id') continue;

    const colType = fieldToSQLiteType(field.type);
    const nullable = field.required ? ' NOT NULL' : '';
    columns.push(`"${field.name}" ${colType}${nullable}`);
  }

  // Add timestamp columns if not present
  if (!collection.fields.find(f => f.name === 'created')) {
    columns.push('"created" TEXT');
  }
  if (!collection.fields.find(f => f.name === 'updated')) {
    columns.push('"updated" TEXT');
  }

  return `CREATE TABLE "${collection.name}" (${columns.join(', ')})`;
}

function fieldToSQLiteType(type: string): string {
  switch (type) {
    case 'number':
      return 'REAL';
    case 'bool':
      return 'INTEGER';
    default:
      return 'TEXT';
  }
}
```
