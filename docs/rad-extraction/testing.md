# Testing Guide

This document covers testing strategies for the extracted PocketBase UI and SqliteClient implementation.

## Current State of Testing

### UI Testing: None

**Important discovery:** The PocketBase admin UI has **no frontend tests**.

- No test files (`*.test.js`, `*.spec.js`) exist in the `ui/` directory
- No test scripts in `package.json`
- No testing framework configured (Jest, Vitest, Playwright, etc.)

This means:
1. There are no existing tests to migrate
2. You have freedom to choose any testing approach
3. **The Go API tests serve as the source of truth for expected behavior**

### Backend Testing: Comprehensive

The Go backend has extensive API tests in `apis/*_test.go` files using a scenario-based framework:

```go
// tests/api.go - ApiScenario struct
type ApiScenario struct {
    Name            string
    Method          string
    URL             string
    Body            io.Reader
    Headers         map[string]string
    ExpectedStatus  int
    ExpectedContent []string           // Must contain these strings
    NotExpectedContent []string        // Must NOT contain these strings
    ExpectedEvents  map[string]int     // Hook event counts
}
```

**Key test files for API contract reference:**

| File | Tests |
|------|-------|
| `apis/collection_test.go` | Collection CRUD, scaffolds |
| `apis/record_crud_test.go` | Record list, view, create, update, delete |
| `apis/record_helpers_test.go` | Expand, filter, sort |

### Test Fixtures

Test data lives in `tests/data/`:
- `data.db` - SQLite database with sample collections and records
- `storage/` - Sample files for file field tests

---

## Testing Strategy for wa-sqlite Implementation

### 1. Unit Tests for SqliteClient

Test each method in isolation against an in-memory database.

**Recommended framework:** Vitest (fast, Vite-native)

```bash
npm install -D vitest @vitest/coverage-v8
```

```javascript
// vitest.config.js
import { defineConfig } from 'vitest/config';

export default defineConfig({
  test: {
    environment: 'jsdom',
    globals: true,
  },
});
```

#### Test Structure

```
src/
├── utils/
│   ├── SqliteClient.ts
│   └── SqliteClient.test.ts
└── ...
```

#### Example Tests

