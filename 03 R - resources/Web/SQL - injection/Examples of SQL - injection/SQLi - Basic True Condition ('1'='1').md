---
tags:
  - cybersecurity
  - pentest
  - web
  - sqli
  - basic
date: 2026-01-10
link:
  - "[[00 MOC SQL - injection]]"
  - "[[00 MOC Stepik - Белый хакер]]"
---
# ✅ Простейшее условие ('1'='1')
---

Хакер вводит:

`'1'='1`

Это условие всегда возвращает `TRUE`.

Пример уязвимого кода:

`String query = "SELECT * FROM accounts WHERE custID=" + request.getParameter("id");`

👉 Итоговый запрос:

`Query HQLQuery = session.createQuery("FROM accounts WHERE custID=" + request.getParameter("id"));`