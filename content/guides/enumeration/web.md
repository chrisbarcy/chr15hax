---
date: '2026-11-13T08:03:27-08:00'
draft: false
title: 'Web'
weight: 2
---

# Web

---

## Discovery with Gobuster

### Brute-force
```bash
gobuster dir -u http://{ip}/ -w {wordlist}
```
Locates directories on a web domain by brute-forcing requests using supplied wordlist.

### DNS
```bash
gobuster dir -u http://{ip}/ -w {wordlist}
```
Locates directories on a web domain by querying a DNS server; ie, host is unaffected.

### Vhost
```bash
gobuster vhost -u http://{domain.ext}/ -w {wordlist} --append-domain
```
Discovers virtual hosts on supplied IP; ie, `help.test.com`, `admin.test.com`, `secret.test.com`, etc. 

---

### Wordlists:

Fast:
`/usr/share/seclists/Discovery/Web-Content/common.txt`

Thorough:
`/usr/share/dirbuster/wordlists/directory-list-2.3-small.txt`

## Extra info
- 
---
