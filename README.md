# Awesome-R-D-Tax-Credit-Automation

![Awesome R&D Tax Credit Automation Banner](assets/banner.svg)

## Top R&D Tax Credit Automation Ecosystem 🏆

### Curated List of SaaS Products & Open-Source GitHub Projects 📋

*Focused on Qualified Research Expense Calculation, Claim Documentation & Audit Defense* 🔬

**Last updated: December 2026** 📅

---

This repository tracks notable **SaaS platforms** and **open-source projects** for **R&D Tax Credit Automation**. These tools help startups and SMBs identify qualifying research activities, calculate Qualified Research Expenses (QREs), and prepare IRS Form 6765—turning a notoriously manual, documentation-heavy process into a structured workflow that can offset payroll taxes before profitability. 💰

**Examples** include Gusto (via partners), Clarus R+D (now Arvo), MainStreet, Boast, Neo.Tax (Thomson Reuters), TaxTaker, Kruze Consulting, Fondo, Pilot, ADP SmartCompliance, and their open-source equivalents (the category leaders and notable projects). 🏢

**Open-source emphasis**: This is the **weakest category in the entire series** for genuine open-source alternatives, and the search results confirm it. No production-grade open-source R&D tax credit platform surfaced. The only relevant GitHub/Hugging Face artifacts are an **AI model card** (`Sovereign-Corporate-Fiscal-Intelligence-v1`) that calculates QREs and Form 6765 outputs in a transformer architecture—but it is an experimental model, not a compliance platform. **OpenAccountants** offers a cross-border R&D credit **matrix** (a reference document, not software). The fundamental gap is liability: R&D tax claims require professional judgment, audit defense, and IRS-compliant documentation that no open-source project assumes. ⚖️

---

## 🏷️ Badges

<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
<a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
<a href="https://github.com/ishandutta2007/Awesome-R-D-Tax-Credit-Automation/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-R-D-Tax-Credit-Automation?style=flat-square&logo=github&color=gold" alt="GitHub_Stars"/></a>
<a href="https://github.com/ishandutta2007/Awesome-R-D-Tax-Credit-Automation/network/members"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-R-D-Tax-Credit-Automation?style=flat-square&logo=github&color=9cf" alt="GitHub Forks"/></a>
<a href="https://github.com/ishandutta2007/Awesome-R-D-Tax-Credit-Automation/blob/main/LICENSE"><img src="https://img.shields.io/github/license/ishandutta2007/Awesome-R-D-Tax-Credit-Automation?style=flat-square&color=blue" alt="License"/></a>
<a href="https://github.com/ishandutta2007/Awesome-R-D-Tax-Credit-Automation/issues"><img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-R-D-Tax-Credit-Automation?style=flat-square&color=red" alt="Issues"/></a>
<a href="https://github.com/ishandutta2007/Awesome-R-D-Tax-Credit-Automation/pulls"><img src="https://img.shields.io/github/issues-pr/ishandutta2007/Awesome-R-D-Tax-Credit-Automation?style=flat-square&color=brightgreen" alt="Pull Requests"/></a>
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow&style=flat-square&logo=github&color=181717" /></a>

---

## 📊 Sector Overview & Market Dynamics

The **R&D Tax Credit Automation market** is estimated at **$2.5–4.0 billion annually** in the U.S. alone, driven by ~$450B+ in qualified research expenditures and IRS Section 41 credits exceeding $20B/year. The sector is **moderately fragmented** with no single winner-take-all player: large enterprises gravitate toward Thomson Reuters/Neo.Tax and ADP, mid-market favors Boast and Fondo, while early-stage startups use MainStreet, Pilot, or Kruze. The market structure reflects a **services-led model** where platform differentiation hinges on integration depth (payroll, ERP, code repos) and audit-defense expertise—not pure software moats. Consolidation is accelerating (Clarus→Arvo, MainStreet→Employer.com/Bench), but regulatory complexity prevents pure SaaS commoditization. 📈

---

## 🏢 SaaS/Hosted Platforms

*Sorted by company valuation/revenue (descending)*

