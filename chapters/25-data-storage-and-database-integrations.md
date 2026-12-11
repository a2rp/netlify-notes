# Chapter 25: Data Storage and Database Integrations

Most applications need data that survives beyond one page view: accounts, orders, comments, uploads, or settings. The right storage choice depends on the shape of the data and how the application needs to query it. Netlify provides platform storage primitives and supports external database integrations.

## 1. Start with the data shape

Ask these questions before choosing a service:

1. Is the data structured into related records, or is it mostly a file/value?
2. Do I need filters, joins, transactions, or sorting across many records?
3. Does the data need to survive deploys and rollbacks?
4. Which functions, builds, or sites need access?
5. What backup, privacy, region, and cost requirements apply?

Example: product records with prices, categories, and inventory often belong in a relational database. A user-uploaded image may belong in blob/object storage. A generated one-off report could be stored as a blob, while report metadata and ownership may live in a database.

## 2. Netlify Blobs versus a database

Netlify Blobs is a key/value and unstructured storage system. Netlify Database is a managed Postgres database integrated with the Netlify workflow. External database providers can also be connected.

| Need | Good starting point |
| --- | --- |
| Uploads and simple key/value data | Netlify Blobs or an object storage service |
| Related records and SQL queries | Postgres or another relational database |
| Complex analytics or specialized search | A service designed for that workload |
| Data that should follow deploy lifecycle | Deploy-specific storage, after checking rollback behavior |

Do not choose based on product name alone. Review limits, pricing, region, backups, and required consistency for the actual app.

## 3. Netlify Database overview

Netlify Database is a managed Postgres option integrated with projects, deploy previews, branches, and migrations. Current documentation describes production deploys using the main database and deploy previews receiving isolated database branches. This lets a preview test data/schema changes without mutating production data.

Plan availability, billing, quotas, backup retention, and runtime settings can change. Check the current Netlify Database billing and usage page before adopting it. In particular, distinguish a product feature from a guarantee that it is free or available in every account plan.

For an existing project, the documented CLI setup flow begins with:

```bash
netlify database init
```

The setup can install the database package, guide the choice of direct SQL or an ORM such as Drizzle, scaffold a migration, and optionally seed data. Confirm the prompts and generated files for the installed CLI version. You can also provision via the Netlify UI and wire the code manually.

## 4. Connect from a function

Install the recommended package and a Postgres driver or ORM suited to your app. Netlify Database provides a connection string for the current environment, so preview code can connect to its isolated branch:

```js
import { getConnectionString } from "@netlify/database";
import pg from "pg";

const pool = new pg.Pool({ connectionString: getConnectionString() });

export default async () => {
  const result = await pool.query("SELECT now() AS server_time");
  return Response.json({ serverTime: result.rows[0].server_time });
};
```

The full connection string is a credential. Do not print it, commit it, or return it to the browser. Reuse connections in an appropriate module scope for the runtime and driver. Consult the driver/platform guidance for connection pooling and serverless behavior.

You can also use `NETLIFY_DB_URL` with a compatible driver. Netlify's helper package exposes the active environment connection through `getConnectionString()`.

## 5. Use parameterized SQL

Never build SQL by concatenating user input:

```js
// Unsafe: user input can change the meaning of the SQL.
const sql = `SELECT * FROM products WHERE name = '${name}'`;
```

Use placeholders supported by your driver:

```js
const result = await pool.query(
  "SELECT id, name, price FROM products WHERE name = $1",
  [name],
);
```

For writes, validate fields and use transactions when a group of database changes must succeed together. Return only fields the client is allowed to see.

## 6. Migrations and schema

A schema describes tables, columns, constraints, and relationships. A migration is a versioned change to the schema, such as creating a table or adding an index.

Example SQL:

