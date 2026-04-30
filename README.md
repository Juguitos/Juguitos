<h1 align="center">Luis Daniel | @Juguitos</h1>

<p align="center">
  Offensive Security Enthusiast · Pentester · Red Team Learner · Tool Builder
</p>

<p align="center">
  I build offensive and defensive security tools for authorized testing, email security analysis,
  web exploitation labs, phishing simulation infrastructure, and Linux security workstations.
</p>

<p align="center">
  <a href="https://github.com/Juguitos?tab=repositories">Repositories</a> ·
  <a href="https://app.hackthebox.com/users/1824788">Hack The Box</a> ·
  <a href="https://dqniel78.xo.je/">Website</a> ·
  <a href="https://xoloc2.vercel.app/">XoloC2</a>
</p>

---

## whoami

```bash
name="Luis Daniel"
alias="Juguitos"
location="Mexico"
focus=("Pentesting" "Red Team" "Active Directory" "Web Security" "Bug Bounty" "CTFs")
current_builds=("XoloC2" "MailShield Radar" "PayloadForge" "copy-fail")
```

I like building tools that solve real problems in offensive security workflows.

My main interests are web exploitation, Active Directory attack paths, post-exploitation tooling, payload testing, phishing simulation infrastructure, email security, and clean Linux workstations for security work.

Everything here is built for learning, lab work, authorized assessments, and security research.

---

## Tech stack

<p>
  <img src="https://img.shields.io/badge/Python-111111?style=for-the-badge&logo=python" />
  <img src="https://img.shields.io/badge/Go-111111?style=for-the-badge&logo=go" />
  <img src="https://img.shields.io/badge/PHP-111111?style=for-the-badge&logo=php" />
  <img src="https://img.shields.io/badge/Bash-111111?style=for-the-badge&logo=gnubash" />
  <img src="https://img.shields.io/badge/FastAPI-111111?style=for-the-badge&logo=fastapi" />
  <img src="https://img.shields.io/badge/Linux-111111?style=for-the-badge&logo=linux" />
  <img src="https://img.shields.io/badge/Docker-111111?style=for-the-badge&logo=docker" />
  <img src="https://img.shields.io/badge/Git-111111?style=for-the-badge&logo=git" />
</p>

---

## Featured projects

### [XoloC2](https://github.com/Juguitos/XoloC2)

Web-based Command & Control framework for authorized penetration testing engagements.

XoloC2 is my main offensive security project. It focuses on operator workflow, multi-agent management, encrypted delivery, pivoting, post-exploitation actions, and engagement reporting from a web dashboard.

**Highlights**

- Python, Java, Go, and PowerShell beacon support
- FastAPI-based backend with a web operator panel
- Encrypted stager delivery and configurable beacon generation
- Interactive terminal, PTY shell, file operations, screenshots, process management, and session notes
- HTTP-tunnelled SOCKS5 pivoting
- Engagement report generation in PDF, Markdown, and HTML
- Multi-operator features, MFA, audit log, webhooks, IP whitelist, and bilingual English/Spanish UI

**Links**

