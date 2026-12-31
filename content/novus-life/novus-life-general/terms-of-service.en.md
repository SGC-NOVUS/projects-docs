---
id: novus-life-terms-of-service
cluster: novus-life
category: novus-life-general
order: 100
status: active
version: 0.12.1-dev
title: Novus Life — Terms of Service (Terms of Use)
description: '> **Effective Date:** October 27, 2026 > **Document Version:** 2.2 Enterprise
  Global Edition > **Applicable Scope:** Worldwide (All countries, currencies, and
  jurisdictions) > *...'
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/novus-life
source_branch: main
source_path: docs/TERMS_OF_SERVICE.md
managed_by: sync_private_docs
---
# Novus Life — Terms of Service (Terms of Use)

> **Effective Date:** October 27, 2026  
> **Document Version:** 2.2 Enterprise Global Edition  
> **Applicable Scope:** Worldwide (All countries, currencies, and jurisdictions)  
> **Documentation URL:** [https://novus-life.online/docs/TERMS_OF_SERVICE.md](https://novus-life.online/docs/TERMS_OF_SERVICE.md)

---

## 1. Acceptance of Terms & Agreement

1.1. These Terms of Service ("Agreement", "Terms") constitute a legally binding agreement between you ("User", "you", or "your") and the **SGC-NOVUS Ecosystem** ("Provider", "we", "us", or "our"), governing your access to and use of the **Novus Life** software suite, including the progressive web application, desktop/mobile clients, server-side APIs, and documentation (collectively, the "Service").

1.2. By accessing, installing, downloading, or using Novus Life in any manner, you acknowledge that you have read, understood, and agree to be bound by these Terms and our [Privacy Policy](PRIVACY_POLICY.md). If you do not agree to these Terms, you must immediately discontinue use of the Service.

1.3. Novus Life is designed as an **independent, universal, non-custodial management system**. It operates regardless of your physical location, legal jurisdiction, or national banking regulations.

---

## 2. Description of the Service & Non-Custodial Nature

2.1. Novus Life provides analytical, mathematical, and organizational tools for personal and family tracking:
- **Property & Resource Accounting:** Calculating consumption of utilities (electricity, water, natural gas, thermal energy, HOA fees) across 24 configurable tariff patterns.
- **Wealth & Cash Flow Management:** Tracking bank cards, loans, multi-currency accounts, and debt repayment timelines.
- **Adaptive Budgeting:** Implementing the 4 Envelopes methodology, two-tier category limits, and targeted savings goals.
- **Work Schedules & Payroll:** Recording shift rosters, night premiums, overtime, and estimated net salaries.

2.2. **Non-Custodial Architecture:**  
Novus Life is strictly a record-keeping and calculation application. The Service **never** executes financial transactions on your behalf, does not hold or custody monetary funds, does not initiate bank transfers, and does not hold custody of payment instruments.

2.3. **Local-First Data Model:**  
All primary records are stored locally on your device within browser-managed IndexedDB. Synchronization with self-hosted PostgreSQL or Supabase servers is initiated at your sole discretion.

---

## 3. Financial & Legal Advisory Disclaimer

3.1. **NO FINANCIAL, INVESTMENT, TAX, OR LEGAL ADVICE:**  
The information, estimates, warnings (including the "Carousel" debt trap alerts), and calculations provided by Novus Life are for **informational and educational purposes only**. They do not constitute certified financial, tax, legal, or investment advice.

3.2. **CALCULATION ACCURACY:**  
While Novus Life employs rigorous mathematical engines to simulate utility bills, mortgage amortization, and payroll taxes, you remain solely responsible for verifying final calculations against actual bank statements, utility invoices, and official tax filings. The Provider assumes no liability for discrepancies arising from user input errors, outdated tariff parameters, or bank fee changes.

---

## 4. User Accounts & Security Responsibilities

4.1. **Account Registration:**  
You may access Novus Life as an anonymous guest (local device only) or register an account via email and password, or Google OAuth. You represent that all registration details are accurate and current.

4.2. **Credential Confidentiality:**  
You are solely responsible for maintaining the confidentiality of your account credentials, master encryption passwords, and device access. You agree to notify us immediately of any unauthorized access to your account.

4.3. **Zero-Knowledge Encryption Notice:**  
Because Novus Life employs end-to-end client-side encryption for sensitive data vaults, **the Provider cannot recover lost or forgotten master encryption keys or passwords**. Losing your master credentials may result in permanent, unrecoverable data loss.

---

## 5. Acceptable Use Policy

When accessing or using the Service, you agree **not** to:
1. Use the Service for any unlawful purpose, money laundering, fraudulent scheme, or violation of applicable local, national, or international laws.
2. Attempt to bypass, compromise, or probe the security boundaries of the server infrastructure, authentication mechanisms, or database Row Level Security (RLS).
3. Transmit any malicious code, viruses, worms, Trojan horses, or automated scrapers designed to disrupt server performance.
4. Reverse engineer, decompile, or disassemble any proprietary components of the Service, except where permitted by applicable open-source licenses.
5. Resell, sublicense, or rent access to hosted multi-tenant Novus Life cloud instances without explicit written authorization from SGC-NOVUS.

---

## 6. Intellectual Property Rights

6.1. **Ownership of the Software:**  
All software code, graphic interfaces, trademarks, logos, visual designs, algorithmic models, and documentation associated with Novus Life are the proprietary property of SGC-NOVUS or its licensors and are protected under international copyright, trademark, and intellectual property treaties.

6.2. **Ownership of User Data:**  
You retain 100% full, exclusive ownership of all data, records, images, notes, and transactions you input into Novus Life. We claim no intellectual property rights or ownership over your content.

---

## 7. Third-Party Integrations & Services

7.1. Novus Life may interface with third-party platforms at your request:
- **Google Cloud & Google Drive:** For OAuth 2.0 authentication and encrypted vault backups in your personal Google Drive (`appDataFolder`).
- **Resend:** For transactional verification emails.
- **Supabase / PostgreSQL:** For remote database synchronization.

7.2. Your interaction with third-party services is governed by their respective terms of service and privacy policies. The Provider is not responsible for the availability, security, or performance of external third-party infrastructure.

---

## 8. Disclaimer of Warranties ("AS-IS")

8.1. TO THE MAXIMUM EXTENT PERMITTED BY APPLICABLE LAW, THE SERVICE IS PROVIDED ON AN **"AS IS"** AND **"AS AVAILABLE"** BASIS, WITHOUT WARRANTIES OF ANY KIND, EITHER EXPRESS, IMPLIED, STATUTORY, OR OTHERWISE.

8.2. THE PROVIDER SPECIFICALLY DISCLAIMS ALL IMPLIED WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE, TITLE, ACCURACY, SYSTEM INTEGRATION, AND NON-INFRINGEMENT. WE DO NOT WARRANT THAT THE SERVICE WILL BE UNINTERRUPTED, BUG-FREE, OR FREE OF TEMPORARY DOWNTIME.

---

## 9. Limitation of Liability

9.1. IN NO EVENT SHALL SGC-NOVUS, ITS DIRECTORS, EMPLOYEES, AFFILIATES, OR AGENTS BE LIABLE FOR ANY INDIRECT, INCIDENTAL, SPECIAL, CONSEQUENTIAL, PUNITIVE, OR EXEMPLARY DAMAGES, INCLUDING BUT NOT LIMITED TO LOSS OF PROFITS, LOSS OF DATA, DEVICE MALFUNCTION, TAX PENALTIES, OVERDUE UTILITY FINES, OR FINANCIAL LOSSES ARISING FROM OR IN CONNECTION WITH YOUR USE OF OR INABILITY TO USE THE SERVICE.

9.2. IN JURISDICTIONS THAT DO NOT ALLOW THE EXCLUSION OR LIMITATION OF LIABILITY FOR CONSEQUENTIAL OR INCIDENTAL DAMAGES, OUR LIABILITY SHALL BE LIMITED TO THE GREATEST EXTENT PERMITTED BY LAW, NOT TO EXCEED THE TOTAL AMOUNT PAID BY YOU TO THE PROVIDER (IF ANY) OVER THE TWELVE (12) MONTHS PRECEDING THE CLAIM, OR \$50.00 USD, WHICHEVER IS LESS.

---

## 10. Modifications to Service & Terms

10.1. We reserve the right to modify, enhance, or discontinue any aspect of the Service, temporarily or permanently, with or without notice.

10.2. We may update these Terms periodically. Any revisions become effective immediately upon posting to this document. Your continued use of Novus Life after modifications constitutes your acceptance of the revised Terms.

---

## 11. Termination

11.1. You may terminate your relationship with the Service at any time by deleting your local database in **Settings $\rightarrow$ Purge Data** and closing your account.

11.2. The Provider may suspend or terminate your access to hosted cloud synchronization services immediately, without prior notice, if you breach any provision of these Terms or engage in abusive platform behavior.

---

## 12. Governing Law & Dispute Resolution

12.1. These Terms shall be construed and governed in accordance with international commercial law principles.

12.2. Any dispute, controversy, or claim arising out of or relating to this contract shall first be submitted to good-faith informal negotiation between the parties. If unresolved within sixty (60) days, disputes shall be submitted to confidential arbitration in accordance with UNCITRAL Arbitration Rules.

---

## 13. Contact & Support

For legal inquiries, terms clarification, or enterprise deployment agreements:
- **Project Repository:** [https://github.com/SGC-NOVUS/novus-life](https://github.com/SGC-NOVUS/novus-life)
- **Legal & Compliance Email:** `legal@novus-life.online`
- **Technical Support:** `support@novus-life.online`

---

*End of Terms of Service.*
