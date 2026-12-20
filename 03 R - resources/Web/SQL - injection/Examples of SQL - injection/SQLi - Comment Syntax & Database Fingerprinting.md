---
tags:
  - web
  - sqli
  - pentest
---
# SQLi - Comment Syntax & Database Fingerprinting

Before dumping data via SQL injection, gather two things:
1. **DBMS type and version** (PostgreSQL, MySQL, MSSQL, Oracle).
2. **Tables and columns** contained in the database (see `information_schema`).

## Why We Use `--` (or `#`)
Comment syntax is **not** used to "dump everything"—it cuts off the trailing part of the application's original SQL query to prevent syntax errors.

- **`--` (double dash):** Standard comment in PostgreSQL, Oracle, and MSSQL (in MySQL, `-- ` typically requires a trailing space).
- **`#` (hash):** Used in **MySQL**. If `--` triggers a syntax error, try `#` instead.

## Related
- [[SQLi - Core Concepts & Commenting Out Queries]]
- [[SQLi - Database Recon (information_schema) & Concatenation]]