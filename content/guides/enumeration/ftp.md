---
date: '2026-11-13T08:03:27-08:00'
draft: false
title: 'FTP'
weight: 2
---

# FTP

---

## Without Access
### Attempt Anonymous Login

```bash
ftp {ip}
```

Enter `anonymous` for name to see if anonymous access is allowed.

## With Access
### Get file

```bash
get {file}
```
Downloads the selected file if perms are correct.

### Upload file

```bash
put {file}
```
Uploads the selected file if perms are correct.


### Dump entire server

```bash
wget -m --no-passive ftp://{username}:{password}@{ip}
```
Downloads all the files on an ftp server.

## Extra info
- 

---
