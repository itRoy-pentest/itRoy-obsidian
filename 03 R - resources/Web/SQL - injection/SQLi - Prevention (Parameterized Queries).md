---
tags:
  - web
  - sqli
  - defense
---
# SQLi - Prevention (Parameterized Queries)

Most SQL injection vulnerabilities can be prevented by using **parameterized queries** (prepared statements) instead of concatenating user input directly into SQL strings.

## Vulnerable Example (String Concatenation)
```java
String query = "SELECT * FROM products WHERE category = '" + input + "'";
Statement statement = connection.createStatement();
ResultSet resultSet = statement.executeQuery(query);
```

## Safe Example (Prepared Statement)
```java
PreparedStatement statement = connection.prepareStatement("SELECT * FROM products WHERE category = ?");
statement.setString(1, input);
ResultSet resultSet = statement.executeQuery();
```

## Important Limitations & Rules
- Parameterized queries work where untrusted input is used as **data** (e.g., `WHERE` clauses, `INSERT` / `UPDATE` values).
- They **cannot** be used for SQL structure like **table names**, **column names**, or **`ORDER BY`**. For those, use strict **whitelisting** of permitted values or different application logic.
- The query string itself must remain a hard-coded constant with zero concatenated variables from any origin.

## Related
- [[SQLi - Core Concepts & Commenting Out Queries]]
- [[SQLi - XML Encoding WAF Bypass & Second-Order SQLi]]