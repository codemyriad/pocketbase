# API Replacement Guide

This document explains how to replace PocketBase's REST API client with direct wa-sqlite calls.

## Current API Client

PocketBase UI uses the official JavaScript SDK (`pocketbase` npm package) wrapped in `ui/src/utils/ApiClient.js`.

### Original ApiClient.js Structure

```javascript
import PocketBase from "pocketbase";

// Extensions for error handling, logout, file tokens
PocketBase.prototype.logout = function() { /* ... */ };
PocketBase.prototype.error = function(err, notify) { /* ... */ };

// Custom auth store syncing with Svelte stores
class AppAuthStore extends LocalAuthStore { /* ... */ }

// Singleton instance
const pb = new PocketBase(backendUrl, new AppAuthStore());
export default pb;
```

---

## SDK Method Mapping

### Collections API

| SDK Method | HTTP | wa-sqlite Replacement |
|------------|------|----------------------|
| `ApiClient.collections.getScaffolds()` | GET /api/collections/meta/scaffolds | Return static `SCAFFOLDS` JSON |
| `ApiClient.collections.getFullList()` | GET /api/collections | `SELECT * FROM _pb_collections` |
| `ApiClient.collections.getOne(id)` | GET /api/collections/:id | `SELECT * FROM _pb_collections WHERE id = ?` |
| `ApiClient.collections.create(data)` | POST /api/collections | `INSERT INTO _pb_collections` + `CREATE TABLE` |
| `ApiClient.collections.update(id, data)` | PATCH /api/collections/:id | `UPDATE _pb_collections` + `ALTER TABLE` |
| `ApiClient.collections.delete(id)` | DELETE /api/collections/:id | `DELETE FROM _pb_collections` + `DROP TABLE` |
| `ApiClient.collections.truncate(id)` | DELETE /api/collections/:id/truncate | `DELETE FROM {tableName}` |

### Records API

| SDK Method | HTTP | wa-sqlite Replacement |
|------------|------|----------------------|
| `ApiClient.collection(name).getList(page, perPage, opts)` | GET /api/collections/:name/records | `SELECT * FROM {table} WHERE {filter} ORDER BY {sort} LIMIT ? OFFSET ?` |
| `ApiClient.collection(name).getFullList(opts)` | GET (paginated) | `SELECT * FROM {table} WHERE {filter} ORDER BY {sort}` |
| `ApiClient.collection(name).getOne(id, opts)` | GET /api/collections/:name/records/:id | `SELECT * FROM {table} WHERE id = ?` |
| `ApiClient.collection(name).create(data)` | POST /api/collections/:name/records | `INSERT INTO {table} (...) VALUES (...)` |
| `ApiClient.collection(name).update(id, data)` | PATCH /api/collections/:name/records/:id | `UPDATE {table} SET ... WHERE id = ?` |
| `ApiClient.collection(name).delete(id)` | DELETE /api/collections/:name/records/:id | `DELETE FROM {table} WHERE id = ?` |

---

## SqliteClient Implementation

### Interface Design

```typescript
// src/utils/SqliteClient.ts

interface SqliteClientOptions {
  db: Database; // wa-sqlite database instance
}

interface ListResult<T> {
  page: number;
  perPage: number;
  totalItems: number;
  totalPages: number;
  items: T[];
}

interface ListOptions {
  filter?: string;      // PocketBase filter syntax
  sort?: string;        // e.g., "-created,title"
  expand?: string;      // e.g., "author,tags"
  fields?: string;      // e.g., "*,excerpt:200"
  skipTotal?: boolean;  // Skip COUNT query
}

class SqliteClient {
  private db: Database;

  constructor(options: SqliteClientOptions);

  // Collections API
  collections: {
    getScaffolds(): Promise<Record<string, Collection>>;
    getFullList(): Promise<Collection[]>;
    getOne(id: string): Promise<Collection>;
    create(data: Partial<Collection>): Promise<Collection>;
    update(id: string, data: Partial<Collection>): Promise<Collection>;
    delete(id: string): Promise<void>;
    truncate(id: string): Promise<void>;
  };

  // Records API (per collection)
  collection(nameOrId: string): {
    getList(page: number, perPage: number, options?: ListOptions): Promise<ListResult<Record>>;
    getFullList(options?: ListOptions): Promise<Record[]>;
    getOne(id: string, options?: { expand?: string }): Promise<Record>;
    create(data: object): Promise<Record>;
    update(id: string, data: object): Promise<Record>;
    delete(id: string): Promise<void>;
  };

  // Error handling (matches PocketBase SDK pattern)
  error(err: Error, notify?: boolean, defaultMsg?: string): void;

  // Auth stub (no-op for wa-sqlite)
  authStore: {
    isValid: boolean;
    clear(): void;
  };
}
```

