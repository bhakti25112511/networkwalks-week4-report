# Mediroza Hospital Web Application Pentest

**Networkwalks Cybersecurity Internship 2026 · Batch B084 · Week 4 · Penetration Testing Project (WK4-PM)**
A full black-box penetration test of a hospital website, from zero access to a database breach, with all 4 milestones completed

---

## Project Overview

In this project I acted as a penetration tester hired by Mediroza General Hospital. The client gave written permission to test its website, and I started with no credentials and no source code. I bypassed the patient portal login with SQL injection, cracked three encrypted patient lab reports, and followed a clue in their metadata to a database backup that exposed staff salaries, national ID numbers and the shareholder register.

📄 **Full report:** [`report/W4-PM-FINAL_Report_Isa_Al_Daaysi.pdf`](report/W4-PM-FINAL_Report_Isa_Al_Daaysi.pdf)

## Results

| Milestone | Goal | What I did | Status |
|---|---|---|---|
| M1 | Initial Access | Bypassed the patient portal login with SQL injection and retrieved 3 confidential lab reports | ✅ Done |
| M2 | Data Extraction | Cracked all 3 RC4-128 PDF passwords with John the Ripper | ✅ Done |
| M3 | Critical Data Exposure | Followed a metadata clue to a public database backup with staff salaries and shareholder details | ✅ Done |
| M4 | Pentest Report | Wrote a professional report with 10 risk-rated findings and fixes | ✅ Done |

## Attack Chain

```
robots.txt + directory listing ──► /patient/ , /staff/ , /old/
        │
        ▼
/patient/login.php ──► ' causes SQL error ──► admin' --  bypasses login (M1)
        │
        ▼
3 encrypted lab reports ──► pdf2john + John ──► 123456 / password / !@#$%^& (M2)
        │
        ▼
exiftool on report 3 ──► "DB backup moved to /old" ──► mediroza_db_backup_2019.sql (M3)
```

## Skills Used

| Skill | How I used it |
|---|---|
| Recon and fingerprinting | `whatweb`, `wafw00f`, `curl` for headers, robots.txt and the sitemap |
| Manual enumeration | Browsing folders, reading page source, mapping login forms |
| SQL injection | Spotting the error, working out which payload the app accepted, bypassing authentication |
| Password cracking | `pdf2john`, fixing the hash format with `sed`, `john --format=PDF` |
| File metadata analysis | `qpdf` to decrypt and `exiftool` to read the hidden Author and Comments fields |
| Risk rating | Rated each vulnerability Critical, High, Medium or Low by how easy it is to exploit and how much damage it causes |

---

## Recon

![Recon](screenshots/recon-whatweb-wafw00f.png)

**Findings:** the site runs on LiteSpeed behind a LiteSpeed WAF, and its code announces **Mediroza CMS 1.4.2**. The WAF blocked WhatWeb's default user agent, but a normal browser user agent got through. robots.txt listed `/patient/`, `/staff/` and `/old/`, and **directory listing was switched on** in all three.

![Directory listing](screenshots/recon-old-directory-db-backup.png)

## M1 – Initial Access

![SQL error](screenshots/m1-login-sql-error.png)

**How I did it:**
1. A made-up username returned *"Username not found"*, so the site confirms which usernames exist.
2. A single `'` in the username returned a raw **MySQL syntax error**, so my input was going straight into the query.
3. The usual `' OR 1=1 -- -` and `' OR '1'='1` were rejected. Each error just echoed my input, so I tried variations until one was accepted.
4. **`admin' -- `** logged me in as admin without a password, and the portal listed 3 encrypted pathology reports.

![Portal access](screenshots/m1-patient-portal-access.png)

**Lesson:** one unescaped quote in a login form is enough to skip the password check completely. Prepared statements fix it.

## M2 – Cracking the Encrypted Files

![John cracked](screenshots/m2-john-cracked-all-three.png)