```typescript
// src/utils/SqliteClient.test.ts
import { describe, it, expect, beforeEach } from 'vitest';
import { initSqliteClient } from './SqliteClient';
import { openDB } from './testHelpers'; // Your wa-sqlite wrapper

describe('SqliteClient', () => {
  let client;
  let db;

  beforeEach(async () => {
    // Create fresh in-memory database for each test
    db = await openDB(':memory:');
    client = initSqliteClient(db);
  });

  describe('collections', () => {
    describe('getScaffolds', () => {
      it('returns base, auth, and view scaffolds', async () => {
        const scaffolds = await client.collections.getScaffolds();

        expect(scaffolds).toHaveProperty('base');
        expect(scaffolds).toHaveProperty('auth');
        expect(scaffolds).toHaveProperty('view');
        expect(scaffolds.base.type).toBe('base');
      });
    });

    describe('create', () => {
      it('creates collection metadata and table', async () => {
        const result = await client.collections.create({
          name: 'posts',
          type: 'base',
          fields: [
            { name: 'title', type: 'text' },
            { name: 'content', type: 'editor' },
          ],
        });

        expect(result.id).toBeDefined();
        expect(result.name).toBe('posts');
        expect(result.fields).toHaveLength(3); // id + 2 custom

        // Verify table was created
        const tables = await db.selectAll(
          "SELECT name FROM sqlite_master WHERE type='table' AND name='posts'"
        );
        expect(tables).toHaveLength(1);
      });

      it('adds default id field', async () => {
        const result = await client.collections.create({
          name: 'test',
          fields: [],
        });

        const idField = result.fields.find(f => f.name === 'id');
        expect(idField).toBeDefined();
        expect(idField.primaryKey).toBe(true);
      });

      it('rejects duplicate collection names', async () => {
        await client.collections.create({ name: 'posts', fields: [] });

        await expect(
          client.collections.create({ name: 'posts', fields: [] })
        ).rejects.toThrow();
      });
    });

    describe('update', () => {
      it('renames collection and table', async () => {
        const created = await client.collections.create({
          name: 'old_name',
          fields: [],
        });

        const updated = await client.collections.update(created.id, {
          name: 'new_name',
        });

        expect(updated.name).toBe('new_name');

        // Verify table was renamed
        const tables = await db.selectAll(
          "SELECT name FROM sqlite_master WHERE type='table' AND name='new_name'"
        );
        expect(tables).toHaveLength(1);
      });

      it('adds new fields to existing table', async () => {
        const created = await client.collections.create({
          name: 'posts',
          fields: [{ name: 'title', type: 'text' }],
        });

        await client.collections.update(created.id, {
          fields: [
            { name: 'title', type: 'text' },
            { name: 'content', type: 'text' }, // new field
          ],
        });

        // Insert a record to verify column exists
        await client.collection('posts').create({
          title: 'Test',
          content: 'Body',
        });

        const records = await client.collection('posts').getFullList();
        expect(records[0].content).toBe('Body');
      });
    });

    describe('delete', () => {
      it('removes collection metadata and drops table', async () => {
        const created = await client.collections.create({
          name: 'posts',
          fields: [],
        });

        await client.collections.delete(created.id);

        const collections = await client.collections.getFullList();
        expect(collections.find(c => c.name === 'posts')).toBeUndefined();

        // Verify table was dropped
        const tables = await db.selectAll(
          "SELECT name FROM sqlite_master WHERE type='table' AND name='posts'"
        );
        expect(tables).toHaveLength(0);
      });

      it('rejects deletion of system collections', async () => {
        // Create a system collection manually
        await db.run(`
          INSERT INTO _pb_collections (id, name, type, system, fields)
          VALUES ('sys1', '_system', 'base', 1, '[]')
        `);

        await expect(
          client.collections.delete('sys1')
        ).rejects.toThrow('Cannot delete system collection');
      });
    });
  });

  describe('records', () => {
    let postsCollection;

    beforeEach(async () => {
      postsCollection = await client.collections.create({
        name: 'posts',
        fields: [
          { name: 'title', type: 'text' },
          { name: 'views', type: 'number' },
          { name: 'published', type: 'bool' },
        ],
      });
    });

    describe('create', () => {
      it('generates id and timestamps', async () => {
        const record = await client.collection('posts').create({
          title: 'Hello World',
        });

        expect(record.id).toHaveLength(15);
        expect(record.created).toBeDefined();
        expect(record.updated).toBeDefined();
      });

      it('stores all field types correctly', async () => {
        const record = await client.collection('posts').create({
          title: 'Test',
          views: 42,
          published: true,
        });

        const fetched = await client.collection('posts').getOne(record.id);
        expect(fetched.title).toBe('Test');
        expect(fetched.views).toBe(42);
        expect(fetched.published).toBe(true);
      });
    });

    describe('getList', () => {
      beforeEach(async () => {
        // Seed test data
        await client.collection('posts').create({ title: 'Post A', views: 10 });
        await client.collection('posts').create({ title: 'Post B', views: 20 });
        await client.collection('posts').create({ title: 'Post C', views: 30 });
      });

      it('returns paginated results', async () => {
        const result = await client.collection('posts').getList(1, 2);

        expect(result.page).toBe(1);
        expect(result.perPage).toBe(2);
        expect(result.totalItems).toBe(3);
        expect(result.totalPages).toBe(2);
        expect(result.items).toHaveLength(2);
      });

      it('supports sorting', async () => {
        const result = await client.collection('posts').getList(1, 10, {
          sort: '-views',
        });

        expect(result.items[0].views).toBe(30);
        expect(result.items[2].views).toBe(10);
      });

      it('supports filtering', async () => {
        const result = await client.collection('posts').getList(1, 10, {
          filter: 'views > 15',
        });

        expect(result.items).toHaveLength(2);
        expect(result.items.every(r => r.views > 15)).toBe(true);
      });

      it('skips total count when requested', async () => {
        const result = await client.collection('posts').getList(1, 10, {
          skipTotal: true,
        });

        expect(result.totalItems).toBe(0);
        expect(result.items).toHaveLength(3);
      });
    });

    describe('update', () => {
      it('updates fields and timestamp', async () => {
        const created = await client.collection('posts').create({
          title: 'Original',
        });

        const originalUpdated = created.updated;

        // Small delay to ensure timestamp difference
        await new Promise(r => setTimeout(r, 10));

        const updated = await client.collection('posts').update(created.id, {
          title: 'Modified',
        });

        expect(updated.title).toBe('Modified');
        expect(updated.updated).not.toBe(originalUpdated);
      });
    });

    describe('delete', () => {
      it('removes record from table', async () => {
        const created = await client.collection('posts').create({
          title: 'To Delete',
        });

        await client.collection('posts').delete(created.id);

        await expect(
          client.collection('posts').getOne(created.id)
        ).rejects.toThrow('Record not found');
      });
    });
  });
});
```

