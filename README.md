# WordPress Database Hardening & Security Optimization

This repository showcases a secure backup of a WordPress database and demonstrates advanced website security implementation.

## 🔒 Security Practices Applied:
- **Custom Table Prefix:** Changed the default `wp_` prefix to `wpcf_` to protect the website from automated SQL Injection attacks and database scanning.
- **Database Backup:** Regular exporting of core tables to ensure data availability and recovery in case of security breaches.
- **Wp-config Security Hardening:** Implemented secure session cookie settings (`HttpOnly`, `Secure`) and unique security keys to mitigate session hijacking and unauthorized access.

## 📸 Proof of Work:
- Database Structure: `Screenshot_1.png`
- Security Configuration (`wp-config.php`): `Screenshot_2.png`