### Core Implementation

```typescript
// src/utils/SqliteClient.ts

import { addErrorToast } from "@/stores/toasts";
import { setErrors } from "@/stores/errors";
import { SCAFFOLDS } from "./scaffolds"; // Static JSON

export class SqliteClient {
  private db: Database;
  private collectionsCache: Map<string, Collection> = new Map();

  constructor({ db }: SqliteClientOptions) {
    this.db = db;
    this.initMetaTables();
  }

  private async initMetaTables() {
    await this.db.exec(`
      CREATE TABLE IF NOT EXISTS _pb_collections (
        id TEXT PRIMARY KEY,
        name TEXT UNIQUE NOT NULL,
        type TEXT DEFAULT 'base',
        system INTEGER DEFAULT 0,
        fields TEXT NOT NULL DEFAULT '[]',
        indexes TEXT DEFAULT '[]',
        listRule TEXT,
        viewRule TEXT,
        createRule TEXT,
        updateRule TEXT,
        deleteRule TEXT,
        options TEXT DEFAULT '{}',
        created TEXT DEFAULT (datetime('now')),
        updated TEXT DEFAULT (datetime('now'))
      )
    `);
  }

  // ─────────────────────────────────────────────
  // Collections API
  // ─────────────────────────────────────────────

  collections = {
    getScaffolds: async () => SCAFFOLDS,

    getFullList: async (): Promise<Collection[]> => {
      const rows = await this.db.selectAll(
        "SELECT * FROM _pb_collections ORDER BY name"
      );
      return rows.map(this.parseCollectionRow);
    },

    getOne: async (id: string): Promise<Collection> => {
      const row = await this.db.selectOne(
        "SELECT * FROM _pb_collections WHERE id = ? OR name = ?",
        [id, id]
      );
      if (!row) throw new Error("Collection not found");
      return this.parseCollectionRow(row);
    },

    create: async (data: Partial<Collection>): Promise<Collection> => {
      const collection = {
        id: this.generateId("pbc"),
        name: data.name,
        type: data.type || "base",
        system: 0,
        fields: JSON.stringify(data.fields || []),
        indexes: JSON.stringify(data.indexes || []),
        options: JSON.stringify(data.options || {}),
        created: new Date().toISOString(),
        updated: new Date().toISOString(),
      };

      // Insert metadata
      await this.db.run(`
        INSERT INTO _pb_collections (id, name, type, system, fields, indexes, options, created, updated)
        VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?)
      `, [collection.id, collection.name, collection.type, collection.system,
          collection.fields, collection.indexes, collection.options,
          collection.created, collection.updated]);

      // Create the actual table
      await this.createTable(collection.name, data.fields || []);

      return this.collections.getOne(collection.id);
    },

    update: async (id: string, data: Partial<Collection>): Promise<Collection> => {
      const existing = await this.collections.getOne(id);

      // Update metadata
      const updates: string[] = [];
      const values: any[] = [];

      if (data.name !== undefined) {
        updates.push("name = ?");
        values.push(data.name);
      }
      if (data.fields !== undefined) {
        updates.push("fields = ?");
        values.push(JSON.stringify(data.fields));
      }
      if (data.indexes !== undefined) {
        updates.push("indexes = ?");
        values.push(JSON.stringify(data.indexes));
      }

      updates.push("updated = ?");
      values.push(new Date().toISOString());
      values.push(id);

      await this.db.run(
        `UPDATE _pb_collections SET ${updates.join(", ")} WHERE id = ?`,
        values
      );

      // Handle schema changes
      if (data.fields) {
        await this.migrateTable(existing.name, existing.fields, data.fields);
      }
      if (data.name && data.name !== existing.name) {
        await this.db.run(
          `ALTER TABLE "${existing.name}" RENAME TO "${data.name}"`
        );
      }

      return this.collections.getOne(id);
    },

    delete: async (id: string): Promise<void> => {
      const collection = await this.collections.getOne(id);
      if (collection.system) {
        throw new Error("Cannot delete system collection");
      }

      await this.db.run("DELETE FROM _pb_collections WHERE id = ?", [id]);
      await this.db.run(`DROP TABLE IF EXISTS "${collection.name}"`);
    },

    truncate: async (id: string): Promise<void> => {
      const collection = await this.collections.getOne(id);
      await this.db.run(`DELETE FROM "${collection.name}"`);
    },
  };

  // ─────────────────────────────────────────────
  // Records API
  // ─────────────────────────────────────────────

  collection(nameOrId: string) {
    return {
      getList: async (
        page: number,
        perPage: number,
        options: ListOptions = {}
      ): Promise<ListResult<Record>> => {
        const collection = await this.collections.getOne(nameOrId);
        const tableName = collection.name;

        const { where, params } = this.buildWhereClause(options.filter);
        const orderBy = this.buildOrderBy(options.sort);
        const offset = (page - 1) * perPage;

        // Get items
        const items = await this.db.selectAll(
          `SELECT * FROM "${tableName}" ${where} ${orderBy} LIMIT ? OFFSET ?`,
          [...params, perPage, offset]
        );

        // Get total (unless skipped)
        let totalItems = 0;
        if (!options.skipTotal) {
          const countResult = await this.db.selectOne(
            `SELECT COUNT(*) as count FROM "${tableName}" ${where}`,
            params
          );
          totalItems = countResult?.count || 0;
        }

        return {
          page,
          perPage,
          totalItems,
          totalPages: Math.ceil(totalItems / perPage),
          items: items.map((row) => this.parseRecordRow(row, collection)),
        };
      },

      getFullList: async (options: ListOptions = {}): Promise<Record[]> => {
        const collection = await this.collections.getOne(nameOrId);
        const { where, params } = this.buildWhereClause(options.filter);
        const orderBy = this.buildOrderBy(options.sort);

        const rows = await this.db.selectAll(
          `SELECT * FROM "${collection.name}" ${where} ${orderBy}`,
          params
        );
        return rows.map((row) => this.parseRecordRow(row, collection));
      },

      getOne: async (id: string): Promise<Record> => {
        const collection = await this.collections.getOne(nameOrId);
        const row = await this.db.selectOne(
          `SELECT * FROM "${collection.name}" WHERE id = ?`,
          [id]
        );
        if (!row) throw new Error("Record not found");
        return this.parseRecordRow(row, collection);
      },

      create: async (data: object): Promise<Record> => {
        const collection = await this.collections.getOne(nameOrId);
        const id = this.generateId();
        const now = new Date().toISOString();

        const record = {
          id,
          ...data,
          created: now,
          updated: now,
        };

        const columns = Object.keys(record);
        const placeholders = columns.map(() => "?").join(", ");
        const values = columns.map((col) => this.serializeValue(record[col]));

        await this.db.run(
          `INSERT INTO "${collection.name}" (${columns.join(", ")}) VALUES (${placeholders})`,
          values
        );

        return this.collection(nameOrId).getOne(id);
      },

      update: async (id: string, data: object): Promise<Record> => {
        const collection = await this.collections.getOne(nameOrId);
        const now = new Date().toISOString();

        const updates = { ...data, updated: now };
        const sets = Object.keys(updates)
          .map((key) => `"${key}" = ?`)
          .join(", ");
        const values = Object.values(updates).map(this.serializeValue);

        await this.db.run(
          `UPDATE "${collection.name}" SET ${sets} WHERE id = ?`,
          [...values, id]
        );

        return this.collection(nameOrId).getOne(id);
      },

      delete: async (id: string): Promise<void> => {
        const collection = await this.collections.getOne(nameOrId);
        await this.db.run(
          `DELETE FROM "${collection.name}" WHERE id = ?`,
          [id]
        );
      },
    };
  }

  // ─────────────────────────────────────────────
  // Helper Methods
  // ─────────────────────────────────────────────

  private generateId(prefix: string = ""): string {
    const chars = "abcdefghijklmnopqrstuvwxyz0123456789";
    let id = prefix;
    for (let i = 0; i < 15 - prefix.length; i++) {
      id += chars[Math.floor(Math.random() * chars.length)];
    }
    return id;
  }

  private parseCollectionRow(row: any): Collection {
    return {
      ...row,
      system: Boolean(row.system),
      fields: JSON.parse(row.fields || "[]"),
      indexes: JSON.parse(row.indexes || "[]"),
      options: JSON.parse(row.options || "{}"),
    };
  }

  private parseRecordRow(row: any, collection: Collection): Record {
    const record: Record = { ...row };

    // Parse JSON fields
    for (const field of collection.fields) {
      if (["json", "select", "relation", "file", "geopoint"].includes(field.type)) {
        if (typeof record[field.name] === "string") {
          try {
            record[field.name] = JSON.parse(record[field.name]);
          } catch {}
        }
      }
    }

    return record;
  }

  private serializeValue(value: any): any {
    if (value === null || value === undefined) return null;
    if (typeof value === "object") return JSON.stringify(value);
    if (typeof value === "boolean") return value ? 1 : 0;
    return value;
  }

  private async createTable(name: string, fields: Field[]) {
    const columns = ["id TEXT PRIMARY KEY"];

    for (const field of fields) {
      if (field.name === "id") continue;
      columns.push(`"${field.name}" ${this.fieldToColumnType(field)}`);
    }

    // Add default timestamp columns if not present
    if (!fields.find((f) => f.name === "created")) {
      columns.push("created TEXT");
    }
    if (!fields.find((f) => f.name === "updated")) {
      columns.push("updated TEXT");
    }

    await this.db.exec(`CREATE TABLE "${name}" (${columns.join(", ")})`);
  }

  private fieldToColumnType(field: Field): string {
    switch (field.type) {
      case "number":
        return "REAL";
      case "bool":
        return "INTEGER";
      case "text":
      case "email":
      case "url":
      case "editor":
      case "password":
      case "date":
      case "autodate":
        return "TEXT";
      case "json":
      case "select":
      case "relation":
      case "file":
      case "geopoint":
        return "TEXT"; // Stored as JSON
      default:
        return "TEXT";
    }
  }

  private async migrateTable(
    tableName: string,
    oldFields: Field[],
    newFields: Field[]
  ) {
    // SQLite doesn't support all ALTER TABLE operations
    // For simplicity, use the 12-step migration:
    // 1. Create new table with new schema
    // 2. Copy data from old table
    // 3. Drop old table
    // 4. Rename new table

    const tempName = `_${tableName}_new`;
    await this.createTable(tempName, newFields);

    // Copy common columns
    const oldCols = new Set(oldFields.map((f) => f.name));
    const newCols = newFields.map((f) => f.name);
    const commonCols = ["id", ...newCols.filter((c) => oldCols.has(c)), "created", "updated"];

    await this.db.run(`
      INSERT INTO "${tempName}" (${commonCols.join(", ")})
      SELECT ${commonCols.join(", ")} FROM "${tableName}"
    `);

    await this.db.run(`DROP TABLE "${tableName}"`);
    await this.db.run(`ALTER TABLE "${tempName}" RENAME TO "${tableName}"`);
  }

  // ─────────────────────────────────────────────
  // Filter/Sort Translation
  // ─────────────────────────────────────────────

  private buildWhereClause(filter?: string): { where: string; params: any[] } {
    if (!filter) return { where: "", params: [] };

    // Simple filter translation (expand as needed)
    // PocketBase syntax: field = "value" && field != "value" || field ~ "pattern"
    // SQL syntax: field = ? AND field != ? OR field LIKE ?

    let sql = filter
      .replace(/&&/g, " AND ")
      .replace(/\|\|/g, " OR ")
      .replace(/~/g, " LIKE ")
      .replace(/!~/g, " NOT LIKE ");

    // Extract string literals and replace with placeholders
    const params: any[] = [];
    sql = sql.replace(/"([^"]*)"/g, (_, value) => {
      // Handle LIKE patterns
      if (value.includes("%")) {
        params.push(value);
      } else {
        params.push(value);
      }
      return "?";
    });

    // Handle ~ operator (contains)
    sql = sql.replace(/LIKE \?/g, () => {
      const idx = params.length - 1;
      if (!params[idx].includes("%")) {
        params[idx] = `%${params[idx]}%`;
      }
      return "LIKE ?";
    });

    return { where: `WHERE ${sql}`, params };
  }

  private buildOrderBy(sort?: string): string {
    if (!sort) return "";

    const parts = sort.split(",").map((s) => {
      s = s.trim();
      if (s.startsWith("-")) {
        return `"${s.slice(1)}" DESC`;
      } else if (s.startsWith("+")) {
        return `"${s.slice(1)}" ASC`;
      } else {
        return `"${s}" ASC`;
      }
    });

    return `ORDER BY ${parts.join(", ")}`;
  }

  // ─────────────────────────────────────────────
  // Error Handling (matches SDK pattern)
  // ─────────────────────────────────────────────

  error(err: Error | any, notify = true, defaultMsg = "") {
    if (!err) return;

    const message = err.message || defaultMsg || "An error occurred";

    if (notify) {
      addErrorToast(message);
    }

    // Handle validation errors
    if (err.data) {
      setErrors(err.data);
    }
  }

  // Auth stub (no-op for local-only mode)
  authStore = {
    isValid: true,
    clear: () => {},
  };
}

// Singleton export
let instance: SqliteClient | null = null;

export function initSqliteClient(db: Database) {
  instance = new SqliteClient({ db });
  return instance;
}

export default {
  get collections() {
    if (!instance) throw new Error("SqliteClient not initialized");
    return instance.collections;
  },
  collection(nameOrId: string) {
    if (!instance) throw new Error("SqliteClient not initialized");
    return instance.collection(nameOrId);
  },
  error: (...args: Parameters<SqliteClient["error"]>) => instance?.error(...args),
  authStore: { isValid: true, clear: () => {} },
};
```

