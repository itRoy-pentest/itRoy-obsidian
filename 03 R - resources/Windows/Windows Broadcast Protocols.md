---
tags:
  - recon
  - windows
  - protocols
  - WPAD
  - LLMNR
date: 2026-05-30
link:
  - "[[MITM-attacks to Windows]]"
  - "[[Windows Enumeration & Scanning]]"
---
# 📡 Анализ трафика широковещательных запросов
---

Машины Windows активно используют протоколы WPAD, LLMNR, NBT-NS ([[Windows Enumeration & Scanning]]), позволяющие определить, что с высокой долей вероятности **именно машины Windows воспользовались данным протоколом**

# 🔄 Логика поиска имен (Fallback-цепочка)
---

**WPAD (Web Proxy Auto-Discovery Protocol)** указывает на файл инструкции выхода в интернет `wpad.dat`. При входе в систему цепочка опроса идет так: 
1. **DHCP:** Первая попытка найти URL-адрес файла. 
2. **DNS:** Если DHCP молчит, опрашивается DNS. 
3. **LLMNR / NBT-NS:** Если DHCP и DNS не знают файл, Windows начинает кричать на всю локальную сеть.

# 🔍 Способы обнаружения в сети
---

**WPAD (Web Proxy Auto-Discovery Protocol)** - это протокол, который указывает на файл инструкцию выхода в интернет `wpad.dat`

При входе в систему, сначала идет попытка поиска URL-адрес (который укажет на `wpad.dat`) через <mark style="background:#fff88f">DHCP</mark>. 

Если <mark style="background:#fff88f">DHCP</mark> ничего не ответил, идет подход <mark style="background:#affad1">DNS</mark>, если он нашел URL-адрес, выдает путь к файлу - `http://wpad.local-domain.ru/wpad.dat`

Но если <mark style="background:#fff88f">DHCP</mark> и <mark style="background:#b1ffff">DNS</mark> не знают такого файла, идет попытка запросов через LLMNR, NBT-NS

**Итак, для поиска Windows машин мы можем:**
1. Просканировать локальную сеть командой:`nmap -Pn -n -sT -p 88,135,137,389,445,1433,3389 -sV -sC --open -iL list-of-machines.txt`
2. Исследовать трафик с использованием _Wireshark_ и фильтром: `nbns || llmnr || mdns`
![[Pasted image 20260430164410.png]]

> [!abstract] Вывод
> 
> Windows по своей природе очень "разговорчива". Если система не получает ответ от легитимных серверов (DHCP/DNS), она переходит на fallback-протоколы и начинает искать хосты вслепую через широковещательные запросы. Для пентестера эта архитектурная особенность — главный источник пассивного обнаружения Windows-машин в сегменте.
