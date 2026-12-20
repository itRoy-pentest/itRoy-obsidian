---
tags:
  - web
  - sqli
  - union
---
# SQLi - UNION Attacks & Column Enumeration

When an application returns query results directly in the HTTP response, a `UNION` attack can retrieve data from other tables.

## Two Strict Requirements for `UNION`
1. Both queries must return the **same number of columns**.
2. Data types in corresponding columns must be **compatible**.

Before building payloads, identify the target DBMS (Oracle, MySQL, Microsoft SQL Server, or PostgreSQL) and watch Burp Suite responses carefully for even small changes.

## Step 1: Determine the Number of Columns
- **Using `ORDER BY`:** Increment the index until an error occurs:
  ```sql
  ' ORDER BY 1--
  ' ORDER BY 2--
  ' ORDER BY 3--
  ```
- **Using `UNION SELECT NULL`:** Add `NULL` values (compatible with most data types) until the query succeeds:
  ```sql
  ' UNION SELECT NULL--
  ' UNION SELECT NULL, NULL, NULL--
  ```

## Step 2: Find Columns That Accept Text (Strings)
Replace one `NULL` at a time with a string literal (e.g., `'a'`). Incompatible types trigger errors (such as `Conversion failed when converting the varchar value 'a' to data type int`):
```sql
' UNION SELECT 'a', NULL, NULL, NULL--
' UNION SELECT NULL, 'a', NULL, NULL--
' UNION SELECT NULL, NULL, 'a', NULL--
' UNION SELECT NULL, NULL, NULL, 'a'--
```

## Related
- [[SQLi - Core Concepts & Commenting Out Queries]]
- [[SQLi - Database Recon (information_schema) & Concatenation]]