```sql
CREATE TABLE notes (
  id BIGSERIAL PRIMARY KEY,
  title TEXT NOT NULL,
  body TEXT NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

Keep migrations in version control. Apply compatible changes in a safe order: add a nullable column, deploy code that writes/reads it, backfill data if needed, then consider making it required. Avoid destructive schema changes that break the currently live code during a rolling deploy.

## 7. Branching and deploy previews

Database branches can make previews safer by isolating data mutations. Still, a copied production dataset may contain personal or confidential information. Confirm the provider's masking and access controls; do not assume preview isolation removes privacy obligations.

Test a migration in a preview and verify:

- The preview connects to the intended branch.
- The migration is repeatable or safely tracked.
- Preview data changes do not alter production.
- Production deploys have a backup/recovery plan.

## 8. External databases and integrations

Netlify can host the frontend while a separate provider runs the database. Store its connection string as a scoped server-side environment variable and connect from a Function or framework server route. Keep the application layer independent enough that the provider or driver can be changed without rewriting every page.

Common options include managed Postgres, serverless SQL, document databases, search platforms, and object storage. Compare:

- Region and data residency
- Authentication and secret rotation
- Connection limits and pooling
- Backups and restore testing
- Free/paid tiers and usage billing
- Query features and consistency
- Local development and preview workflows

Netlify Functions are not an authorization layer by themselves. Authenticate the user, check permissions for each record, and use least-privilege database credentials.

## 9. Local development and test data

Current Netlify Database docs describe a local Postgres environment started with `netlify dev`. Use seed data for repeatable development and tests. Do not point local scripts at production by default. If an environment variable chooses a database URL, display a clear warning before any destructive local command.

Never run broad updates or deletes against production while learning SQL. Begin with a `SELECT` using the same `WHERE` clause, make a backup, and use a transaction where supported.

## Exercises

### Exercise 1: Choose storage

Where should a small set of user-uploaded PDF files go: a relational database row as raw bytes, or object/blob storage with metadata in a database?

**Answer:** Usually object/blob storage for the files and a database row for ownership, filename, access rules, and metadata. The exact choice depends on size, access, and compliance needs.

### Exercise 2: Find SQL injection

What is wrong with `"SELECT * FROM users WHERE email = '" + email + "'"`?

**Answer:** User input is concatenated into SQL and could alter the query. Use parameterized SQL.

### Exercise 3: Preview safety

Why use a separate database branch for a deploy preview?

**Answer:** It isolates preview writes/schema changes from production. Also check data privacy because the branch may contain copied data.

### Exercise 4: Secret handling

Should a browser receive `NETLIFY_DB_URL`?

**Answer:** No. It contains credentials and must remain on the server.

## Challenges

### Challenge 1: Model a library

Choose tables for books and authors, then describe one relationship.

**One answer:** `authors(id, name)` and `books(id, title, author_id)`, where `books.author_id` references `authors.id`. If a book may have many authors, use a join table such as `book_authors(book_id, author_id)`.

### Challenge 2: Make a safe lookup

Write a parameterized SQL query to find a product by its ID.

**Answer:** `pool.query("SELECT id, name, price FROM products WHERE id = $1", [productId])`.

### Challenge 3: Plan a migration

You need to add `description` to a live `products` table. What is a low-risk first step?

**Answer:** Add it as nullable (or with a safe default) in a versioned migration, deploy code that handles old and new rows, backfill if necessary, then tighten the constraint in a later migration if the product requires it.

## Key takeaways

- Match storage to data shape and query needs.
- Blobs fit unstructured values; Postgres fits related data and SQL queries.
- Netlify Database has branch-aware preview workflows; confirm availability and billing for your plan.
- Keep credentials server-side, parameterize SQL, and enforce per-record authorization.
- Version migrations, seed local data, and test backup/restore procedures.

## Official references

- [Netlify Data and Storage overview](https://docs.netlify.com/build/data-and-storage/overview/)
- [Netlify Database](https://docs.netlify.com/build/data-and-storage/netlify-database/)
- [Getting started with Netlify Database](https://docs.netlify.com/build/data-and-storage/netlify-database/getting-started/)
- [Database tooling and drivers](https://docs.netlify.com/build/data-and-storage/netlify-database/tooling/)
- [Netlify Database billing and usage](https://docs.netlify.com/build/data-and-storage/netlify-database/billing-and-usage/)
- [Netlify Blobs](https://docs.netlify.com/build/data-and-storage/netlify-blobs/)