---

## Filter Expression Translation

### PocketBase Filter Syntax → SQL

| PocketBase | SQL | Example |
|------------|-----|---------|
| `=` | `=` | `status = "active"` → `status = ?` |
| `!=` | `!=` | `status != "deleted"` → `status != ?` |
| `>` | `>` | `age > 18` → `age > ?` |
| `>=` | `>=` | `age >= 18` → `age >= ?` |
| `<` | `<` | `age < 65` → `age < ?` |
| `<=` | `<=` | `age <= 65` → `age <= ?` |
| `~` | `LIKE` | `name ~ "john"` → `name LIKE ?` ('%john%') |
| `!~` | `NOT LIKE` | `name !~ "test"` → `name NOT LIKE ?` |
| `&&` | `AND` | `a = 1 && b = 2` → `a = ? AND b = ?` |
| `\|\|` | `OR` | `a = 1 \|\| b = 2` → `a = ? OR b = ?` |
| `()` | `()` | Same grouping |

### Advanced Filter Features (implement as needed)

```javascript
// Relation expansion (simplified - requires JOINs)
// PocketBase: author.name = "John"
// SQL: JOIN authors ON records.author = authors.id WHERE authors.name = ?

// Array contains (for select/relation multi-value)
// PocketBase: tags ?= "featured"
// SQL: JSON_EXTRACT(tags, '$') LIKE '%"featured"%'

// Date comparisons
// PocketBase: created >= "2024-01-01"
// SQL: created >= ?
```