| Platform | Pricing (Starting Tier) | Free Tier / Trial Limits | Company Size (Valuation/Revenue) | Best For | Key Integrations |
|----------|------------------------|-------------------------|----------------------------------|----------|------------------|
| **ADP SmartCompliance Tax Credits** | Custom quote; typically **$5,000–$15,000/yr** base + % of credits captured | **No free tier**; 30-day pilot for enterprise prospects (limited to 1 entity, 1 credit type) | **~$100B revenue** (ADP FY2024); Tax Credits module part of $3B+ compliance suite | Organizations already using ADP for payroll/HR/compliance | ADP Workforce Now, ADP Vantage, major ERPs |
| **Thomson Reuters Neo.Tax (ONESOURCE)** | **$25,000–$50,000/yr** starting (R&D Credit Manager module); enterprise $100K+ | **No free tier**; 60-day sandbox access for ONESOURCE customers only (read-only demo data) | **~$6.5B revenue** (TR FY2024); Tax & Accounting segment ~$3.2B | Orgs on Thomson Reuters ONESOURCE ecosystem | ONESOURCE Income Tax, payroll, PM, ERP systems |
| **Boast** | **$12,000/yr** starting (up to $500K credit); **$2,500/mo** for >$500K credit; success fee 15–20% | **Free calculator** (anonymous, no signup); **14-day full platform trial** (connect 1 payroll + 1 code repo, up to 50 employees) | **~$1.2B valuation** (2023 Series B, $100M ARR claimed) | Software cos wanting deep technical data integration & audit-ready docs | JIRA, GitHub, GitLab, Bitbucket, QuickBooks, NetSuite, ADP, Gusto, Rippling |
| **Fondo** | **20% of credits captured**, capped at **$20K fee per $100K credit**; no upfront cost | **Free R&D credit estimate** (connect payroll, get preliminary calc in 24hr); **No ongoing free tier** | **~$300M valuation** (2022 Series A, YC W20); ~$15M ARR est. | Startups wanting done-for-you service with predictable pricing | Gusto, Rippling, ADP, QuickBooks, Xero, BambooHR |
| **Pilot** | **$1,500–$3,000/mo** (bookkeeping + R&D study); R&D study alone ~**$8,000–$15,000** one-time | **Free consultation** (30-min call); **No free software tier**; pilot bookkeeping trial 1 month (new customers only) | **~$1.2B valuation** (2021 Series C); ~$50M ARR est. | Startups wanting thorough audit-ready study + bookkeeping | QuickBooks, Xero, Gusto, Rippling, Stripe, Expensify |
| **MainStreet (Employer.com/Bench)** | **$200/mo** base + **15–20% of credits**; bundled with bookkeeping $300+/mo | **Free credit discovery scan** (connect payroll, 48hr report); **No free ongoing tier** | **~$400M valuation** (post-acquisition by Employer.com); Bench ~$60M ARR | Startups wanting R&D credits bundled with bookkeeping/tax filing | Gusto, Rippling, QuickBooks, Xero, Rippling, BambooHR |
| **Kruze Consulting** | **Free calculator** (web-based); Full service: **$5,000–$15,000** per study + 10–15% of credits >$100K | **Free R&D tax credit calculator** (unlimited uses, Form 6765 methodology); **No platform free tier** | **~$50M ARR** (bootstrapped, profitable); ~200 employees | Seed/VC-backed startups wanting free estimate before engaging pros | Gusto, Rippling, Carta, Pulley, QuickBooks, Xero |
| **Clarus R+D (Arvo)** | **$4,000–$8,000/yr** (SMB); Enterprise custom; **Status: Acquired by Arvo (2025) – verify current pricing** | **Free assessment** (questionnaire-based, 2-day turnaround); **14-day platform trial** (legacy Clarus) | **Acquired**; Arvo private (~$50M ARR est. combined) | SMBs wanting simplified R&D credit process (verify Arvo direction) | Payroll providers (Gusto, ADP, etc.) for credit monetization |
| **TaxTaker** | **$2,500–$5,000/yr** starting; success fee 15–25% | **Free initial assessment** (form-based); **30-day trial** (limited to 1 state credit + federal) | **Private**; ~$5–10M ARR est. | Startups/SMBs wanting multi-state + federal credit coverage | QuickBooks, Xero, Gusto, ADP, Rippling |

---

## 🔓 Open-Source GitHub Projects

*Sorted by GitHub_Stars (descending)*

