# SQL Data Types

## Table of Contents

- [1. Introduction to Data Types](#1-introduction-to-data-types)
- [2. Numeric Data Types](#2-numeric-data-types)
- [3. String Data Types](#3-string-data-types)
- [4. Date and Time Data Types](#4-date-and-time-data-types)
- [5. Boolean Data Type](#5-boolean-data-type)
- [6. Binary Data Types](#6-binary-data-types)
- [7. Specialized Data Types](#7-specialized-data-types)
- [8. NULL Values](#8-null-values)
- [9. Type Conversion](#9-type-conversion)
- [10. Data Type Selection Reference](#10-data-type-selection-reference)
- [References](#references)

## 1. Introduction to Data Types

### 1.1 What Are Data Types?

A **data type** defines a column's permitted values, representation, storage requirements, and supported operations. This note uses **MySQL 8.4 LTS**; storage figures describe type payloads, excluding row/index overhead and engine-specific differences.

Examples labeled **column fragments** belong inside `CREATE TABLE` definitions; standalone `SELECT` examples require no tables unless stated.

### 1.2 Importance of Choosing the Right Data Type

- **Integrity/accuracy:** represent valid values and required precision.
- **Storage/performance:** appropriately sized columns reduce data and index size; matching types avoids costly conversions.
- **Application fit:** account for growth, encoding, ranges, formatting, and portability.

## 2. Numeric Data Types

### 2.1 Integer Types

Exact whole numbers; signed by default. [Verified ranges](https://dev.mysql.com/doc/refman/8.4/en/integer-types.html):

| Type | Bytes | Signed range | Unsigned range | Typical use |
|---|---|---|---|---|
| `TINYINT` | 1 | -128–127 | 0–255 | Small counters |
| `SMALLINT` | 2 | -32,768–32,767 | 0–65,535 | Bounded quantities |
| `MEDIUMINT` | 3 | -8,388,608–8,388,607 | 0–16,777,215 | Medium counters |
| `INT` / `INTEGER` | 4 | -2,147,483,648–2,147,483,647 | 0–4,294,967,295 | General IDs |
| `BIGINT` | 8 | -2^63–(2^63 - 1) | 0–(2^64 - 1) | Large IDs/counters |

Integer display width, e.g., `INT(11)`, changes neither capacity nor storage; it is deprecated. Prefer `INT`.

### 2.2 Fixed-Point Types

`DECIMAL(M, D)` / `NUMERIC(M, D)` store exact decimal values: **precision** `M` counts all digits; **scale** `D` counts fractional digits. MySQL permits `1 <= M <= 65`, `0 <= D <= 30`, and `D <= M`.

Column fragment:

```sql
price DECIMAL(10, 2)
```

Eight integer digits (`10 - 2`) plus two fractional digits: -99,999,999.99–99,999,999.99. Suitable for money; excess fractional precision still requires rounding. Packed storage depends on precision/scale: nine digits per four bytes, with integer/fractional groups counted separately; this example uses five bytes. [DECIMAL reference](https://dev.mysql.com/doc/refman/8.4/en/precision-math-decimal-characteristics.html).

### 2.3 Floating-Point Types

`FLOAT` and `DOUBLE` represent approximate binary numbers; rounding affects arithmetic and equality. Prefer them for measurements/scientific values with acceptable error.

```sql
SELECT CAST('0.1' AS DOUBLE) + CAST('0.2' AS DOUBLE)
       = CAST('0.3' AS DOUBLE) AS equal_values; -- Typically 0
```

Decimal fractions may lack exact binary representations; avoid floating-point for exact financial calculations. Plain `0.1 + 0.2` uses exact decimal literals in MySQL, so it does not demonstrate this issue.

### 2.4 Signed and Unsigned Types

Signed integers allow negative values; `UNSIGNED` trades the negative range for a larger nonnegative range without increasing storage. Column fragment for nonnegative inventory:

```sql
quantity INT UNSIGNED
```

Overflow does not reliably wrap: assignments may error or clip with warnings. Unsigned subtraction normally produces an unsigned result; negative results can error unless `NO_UNSIGNED_SUBTRACTION` applies. `UNSIGNED` on `DECIMAL`, `FLOAT`, and `DOUBLE` is deprecated. [Numeric attributes](https://dev.mysql.com/doc/refman/8.4/en/numeric-type-syntax.html).

### 2.5 DECIMAL vs FLOAT vs DOUBLE

| Criterion | `DECIMAL` | `FLOAT` | `DOUBLE` |
|---|---|---|---|
| Representation/accuracy | Exact decimal | Approximate binary | Approximate binary |
| Precision | Up to 65 decimal digits | About 7 significant digits | About 15–16 significant digits |
| Storage | Depends on `M`, `D` | 4 bytes | 8 bytes |
| Typical use | Prices, balances | Measurements | Scientific/statistical values |
| Exact financial calculations | Suitable; choose scale | Generally unsuitable | Generally unsuitable |

[Floating-point types](https://dev.mysql.com/doc/refman/8.4/en/floating-point-types.html); precision is significant digits, not guaranteed decimal places.

## 3. String Data Types

### 3.1 CHAR

`CHAR(M)` is fixed-length, with `0 <= M <= 255` **characters**. Values are space-padded; trailing spaces are normally removed on retrieval. The deprecated `PAD_CHAR_TO_FULL_LENGTH` mode changes retrieval behavior. Useful for fixed-format codes.

### 3.2 VARCHAR

`VARCHAR(M)` stores variable-length character strings using actual encoded bytes plus a one-byte prefix when the maximum byte length is at most 255, otherwise two bytes. Although declared `M` can reach 65,535, the effective limit shares a **65,535-byte row budget** with other columns/overhead; encoding and engine limits reduce it. `utf8mb4` can require four bytes per character. [CHAR/VARCHAR rules](https://dev.mysql.com/doc/refman/8.4/en/char.html).

### 3.3 TEXT Types

| Type | Maximum bytes | Prefix bytes | Typical use |
|---|---|---|---|
| `TINYTEXT` | 255 | 1 | Short notes |
| `TEXT` | 65,535 | 2 | Articles |
| `MEDIUMTEXT` | 16,777,215 | 3 | Large documents |
| `LONGTEXT` | 4,294,967,295 | 4 | Very large text |

Capacities are byte ceilings, not character counts. Packet limits (`max_allowed_packet`), memory, and operational constraints reduce practical sizes.

### 3.4 CHAR vs VARCHAR

| Criterion | `CHAR` | `VARCHAR` |
|---|---|---|
| Length | Fixed character count | Variable, bounded by `M` |
| Storage | Encoding/row-format dependent | Actual bytes + prefix |
| Padding | Spaces | None |
| Trailing spaces on retrieval | Normally stripped | Preserved |
| Use | Fixed-format codes | Names, emails |

Comparison of trailing spaces depends on the collation's `PAD SPACE`/`NO PAD` attribute. `CHAR` is not universally faster.

### 3.5 VARCHAR vs TEXT

| Criterion | `VARCHAR` | `TEXT` family |
|---|---|---|
| Capacity | Declared character bound; row-limited | Type-specific byte ceiling |
| Storage | Actual bytes + 1–2-byte prefix | Actual bytes + 1–4-byte prefix; placement engine-dependent |
| Ordinary indexes | Full or prefix, within key limits | Prefix required; separate `FULLTEXT` support exists |
| Defaults | Literal or expression | Expression syntax, e.g., `DEFAULT ('')` |
| Use | Bounded fields | Long content |

MySQL 8.4 supports expression defaults for `TEXT`/`BLOB`; a blanket “no defaults” rule is outdated. [Default rules](https://dev.mysql.com/doc/refman/8.4/en/data-type-defaults.html).

### 3.6 Character Sets and Collations

A **character set** defines available characters; its **encoding** maps them to bytes. A **collation** defines comparison/sorting rules, including case sensitivity. `utf8mb4` supports full Unicode through one-to-four-byte UTF-8 encoding.

```sql
SELECT LENGTH(_utf8mb4'é'), CHAR_LENGTH(_utf8mb4'é'); -- 2 bytes, 1 character
```

[Character sets and collations](https://dev.mysql.com/doc/refman/8.4/en/charset.html).

## 4. Date and Time Data Types

### 4.1 DATE

Calendar dates: `YYYY-MM-DD`, `1000-01-01`–`9999-12-31`; three bytes. Use for birth dates or business dates.

### 4.2 TIME

Clock time or signed elapsed duration: `[-]hhh:mm:ss[.fraction]`; whole-second range -838:59:59–838:59:59. Three bytes plus fractional storage. Time-of-day values need an application/domain restriction to less than 24 hours. [TIME reference](https://dev.mysql.com/doc/refman/8.4/en/time.html).

### 4.3 DATETIME

Calendar date/time: `YYYY-MM-DD hh:mm:ss[.fraction]`; whole-second range `1000-01-01 00:00:00`–`9999-12-31 23:59:59`. Five bytes plus fractional storage. No automatic session time zone conversion; useful for civil appointments or application-managed UTC values. It does not inherently store UTC.

### 4.4 TIMESTAMP

Same display format; whole-second UTC range `1970-01-01 00:00:01`–`2038-01-19 03:14:07`. Four bytes plus fractional storage. MySQL converts session-local input to UTC for storage and back to the session time zone on retrieval; it does not retain a zone identifier. Useful for event instants within its **2038 limit**.

`TIME`, `DATETIME`, and `TIMESTAMP` accept `(fsp)` from 0–6 (default 0). Extra storage: 0 bytes for `fsp=0`, 1 for 1–2, 2 for 3–4, 3 for 5–6. The manual documents fractional upper endpoints `.499999` for `DATETIME`/`TIMESTAMP`. [Temporal ranges](https://dev.mysql.com/doc/refman/8.4/en/datetime.html).

### 4.5 YEAR

Use `YEAR`: one byte; `1901`–`2155` and `0000`. Suitable for standalone model/publication years within range; use four-digit inputs, avoiding deprecated `YEAR(4)` syntax. [YEAR reference](https://dev.mysql.com/doc/refman/8.4/en/year.html).

### 4.6 DATETIME vs TIMESTAMP

| Criterion | `DATETIME` | `TIMESTAMP` |
|---|---|---|
| Range | Years 1000–9999 | 1970–2038, endpoints above |
| Base storage | 5 bytes | 4 bytes |
| Session zone conversion | No | Yes, through UTC |
| Fractional seconds | 0–6 digits | 0–6 digits |
| Automatic initialization | Explicit default supported | Explicit default supported |
| Automatic updates | Explicit clause supported | Explicit clause supported |
| Use | Civil dates; wider-range instants by convention | Range-bounded instants |

Column fragments; either type supports both clauses:

```sql
created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
```

Auto-update normally runs when another column's value changes. Prefer explicit definitions over legacy implicit timestamp behavior. [Automatic timestamp rules](https://dev.mysql.com/doc/refman/8.4/en/timestamp-initialization.html).

## 5. Boolean Data Type

MySQL `BOOLEAN`/`BOOL` are synonyms for `TINYINT(1)` (one byte), not a dedicated logical storage type. `TRUE`/`FALSE` mean `1`/`0`; zero is false and nonzero numbers are true in conditions. The `(1)` does not restrict values to 0/1; `= TRUE` tests equality to 1, not general truthiness.

Strict boolean column fragment:

```sql
is_active BOOLEAN NOT NULL CHECK (is_active IN (0, 1))
```

## 6. Binary Data Types

### 6.1 BINARY

`BINARY(M)` stores exactly `M` bytes (`0–255`), right-padding with `0x00`; padding survives retrieval and comparison. Useful for fixed-size digests or 16-byte UUIDs.

### 6.2 VARBINARY

`VARBINARY(M)` stores up to `M` bytes without padding, plus a one/two-byte prefix. Shares row-size limits; useful for variable binary tokens. [Binary string rules](https://dev.mysql.com/doc/refman/8.4/en/binary-varbinary.html).

### 6.3 BLOB Types

| Type | Maximum bytes | Prefix bytes |
|---|---|---|
| `TINYBLOB` | 255 | 1 |
| `BLOB` | 65,535 | 2 |
| `MEDIUMBLOB` | 16,777,215 | 3 |
| `LONGBLOB` | 4,294,967,295 | 4 |

Actual storage is payload plus prefix; the practical limits noted for `TEXT` apply.

### 6.4 Binary vs Character Data Types

`BINARY`/`CHAR`, `VARBINARY`/`VARCHAR`, and `BLOB`/`TEXT` pair byte strings with character strings. Binary strings compare byte values, including trailing bytes; character strings follow collations. A character `_bin` collation still operates on encoded characters, not arbitrary bytes.

## 7. Specialized Data Types

### 7.1 ENUM

One predefined label, internally a numeric ordinal starting at 1; sorting follows declaration order. Compact (one/two bytes) and domain-enforcing, but changing labels requires schema evolution. Good for stable statuses; avoid frequently changing lists and numeric-looking labels. Invalid values error in strict mode; permissive handling can store the special empty-string value with ordinal 0. [ENUM reference](https://dev.mysql.com/doc/refman/8.4/en/enum.html).

Column fragment:

```sql
order_status ENUM('pending', 'paid', 'shipped')
```

### 7.2 SET

`SET('email', 'sms')` permits zero or more selected members, represented as bits; maximum 64 members, using 1–8 bytes. Compact for stable flags, but membership changes and relational querying are awkward; prefer normalized linking rows for evolving multi-value relationships. [SET reference](https://dev.mysql.com/doc/refman/8.4/en/set.html).

### 7.3 JSON

Native `JSON` validates document syntax and stores an optimized binary representation. Useful for optional metadata; validation does not enforce an application's business schema. Prefer relational columns for stable, constrained, frequently queried fields; JSON increases portability and query complexity concerns. [JSON reference](https://dev.mysql.com/doc/refman/8.4/en/json.html).

Column fragment:

```sql
metadata JSON
```

### 7.4 ENUM vs VARCHAR

| Criterion | `ENUM` | `VARCHAR` |
|---|---|---|
| Integrity | Declared labels, mode caveats | Additional validation needed |
| Flexibility/evolution | Schema-bound list | New values within existing bound |
| Storage | 1–2-byte ordinal | Encoded bytes + prefix |
| Ordering | Declaration order | Collation order |
| Use | Stable small domains | Flexible labels; portable schemas |

## 8. NULL Values

### 8.1 Meaning of NULL

`NULL` marks missing, unknown, or inapplicable information; it is **not a data type**. Nullable columns permit it; `NOT NULL` forbids it.

### 8.2 NULL vs Zero vs Empty String

| Value | Meaning |
|---|---|
| `NULL` | Missing/unknown information |
| `0` | Known numeric zero |
| `FALSE` | Logical false; MySQL numeric 0 |
| `''` | Known zero-length string |

These are not interchangeable domain meanings, even where MySQL aliases or coerces values.

### 8.3 NULL Comparisons

Assuming an existing `users.email` column:

```sql
SELECT email FROM users WHERE email IS NULL;
SELECT email FROM users WHERE email IS NOT NULL;
SELECT NULL = NULL, NULL != NULL, NULL <=> NULL; -- NULL, NULL, 1
```

Ordinary equality/inequality with `NULL` produces unknown, not a missing-value test. MySQL's NULL-safe `<=>` returns 1 for two `NULL`s, 0 for exactly one, otherwise equality. [Comparison operators](https://dev.mysql.com/doc/refman/8.4/en/comparison-operators.html).

### 8.4 Three-Valued Logic

SQL predicates can be **TRUE**, **FALSE**, or **UNKNOWN**. Comparisons involving `NULL` commonly yield UNKNOWN; `WHERE` retains only TRUE, excluding both FALSE and UNKNOWN. [NULL behavior](https://dev.mysql.com/doc/refman/8.4/en/working-with-null.html).

## 9. Type Conversion

### 9.1 Implicit Type Conversion

MySQL converts operands automatically according to context, sometimes unexpectedly:

```sql
SELECT '12cats' = 12; -- 1, with a conversion warning
```

String/numeric comparisons can lose information and prevent indexed string lookups. Match operand types instead of relying on coercion. [Conversion rules](https://dev.mysql.com/doc/refman/8.4/en/type-conversion.html).

### 9.2 Explicit Type Conversion

`CAST()` and `CONVERT()` express the intended target; `SIGNED` is MySQL's signed integer cast target:

```sql
SELECT CAST('42' AS SIGNED);
SELECT CAST('19.95' AS DECIMAL(10, 2));
SELECT CONVERT(42, CHAR);
```

Explicit conversion still obeys target ranges and rounding rules. [Cast functions](https://dev.mysql.com/doc/refman/8.4/en/cast-functions.html).

### 9.3 Invalid Values and SQL Modes

Strict mode generally rejects invalid/out-of-range assignments; non-strict handling may clip numbers, truncate strings, or coerce invalid values with warnings. Excess decimal scale can round even in strict mode. Behavior also depends on statement, engine, and `IGNORE`; plain `SELECT` conversion warnings can persist under strict mode. Inspect warnings rather than assuming successful execution preserved the input. [Overflow handling](https://dev.mysql.com/doc/refman/8.4/en/out-of-range-and-overflow.html).

## 10. Data Type Selection Reference

Illustrative choices, not universal schema rules: size for requirements, anticipated growth, encoding, precision, supported ranges, and portability.

| Use case | Suggested type | Consideration |
|---|---|---|
| User ID | `INT UNSIGNED` / `BIGINT UNSIGNED` | Growth and application integer support |
| Full name | `VARCHAR(200)` | Unicode; choose a justified bound |
| Email address | `VARCHAR(254)` | Validation/collation policy separate |
| Phone number | `VARCHAR(32)` | Preserve `+`, zeros, formatting; size for extensions |
| Password hash | `VARCHAR(255)` | Encoded password-hash string; size for algorithm |
| Product price | `DECIMAL(10, 2)` | Adjust scale/range for currencies and calculations |
| Product quantity | `INT UNSIGNED` | Nonnegative whole stock; fractional stock needs decimal |
| Country code | `CHAR(2)` | For ISO alpha-2 codes; validate domain |
| Boolean status | `BOOLEAN` + constraint | Enforce 0/1; choose nullability |
| Date of birth | `DATE` | No time component |
| Creation timestamp | `TIMESTAMP` / `DATETIME` | Zone policy, 2038 limit; explicit default |
| Modification timestamp | `TIMESTAMP` / `DATETIME` | Same policy; explicit auto-update clause |
| Article content | `TEXT` / `MEDIUMTEXT` | Encoded byte capacity |
| Order status | `ENUM` / `VARCHAR(32)` | Stable list vs evolving validated domain |
| Binary UUID | `BINARY(16)` | Consistent application encoding |
| IPv4 / IPv6 | `VARBINARY(16)` | Packed 4-/16-byte addresses; explicit conversion |
| Flexible metadata | `JSON` | Variable structure; business validation separate |
| Binary file content | `BLOB` / `MEDIUMBLOB` | Size/packet limits; consider external object storage |

## References

- [MySQL 8.4 Reference Manual](https://dev.mysql.com/doc/refman/8.4/en/) and [Data Types](https://dev.mysql.com/doc/refman/8.4/en/data-types.html) — reference dialect and type definitions.
- [Storage requirements](https://dev.mysql.com/doc/refman/8.4/en/storage-requirements.html) — numeric, string, binary, and temporal sizes.
- [Type conversion](https://dev.mysql.com/doc/refman/8.4/en/type-conversion.html) and [SQL modes](https://dev.mysql.com/doc/refman/8.4/en/sql-mode.html) — coercion and validation behavior.
- [CodeWithHarry SQL course](https://www.youtube.com/watch?v=yE6tIle64tU) — supplementary revision source; technical details follow the official manual.