[Repository](https://github.com/Juguitos/XoloC2) · [Project site](https://xoloc2.vercel.app/)

---

### [MailShield Radar](https://github.com/Juguitos/mailshield-radar)

Static web radar for reviewing a domain's email DNS security posture.

MailShield Radar helps analyze SPF, DMARC, DKIM, MX, MTA-STS, TLS-RPT, and BIMI from the browser without a backend or database. It is built for quick email security checks, evidence collection, and clean reporting.

**Highlights**

- SPF checks with recursive `include` and `redirect` expansion
- DMARC, DKIM, MX, MTA-STS, TLS-RPT, and BIMI review
- Common DKIM selector testing with support for custom selectors
- Severity scoring with `Critical`, `High`, `Medium`, `Low`, and `Info`
- Markdown and JSON report export
- Shareable analysis links
- English and Spanish UI
- Light and dark mode

**Links**

[Repository](https://github.com/Juguitos/mailshield-radar) · [Live Demo](https://juguitos.github.io/mailshield-radar/)

---

### [PayloadForge](https://github.com/Juguitos/payloadforge)

Self-hosted WAF bypass payload laboratory for web application testing.

PayloadForge helps organize, mutate, and export payloads for controlled web security testing. It is designed as a practical lab for payload behavior, encoding, obfuscation, and WAF bypass profiles.

**Highlights**

- Payload categories for XSS, SQLi, SSTI, LFI, IDOR, CmdInj, CORS, JWT, LDAP, NoSQL, SSI, SSRF, XXE, and Clickjacking
- Curated payloads with source attribution
- Mutation techniques such as URL encoding, double encoding, Base64, hex, Unicode escapes, HTML entities, case alternation, null bytes, SQL comments, and JSON-safe encodings
- WAF profiles for Cloudflare, ModSecurity, AWS WAF, Akamai, F5 BIG-IP, Imperva, and generic bypass testing
- JWT editor for browser-based token testing
- Export-ready payload sets for Burp Intruder and ffuf
- Pure PHP 8.0+, no Composer, no Node

**Links**

[Repository](https://github.com/Juguitos/payloadforge)

---

### [copy-fail](https://github.com/Juguitos/copy-fail)

Python proof of concept for controlled Linux vulnerability research labs.

copy-fail is a lab-focused PoC for testing CVE-2026-31431 behavior in authorized environments. It includes safety notes, CLI smoke tests, and documentation for controlled research use.

**Highlights**

- Python 3.10+ implementation
- Linux-focused local lab testing
- Checks kernel support for `AF_ALG` and `algif_aead`
- Includes payload support for `x86_64`, `i686`, and `aarch64`
- Uses only Python standard library modules
- Includes safe CLI tests for inert paths like help and version output
- Documented with security notes, disclaimer, changelog, and contribution guide

**Links**

[Repository](https://github.com/Juguitos/copy-fail)

---

### [gophish_fileAttachmentModding](https://github.com/Juguitos/gophish_fileAttachmentModding)

Hardened GoPhish fork for authorized phishing simulations and security awareness campaigns.

This project modifies GoPhish for controlled internal exercises, especially campaigns that need attachment tracking, document generation, and cleaner infrastructure behavior.

**Highlights**

- Attachment download tracking
- DOCX and XLSX tracking document generator
- Embedded tracking pixel support for controlled simulations
- Header and server fingerprint modifications
- Apache-style 404 page behavior
- Built for authorized phishing simulations and awareness training only

**Links**

[Repository](https://github.com/Juguitos/gophish_fileAttachmentModding)

---

### [AutoBspwm](https://github.com/Juguitos/AutoBspwm)

Automatic BSPWM workstation setup for Kali Linux with a custom RX7-themed environment.

AutoBspwm builds a clean offensive-security workstation with a tiling window manager, terminal workflow, Polybar modules, shell customization, and optional Neovim configuration.

**Highlights**

- Installs BSPWM, SXHKD, Polybar, Rofi, Picom, Kitty, Dunst, ZSH, Thunar, and Fastfetch
- Includes custom RX7 theme, wallpapers, fonts, and workflow scripts
- Polybar modules for HTB target, VPN, IP, CPU, RAM, and volume
- Optional Neovim setup with pentesting-focused configuration
- Built for Kali Linux lab environments

**Links**

[Repository](https://github.com/Juguitos/AutoBspwm)

---

## Certifications

<p>
  <a href="https://api.accredible.com/v1/frontend/credential_website_embed_image/badge/166208757">
    <img src="https://api.accredible.com/v1/frontend/credential_website_embed_image/badge/166208757" alt="Certification badge 01" height="120" />
  </a>
  <a href="https://api.accredible.com/v1/frontend/credential_website_embed_image/badge/167909565">
    <img src="https://api.accredible.com/v1/frontend/credential_website_embed_image/badge/167909565" alt="Certification badge 02" height="120" />
  </a>
</p>

- [INE Credential 01](https://certs.ine.com/977a5586-689b-40c1-882c-96b720888844#acc.D1rfsmSj)
- [INE Credential 02](https://certs.ine.com/faaf029d-131c-4b7a-8aa6-343ee560df1f#acc.NEUKsOzB)

---

## Practice and learning

- Hack The Box labs
- Active Directory attack paths
- Web exploitation methodology
- Bug bounty testing
- CTF environments
- Offensive tooling development
- Email security analysis
- Linux workstation automation

---

## Current focus

```bash
learning=("Active Directory" "Web Exploitation" "Red Team Ops" "Payload Engineering")
building=("XoloC2" "MailShield Radar" "PayloadForge")
improving=("Go" "Python" "OPSEC" "Reporting" "Automation")
```

---

## Find me online

- GitHub: [@Juguitos](https://github.com/Juguitos)
- Hack The Box: [Profile](https://app.hackthebox.com/users/1824788)
- Website: [dqniel78.xo.je](https://dqniel78.xo.je/)
- Project site: [xoloc2.vercel.app](https://xoloc2.vercel.app/)

---

> I care about building tools that are useful in real offensive security workflows, not just projects that look good in a screenshot.
