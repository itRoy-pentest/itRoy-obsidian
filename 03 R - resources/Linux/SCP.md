---
tags:
  - linux
  - cybersecurity
  - pentest
date: 2026-01-09
link: "[[00 MOC HTB - Gettings started]]"
---
# Копирование файлов через SCP
---

### 📤 Отправка файла на сервер:

`scp linenum.sh user@ip:/tmp/linenum.sh`

- `linenum.sh` — файл на нашей машине.
    
- `user@ip` — удаленный сервер.
    
- `/tmp/linenum.sh` — путь и имя файла на удаленном сервере.
    

### 📥 Получение файла с сервера:

`scp user@ip:/tmp/linenum.sh linenum.sh`

💡 Работает в обратном направлении для скачивания файлов.
