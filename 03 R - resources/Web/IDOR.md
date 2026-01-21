---
tags:
  - web
date: 2026-01-10
link:
---
# 🆔 IDOR (Insecure Direct Object References)
---

- 📌 Уязвимость, связанная с небезопасными прямыми ссылками на объекты.  
    
- ⚠ Пользователь может подменить идентификатор в запросе и получить доступ к чужим данным.  
    

👉 Пример:

`https://insecure-website.com/customer_account?customer_number=132355`

Если заменить `customer_number` на другой ID, можно получить доступ к чужому аккаунту.