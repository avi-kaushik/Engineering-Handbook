# SQL Fundamentals

## Table of Contents

- [1. Database Fundamentals](#1-database-fundamentals)
- [2. Introduction to SQL](#2-introduction-to-sql)
- [3. Relational Database Terminology](#3-relational-database-terminology)
- [4. SQL Command Categories](#4-sql-command-categories)
- [5. SQL Syntax and Conventions](#5-sql-syntax-and-conventions)
- [References](#references)

## 1. Database Fundamentals

### 1.1 Database

A **database** is an organized collection of related data for storage, retrieval, and modification.

### 1.2 Database Management System (DBMS)

A **DBMS** is software managing databases and access by applications/users.

- Core responsibilities: data storage and retrieval, access control, integrity enforcement, concurrency management, and backup/recovery.
- Examples: MySQL, PostgreSQL, MongoDB, and Redis; capabilities vary by system.

### 1.3 Relational Database Management System (RDBMS)

An **RDBMS** uses the relational model: tables of rows and columns. Keys connect tables; constraints enforce data integrity.

Examples: MySQL, PostgreSQL, SQLite, SQL Server, and Oracle Database.

### 1.4 DBMS vs RDBMS

**RDBMS is a category of DBMS.**

| Aspect | DBMS | RDBMS |
|---|---|---|
| Scope | General database management software | DBMS using the relational model |
| Data model | Relational, document, graph, key-value, etc. | Relations represented as tables |
| Relationships/integrity | Mechanisms depend on the system | Typically keys and relational constraints |

Non-relational systems can also support relationships, validation, transactions, and concurrent access.

## 2. Introduction to SQL

### 2.1 Structured Query Language (SQL)

**SQL** is a language for defining, querying, and manipulating relational data. It also supports access control and transaction management.

### 2.2 Declarative Nature of SQL

SQL queries specify **what result is required**; the database chooses **how to retrieve it**. The query optimizer selects an execution plan.

Assuming `users` contains a `user_name` column:

```sql
SELECT user_name FROM users;
```

### 2.3 SQL vs MySQL

| Aspect | SQL | MySQL |
|---|---|---|
| What it is | Query language | RDBMS software |
| Role | Express database operations | Store/manage data and execute SQL |

### 2.4 SQL Standards and Dialects

ISO/IEC standardizes SQL. MySQL, PostgreSQL, SQLite, SQL Server, and Oracle Database implement dialects with differing features, syntax, and extensions; check vendor behavior for portability.

**MySQL 8.4 LTS is this series' reference dialect.**

## 3. Relational Database Terminology

### 3.1 Table, Row, and Column

Example `users` table:

| user_id | user_name | age |
|---|---|---|
| 1 | Asha | 28 |
| 2 | Ravi | 31 |

- **Table / relation:** collection of records, here `users`.
- **Row / tuple:** one record, e.g., `(1, Asha, 28)`.
- **Column / attribute:** one named property, e.g., `age`.

SQL tables are not strictly mathematical relations: relations contain unique tuples; SQL tables permit duplicate rows and `NULL`. Neither guarantees row order; use `ORDER BY` for ordered results.

### 3.2 Schema and Domain

- **Database schema:** structural definition of database objects, relationships, and constraints.
- **Relation schema:** relation name and attributes with their domains, e.g., `users(user_id, user_name, age)`.
- **Domain:** permitted values for an attribute, determined by its type and applicable rules.

In MySQL, **schema** also means **database**: `CREATE SCHEMA` and `CREATE DATABASE` are synonyms. [MySQL glossary](https://dev.mysql.com/doc/refman/8.4/en/glossary.html#glos_schema).

### 3.3 Degree and Cardinality

For `users` above:

| Term | Meaning | Value |
|---|---|---|
| Degree | Number of attributes (columns) | 3 |
| Cardinality | Number of tuples (rows) | 2 |

**Relation cardinality** counts rows; **relationship cardinality** describes permitted associations between entities.

### 3.4 Keys and Relationships

- **Primary key:** selected column(s) uniquely identifying each row; values must be unique and non-`NULL`.
- **Foreign key:** column(s) referencing a key in the same or another table, enforcing referential integrity.
- **One-to-one:** each entity relates to at most one on the other side, e.g., user/profile.
- **One-to-many:** one user can have many orders; each order belongs to one user.
- **Many-to-many:** orders contain many products; products occur in many orders, typically through a linking table.

## 4. SQL Command Categories

This common **educational classification** is not universal: [MySQL documentation](https://dev.mysql.com/doc/refman/8.4/en/sql-data-manipulation-statements.html) classifies `SELECT` under DML instead of separate DQL.

| Category | Purpose | Common commands |
|---|---|---|
| DDL | Define/change database structures | `CREATE`, `ALTER`, `DROP`, `TRUNCATE` |
| DML | Modify data | `INSERT`, `UPDATE`, `DELETE` |
| DQL | Retrieve data | `SELECT` |
| DCL | Control access | `GRANT`, `REVOKE` |
| TCL | Control transactions | `START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT` |

### 4.1 Data Definition Language (DDL)

Defines or changes database objects. With a database selected and no existing `users` table:

```sql
CREATE TABLE users (user_id INT PRIMARY KEY, user_name VARCHAR(100), age INT);
```

Subsequent examples assume this structure and appropriate privileges.

### 4.2 Data Manipulation Language (DML)

Inserts, updates, or deletes rows. Assuming `user_id = 1` is unused:

```sql
INSERT INTO users (user_id, user_name, age) VALUES (1, 'Asha', 28);
```

### 4.3 Data Query Language (DQL)

Retrieves data without changing the stored rows:

```sql
SELECT user_id, user_name FROM users;
```

### 4.4 Data Control Language (DCL)

Grants/revokes permissions. Requires `app_db.users`, an existing account, and grant authority:

```sql
GRANT SELECT ON app_db.users TO 'reader'@'localhost';
```

### 4.5 Transaction Control Language (TCL)

Controls transaction boundaries and savepoints. Assuming InnoDB and row `1` exists:

```sql
START TRANSACTION;
UPDATE users SET age = 29 WHERE user_id = 1;
COMMIT;
```

`ROLLBACK` discards uncommitted changes instead. Many MySQL DDL statements, including `TRUNCATE`, implicitly commit and cannot be rolled back. [Transaction rules](https://dev.mysql.com/doc/refman/8.4/en/implicit-commit.html).

## 5. SQL Syntax and Conventions

### 5.1 Statements and Clauses

A **statement** is a complete SQL instruction; **clauses** are its functional parts:

```sql
SELECT user_id, user_name
FROM users
WHERE age >= 18
ORDER BY user_name;
```

Clauses specify columns (`SELECT`), source (`FROM`), condition (`WHERE`), and ordering (`ORDER BY`).

### 5.2 Keywords and Identifiers

- **Keywords** have SQL meaning, e.g., `SELECT` and `FROM`.
- **Reserved keywords** generally require quoting when used as identifiers; avoid such names.
- **Identifiers** name objects such as tables and columns.
- Portable naming convention: start with a letter; use letters, digits, and underscores. MySQL permits additional forms, including some digit-leading names. Spaces generally require quoting.

### 5.3 Literals and Quoting

| Form | Meaning |
|---|---|
| `'Asha'`, `'O''Brien'` | String literals; double an embedded apostrophe |
| `28`, `19.95` | Numeric literals, unquoted |
| `"user_name"` | Standard SQL quoted identifier |
| `` `user_name` `` | MySQL quoted identifier |

MySQL normally accepts double-quoted strings; `ANSI_QUOTES` makes double quotes delimit identifiers instead. Use single quotes for strings in either mode. [Quoting rules](https://dev.mysql.com/doc/refman/8.4/en/identifiers.html).

Use `;` to terminate statements in SQL scripts and the MySQL command-line client; APIs may accept a single statement without it.

### 5.4 Case Sensitivity

- SQL keywords are case-insensitive: `SELECT` and `select` are equivalent.
- MySQL database/table name sensitivity depends on OS/filesystem and `lower_case_table_names`; use consistent lowercase spelling. Column names are case-insensitive. [Identifier case rules](https://dev.mysql.com/doc/refman/8.4/en/identifier-case-sensitivity.html).
- Character string comparisons depend on collation, including case sensitivity. Binary strings compare bytes. [String comparison rules](https://dev.mysql.com/doc/refman/8.4/en/case-sensitivity.html).

### 5.5 Comments

```sql
-- Standard single-line comment
/* Standard block comment;
   can span multiple lines */
# MySQL-specific single-line comment
```

MySQL requires whitespace/control characters immediately after `--`; use `-- ` with a space. [Comment syntax](https://dev.mysql.com/doc/refman/8.4/en/comments.html).

### 5.6 Naming and Formatting Conventions

Recommended for this series, rather than mandatory SQL syntax:

- Uppercase keywords; lowercase `snake_case` identifiers.
- Meaningful table/column names, e.g., `users`, `user_id`.
- Single quotes for strings; consistent indentation for continued lines.
- Put major clauses on separate lines in multi-clause queries, as in §5.1.

## References

- [MySQL 8.4 Reference Manual](https://dev.mysql.com/doc/refman/8.4/en/) — primary technical reference; relevant sections linked above.
- [MySQL standards compliance](https://dev.mysql.com/doc/refman/8.4/en/compatibility.html), [string literals](https://dev.mysql.com/doc/refman/8.4/en/string-literals.html), and [transaction control](https://dev.mysql.com/doc/refman/8.4/en/commit.html).
- [CodeWithHarry SQL course](https://www.youtube.com/watch?v=yE6tIle64tU) — supplementary course reference.
- [Accompanying written course material](https://www.codewithharry.com/blogpost/the-ultimate-sql-course) — supplementary revision material.