---

## Migration from ApiClient

### Step 1: Update Imports

```javascript
// Before
import ApiClient from "@/utils/ApiClient";

// After
import ApiClient from "@/utils/SqliteClient";
```

### Step 2: Initialize on App Start

```javascript
// src/main.js
import { initSqliteClient } from "@/utils/SqliteClient";
import initWaSqlite from "wa-sqlite"; // Your wa-sqlite setup

async function init() {
  const db = await initWaSqlite(); // Initialize wa-sqlite
  initSqliteClient(db);

  // Mount Svelte app
  new App({ target: document.getElementById("app") });
}

init();
```

### Step 3: Remove Auth-Related Code

In `stores/collections.js`, remove auth refresh:

```javascript
// Remove this
if (pb.authStore.isValid) {
  pb.collection("_superusers").authRefresh();
}
```

### Step 4: Simplify Error Handling

In `ApiClient.error()` replacement, remove HTTP status code handling:

```javascript
// Remove 401/403 redirect logic
// Keep toast notifications and form error population
```

---

## Testing the Replacement

### Unit Test Example

```javascript
import { initSqliteClient } from "./SqliteClient";
import { openDB } from "wa-sqlite"; // Your wa-sqlite wrapper

describe("SqliteClient", () => {
  let client;

  beforeEach(async () => {
    const db = await openDB(":memory:");
    client = initSqliteClient(db);
  });

  test("creates and retrieves collection", async () => {
    const created = await client.collections.create({
      name: "posts",
      type: "base",
      fields: [
        { id: "f1", name: "title", type: "text" },
        { id: "f2", name: "content", type: "editor" },
      ],
    });

    expect(created.id).toBeDefined();
    expect(created.name).toBe("posts");

    const list = await client.collections.getFullList();
    expect(list).toHaveLength(1);
  });

  test("creates and queries records", async () => {
    await client.collections.create({
      name: "posts",
      fields: [{ id: "f1", name: "title", type: "text" }],
    });

    await client.collection("posts").create({ title: "Hello" });
    await client.collection("posts").create({ title: "World" });

    const result = await client.collection("posts").getList(1, 10);
    expect(result.items).toHaveLength(2);
  });

  test("filters records", async () => {
    await client.collections.create({
      name: "posts",
      fields: [{ id: "f1", name: "status", type: "text" }],
    });

    await client.collection("posts").create({ status: "draft" });
    await client.collection("posts").create({ status: "published" });

    const result = await client.collection("posts").getList(1, 10, {
      filter: 'status = "published"',
    });
    expect(result.items).toHaveLength(1);
    expect(result.items[0].status).toBe("published");
  });
});
```

