---
tags:
  - web
  - sqli
  - pentest
---
# SQLi - Core Concepts & Commenting Out Queries

**SQL injection (SQLi)** occurs when untrusted user input alters the structure of a database query.

## Retrieving Hidden Data (`OR 1=1`)
If an application runs:
```sql
SELECT * FROM products WHERE category = 'Gifts' AND released = 1
```
Injecting `' OR 1=1--` comments out the `AND released = 1` check and makes the condition true for every row:
```sql
SELECT * FROM products WHERE category = 'Gifts' OR 1=1--' AND released = 1
```

## Operator Precedence (`AND` vs. `OR`)
- In SQL, **`AND` has higher precedence than `OR`**.
- Injecting `password` as `'' OR 1=1` behaves like `(username = 'administrator' AND password = '') OR (1=1)`, which can fail or behave unexpectedly if the rest of the query breaks.
- Commenting out the trailing check directly on the `username` field (`administrator'--`) removes the password check entirely:
```sql
SELECT * FROM users WHERE username = 'administrator'--' AND password = '...'
```
*(In MySQL, `--` generally needs a trailing space, or you can use `#`.)*

## Impact by Query Context
- **`SELECT`:** Extract hidden or unauthorized data (e.g., via `UNION` or blind SQLi).
- **`INSERT` (e.g., registration):** Use a subquery to copy sensitive data into your own newly created record.
- **`UPDATE` (e.g., profile edit):** Append extra column assignments (separated by commas) to modify fields like role/admin status.

## Related
- [[SQLi - UNION Attacks & Column Enumeration]]
- [[SQLi - Database Recon (information_schema) & Concatenation]]