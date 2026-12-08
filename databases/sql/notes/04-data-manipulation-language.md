# SQL Data Manipulation Language (DML)

## Table of Contents

- [1. Introduction to DML](#1-introduction-to-dml)
- [2. Inserting Records](#2-inserting-records)
- [3. Updating Records](#3-updating-records)
- [4. Deleting Records](#4-deleting-records)
- [5. Duplicate Handling and Upserts](#5-duplicate-handling-and-upserts)
- [6. Important DML Behaviours](#6-important-dml-behaviours)
- [7. Safe Data Manipulation Practices](#7-safe-data-manipulation-practices)
- [8. Quick Command Reference](#8-quick-command-reference)
- [References](#references)

## 1. Introduction to DML

**DML** reads or changes records in existing tables. In CRUD terminology:

| SQL command | CRUD operation |
|---|---|
| `INSERT` | Create |
| `SELECT` | Read |
| `UPDATE` | Update |
| `DELETE` | Delete |

Educational classifications often separate `SELECT` as DQL; [MySQL includes it under DML](https://dev.mysql.com/doc/refman/8.4/en/sql-data-manipulation-statements.html). Detailed querying belongs in a subsequent note; see [Fundamentals](01-fundamentals.md) for categories.

**MySQL 8.4 LTS; InnoDB throughout. Examples are independent unless marked sequential.** Assume `ecommerce` selected, suitable privileges, and these existing schemas:

| Table | Required definitions / assumptions |
|---|---|
| `users` | [DDL §3.1](03-data-definition-language.md#31-create-table): `id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY`, `name VARCHAR(150) NOT NULL`, `email VARCHAR(254) NOT NULL UNIQUE`, `is_active BOOLEAN NOT NULL DEFAULT TRUE`, `created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP` |
| `products` | Extend the DDL example with `stock INT UNSIGNED NOT NULL DEFAULT 0`, `category_id BIGINT UNSIGNED`; retain `id` primary key and decimal `price` |
| `categories` | `id BIGINT UNSIGNED PRIMARY KEY`, `name VARCHAR(100) NOT NULL` |
| `orders` | `id BIGINT UNSIGNED PRIMARY KEY`, `user_id BIGINT UNSIGNED`, `status VARCHAR(20)`, `created_at DATETIME` |
| `logs` | `id BIGINT UNSIGNED PRIMARY KEY`, `created_at DATETIME` |
| `archived_users` | `id BIGINT UNSIGNED PRIMARY KEY`, `name VARCHAR(150) NOT NULL`, `email VARCHAR(254) NOT NULL UNIQUE` |
| `user_counters` | `user_id BIGINT UNSIGNED PRIMARY KEY`, `login_count BIGINT UNSIGNED NOT NULL` |

Assume target IDs exist where changes are intended, new emails/keys are unused except in conflict examples, and related IDs are valid. Actual foreign keys/triggers can change outcomes. Use disposable test data; deletion/replacement examples are destructive.

## 2. Inserting Records

### 2.1 INSERT INTO

`INSERT INTO table_name (columns) VALUES (values);` adds a record. Values correspond positionally to listed columns and must satisfy types/constraints:

```sql
INSERT INTO users (name, email)
VALUES ('Aman', 'aman@example.com');
```

Explicit lists document intent and avoid dependence on table column order.

### 2.2 Inserting Selected Columns

The preceding example omits `id`, `is_active`, and `created_at`: MySQL generates the ID and applies declared defaults. Nullable columns without explicit defaults generally default to `NULL`. Required columns without defaults normally error in strict mode; permissive modes may supply implicit values. Never assume every omission means `NULL`. [Default rules](https://dev.mysql.com/doc/refman/8.4/en/data-type-defaults.html).

### 2.3 Inserting Multiple Records

Each tuple must match the same column list:

```sql
INSERT INTO users (name, email)
VALUES
    ('Aman', 'aman@example.com'),
    ('Rahul', 'rahul@example.com'),
    ('Priya', 'priya@example.com');
```

Reduces round trips; bound large statements by packet size and transaction/error-handling needs.

### 2.4 DEFAULT and NULL Values

| Input approach | Meaning / behavior |
|---|---|
| Omit column | Apply default or column-specific insertion rule |
| `DEFAULT` | Request default, subject to column rules |
| `NULL` | Explicit missing value if allowed; not a general default request |
| Concrete value | Validate/convert supplied value |

```sql
INSERT INTO users (name, email, is_active)
VALUES ('Aman', 'aman@example.com', DEFAULT);
```

Here `DEFAULT` supplies `TRUE`; explicit `NULL` for `is_active` fails in ordinary strict insertion. Exceptions exist: `NULL` generates an `AUTO_INCREMENT` value, and legacy timestamp configuration has special rules. SQL mode and statement form matter.

### 2.5 INSERT INTO SELECT

Copies query results into an **existing** destination, for archiving or migration:

```sql
INSERT INTO archived_users (id, name, email)
SELECT id, name, email
FROM users
WHERE is_active = FALSE;
```

Destination count/order must match compatible result types; constraints still apply. Unlike [DDL's `CREATE TABLE AS SELECT`](03-data-definition-language.md#35-create-table-as-select), this does not create a table or remove source rows.

### 2.6 Retrieving Generated IDs

Sequential pair on the **same connection**:

```sql
INSERT INTO users (name, email)
VALUES ('Aman', 'aman@example.com');
SELECT LAST_INSERT_ID();
```

Returns the first automatically generated ID for the successful insert, including multi-row inserts. Other connections cannot overwrite it; retrieve before reusing a pooled connection. Drivers often expose it directly. IDs need not be consecutive/gapless; error/rollback cases do not provide a reliable fresh ID. [Information functions](https://dev.mysql.com/doc/refman/8.4/en/information-functions.html#function_last-insert-id).

## 3. Updating Records

### 3.1 UPDATE

`UPDATE table_name SET assignments WHERE condition;` changes matching records:

```sql
UPDATE users
SET name = 'Aman Sharma'
WHERE id = 1;
```

No match means no changes. **Omitting `WHERE` targets every row.**

### 3.2 Updating Multiple Columns

Comma-separate assignments:

```sql
UPDATE users
SET name = 'Aman Sharma',
    email = 'aman.sharma@example.com',
    is_active = TRUE
WHERE id = 1;
```

MySQL single-table assignments generally evaluate left to right; later expressions can see earlier updated values. Multi-table assignment order is not guaranteed; other dialects differ.

### 3.3 Conditional Updates

Conditions may select many rows; verify the intended population:

```sql
UPDATE products
SET price = price * 0.90
WHERE category_id = 5;
```

### 3.4 Updating Using Existing Values

Arithmetic can operate directly on stored values; independent examples:

```sql
UPDATE products SET stock = stock + 10 WHERE id = 101;

UPDATE products
SET stock = stock - 1
WHERE id = 101 AND stock > 0;
```

The conditional statement prevents this decrement from taking stock below zero and avoids a separate application read/write gap (§6.5).

### 3.5 UPDATE with ORDER BY and LIMIT

MySQL single-table batching:

```sql
UPDATE orders
SET status = 'expired'
WHERE status = 'pending'
ORDER BY created_at ASC, id ASC
LIMIT 100;
```

`LIMIT` bounds **matched**, not necessarily changed rows. A unique tie-breaker gives deterministic ordering. These clauses are unavailable in multi-table updates and are not portable across dialects.

### 3.6 Updating Records Using Joins

```sql
UPDATE products AS p
INNER JOIN categories AS c ON p.category_id = c.id
SET p.price = p.price * 0.90
WHERE c.name = 'Electronics';
```

Only `products.price` is assigned; `categories` selects related rows. This uses multi-table syntax even with one modification target: no `ORDER BY`/`LIMIT`; check foreign key dependencies. [UPDATE reference](https://dev.mysql.com/doc/refman/8.4/en/update.html).

## 4. Deleting Records

### 4.1 DELETE

`DELETE FROM table_name WHERE condition;` removes matching records, retaining the definition:

```sql
DELETE FROM users WHERE id = 1;
```

No match deletes nothing; foreign keys may block or propagate a deletion.

### 4.2 Conditional Deletion

```sql
DELETE FROM orders
WHERE status = 'cancelled'
    AND created_at < '2025-01-01';
```

All matching rows are targeted; check constraints and related records first.

### 4.3 Deleting All Records

**Destructive, unrestricted deletion:**

```sql
DELETE FROM users;
```

Omitting `WHERE` attempts to delete every row. `DELETE` retains the table; `TRUNCATE` empties/resets it with DDL semantics; `DROP` removes it. See [DDL comparison](03-data-definition-language.md#73-drop-vs-truncate-vs-delete).

### 4.4 DELETE with ORDER BY and LIMIT

MySQL single-table batch deletion:

```sql
DELETE FROM logs
WHERE created_at < '2025-01-01'
ORDER BY created_at ASC, id ASC
LIMIT 1000;
```

Repeat bounded deletions for controlled cleanup; the unique `id` resolves ties. Batch sizing is workload-dependent, not universally faster. Multi-table deletes support neither clause.

### 4.5 Deleting Records Using Joins

```sql
DELETE o
FROM orders AS o
INNER JOIN users AS u ON o.user_id = u.id
WHERE u.is_active = FALSE;
```

Only `orders` is deleted from; `users` participates in matching. MySQL supports multiple explicit deletion targets, but foreign key dependencies can reject such operations. [DELETE reference](https://dev.mysql.com/doc/refman/8.4/en/delete.html).

## 5. Duplicate Handling and Upserts

### 5.1 Duplicate Key Errors

Ordinary `INSERT` errors on conflicting primary/unique keys; arbitrary equal values do not define duplicates. InnoDB normally rolls back that failing statement, not automatically the whole transaction.

### 5.2 INSERT IGNORE

```sql
INSERT IGNORE INTO users (name, email)
VALUES ('Aman', 'aman@example.com');
SHOW WARNINGS;
```

Sequential example: conflicting rows are skipped; other ignorable errors become warnings and invalid values may be adjusted. Not all errors are ignored. Inspect warnings immediately; this is not a universal insertion fix. [INSERT behavior](https://dev.mysql.com/doc/refman/8.4/en/insert.html).

### 5.3 INSERT ON DUPLICATE KEY UPDATE

MySQL **upsert** inserts without conflict, otherwise updates selected columns:

```sql
INSERT INTO users (name, email)
VALUES ('Aman Sharma', 'aman@example.com') AS new
ON DUPLICATE KEY UPDATE name = new.name;
```

Requires unique `email` for the intended match. `new.name` references incoming data; existing values can be used for counters:

```sql
INSERT INTO user_counters (user_id, login_count)
VALUES (1, 1)
ON DUPLICATE KEY UPDATE login_count = login_count + 1;
```

Useful for synchronization/counters. Multiple unique indexes may conflict with different rows: only one is updated, and the update may itself violate uniqueness. Inspect affected counts (§6.2). Row aliases replace deprecated `VALUES(column)` references; the ordinary `VALUES` clause remains supported. [Upsert reference](https://dev.mysql.com/doc/refman/8.4/en/insert-on-duplicate.html).

### 5.4 REPLACE INTO

**Destructive replacement**, not an update:

```sql
REPLACE INTO users (id, name, email)
VALUES (1, 'Aman Sharma', 'aman@example.com');
```

Inserts without conflict; otherwise logically deletes conflicting records and inserts anew. Omitted fields use insertion rules, potentially resetting status/timestamps. Delete/insert triggers and foreign key actions can run or block replacement. Multiple unique indexes can cause multiple old rows to be removed. [REPLACE reference](https://dev.mysql.com/doc/refman/8.4/en/replace.html).

### 5.5 Comparison of Duplicate Handling Strategies

Ordinary successful paths; other constraints, modes, and triggers still matter:

| Strategy | No conflict | Duplicate key | Existing values | Errors/warnings | Use / risk |
|---|---|---|---|---|---|
| `INSERT` | Insert | Error | Unchanged by failed statement | Normal validation | New records; caller handles conflicts |
| `INSERT IGNORE` | Insert | Skip conflicting row | Existing row retained | Ignorable errors downgraded | Tolerant import; silent adjustment risk |
| Upsert | Insert | Update selected columns | Unassigned fields normally retained | Other violations can fail | Synchronization; ambiguous unique conflicts |
| `REPLACE` | Insert | Delete then insert | Omitted fields reset | Normal validation; delete side effects | Full replacement; data loss/cascades |

## 6. Important DML Behaviours

### 6.1 Autocommit and Transactions

Autocommit normally commits each successful standalone statement. It still permits explicit multi-statement transactions; sequential example:

```sql
START TRANSACTION;
UPDATE products
SET stock = stock - 1
WHERE id = 101 AND stock > 0;
ROLLBACK;
```

`COMMIT` persists pending changes; `ROLLBACK` discards them only in an appropriate uncommitted transaction on transactional storage such as InnoDB. Committed changes/nontransactional effects cannot be undone this way; DDL may implicitly commit. [Transaction reference](https://dev.mysql.com/doc/refman/8.4/en/commit.html).

### 6.2 Affected Rows

Matched rows satisfy conditions; changed rows actually acquire different stored values. Capture execution results or call `ROW_COUNT()` immediately afterward on the same connection:

```sql
UPDATE users SET is_active = FALSE WHERE id = 1;
SELECT ROW_COUNT();
```

| Statement | Normal affected count |
|---|---|
| `INSERT` | Rows inserted |
| `UPDATE` | Rows changed, possibly fewer than matched |
| `DELETE` | Rows directly deleted |
| Upsert, per input row | 1 inserted; 2 changed existing row; 0 unchanged |
| `REPLACE` | Deleted rows + inserted rows; replacement can exceed 2 |
| Result-set `SELECT` | `ROW_COUNT()` is -1, not returned-row count |

`CLIENT_FOUND_ROWS` changes update reporting to matched rows and unchanged-upsert reporting from 0 to 1. Driver settings affect interpretation; returned result rows are a separate count. [ROW_COUNT rules](https://dev.mysql.com/doc/refman/8.4/en/information-functions.html#function_row-count).

### 6.3 Constraint Violations

Relevant operations enforce primary/unique keys, foreign keys, `NOT NULL`, and `CHECK` constraints; invalid/out-of-range values can also fail. Statement, engine, SQL mode, and `IGNORE` affect outcomes.

### 6.4 SQL Modes and Error Handling

Strict mode generally rejects invalid assignments; permissive/`IGNORE` handling can warn, coerce, or truncate. See [data types §9.3](02-data-types.md#93-invalid-values-and-sql-modes). Nontransactional tables may retain partial effects. InnoDB commonly rolls back only the failing statement; some errors roll back the transaction. Check errors and transaction state before retrying. [InnoDB error handling](https://dev.mysql.com/doc/refman/8.4/en/innodb-error-handling.html).

### 6.5 Atomic Updates

Lost-update example: A and B each read stock `10`, independently compute `9`, then both write `9`; one decrement disappears.

```sql
UPDATE products
SET stock = stock - 1
WHERE id = 101 AND stock > 0;
```

InnoDB performs the condition and arithmetic as one database-side operation, removing that separate read/write gap. One changed row signals a successful decrement; zero means absent/ineligible. This does not make a larger workflow atomic or eliminate all concurrency failures; handle errors and commit appropriately.

## 7. Safe Data Manipulation Practices

### 7.1 Safe Updates and Deletes

- Review predicates; prefer primary/unique keys for individual targets.
- Preview records; check affected counts and foreign key dependencies.
- Use transactions appropriately; back up destructive bulk targets and test complex changes in isolation.

Sequential illustration on disposable data:

```sql
SELECT * FROM users WHERE is_active = FALSE;
-- Destructive: remove intended matches
DELETE FROM users WHERE is_active = FALSE;
```

A preview validates intent, but concurrent changes can alter the actual target set.

### 7.2 MySQL Safe Update Mode

```sql
SELECT @@SQL_SAFE_UPDATES;
SET SESSION SQL_SAFE_UPDATES = 1;
```

Rejects updates/deletes lacking a usable key restriction in `WHERE` or a `LIMIT`. Merely naming an indexed column may be insufficient if its index is not used. A broad key predicate or bounded wrong target can still be unsafe: protection supplements review. [Safe-update rules](https://dev.mysql.com/doc/refman/8.4/en/mysql-tips.html#safe-updates).

### 7.3 Soft Delete vs Hard Delete

Soft deletion is an application pattern, not a SQL deletion command. Assume an additional `users.deleted_at DATETIME NULL DEFAULT NULL`; independent operations:

```sql
-- Soft delete
UPDATE users SET deleted_at = CURRENT_TIMESTAMP WHERE id = 1;
-- Restore
UPDATE users SET deleted_at = NULL WHERE id = 1;
-- Destructive hard delete
DELETE FROM users WHERE id = 1;
```

| Criterion | Soft delete | Hard delete |
|---|---|---|
| Retention | Row remains logically hidden | Row removed logically from table |
| Recovery | Clear marker, subject to rules | Uncommitted rollback or external recovery |
| Queries | Filter `deleted_at IS NULL` | No soft-delete filter needed |
| Storage | Data/index entries remain | Space reclamation is engine-managed |
| Uniqueness | Keys remain occupied | Removed keys can generally be reused |
| Use | Restore/audit workflows | Permanent cleanup/retention requirements |

An `is_deleted` flag is another option; it lacks deletion time. Consistently filter hidden rows and plan permanent retention cleanup. `DELETE` does not promise immediate disk-space return to the OS.

### 7.4 Bulk Operations and Batching

Use multi-row inserts, set-based updates, or bounded deletes. Choose batches for workload, transaction size, lock duration, statement/packet limits (`max_allowed_packet`), and recovery needs; no universal size fits. Design retries to avoid repeated discounts/increments after uncertain outcomes. MySQL `LOAD DATA` supports bulk loading; syntax is outside scope.

### 7.5 Parameterized Statements

Prepared/client context only:

```sql
UPDATE users SET name = ? WHERE id = ?;
```

Bind values separately from SQL syntax to prevent value-based SQL injection; avoid concatenating user input. `?` is a supported-context parameter marker, not a standalone literal or placeholder for identifiers. [Prepared statements](https://dev.mysql.com/doc/refman/8.4/en/sql-prepared-statements.html).

## 8. Quick Command Reference

Templates use replaceable names/expressions and `...`; adapt before execution. Join/batch/upsert forms below are MySQL-specific.

| Operation | Generic syntax | Consideration |
|---|---|---|
| Insert one | `INSERT INTO t (a, b) VALUES (x, y);` | Explicit correspondence |
| Insert selected columns | `INSERT INTO t (a) VALUES (x);` | Omitted-column rules |
| Insert multiple | `INSERT INTO t (a) VALUES (x), (y);` | Same tuple shape |
| Insert default | `INSERT INTO t (a) VALUES (DEFAULT);` | Not equivalent to `NULL` |
| Insert results | `INSERT INTO dest (a) SELECT a FROM src;` | Destination exists |
| Generated ID | `SELECT LAST_INSERT_ID();` | Same connection; first generated ID |
| Update | `UPDATE t SET a = x WHERE condition;` | Missing predicate targets all |
| Update multiple columns | `UPDATE t SET a = x, b = y WHERE condition;` | Assignment order matters |
| Existing-value update | `UPDATE t SET n = n + 1 WHERE condition;` | Avoid read/write gap |
| Conditional atomic update | `UPDATE t SET n = n - 1 WHERE id = x AND n > 0;` | Check changed count |
| Update join | `UPDATE t JOIN u ON condition SET t.a = x WHERE filter;` | Assignments identify targets |
| Batch update | `UPDATE t SET a = x WHERE condition ORDER BY id LIMIT n;` | Bounds matches |
| Delete | `DELETE FROM t WHERE condition;` | Destructive |
| Delete all | `DELETE FROM t;` | Unrestricted/destructive |
| Delete join | `DELETE t FROM t JOIN u ON condition WHERE filter;` | Only listed targets removed |
| Batch delete | `DELETE FROM t WHERE condition ORDER BY id LIMIT n;` | Single-table form |
| Ignore insertion errors | `INSERT IGNORE INTO t (a) VALUES (x);` | Inspect adjustments/skips |
| Upsert | `INSERT INTO t (a) VALUES (x) AS new ON DUPLICATE KEY UPDATE a = new.a;` | Requires unique conflict |
| Replace | `REPLACE INTO t (a) VALUES (x);` | Delete/insert semantics |
| Affected count | `SELECT ROW_COUNT();` | Immediately after statement |
| Statement diagnostics | `SHOW WARNINGS;` | Inspect immediately |

## References

- [MySQL 8.4 Reference Manual](https://dev.mysql.com/doc/refman/8.4/en/) and [Data Manipulation Statements](https://dev.mysql.com/doc/refman/8.4/en/sql-data-manipulation-statements.html).
- [INSERT](https://dev.mysql.com/doc/refman/8.4/en/insert.html) and [INSERT SELECT](https://dev.mysql.com/doc/refman/8.4/en/insert-select.html).
- [UPDATE](https://dev.mysql.com/doc/refman/8.4/en/update.html) and [DELETE](https://dev.mysql.com/doc/refman/8.4/en/delete.html).
- [INSERT ON DUPLICATE KEY UPDATE](https://dev.mysql.com/doc/refman/8.4/en/insert-on-duplicate.html) and [REPLACE](https://dev.mysql.com/doc/refman/8.4/en/replace.html).
- [Server SQL Modes](https://dev.mysql.com/doc/refman/8.4/en/sql-mode.html), [COMMIT and ROLLBACK](https://dev.mysql.com/doc/refman/8.4/en/commit.html), and [SHOW WARNINGS](https://dev.mysql.com/doc/refman/8.4/en/show-warnings.html).
- [Information functions](https://dev.mysql.com/doc/refman/8.4/en/information-functions.html) and [SQL_SAFE_UPDATES](https://dev.mysql.com/doc/refman/8.4/en/server-system-variables.html#sysvar_sql_safe_updates) — generated IDs, affected counts, and session protection.
- [CodeWithHarry SQL course](https://www.youtube.com/watch?v=yE6tIle64tU) — supplementary revision; technical behavior follows the official manual.