### 2. Filter Parser Tests

The filter parser is critical - test thoroughly:

```typescript
// src/utils/FilterParser.test.ts
import { describe, it, expect } from 'vitest';
import { FilterParser } from './FilterParser';

describe('FilterParser', () => {
  describe('simple comparisons', () => {
    it('parses equality', () => {
      const { sql, params } = new FilterParser('name = "John"').parse();
      expect(sql).toBe('"name" = ?');
      expect(params).toEqual(['John']);
    });

    it('parses inequality', () => {
      const { sql, params } = new FilterParser('age != 0').parse();
      expect(sql).toBe('"age" != ?');
      expect(params).toEqual([0]);
    });

    it('parses greater than', () => {
      const { sql, params } = new FilterParser('age > 18').parse();
      expect(sql).toBe('"age" > ?');
      expect(params).toEqual([18]);
    });

    it('parses LIKE operator', () => {
      const { sql, params } = new FilterParser('name ~ "john"').parse();
      expect(sql).toBe('"name" LIKE ?');
      expect(params).toEqual(['%john%']);
    });

    it('parses NOT LIKE operator', () => {
      const { sql, params } = new FilterParser('name !~ "test"').parse();
      expect(sql).toBe('"name" NOT LIKE ?');
      expect(params).toEqual(['%test%']);
    });
  });

  describe('logical operators', () => {
    it('parses AND', () => {
      const { sql, params } = new FilterParser('a = 1 && b = 2').parse();
      expect(sql).toBe('("a" = ? AND "b" = ?)');
      expect(params).toEqual([1, 2]);
    });

    it('parses OR', () => {
      const { sql, params } = new FilterParser('a = 1 || b = 2').parse();
      expect(sql).toBe('("a" = ? OR "b" = ?)');
      expect(params).toEqual([1, 2]);
    });

    it('handles operator precedence (AND before OR)', () => {
      const { sql, params } = new FilterParser('a = 1 || b = 2 && c = 3').parse();
      // Should be: a = 1 OR (b = 2 AND c = 3)
      expect(sql).toBe('("a" = ? OR ("b" = ? AND "c" = ?))');
    });
  });

  describe('parentheses', () => {
    it('respects explicit grouping', () => {
      const { sql, params } = new FilterParser('(a = 1 || b = 2) && c = 3').parse();
      expect(sql).toBe('(("a" = ? OR "b" = ?) AND "c" = ?)');
      expect(params).toEqual([1, 2, 3]);
    });

    it('handles nested parentheses', () => {
      const { sql, params } = new FilterParser('((a = 1))').parse();
      expect(sql).toBe('(("a" = ?))');
    });
  });

  describe('value types', () => {
    it('parses string values', () => {
      const { params } = new FilterParser('name = "hello world"').parse();
      expect(params).toEqual(['hello world']);
    });

    it('parses single-quoted strings', () => {
      const { params } = new FilterParser("name = 'hello'").parse();
      expect(params).toEqual(['hello']);
    });

    it('parses numbers', () => {
      const { params } = new FilterParser('count = 42').parse();
      expect(params).toEqual([42]);
    });

    it('parses floats', () => {
      const { params } = new FilterParser('price = 19.99').parse();
      expect(params).toEqual([19.99]);
    });

    it('parses booleans', () => {
      const { params: p1 } = new FilterParser('active = true').parse();
      expect(p1).toEqual([true]);

      const { params: p2 } = new FilterParser('active = false').parse();
      expect(p2).toEqual([false]);
    });

    it('parses null', () => {
      const { params } = new FilterParser('value = null').parse();
      expect(params).toEqual([null]);
    });
  });

  describe('edge cases', () => {
    it('handles special characters in strings', () => {
      const { params } = new FilterParser('title = "Fish && Chips"').parse();
      expect(params).toEqual(['Fish && Chips']);
    });

    it('handles dotted field names', () => {
      const { sql } = new FilterParser('user.name = "John"').parse();
      expect(sql).toBe('"user.name" = ?');
    });

    it('handles empty filter', () => {
      const { sql, params } = new FilterParser('').parse();
      expect(sql).toBe('');
      expect(params).toEqual([]);
    });
  });
});
```

