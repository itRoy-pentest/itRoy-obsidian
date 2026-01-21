---
tags:
  - cybersecurity
  - pentest
  - web
  - sqli
  - bypass
date: 2026-01-10
link:
  - "[[00 MOC SQL - injection]]"
  - "[[00 MOC Stepik - Белый хакер]]"
---
# 🛠 Обход блокировок по IP (X-Forwarded-For)
---

В **Burp Suite** можно вставить заголовок:

`X-Forwarded-For: 192.168.0.10`

👉 Это может снять блокировку по IP, которая часто используется для защиты от брутфорса или частых запросов.