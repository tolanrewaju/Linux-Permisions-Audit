# Linux Permission Audit — Practical Documentation
Linux Permission Audit File Permission Analysis, Identification, and Modification — Kali Linux project

A hands-on practical report documenting Linux file permission analysis,
identification, and modification across multiple Kali Linux environments.

## 📋 Overview

This project covers the core concepts of Linux file permissions, including
how to read, assign, and verify permissions using both the symbolic and
numeric (octal) methods. The practical was conducted across three distinct
Linux environments using real terminal output and live chmod operations.

## 🖥️ Environments Used

| Environment | User | Description |
|-------------|------|-------------|
| Kali Linux VM | `Busola@kali` | Home directory permission analysis |
| Kali Linux VM | `kali@kali` | Hackingtool project directory audit |
| Cloud Shell | `root@cs` | Cloud-based Linux permission review |

## 🔎 What Was Covered

- Reading permissions using `ls -l`
- Understanding the 4-part permission structure (type + user + group + others)
- Symbolic method — `chmod u+x`, `chmod o-wx`, `chmod a=r`, etc.
- Numeric (octal) method — `chmod 755`, `chmod 713`, `chmod 644`, etc.
- Verifying changes after every `chmod` operation
- Mapping Linux permissions to cloud IAM concepts

## 🔢 Permission Quick Reference

| Value | Permissions |
|-------|------------|
| `7` | read + write + execute |
| `6` | read + write |
| `5` | read + execute |
| `4` | read only |
| `0` | no permissions |

## 🛠️ Tools Used

- **Kali Linux** — primary analysis environment
- **Terminal / Bash** — `ls -l`, `chmod`
- **Canva** — permission structure diagrams
- **Cloud Shell** — cloud Linux environment review

## 📁 Repository Contents

- `Linux_Permission_Audit_Report.docx` — Full practical report with findings
- `screenshots/` — Terminal and diagram screenshots from the practical

## ⚠️ Disclaimer

This practical was conducted in an isolated virtual machine environment
for educational and cybersecurity training purposes only.