### 3. Integration Tests with Svelte Components

Test components with their stores and mocked SqliteClient.

```typescript
// src/components/records/RecordsList.test.ts
import { render, screen, fireEvent } from '@testing-library/svelte';
import { describe, it, expect, vi, beforeEach } from 'vitest';
import RecordsList from './RecordsList.svelte';
import * as collectionsStore from '@/stores/collections';

// Mock SqliteClient
vi.mock('@/utils/SqliteClient', () => ({
  default: {
    collection: vi.fn(() => ({
      getList: vi.fn().mockResolvedValue({
        page: 1,
        perPage: 40,
        totalItems: 2,
        items: [
          { id: 'rec1', title: 'Post 1' },
          { id: 'rec2', title: 'Post 2' },
        ],
      }),
      delete: vi.fn().mockResolvedValue(undefined),
    })),
    error: vi.fn(),
  },
}));

describe('RecordsList', () => {
  const mockCollection = {
    id: 'col1',
    name: 'posts',
    type: 'base',
    fields: [
      { id: 'f1', name: 'id', type: 'text', primaryKey: true },
      { id: 'f2', name: 'title', type: 'text' },
    ],
  };

  beforeEach(() => {
    vi.clearAllMocks();
  });

  it('renders records in table', async () => {
    render(RecordsList, {
      props: {
        collection: mockCollection,
        filter: '',
        sort: '',
      },
    });

    // Wait for async load
    await screen.findByText('Post 1');
    expect(screen.getByText('Post 2')).toBeInTheDocument();
  });

  it('emits select event on row click', async () => {
    const { component } = render(RecordsList, {
      props: {
        collection: mockCollection,
        filter: '',
        sort: '',
      },
    });

    const selectHandler = vi.fn();
    component.$on('select', selectHandler);

    await screen.findByText('Post 1');
    await fireEvent.click(screen.getByText('Post 1'));

    expect(selectHandler).toHaveBeenCalledWith(
      expect.objectContaining({
        detail: expect.objectContaining({ id: 'rec1' }),
      })
    );
  });
});
```

### 4. E2E Tests (Optional)

For full integration testing, use Playwright:

```bash
npm install -D @playwright/test
npx playwright install
```

```typescript
// e2e/collections.spec.ts
import { test, expect } from '@playwright/test';

test.describe('Collections', () => {
  test.beforeEach(async ({ page }) => {
    // Initialize app with test database
    await page.goto('/');
    await page.waitForSelector('[data-testid="collections-sidebar"]');
  });

  test('creates a new collection', async ({ page }) => {
    // Click create button
    await page.click('button:has-text("Create new collection")');

    // Fill form
    await page.fill('input[name="name"]', 'test_posts');

    // Add a field
    await page.click('button:has-text("New field")');
    await page.click('[data-field-type="text"]');
    await page.fill('input[name="fieldName"]', 'title');

    // Save
    await page.click('button:has-text("Create")');

    // Verify in sidebar
    await expect(page.locator('[data-testid="collection-item"]:has-text("test_posts")')).toBeVisible();
  });

  test('lists records', async ({ page }) => {
    // Navigate to a collection with records
    await page.click('[data-testid="collection-item"]:has-text("posts")');

    // Verify table is visible
    await expect(page.locator('table.table')).toBeVisible();
  });
});
```