| File | Protection | Method | Result |
|---|---|---|---|
| patient_report_1.pdf | RC4 128-bit (R3) | John, default wordlist | `123456` |
| patient_report_2.pdf | RC4 128-bit (R3) | John, default wordlist | `password` |
| patient_report_3.pdf | RC4 128-bit (R3) | John, default wordlist | `!@#$%^&` |

**Challenge:** John first said *"No password hashes loaded"*. The hashes stored the PDF permissions value as `4294967292` instead of `-4`, so I fixed it with `sed` and forced `--format=PDF`.

**Lesson:** encryption is only as strong as its password. All three cracked in under a second.

![Report decrypted](screenshots/m2-report-decrypted-masked.png)

## M3 – Critical Data Exposure

![Metadata clue](screenshots/m3-metadata-clue.png)

**How I did it:**
1. `exiftool` on report 3 showed **Author: j.malik** and the comment *"DB backup moved to /old before site migration, do not delete"*.
2. The backup in `/old/` could be downloaded with no login, and held two tables: `staff` and `shareholders`.

**Findings:** 30 staff records with names, roles, emails, phone numbers, **national ID numbers and salaries** (from 19,000 for the receptionist to 160,000 for the medical director, a total payroll of 2,027,000), and **10 shareholders** holding 4% to 18% each. (Names and ID numbers are left out here on purpose.)

![Database backup](screenshots/m3-db-backup-masked.png)

**Lesson:** a forgotten backup and a careless comment in a PDF turned a login bug into a full data breach.

## M4 – Risk Rating and Recommendations

| # | Vulnerability | Risk | Fix |
|---|---|---|---|
| 1 | SQL injection in the patient login | 🔴 Critical | Prepared statements, input validation |
| 2 | Database backup publicly downloadable | 🔴 Critical | Remove it, store backups outside the web root |
| 3 | Directory listing enabled | 🔴 High | Turn off auto-indexing |
| 4 | Weak passwords on patient PDFs | 🔴 High | Authenticated portal or long random passwords with AES-256 |
| 5 | Sensitive metadata in documents | 🟠 Medium | Strip metadata before publishing |
| 6 | Verbose SQL error messages | 🟠 Medium | Turn off display_errors in production |
| 7 | Username enumeration | 🟠 Medium | One generic login error, rate limiting |
| 8 | robots.txt reveals sensitive folders | 🔵 Low | Protect folders with authentication instead |
| 9 | Software version disclosure | 🔵 Low | Remove the generator tag, keep the CMS patched |
| 10 | WAF filters by user agent only | 🔵 Info | Add real SQL injection and scanning rules |

---

## Key Takeaways

- **Small weaknesses chain together.** None of these issues was sophisticated, but together they gave full access to patient records and confidential business data.
- **Error messages are clues.** The SQL error confirmed the injection, and noticing that it echoed my input is what got me past the rejected payloads.
- **Check your tools, not just the target.** John "failing" was a hash-format problem, not a cracking problem.

## Security & Ethical Use

The target was set up by Networkwalks for this project, and the client gave written permission to test its website. I stayed within the rules of engagement: target domain only, no social engineering and no denial of service. The patient reports, database backup and other confidential files are not included in this repository. They stayed inside my isolated Kali virtual machine, and every name, ID, figure and IP address shown here is masked. I never test a system I don't own or have written permission to test.

## Tools & Resources

- [Kali Linux](https://www.kali.org/)
- [John the Ripper](https://www.openwall.com/john/)
- [ExifTool](https://exiftool.org/)
- [OWASP: SQL Injection](https://owasp.org/www-community/attacks/SQL_Injection)
- [Networkwalks](https://networkwalks.com/)

## Author

**Isa** · Networkwalks Cybersecurity Internship 2026 · Batch B084 · Week 4
GitHub: [IDAC1899](https://github.com/IDAC1899) · LinkedIn: [isa-al-daaysi](https://www.linkedin.com/in/isa-al-daaysi/)
