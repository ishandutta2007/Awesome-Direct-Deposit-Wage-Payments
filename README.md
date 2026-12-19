<p align="center">
  <img src="assets/banner.svg" alt="Awesome Direct Deposit & Wage Payments Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" />
  <img src="https://img.shields.io/badge/FinTech-Payroll%20%26%20ACH-0ea5e9?style=flat-square" alt="FinTech Payroll & ACH" />
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 💸 Awesome Direct Deposit & Wage Payments

> **Curated List of SaaS/Commercial Payroll Platforms & Open-Source Fintech Payment Infrastructure**  
> *Focused on Automated Payroll Disbursements, ACH / SEPA / FedNow / UPI Bank Transfers, Double-Entry Payment Ledgers, ISO 20022 / NACHA File Generation, Open Banking Verification & Treasury Orchestration.*

**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source GitHub projects** for **Direct Deposit & Wage Payments**. Whether you are building an automated employee and contractor payout engine, generating NACHA/ISO 20022/SEPA bank payment files, verifying bank account ownership, or managing real-time double-entry financial ledgers, this guide provides vetted tools for fintech engineers, payroll developers, CFOs, and payment infrastructure architects.

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [💼 SaaS/Hosted Platforms](#-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [📈 Star History](#-star-history)
- [🤝 How to Contribute](#-how-to-contribute)
- [💖 Support](#-support)

---

## 📊 Sector Overview & Market Dynamics

The global **Direct Deposit Payroll Software** market is valued at approximately **$3.50 billion** (within the broader **$13.6B–$14.7B** global payroll software market) and is growing at ~**8.1% CAGR**, with direct deposit adoption surpassing **95.8%** of employees. The sector is **moderately consolidated at the enterprise apex** (anchored by incumbents like Intuit, ADP, and Workday alongside high-growth platforms like Stripe, Ramp, and Rippling) while remaining **highly fragmented across the mid-market, SME, and regional compliance tiers** with thousands of localized payroll and payment-rail providers.

---

## 💼 SaaS/Hosted Platforms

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

---

## 🛠️ Open-Source GitHub Projects

*Sorted by GitHub Stars_Count (descending).*

- **[Hyperswitch (Juspay)](https://github.com/juspay/hyperswitch)** <a href="https://github.com/juspay/hyperswitch/stargazers"><img src="https://img.shields.io/github/stars/juspay/hyperswitch?style=social&color=white" alt="GitHub_Stars"/></a>  
  Fast, modular open-source payments switch written in Rust providing unified payout APIs, smart payment routing, and reconciliation across global payment processors.

- **[Metabase](https://github.com/metabase/metabase)** <a href="https://github.com/metabase/metabase/stargazers"><img src="https://img.shields.io/github/stars/metabase/metabase?style=social&color=white" alt="GitHub_Stars"/></a>  
  Open-source BI and analytics platform used by finance and payroll operations teams to audit payout batches, tax liabilities, and reconciliation exceptions.

- **[TigerBeetle](https://github.com/tigerbeetle/tigerbeetle)** <a href="https://github.com/tigerbeetle/tigerbeetle/stargazers"><img src="https://img.shields.io/github/stars/tigerbeetle/tigerbeetle?style=social&color=white" alt="GitHub_Stars"/></a>  
  Mission-critical, distributed financial accounting database engineered in Zig for ultra-high-throughput, strictly serializable double-entry debit/credit transfers and ledger integrity.

- **[Temporal](https://github.com/temporalio/temporal)** <a href="https://github.com/temporalio/temporal/stargazers"><img src="https://img.shields.io/github/stars/temporalio/temporal?style=social&color=white" alt="GitHub_Stars"/></a>  
  Durable execution workflow engine widely used in modern fintech and payroll platforms to guarantee idempotent, exactly-once multi-step payout sagas.

- **[Akaunting](https://github.com/akaunting/akaunting)** <a href="https://github.com/akaunting/akaunting/stargazers"><img src="https://img.shields.io/github/stars/akaunting/akaunting?style=social&color=white" alt="GitHub_Stars"/></a>  
  Free, self-hosted open-source accounting platform supporting employee wage tracking, vendor payments, bank feeds, and financial reporting.

- **[Kill Bill](https://github.com/killbill/killbill)** <a href="https://github.com/killbill/killbill/stargazers"><img src="https://img.shields.io/github/stars/killbill/killbill?style=social&color=white" alt="GitHub_Stars"/></a>  
  Battle-tested open-source billing and payments platform supporting automated payment runs, plugin-based bank/gateway connectors, and double-entry ledger integrations.

- **[OpenBao](https://github.com/openbao/openbao)** <a href="https://github.com/openbao/openbao/stargazers"><img src="https://img.shields.io/github/stars/openbao/openbao?style=social&color=white" alt="GitHub_Stars"/></a>  
  Open-source secrets and encryption engine used to tokenize sensitive employee bank routing/account numbers and sign bank SFTP/API payloads.

- **[Apache Fineract](https://github.com/apache/fineract)** <a href="https://github.com/apache/fineract/stargazers"><img src="https://img.shields.io/github/stars/apache/fineract/stargazers?style=social&color=white" alt="GitHub_Stars"/></a>  
  Enterprise-grade open-source core banking platform offering deposit accounts, automated batch payment disbursements, double-entry accounting, and multi-currency ledgering.

- **[Formance Ledger](https://github.com/formancehq/ledger)** <a href="https://github.com/formancehq/ledger/stargazers"><img src="https://img.shields.io/github/stars/formancehq/ledger?style=social&color=white" alt="GitHub_Stars"/></a>  
  Programmable, open-source double-entry financial ledger and payment orchestration engine written in Go for tracking multi-currency balances, payroll holds, and payout settlements.

- **[Moov ACH](https://github.com/moov-io/ach)** <a href="https://github.com/moov-io/ach/stargazers"><img src="https://img.shields.io/github/stars/moov-io/ach?style=social&color=white" alt="GitHub_Stars"/></a>  
  Go library and HTTP server for reading, writing, and validating NACHA-compliant ACH files—heavily used for U.S. payroll and direct deposit processing.

- **[Blnk](https://github.com/blnkfinance/blnk)** <a href="https://github.com/blnkfinance/blnk/stargazers"><img src="https://img.shields.io/github/stars/blnkfinance/blnk?style=social&color=white" alt="GitHub_Stars"/></a>  
  Open-source financial ledger backend built in Go providing double-entry accounting, escrow/holding balances, reconciliation, and webhook notifications for fintech and payroll apps.

- **[Mojaloop](https://github.com/mojaloop/mojaloop)** <a href="https://github.com/mojaloop/mojaloop/stargazers"><img src="https://img.shields.io/github/stars/mojaloop/mojaloop?style=social&color=white" alt="GitHub_Stars"/></a>  
  Open-source real-time interoperable payment switch designed for instant push-payment clearing, settlement, and financial inclusion across banks and mobile money providers.

- **[Prowide ISO 20022](https://github.com/prowide/prowide-iso20022)** <a href="https://github.com/prowide/prowide-iso20022/stargazers"><img src="https://img.shields.io/github/stars/prowide/prowide-iso20022?style=social&color=white" alt="GitHub_Stars"/></a>  
  Open-source Java framework for parsing, building, and validating SWIFT MT and ISO 20022 MX bank transfer messages.

- **[PayrollEngine](https://github.com/Payroll-Engine/PayrollEngine)** <a href="https://github.com/Payroll-Engine/PayrollEngine/stargazers"><img src="https://img.shields.io/github/stars/Payroll-Engine/PayrollEngine?style=social&color=white" alt="GitHub_Stars"/></a>  
  Extensible, open-source payroll calculation engine built in C#/.NET supporting country-agnostic wage rules, progressive tax brackets, retro-pay, and audit trails.

- **[Moov ISO 20022](https://github.com/moov-io/iso20022)** <a href="https://github.com/moov-io/iso20022/stargazers"><img src="https://img.shields.io/github/stars/moov-io/iso20022?style=social&color=white" alt="GitHub_Stars"/></a>  
  Go library and API for reading, writing, and validating ISO 20022 financial messages (`pain`, `pacs`, `camt`).

- **[pain001](https://github.com/sebastienrousseau/pain001)** <a href="https://github.com/sebastienrousseau/pain001/stargazers"><img src="https://img.shields.io/github/stars/sebastienrousseau/pain001?style=social&color=white" alt="GitHub_Stars"/></a>  
  Python library for generating and validating ISO 20022 payment initiation files (`pain.001`, `pain.008`) from CSV, JSON, or SQLite for modern global bank transfers.

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Direct-Deposit-Wage-Payments&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Direct-Deposit-Wage-Payments&type=date&legend=top-left)

---

## 🤝 How to Contribute

Contributions are welcome! Open a Pull Request to add or update SaaS platforms or open-source payroll/payment projects. Please keep descriptions factual, include official links, and follow the existing table/list formatting.

---

## 💖 Support

Thank you for visiting **Awesome Direct Deposit & Wage Payments**! 🙏  
If you found this curated list helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new tools
- 📢 **Sharing** it with your team or fintech community

<a href="https://github.com/sponsors/ishandutta2007"><img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-Sponsor%20on%20GitHub-ea4aaa?style=for-the-badge&logo=github-sponsors" alt="Sponsor on GitHub" /></a>
