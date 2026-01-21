---
tags:
  - web
date: 2026-01-12
link:
  - "[[00 MOC Stepik - Белый хакер]]"
---
# 📄 Утечка информации (Information Disclosure)
---
[OWASP Top 10 - Information Disclosure](https://owasp.org/www-project-top-ten/2017/A3_2017-Sensitive_Data_Exposure)

Служебные файлы часто выдают архитектуру системы или конфиденциальные пути.

* **[[Information Disclosure via robots.txt | robots.txt]]:** Должен использоваться только для поисковиков. В нём **не должно быть** путей к админкам или конфиденциальных данных, так как он виден всем.
* **[[Temporary File Access on Web Servers| Временные файлы]]:** Проверка, могут ли сторонние пользователи просматривать временные директории и извлекать оттуда данные.