---

## API Contract Reference

Use the Go tests to understand expected behavior. Key patterns from `apis/record_crud_test.go`:

### List Response Shape

```json
{
  "page": 1,
  "perPage": 30,
  "totalPages": 1,
  "totalItems": 3,
  "items": [
    {
      "id": "abc123...",
      "collectionId": "xyz789...",
      "collectionName": "posts",
      "created": "2024-01-01 00:00:00.000Z",
      "updated": "2024-01-01 00:00:00.000Z",
      "title": "...",
      "expand": {}
    }
  ]
}
```

### Error Response Shape

```json
{
  "code": 400,
  "message": "Something went wrong.",
  "data": {
    "fieldName": {
      "code": "validation_required",
      "message": "Cannot be blank."
    }
  }
}
```

### Filter Syntax Examples (from tests)

```
name = "John"           // Exact match
name != "John"          // Not equal
age > 18                // Greater than
age >= 18               // Greater than or equal
name ~ "test"           // Contains (LIKE %test%)
name !~ "test"          // Not contains
status = true           // Boolean
status = false          // Boolean
a = 1 && b = 2          // AND
a = 1 || b = 2          // OR
(a = 1 || b = 2) && c = 3  // Grouped
```

### Sort Syntax

```
sort=created            // Ascending
sort=-created           // Descending
sort=-created,title     // Multiple fields
sort=@rowid             // Special: row insertion order
```

---

## Test Data Seeding

Create a helper to seed test collections and records:

```typescript
// src/testHelpers.ts

export async function seedTestData(client) {
  // Create test collections
  const posts = await client.collections.create({
    name: 'posts',
    fields: [
      { name: 'title', type: 'text', required: true },
      { name: 'content', type: 'editor' },
      { name: 'views', type: 'number' },
      { name: 'published', type: 'bool' },
      { name: 'author', type: 'relation', collectionId: '' }, // Set after users created
    ],
  });

  const users = await client.collections.create({
    name: 'users',
    type: 'base', // Not auth - simplified for testing
    fields: [
      { name: 'name', type: 'text' },
      { name: 'email', type: 'email' },
    ],
  });

  // Update posts.author to reference users
  posts.fields.find(f => f.name === 'author').collectionId = users.id;
  await client.collections.update(posts.id, { fields: posts.fields });

  // Seed users
  const user1 = await client.collection('users').create({
    name: 'Alice',
    email: 'alice@example.com',
  });

  const user2 = await client.collection('users').create({
    name: 'Bob',
    email: 'bob@example.com',
  });

  // Seed posts
  await client.collection('posts').create({
    title: 'First Post',
    content: '<p>Hello world</p>',
    views: 100,
    published: true,
    author: user1.id,
  });

  await client.collection('posts').create({
    title: 'Draft Post',
    content: '<p>Work in progress</p>',
    views: 0,
    published: false,
    author: user2.id,
  });

  return { posts, users, user1, user2 };
}
```

---

## Running Tests

```bash
# Run all tests
npm test

# Run with coverage
npm test -- --coverage

# Run specific file
npm test -- src/utils/SqliteClient.test.ts

# Run in watch mode
npm test -- --watch

# Run E2E tests
npx playwright test
```

---

## CI Integration

```yaml
# .github/workflows/test.yml
name: Tests

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'

      - run: npm ci
      - run: npm test -- --coverage

      - name: Upload coverage
        uses: codecov/codecov-action@v3
```

---

## Coverage Goals

| Area | Target | Priority |
|------|--------|----------|
| SqliteClient methods | 90%+ | Critical |
| FilterParser | 95%+ | Critical |
| Store actions | 80%+ | High |
| Svelte components | 60%+ | Medium |
| E2E flows | Key paths | Medium |

Focus testing effort on the **data layer** (SqliteClient, FilterParser) since that's the novel code being written. The Svelte components are largely unchanged from PocketBase.
