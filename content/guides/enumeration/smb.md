---
date: '2026-11-13T08:03:27-08:00'
draft: false
title: 'SMB'
weight: 3
---

# SMB

---

## Share Enumeration

### No username
```bash
smbclient -N -L //{ip}
```
The `-N` flag here suppresses the login prompt.

### With username
```bash
smbclient -U 'username' -L //{ip}
```

## Connect to Share

### No username
```bash
smbclient -N -L //{ip}/{share}
```
The `-N` flag here suppresses the login prompt.

### With username
```bash
smbclient -U 'username' -L //{ip}/{share}
```

## Accessing Files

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

## Using SMBMap

```bash
smbmap -H {ip} -u 'guest' -p '' -R
```

`-H` here is the host flag (right before IP) and `-R` is the recursive flag, meaning directories will be outputted recursively.

## Using enum4linux-ng

### Basic Scan

```bash
enum4linux-ng -A {ip}
```

`-A` here is "all," meaning every of enum4linux's basic scans are run.

## Using rpcclient

### SMB Scan

```bash
rpcclient -U "" $TARGET
```

## Extra info
- 
---
