# WordPress Core Hardening, Database Security & Malware Auditing

This repository showcases advanced website security implementations, database hardening, and complete vulnerability auditing for a WordPress environment.

## 🔒 Security Practices Applied:
- **Custom Table Prefix:** Changed the default `wp_` prefix to `wpcf_` to protect the website from automated SQL Injection attacks and database scanning.
- **Database Backup Management:** Regular exporting of core tables to ensure data availability and rapid disaster recovery.
- **Wp-config Security Hardening:** Implemented secure session cookie settings (`HttpOnly`, `Secure`) and unique security keys to mitigate session hijacking.
- **Malware Scanning & Core Audit:** Performed deep security scans using Wordfence to detect plugin vulnerabilities, file changes, and potential malware signatures.

## 📸 Proof of Work (Screenshots Attached):
- **Database Structure & Prefix:** Verified in `Screenshot_1.png`
- **Security Configuration (`wp-config.php`):** Verified in `Screenshot_2.png`
- **Wordfence Security Scan Dashboard:** Verified in `Screenshot_3.png`
