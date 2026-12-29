# wordpress-security-checklist-
A practical WordPress security, malware removal, and hardening checklist, Penetration Testing &amp; Vulnerability Assessment.
# WordPress Security & Penetration Testing Checklist

A practical security checklist I use when auditing, cleaning, hardening, and penetration testing WordPress websites and web applications for clients.

*Maintained by:* Rashaduzzaman Rakat Ali (Rashed)  
*Focus:* WordPress Security, Malware Removal, Error Fixing & Ethical Hacking

---

## 1. Initial Audit & Backup
- [ ] Take a full backup (files + database) before making any changes.
- [ ] Check hosting panel for unknown cron jobs, FTP accounts, or suspicious files.
- [ ] Review all administrator accounts and remove any unauthorized users.

## 2. Malware Removal & Cleanup
- [ ] Run a deep scan using *Wordfence* (enable high sensitivity).
- [ ] Inspect core WordPress files (wp-admin, wp-includes, wp-config.php, .htaccess) for injected code.
- [ ] Reinstall WordPress core files cleanly if tampering is detected.
- [ ] Remove nulled, outdated, or abandoned plugins and themes.

## 3. Hardening & Protection
- [ ] Enforce strong passwords and enable *Two-Factor Authentication (2FA)* for all admin accounts.
- [ ] Disable XML-RPC if not needed to prevent brute-force and DDoS attempts.
- [ ] Disable file editing from the WordPress dashboard (define('DISALLOW_FILE_EDIT', true); in wp-config.php).
- [ ] Set proper file and folder permissions (755 for folders, 644 for files, 600 for wp-config.php).
- [ ] Configure a Web Application Firewall (WAF) and limit login attempts.

## 4. Database & Performance Check
- [ ] Change the default wp_ database prefix (for fresh/hardened setups).
- [ ] Clean up leftover database tables from removed plugins.
- [ ] Verify SSL (HTTPS) is active and forced across all pages.

## 5. Post-Cleanup Monitoring
- [ ] Update WordPress core, themes, and active plugins to the latest stable versions.
- [ ] Test site functionality (forms, checkout, mobile view, page speed).
- [ ] Set up automated scheduled backups and security email alerts.

## 6. Penetration Testing & Vulnerability Assessment
- [ ] Perform reconnaissance and subdomain enumeration (*Subfinder, **OSINT* tools).
- [ ] Scan for known vulnerabilities, misconfigurations, and outdated server software (*Nikto, **Nuclei*).
- [ ] Test web applications for *SQL Injection, **XSS, **LFI*, and broken authentication.
- [ ] Check directory listings, exposed sensitive files (.env, .git, backup archives), and security headers.
- [ ] Document findings with severity levels, proof of concept (PoC), and clear remediation steps.

---

### Need Help Securing Your WordPress Site?
If your site is hacked, redirecting, showing critical errors, or needs a vulnerability assessment, feel free to connect on LinkedIn or reach out via GitHub.
