---
tags:
  - linux
date: 2026-01-09
link: "[[00 MOC HTB - Gettings started]]"
---
---

Для снятия ограничений на команды можно превратить[[Reverse shell | nc]] в полноценный TTY.  
Например, используя Python:

`python3 -c 'import pty; pty.spawn("/bin/bash")'`
