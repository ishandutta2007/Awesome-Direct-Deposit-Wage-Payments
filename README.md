# Awesome-Direct-Deposit-Wage-Payments

## Top Direct Deposit & Wage Payments Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on Automated Payroll Disbursements, ACH/SEPA/FedNow/UPI Bank Transfers, Double-Entry Payment Ledgers, Open Banking Verification & Treasury Orchestration*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Direct Deposit & Wage Payments**. These tools orchestrate automated employee and contractor payouts, generate NACHA/ISO 20022/SEPA bank payment files, verify bank account ownership, manage real-time double-entry financial ledgers, reconcile bank settlements, and automate tax withholding and compliance across payroll, fintech, and HR systems.



**Examples** include Gusto Direct Deposit, Stripe, Plaid, Dwolla, Modern Treasury, Mercury, Brex, Ramp, Rippling, and QuickBooks Payroll (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, double-entry payment ledgers (Formance, TigerBeetle, Blnk), NACHA/ISO 20022 payment file generators, open-source payroll engines, payment orchestrators, and core banking platforms — ideal for fintech engineers, payroll developers, CFOs, and payment infrastructure architects.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Product | Description | Pricing (Starting Tier) | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Stripe Connect & Payouts](https://stripe.com)** | Global programmable payments infrastructure enabling platforms and marketplaces to route funds, verify bank accounts, and disburse instant or scheduled direct deposits worldwide. | $0 platform fee (Stripe-managed pricing) or $2/active account/mo + 0.25% + $0.25/payout (custom pricing); 2.9% + $0.30/card charge. | Free forever infrastructure tier when Stripe handles end-user pricing; custom-pricing platforms incur $2/mo per active payout account. | $159B valuation |
| **[QuickBooks Payroll](https://intuit.com)** | Integrated small-business payroll service providing direct deposit runs, automated tax calculations/filings, and direct general ledger syncing with QuickBooks accounting. | Payroll Core starts at $45/mo base + $5/employee/mo. | 30-day free trial (covers base subscription fee only; excludes per-employee, contractor, and state tax setup fees). | ~$74B market cap ($21.45B FY26 revenue, Intuit) |
| **[Ramp](https://ramp.com)** | Corporate spend and accounts payable automation platform streamlining vendor onboarding, tax form (W-9/1099) collection, and multi-currency ACH/wire disbursements. | $0/user/mo (Free tier); Plus starts at $15/user/mo + team platform fee. | Free forever tier with unlimited cards and ACH/check bill pay; limited to 1 legal entity, basic approval workflows, and standard ERP integrations. | $60B valuation ($2B+ ARR) |
| **[Rippling Global Payroll & Payments](https://rippling.com)** | Unified workforce platform automating domestic direct deposits, international contractor payouts in local currencies, and automated payroll tax compliance. | Core HR starts at $8/user/mo + ~$35–$40/mo base; Payroll & Spend sold as add-ons (~$20–$30+/user/mo blended). | No general free trial for core HR/Payroll (14-day trial on select IT modules; up to 6 months free for eligible VC-backed startups). | $16.8B valuation ($1B+ ARR) |
| **[Brex](https://brex.com)** | AI-powered spend management and business account platform offering automated vendor/contractor bill pay, global wire/ACH payouts, and ERP reconciliation. | Essentials starts at $0/user/mo; Premium at $12/user/mo. | Free forever Essentials tier includes bill pay, reimbursements, and local wires; limited to 2 entities (max 1 global) and 1 local card program. | $12B+ peak valuation |
| **[Gusto Direct Deposit & Payroll](https://gusto.com)** | Full-service cloud payroll and HR platform offering automated same-day and next-day ACH direct deposits, automated federal/state tax filings, and contractor payouts. | Simple plan starts at $49/mo base + $6/person/mo. | No general free trial for core payroll (free account setup; billing starts upon activating payroll; limited trials on select add-ons). | $9.3B valuation ($1B+ TTM revenue) |
| **[Plaid (Auth & Transfer)](https://plaid.com)** | Open banking and payments network providing instant bank account authentication, routing/account number verification, balance checks, and automated ACH money movement. | Pay-as-you-go starts at ~$1.00–$1.25 one-time per Auth connection; Growth plans from ~$1,000/mo minimum. | Free tier capped at 10 live Production Items (connected bank accounts) plus unlimited Sandbox testing with mock data. | $8B valuation ($500M+ ARR) |
| **[Mercury](https://mercury.com)** | Business banking and treasury platform built for startups featuring API-driven ACH/wire batch payments, automated payroll funding, and granular team approval controls. | Standard starts at $0/mo; Plus at $35/mo ($29.90/mo annual); Pro at $350/mo ($299/mo annual). | Free forever Standard tier with $0 minimum balance, free ACH/domestic wires, and expense reimbursements capped at 5 active users/mo. | $5.2B valuation ($800M–$1B+ annualized revenue) |
| **[Modern Treasury](https://moderntreasury.com)** | Payment operations and ledgering software connecting directly to commercial banks to automate high-volume payouts, virtual accounts, approvals, and real-time reconciliation. | Platform access subscription + per-transaction rail fees (starts at ~$1,000+/mo under custom annual contracts). | No free tier or free trial (requires custom enterprise/mid-market contract and bank integration setup). | $2.2B valuation |
| **[Dwolla](https://dwolla.com)** | Account-to-account (A2A) payment API platform facilitating automated ACH transfers, Real-Time Payments (RTP), FedNow disbursements, and white-label payout workflows. | Platform base fee (~$100–$500+/mo) + per-transaction ACH/RTP/FedNow fees. | Free forever Sandbox environment mirroring the production API (no live production free trial; facilitator fees capped at 50% of transfer amount). | ~$84M valuation (Series E; acquired by NMI) |



## Open-Source GitHub Projects



- **[Formance Ledger (Numary)](https://github.com)**  

  Programmable, open-source double-entry financial ledger and payment orchestration engine written in Go for tracking multi-currency balances, payroll holds, and payout settlements.



- **[TigerBeetle](https://github.com)**  

  Mission-critical, distributed financial accounting database engineered in Zig for ultra-high-throughput, strictly serializable double-entry debit/credit transfers and ledger integrity.



- **[Blnk](https://github.com)**  

  Open-source financial ledger backend built in Go providing double-entry accounting, escrow/holding balances, reconciliation, and webhook notifications for fintech and payroll apps.



- **[Apache Fineract](https://github.com)**  

  Enterprise-grade open-source core banking platform offering deposit accounts, automated batch payment disbursements, double-entry accounting, and multi-currency ledgering.



- **[Mojaloop](https://github.com)**  

  Open-source real-time interoperable payment switch designed for instant push-payment clearing, settlement, and financial inclusion across banks and mobile money providers.



- **[Hyperswitch (Juspay)](https://github.com)**  

  Fast, modular open-source payments switch written in Rust providing unified payout APIs, smart payment routing, and reconciliation across global payment processors.



- **[Kill Bill](https://github.com)**  

  Battle-tested open-source billing and payments platform supporting automated payment runs, plugin-based bank/gateway connectors, and double-entry ledger integrations.



- **[Moov `ach` (NACHA File Generator & Parser)](https://github.com)**  

  Industry-standard open-source Go library, CLI, and HTTP server for reading, writing, validating, and batching US NACHA ACH direct deposit files.



- **[Moov `iso20022` & `wire` / `fednow`](https://github.com)**  

  Comprehensive open-source financial messaging libraries in Go for generating and parsing ISO 20022 (`pain.001`, `pacs.008`), Fedwire, and real-time bank transfer payloads.



- **[ISO20022.js](https://github.com)**  

  Modern open-source TypeScript SDK enabling developers to programmatically construct ISO 20022 XML payment initiation messages (`pain.001`) for automated bank batch transfers.



- **[ERPNext (Frappe HR & Payroll)](https://github.com)**  

  Complete open-source HR and Payroll suite featuring configurable salary structures, tax slab calculations, automated payroll runs, and bank payment export sheets.



- **[Odoo Community Edition (Payroll & Accounting)](https://github.com)**  

  Modular open-source business suite supporting employee salary rules, payslip batch generation, SEPA Credit Transfer (SCT) XML exports, and general ledger reconciliation.



- **[Horilla HRMS & Payroll](https://github.com)**  

  Modern open-source Human Resource Management and Payroll software built on Python/Django offering attendance-linked wage calculation, payslip generation, and employee portals.



- **[OrangeHRM](https://github.com)**  

  Widely deployed open-source HR information system providing employee bank detail management, leave/attendance tracking, and payroll export integrations.



- **[Payroll Engine (`payroll-engine`)](https://github.com)**  

  Extensible, open-source payroll calculation engine built in C#/.NET supporting country-agnostic wage rules, progressive tax brackets, retro-pay, and audit trails.



- **[Midaz (Lerian Studio)](https://github.com)**  

  Cloud-native, open-source multi-asset financial ledger engineered in Go and Rust for high-concurrency payment clearing, multi-entity accounting, and real-time balance tracking.



- **[GoCardless / Nordigen Open Banking Connectors (`enablebanking` / `yapily` community tools)](https://github.com)**  

  Open-source PSD2/Open Banking client libraries and account-information connectors for verifying IBAN ownership and initiating bank-to-bank transfers.



- **[hledger & Beancount (Payroll & Bank Reconciliation)](https://github.com)**  

  Plain-text double-entry accounting ecosystems used by engineering teams to model payroll liabilities, tax withholdings, and automated OFX/CSV bank payout reconciliation.



- **[Bigcapital](https://github.com)**  

  Open-source continuous accounting platform built with TypeScript for tracking payroll expenses, vendor bills, bank accounts, and automated statement reconciliation.



- **[Akaunting (with Payroll & Double-Entry Modules)](https://github.com)**  

  Free, self-hosted open-source accounting platform supporting employee wage tracking, vendor payments, bank feeds, and financial reporting.



### Additional Strong Open-Source Options



- **[Prowide Core / Prowide ISO 20022](https://github.com)** — Open-source Java framework for parsing, building, and validating SWIFT MT and ISO 20022 MX bank transfer messages.

- **[SEPA XML Generator (`sepaxml` in Python)](https://github.com)** — Lightweight, battle-tested open-source Python library for generating valid SEPA Credit Transfer (`pain.001.001.03`) direct deposit XML files.

- **[Temporal](https://github.com)** — Durable execution workflow engine widely used in modern fintech and payroll platforms to guarantee idempotent, exactly-once multi-step payout sagas.

- **[Vault / OpenBao](https://github.com)** — Open-source secrets and encryption engine used to tokenize sensitive employee bank routing/account numbers and sign bank SFTP/API payloads.

- **[Metabase](https://github.com)** — Open-source BI and analytics platform used by finance and payroll operations teams to audit payout batches, tax liabilities, and reconciliation exceptions.