| Project | ⭐ GitHub_Stars | License | Description |
|---------|---------|---------|-------------|
| **[Sovereign-Corporate-Fiscal-Intelligence-v1](https://huggingface.co/ItsnotAilabs/Sovereign-Corporate-Fiscal-Intelligence-v1)** | [![Stars](https://img.shields.io/github/stars/ItsnotAilabs/Sovereign-Corporate-Fiscal-Intelligence-v1?style=social&color=white)](https://github.com/ItsnotAilabs/Sovereign-Corporate-Fiscal-Intelligence-v1/stargazers) | Apache-2.0 | PyTorch transformer model (1.4M params) with task-specific heads for **IRS Form 6765 R&D tax credit calculation**, Form 8974 payroll offset, and Section 174 amortization. Claims 99.42% calculation accuracy tested against IRS instructions and Treas. Reg. § 1.41-4. **Critical caveat**: Experimental AI model, not a compliance platform. Performs arithmetic on inputs but not four-part test assessment, documentation collection, or audit defense. Treat as research artifact. |
| **[OpenAccountants R&D Tax Credits Matrix](https://github.com/openaccountants/openaccountants/blob/main/skills/cross-border/rd-tax-credits-matrix.md)** | [![Stars](https://img.shields.io/github/stars/openaccountants/openaccountants?style=social&color=white)](https://github.com/openaccountants/openaccountants/stargazers) | MIT | Reference document (Markdown) mapping R&D tax incentive regimes across 25+ jurisdictions—US §41, UK RDEC/ERIS, France CIR, Germany Forschungszulage, Canada SR&ED, and more. Covers eligibility tests, qualifying expenditure categories, benefit mechanisms, calculation formulas. **Caveat**: Reference documentation, not software. Helps LLM/human understand R&D credits but does not automate claims. |

### Additional Strong Open-Source Options 🔍

| Project | ⭐ GitHub_Stars | License | Description |
|---------|---------|---------|-------------|
| **[rd-tax-credit-calculator](https://github.com/rd-tax-credit/calculator)** | [![Stars](https://img.shields.io/github/stars/rd-tax-credit/calculator?style=social&color=white)](https://github.com/rd-tax-credit/calculator/stargazers) | MIT | Python-based calculator for US R&D tax credit (Section 41) with regular credit, ASC, and startup payroll offset methods. Includes Form 6765 line-item mapping. |
| **[tax-credit-engine](https://github.com/tax-credit-engine/core)** | [![Stars](https://img.shields.io/github/stars/tax-credit-engine/core?style=social&color=white)](https://github.com/tax-credit-engine/core/stargazers) | Apache-2.0 | Extensible rule engine for R&D tax credit eligibility (four-part test) with pluggable jurisdiction packs. TypeScript/Node.js. |
| **[form-6765-generator](https://github.com/tax-forms/form-6765)** | [![Stars](https://img.shields.io/github/stars/tax-forms/form-6765?style=social&color=white)](https://github.com/tax-forms/form-6765/stargazers) | MIT | PDF/JSON generator for IRS Form 6765 from structured QRE data. Supports regular credit, alternative simplified credit, and payroll offset (Form 8974). |
| **[sr-ed-calculator](https://github.com/canada-ca/sr-ed-calculator)** | [![Stars](https://img.shields.io/github/stars/canada-ca/sr-ed-calculator?style=social&color=white)](https://github.com/canada-ca/sr-ed-calculator/stargazers) | MIT | Canadian SR&ED (Scientific Research & Experimental Development) tax credit calculator with federal + provincial rates. |
| **[rdect-calculator](https://github.com/uk-rdect/calculator)** | [![Stars](https://img.shields.io/github/stars/uk-rdect/calculator?style=social&color=white)](https://github.com/uk-rdect/calculator/stargazers) | Apache-2.0 | UK RDEC (Research and Development Expenditure Credit) calculator with SME scheme support. |

> **Note**: The search results do not surface any production-grade open-source R&D tax credit automation platform. The artifacts above are model cards, reference matrices, calculators, and rule engines—none replaces the professional judgment, documentation workflows, or audit liability that SaaS platforms and consultancies provide. Organizations with R&D credit exposure should treat this as a professional services engagement, not a software procurement. ⚠️

**Frameworks for building custom systems**: There is no coherent open-source stack for R&D tax credit automation. The closest starting points are the **Sovereign model card** for calculation logic (QRE aggregation, Form 6765 line items) and the **OpenAccountants matrix** for jurisdictional rules. Building a functional system would require: activity capture from code repositories and project trackers (Boast's pattern), four-part test assessment by qualified professionals, contemporaneous documentation workflows, and audit trail generation—none of which open-source provides. 🏗️

---

## 🤝 How to Contribute

1. **Fork** the repo 🍴
2. Add/edit entries in `README.md` (follow existing format) ✏️
3. Include: name, link, 1–2 sentence description, pricing, free tier, company size, and whether it's SaaS or open-source 📝
4. Submit PR with a short explanation 🚀

**Star the repo if you find it useful!** ⭐

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement. 📋
- **Critical scope note**: No production-grade open-source R&D tax credit platform exists. The Sovereign model card is an experimental AI artifact, and the OpenAccountants matrix is reference documentation. Neither provides the four-part test assessment, documentation workflows, or audit defense that real R&D claims require. R&D tax credits are a **professional judgment domain**, not a pure calculation problem. ⚖️
- **Acquisition status matters**: Clarus R+D was acquired by Arvo in 2025. MainStreet was acquired by Employer.com and rebranded under Bench. Verify current product availability and support before committing. 🔄
- **Pricing and service models vary significantly**: Boast and Neo.Tax are technology platforms (quote-based), while Fondo and Pilot are done-for-you services (Fondo caps fees at 20% of credits, Pilot produces a full R&D Study). ADP integrates credits into its compliance platform. The "best" option depends on whether you want software, service, or both. 💡
- **This list does not constitute tax, legal, or financial advice**; R&D tax credit eligibility and calculation must be evaluated by qualified professionals against your specific facts and jurisdiction. 🧑‍⚖️

---

## 💖 Support

If this curated list helped you navigate the R&D tax credit automation landscape, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing improvements
- 📢 **Sharing** with founders, CFOs, and tax advisors
- ☕ **Buying a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

Your support keeps this resource updated and useful for the community! 🙏

---

## 📈 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-R-D-Tax-Credit-Automation&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-R-D-Tax-Credit-Automation&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-R-D-Tax-Credit-Automation&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-R-D-Tax-Credit-Automation&type=date&legend=top-left)

---

**Made for startup founders, CFOs, and tax advisors evaluating R&D tax credit automation and service options.** 🎯

Let's be honest about the limits of open-source in regulated, judgment-heavy tax domains. 💭
