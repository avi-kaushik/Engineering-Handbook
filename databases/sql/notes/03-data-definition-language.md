# SQL Data Definition Language (DDL)

## Table of Contents

- [1. Introduction to DDL](#1-introduction-to-ddl)
- [2. Database Management](#2-database-management)
- [3. Table Creation](#3-table-creation)
- [4. Inspecting Database Structures](#4-inspecting-database-structures)
- [5. Table Modification](#5-table-modification)
- [6. Renaming Tables](#6-renaming-tables)
- [7. Removing and Clearing Tables](#7-removing-and-clearing-tables)
- [8. Important DDL Behaviours](#8-important-ddl-behaviours)
- [9. Quick Command Reference](#9-quick-command-reference)
- [References](#references)

## 1. Introduction to DDL

**DDL** defines and changes schema objects such as databases, tables, and indexes. Common commands: `CREATE`, `ALTER`, `RENAME`, `DROP`, and `TRUNCATE`.

| Aspect | DDL | DML |
|---|---|---|
| Focus | Structures and their lifecycle | Stored records |
| Examples | `CREATE TABLE`, `ALTER TABLE` | `INSERT`, `UPDATE`, `DELETE` |

This **MySQL 8.4 LTS** reference also includes inspection/utility statements for convenience; these are not strictly DDL. See [Fundamentals](01-fundamentals.md) for command categories and [Data Types](02-data-types.md) for column types.

**Examples are independent unless labeled sequential.** Table examples assume `ecommerce` is selected and suitable privileges are available. Unless creating it, examples using `users` assume the §3.1 definition exists; creation/rename targets should be unused. Adjust prerequisites stated below; this document is not one executable migration.

## 2. Database Management

### 2.1 CREATE DATABASE

Creates a database; basic form: `CREATE DATABASE db_name;`. Optional defaults apply when subsequently creating objects without their own overrides:

```sql
CREATE DATABASE IF NOT EXISTS ecommerce
    DEFAULT CHARACTER SET = utf8mb4
    DEFAULT COLLATE = utf8mb4_0900_ai_ci;
```

`IF NOT EXISTS` avoids an existing-database error; it does not change that database's definition.

### 2.2 SHOW DATABASES

Lists accessible databases; visibility depends on privileges and server configuration:

```sql
SHOW DATABASES;
SHOW DATABASES LIKE 'ecommerce%';
```

### 2.3 USE

`USE` is a utility statement selecting the session's default database. Qualified names work independently of that default:

```sql
USE ecommerce;
SELECT DATABASE();
SELECT id FROM ecommerce.users;
```

### 2.4 ALTER DATABASE

Changes database defaults, not existing table/column encodings:

```sql
ALTER DATABASE ecommerce
    DEFAULT CHARACTER SET = utf8mb4
    DEFAULT COLLATE = utf8mb4_0900_as_cs;
```

This changes the default comparison policy; existing objects require separate changes. [Database defaults](https://dev.mysql.com/doc/refman/8.4/en/alter-database.html).

### 2.5 DROP DATABASE

**Destructive:** removes the database and its persistent objects/data; ordinary `ROLLBACK` cannot restore them. Confirm the target and a usable backup first.

```sql
DROP DATABASE IF EXISTS ecommerce;
```

`IF EXISTS` suppresses a missing-database error, not data loss. In MySQL, `SCHEMA` is synonymous with `DATABASE` for these `CREATE`, `ALTER`, and `DROP` statements. Session temporary tables survive database removal; database-specific grants also require separate cleanup. [DROP DATABASE](https://dev.mysql.com/doc/refman/8.4/en/drop-database.html).

## 3. Table Creation

### 3.1 CREATE TABLE

General form: `CREATE TABLE table_name (definitions) options;`. Each column has a name, type, and optional attributes:

```sql
CREATE TABLE users (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(150) NOT NULL,
    email VARCHAR(254) NOT NULL UNIQUE,
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
) ENGINE = InnoDB;
```

`AUTO_INCREMENT` supplies IDs; `PRIMARY KEY` identifies rows; `NOT NULL`, `UNIQUE`, and `DEFAULT` constrain or supply values. Definitions can be column-level, as above, or table-level, such as `PRIMARY KEY (id)`.

### 3.2 IF NOT EXISTS

`CREATE TABLE IF NOT EXISTS users (...);` skips an existing table without verifying its structure. It neither reconciles differences nor performs a schema migration. [CREATE TABLE](https://dev.mysql.com/doc/refman/8.4/en/create-table.html).

### 3.3 Column Definitions and Table Options

Attributes include nullability, defaults, constraints, and `AUTO_INCREMENT`; table options choose engine and character defaults:

```sql
CREATE TABLE products (
    id BIGINT UNSIGNED AUTO_INCREMENT,
    price DECIMAL(10, 2) NOT NULL DEFAULT 0.00,
    PRIMARY KEY (id)
) ENGINE = InnoDB DEFAULT CHARACTER SET = utf8mb4
    COLLATE = utf8mb4_0900_ai_ci;
```

### 3.4 CREATE TABLE LIKE

Creates an **empty** structural copy of a base table:

```sql
CREATE TABLE users_backup LIKE users;
```

Copies column attributes, indexes/primary keys, generated-column definitions, defaults including expressions, and `CHECK` constraints (with newly generated constraint names). Engine/character options are retained; foreign keys, `DATA DIRECTORY`, `INDEX DIRECTORY`, and `TEMPORARY` status are not. Triggers and records are not copied. Useful for staging tables, not a complete backup. [LIKE behavior](https://dev.mysql.com/doc/refman/8.4/en/create-table-like.html).

### 3.5 CREATE TABLE AS SELECT

Creates and populates columns derived from query results:

```sql
CREATE TABLE active_users AS
SELECT *
FROM users
WHERE is_active = TRUE;
```

**Not an exact clone:** result expressions determine names/types; types may change. Indexes, primary/foreign keys, and checks are not inherited automatically. `AUTO_INCREMENT` and generated-column status are lost. Directly selected columns can retain nullability, character settings, comments, and defaults, including expression defaults. Explicit definitions before `AS SELECT` can supply types, attributes, and keys. [SELECT-copy behavior](https://dev.mysql.com/doc/refman/8.4/en/create-table-select.html).

### 3.6 CREATE TABLE LIKE vs CREATE TABLE AS SELECT

For the forms above, without additional destination definitions:

| Property | `LIKE` | `AS SELECT` |
|---|---|---|
| Columns | Source definitions | Derived from results |
| Existing data | None | Matching query rows |
| Indexes / primary keys | Copied | Not inherited |
| Foreign keys | Omitted | Not inherited |
| Column attributes | Preserved | Selected attributes; exceptions above |
| Generated columns / checks | Preserved; check names regenerated | Generation/check definitions not inherited |
| Use | Empty staging structure | Materialized query snapshot |

### 3.7 Temporary Tables

Session-private scratch tables disappear at session end. The following pair is sequential:

```sql
CREATE TEMPORARY TABLE selected_users (id BIGINT UNSIGNED);
DROP TEMPORARY TABLE selected_users;
```

Sessions can reuse names; a temporary table hides a same-named permanent table in its session until dropped. Creation and explicit `DROP TEMPORARY TABLE` do not implicitly commit, but cannot themselves be rolled back. Other temporary-table DDL can commit (§8.1). [Temporary tables](https://dev.mysql.com/doc/refman/8.4/en/create-temporary-table.html).

## 4. Inspecting Database Structures

### 4.1 SHOW TABLES

Lists visible persistent tables and views; excludes session temporary tables. `FULL` adds object type:

| Command | Result |
|---|---|
| `SHOW TABLES;` | Objects in default database |
| `SHOW TABLES FROM ecommerce;` | Objects in specified database |
| `SHOW FULL TABLES FROM ecommerce;` | Names plus `BASE TABLE` / `VIEW` type |

### 4.2 DESCRIBE / DESC

`DESCRIBE users;` and `DESC users;` summarize columns:

| Output field | Meaning |
|---|---|
| `Field`, `Type` | Column name and type |
| `Null`, `Default` | Nullability and default |
| `Key` | Key summary, not complete index definitions |
| `Extra` | Attributes such as `auto_increment` |

### 4.3 SHOW COLUMNS

`SHOW COLUMNS FROM users;` provides equivalent column metadata; `SHOW FULL COLUMNS FROM users;` adds details including collation and comments.

### 4.4 SHOW CREATE TABLE

`SHOW CREATE TABLE users;` returns the current creation definition, including keys and options. Prefer it over column summaries when checking attributes before schema changes; output is reconstructed, not necessarily the original SQL text.

## 5. Table Modification

### 5.1 ALTER TABLE

`ALTER TABLE table_name alteration [, alteration ...];` adds, removes, or redefines columns, keys, and options. Existing data may be converted; costs and locking depend on the operation.

### 5.2 ADD COLUMN

Adds columns; separate examples:

```sql
ALTER TABLE users ADD COLUMN phone VARCHAR(20);
ALTER TABLE users ADD COLUMN login_count INT UNSIGNED NOT NULL DEFAULT 0;
```

For populated tables, assess existing-row values, defaults, and SQL mode before adding `NOT NULL`; do not assume every definition safely backfills.

### 5.3 DROP COLUMN

**Destructive:** removes the column and stored values. Assuming `phone` exists:

```sql
ALTER TABLE users DROP COLUMN phone;
```

Check dependencies; some associated index parts can be removed automatically, while other dependencies block the operation.

### 5.4 MODIFY COLUMN

Redefines a column without renaming it; here the default changes while nullability is preserved:

```sql
ALTER TABLE users MODIFY COLUMN is_active BOOLEAN NOT NULL DEFAULT FALSE;
```

Restate all intended attributes, including defaults, nullability, `UNSIGNED`, and comments; omitted attributes may disappear. Index attributes such as existing `PRIMARY KEY`/`UNIQUE` need not be restated. Type changes attempt conversion and can fail or lose information.

### 5.5 CHANGE COLUMN

Supplies old name, new name, and complete intended definition:

```sql
ALTER TABLE users CHANGE COLUMN name full_name VARCHAR(200) NOT NULL;
```

Using the same old/new name changes only the definition. Attribute-restatement rules match `MODIFY`.

### 5.6 RENAME COLUMN

Changes only the name, preserving the definition:

```sql
ALTER TABLE users RENAME COLUMN name TO full_name;
```

Update application queries and dependent views/programs. Generated-column and partition expressions may require explicit redefinition in the same alteration.

### 5.7 MODIFY vs CHANGE vs RENAME COLUMN

| Criterion | `MODIFY` | `CHANGE` | `RENAME COLUMN` |
|---|---|---|---|
| Rename | No | Yes | Yes |
| Redefine | Yes | Yes | No |
| Restate definition | Required | Required | Not supplied |
| Existing attributes | Restate intended attributes | Restate intended attributes | Preserved |
| Use | Definition change | Rename plus definition change | Name-only change |

### 5.8 Column Positioning

MySQL `FIRST`/`AFTER` change definition order, not result row ordering:

```sql
ALTER TABLE users ADD COLUMN external_id VARCHAR(40) FIRST;
ALTER TABLE users MODIFY COLUMN name VARCHAR(150) NOT NULL AFTER email;
```

Query row ordering still requires `ORDER BY`; select-list order controls result columns.

### 5.9 Multiple Alterations

Comma-separate compatible changes. Assuming `phone` exists, independently of earlier examples:

```sql
ALTER TABLE users
    ADD COLUMN last_login DATETIME,
    MODIFY COLUMN name VARCHAR(200) NOT NULL,
    DROP COLUMN phone;
```

Combining changes may reduce repeated rebuilds; it does not guarantee lower cost. [ALTER TABLE rules](https://dev.mysql.com/doc/refman/8.4/en/alter-table.html), [examples](https://dev.mysql.com/doc/refman/8.4/en/alter-table-examples.html).

## 6. Renaming Tables

### 6.1 RENAME TABLE

Renames one or multiple tables; examples are alternatives, with `orders` additionally required for the second:

```sql
RENAME TABLE users TO customers;
RENAME TABLE users TO customers, orders TO customer_orders;
```

Multiple renames execute left to right; target-name conflicts must be avoided.

### 6.2 ALTER TABLE RENAME

Single-table alternative, also usable for temporary tables (unlike `RENAME TABLE`):

```sql
ALTER TABLE users RENAME TO customers;
```

InnoDB maintains foreign key relationships and adjusts relevant constraint names; conflicts can fail the rename. Application queries, dependent views/stored programs, and table-specific privileges need review; grants do not migrate to the new name. [Rename behavior](https://dev.mysql.com/doc/refman/8.4/en/rename-table.html).

## 7. Removing and Clearing Tables

### 7.1 DROP TABLE

**Destructive:** removes definitions, records, indexes, and associated triggers. Independent examples:

```sql
DROP TABLE IF EXISTS users_backup;
DROP TABLE IF EXISTS active_users, selected_products;
```

`IF EXISTS` tolerates missing targets. Referencing foreign keys can block drops; resolve dependencies deliberately. Ordinary drops implicitly commit and cannot be user-rolled back; table-specific grants remain. [DROP TABLE](https://dev.mysql.com/doc/refman/8.4/en/drop-table.html).

### 7.2 TRUNCATE TABLE

**Destructive:** empties the table while retaining its definition:

```sql
TRUNCATE TABLE users;
```

Resets `AUTO_INCREMENT`, accepts no `WHERE`, and fires no `DELETE` triggers. With foreign key checks enabled, InnoDB rejects truncation when other tables reference it, even if empty; self-references are permitted. It implicitly commits and cannot be manually rolled back. Performance depends on context. [TRUNCATE TABLE](https://dev.mysql.com/doc/refman/8.4/en/truncate-table.html).

### 7.3 DROP vs TRUNCATE vs DELETE

Ordinary InnoDB tables, foreign key checks enabled:

| Criterion | `DROP TABLE` | `TRUNCATE TABLE` | `DELETE` |
|---|---|---|---|
| Classification | DDL | DDL | DML |
| Records removed | All | All | Matching rows, or all |
| Definition removed | Yes | No | No |
| `WHERE` support | No | No | Yes |
| `AUTO_INCREMENT` | Object removed | Reset to start | Normally not reset in InnoDB |
| User rollback | No | No | Yes, in an uncommitted transaction |
| Implicit commit | Yes | Yes | No; autocommit may still commit |
| `DELETE` triggers | Not fired; triggers dropped | Not fired; triggers retained | Fired for directly deleted rows |
| Foreign keys | Referenced parent drop blocked | Other-table references block | Enforced; configured actions apply |
| Use | Remove object | Empty/reset table | Selective or transactional deletion |

Rollback for `DELETE` requires a transactional engine and an uncommitted transaction. `DROP TEMPORARY TABLE` avoids implicit commit but remains non-rollbackable; `TRUNCATE` has no equivalent temporary-table exception. Detailed `DELETE` usage belongs in the subsequent DML note.

## 8. Important DDL Behaviours

### 8.1 Implicit Commits

Many MySQL DDL statements end an active transaction **before execution**, usually committing afterward too: the statement runs in its own transaction boundary. A later failure does not undo preceding committed DML.

Sequential illustration; assumes row `id = 1` exists and `ddl_demo` does not:

```sql
START TRANSACTION;
UPDATE users SET name = 'Asha' WHERE id = 1;
CREATE TABLE ddl_demo (id INT); -- Commits the preceding UPDATE
ROLLBACK;                     -- Undoes neither the UPDATE nor CREATE
```

`CREATE TEMPORARY TABLE` and `DROP TEMPORARY TABLE` neither commit nor roll back their structural changes; temporary-table `ALTER TABLE` and `TRUNCATE TABLE` still commit. [Implicit commits](https://dev.mysql.com/doc/refman/8.4/en/implicit-commit.html).

### 8.2 Atomic DDL

Supported MySQL 8.4 DDL succeeds or rolls back as one operation, including on server failure, preventing partially applied changes. Table DDL requires engine support; InnoDB supports atomic DDL, subject to operation-specific limitations.

**Atomic DDL is not transactional DDL:** it does not let users group successful schema changes with DML and undo everything using `ROLLBACK`. [Atomic DDL support](https://dev.mysql.com/doc/refman/8.4/en/atomic-ddl.html).

### 8.3 Dependency Considerations

Check foreign keys, constraints, indexes, views, generated columns, stored programs, application code, and grants. Handling varies: an operation may update metadata, remove a dependent structure, reject the change, or leave references requiring manual repair.

### 8.4 Schema Modification Safety

Recommended engineering practices:

- Inspect `SHOW CREATE TABLE`; validate existing values before narrowing/converting types.
- Back up destructive targets and plan a tested recovery path.
- Test migrations outside production; assess table size, locking, duration, and conversion failures.
- Preserve application compatibility; version-control migrations and their deployment order.

`ALTER TABLE` execution costs vary: even a concise statement may rebuild data or wait for locks.

## 9. Quick Command Reference

Generic templates: replace names, definitions, options, and `...`; brackets denote optional syntax, not literal SQL.

| Operation | Syntax | Consideration |
|---|---|---|
| Create database | `CREATE DATABASE [IF NOT EXISTS] db;` | Does not reconcile existing defaults |
| List databases | `SHOW DATABASES;` | Privilege-dependent visibility |
| Select database | `USE db;` | Current session only |
| Modify database defaults | `ALTER DATABASE db CHARACTER SET charset COLLATE collation;` | No existing-column conversion |
| Drop database | `DROP DATABASE [IF EXISTS] db;` | Destructive |
| Create table | `CREATE TABLE t (definitions) options;` | Column/table definitions |
| List tables | `SHOW [FULL] TABLES FROM db;` | Includes views; excludes temporary tables |
| Inspect columns | `DESCRIBE t;` / `SHOW COLUMNS FROM t;` | Summary metadata |
| Retrieve creation definition | `SHOW CREATE TABLE t;` | Inspect before redefining |
| Add column | `ALTER TABLE t ADD COLUMN c definition;` | Check defaults/existing rows |
| Drop column | `ALTER TABLE t DROP COLUMN c;` | Destructive |
| Modify column | `ALTER TABLE t MODIFY COLUMN c definition;` | Restate attributes |
| Rename column | `ALTER TABLE t RENAME COLUMN old_name TO new_name;` | Definition preserved |
| Rename and redefine column | `ALTER TABLE t CHANGE COLUMN old_name new_name definition;` | Restate attributes |
| Rename table | `RENAME TABLE t TO new_name;` | Review dependencies/grants |
| Clear table | `TRUNCATE TABLE t;` | All rows; resets counter |
| Drop table | `DROP TABLE [IF EXISTS] t;` | Definition and records removed |
| Copy structure | `CREATE TABLE copy_t LIKE t;` | Empty; foreign keys omitted |
| Create from results | `CREATE TABLE copy_t AS SELECT ...;` | Not a structural clone |
| Create temporary table | `CREATE TEMPORARY TABLE t (definitions);` | Session-scoped |

## References

- [MySQL 8.4 Reference Manual](https://dev.mysql.com/doc/refman/8.4/en/) and [Data Definition Statements](https://dev.mysql.com/doc/refman/8.4/en/sql-data-definition-statements.html).
- [CREATE DATABASE](https://dev.mysql.com/doc/refman/8.4/en/create-database.html), [SHOW DATABASES](https://dev.mysql.com/doc/refman/8.4/en/show-databases.html), and [USE](https://dev.mysql.com/doc/refman/8.4/en/use.html).
- [CREATE TABLE](https://dev.mysql.com/doc/refman/8.4/en/create-table.html) and [ALTER TABLE](https://dev.mysql.com/doc/refman/8.4/en/alter-table.html) — syntax and structural changes.
- [SHOW TABLES](https://dev.mysql.com/doc/refman/8.4/en/show-tables.html), [SHOW COLUMNS](https://dev.mysql.com/doc/refman/8.4/en/show-columns.html), and [SHOW CREATE TABLE](https://dev.mysql.com/doc/refman/8.4/en/show-create-table.html).
- [RENAME TABLE](https://dev.mysql.com/doc/refman/8.4/en/rename-table.html), [TRUNCATE TABLE](https://dev.mysql.com/doc/refman/8.4/en/truncate-table.html), and [DELETE](https://dev.mysql.com/doc/refman/8.4/en/delete.html).
- [Statements That Cause an Implicit Commit](https://dev.mysql.com/doc/refman/8.4/en/implicit-commit.html) and [Atomic Data Definition Statement Support](https://dev.mysql.com/doc/refman/8.4/en/atomic-ddl.html).
- [CodeWithHarry SQL course](https://www.youtube.com/watch?v=yE6tIle64tU) — supplementary revision source; MySQL-specific details follow the official manual.