---

## Caveats and Limitations

### 1. No Relation Expansion

The simple implementation doesn't support `expand` queries. To add:

```javascript
// Implement JOIN logic for relations
async expandRelations(record, collection, expandFields) {
  for (const expandField of expandFields.split(",")) {
    const field = collection.fields.find(f => f.name === expandField);
    if (field?.type === "relation") {
      const relatedId = record[expandField];
      if (relatedId) {
        record.expand = record.expand || {};
        record.expand[expandField] = await this.collection(field.collectionId).getOne(relatedId);
      }
    }
  }
}
```

### 2. No File Handling

File fields store references but don't handle uploads. For wa-sqlite:
- Store file as base64 in the record
- Or store in IndexedDB and reference by key
- Or use browser File API with ObjectURLs

### 3. Limited Filter Syntax

The basic filter translation handles simple cases. Complex expressions may need a proper parser. Consider using a library like `pocketbase-filter-parser` or writing a recursive descent parser.

### 4. No Real-time Updates

PocketBase uses SSE for real-time. In a browser-only context, consider:
- BroadcastChannel for cross-tab sync (already used by PocketBase UI)
- SharedWorker for shared state
- Or simply poll/refresh on focus

### 5. SQLite Limitations

- No `ALTER TABLE DROP COLUMN` (use table recreation)
- No native JSON functions in older SQLite (wa-sqlite varies)
- LIKE is case-sensitive by default (use `COLLATE NOCASE`)
