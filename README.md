# Awesome-R-D-Tax-Credit-Automation

# Top R&D Tax Credit Automation Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Qualified Research Expense Calculation, Claim Documentation & Audit Defense*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **R&D Tax Credit Automation**. These tools help startups and SMBs identify qualifying research activities, calculate Qualified Research Expenses (QREs), and prepare IRS Form 6765—turning a notoriously manual, documentation-heavy process into a structured workflow that can offset payroll taxes before profitability.

**Examples** include Gusto (via partners), Clarus R+D (now Arvo), MainStreet, Boast, Neo.Tax (Thomson Reuters), TaxTaker, Kruze Consulting, Fondo, Pilot, ADP SmartCompliance, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This is the **weakest category in the entire series** for genuine open-source alternatives, and the search results confirm it. No production-grade open-source R&D tax credit platform surfaced. The only relevant GitHub/Hugging Face artifacts are an **AI model card** (`Sovereign-Corporate-Fiscal-Intelligence-v1`) that calculates QREs and Form 6765 outputs in a transformer architecture—but it is an experimental model, not a compliance platform . **OpenAccountants** offers a cross-border R&D credit **matrix** (a reference document, not software) . The fundamental gap is liability: R&D tax claims require professional judgment, audit defense, and IRS-compliant documentation that no open-source project assumes.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Boast](https://www.boast.ai/en-us/platform)**  
  AI-powered R&D tax credit platform with direct integrations to JIRA, GitHub, QuickBooks, NetSuite, and ADP. Analyzes code commits, technical specs, and payroll data to identify qualifying activities against the IRS four-part test. Provides real-time credit estimation, contemporaneous documentation, and automated audit binders. SOC 2 Type II certified . **Best for**: software companies wanting deep technical data integration and audit-ready documentation.

- **[Neo.Tax (Thomson Reuters)](https://tax.thomsonreuters.com/en/corporation-solutions/c/neotax)**  
  R&D Credit Manager integrated with ONESOURCE Income Tax. Uses AI to ingest task-level data from payroll, project management, and ERP systems, then generates Form 6765, R&D studies, and Section 174 capitalization schedules. Claims customers save 150+ hours on data gathering and $100K–$500K on study fees . **Best for**: organizations already on Thomson Reuters ONESOURCE.

- **[MainStreet (formerly Mainstreet Tax Credits, now under Employer.com/Bench)](https://www.mainstreet.com/news/mainstreetrebrandannouncement)**  
  R&D tax credit software consolidated into a unified back-office platform alongside bookkeeping and tax filing. Automated tax credit discovery including R&D and payroll credits . **Best for**: startups wanting R&D credits bundled with bookkeeping and tax filing in one platform.

- **[Clarus R+D (acquired by Arvo)](https://pitchbook.com/profiles/company/431340-31)**  
  Cloud-based software simplifying the R&D tax credit process for SMBs. Founded 2016, acquired by Arvo in 2025 . Integrates with payroll providers for credit monetization. **Status**: Acquired—verify current product direction under Arvo ownership.

- **[ADP SmartCompliance Tax Credits](https://www.adp.com/what-we-offer/products/adp-smartcompliance/employment-tax-credits)**  
  Integrated tax credit module within ADP's compliance platform. Provides tools and specialists to assess qualified R&D activities, calculate credits, and integrate with payroll/HR/ERP systems. Performance-based pricing aligned to successful credit capture . **Best for**: organizations already using ADP for payroll and compliance.

- **[Kruze Consulting](https://kruzeconsulting.com/rd-tax-calculator/)**  
  Free R&D tax credit calculator based on Form 6765 methodology, plus full-service R&D tax credit preparation for VC-backed startups. Services include qualification assessment, credit calculation, and Form 6765 filing . **Best for**: seed/VC-backed startups wanting a free estimate before engaging professional services.

- **[Fondo](https://fondo.com/blog/fondo-rd-credits-faq)**  
  R&D tax credit service for startups with transparent fee structure (capped at 20% of credits, e.g., $20K fee on $100K credit). Connects to payroll systems (Gusto, Rippling, ADP, QuickBooks, etc.), prepares Form 6765, and handles payroll tax refunds . **Best for**: startups wanting done-for-you service with predictable pricing.

- **[Pilot](https://pilot.com/blog/pilot-rd-tax-credit-how-it-works)**  
  R&D tax credit preparation with a comprehensive R&D Study document built for audit defense. Process includes expert interview, technical narrative, financial documentation, and Form 6765 filing coordination . **Best for**: startups wanting a thorough, audit-ready study alongside bookkeeping services.

- **[TaxTaker](https://www.taxtaker.com/)**  
  R&D tax credit platform for startups and SMBs (limited search result coverage; included per user reference).

## Open-Source GitHub Projects

- **[Sovereign-Corporate-Fiscal-Intelligence-v1 (Hugging Face)](https://huggingface.co/ItsnotAilabs/Sovereign-Corporate-Fiscal-Intelligence-v1)**  
  Apache-2.0 PyTorch transformer model (1.4M parameters) with task-specific heads for **IRS Form 6765 R&D tax credit calculation**, Form 8974 payroll offset, and Section 174 amortization. Claims 99.42% calculation accuracy tested against IRS instructions and Treas. Reg. § 1.41-4 . **Critical caveat**: This is an **experimental AI model**, not a compliance platform. It performs arithmetic on input values but does not perform the four-part test assessment, documentation collection, or audit defense that actual R&D claims require. Treat as a research artifact, not a filing tool.

- **[OpenAccountants R&D Tax Credits Matrix](https://github.com/openaccountants/openaccountants/blob/main/skills/cross-border/rd-tax-credits-matrix.md)**  
  MIT-licensed reference document (Markdown) mapping R&D tax incentive regimes across 25+ jurisdictions—US Section 41, UK RDEC/ERIS, France CIR, Germany Forschungszulage, Canada SR&ED, and more. Covers eligibility tests, qualifying expenditure categories, benefit mechanisms, and calculation formulas . **Caveat**: This is **reference documentation**, not software. It helps an LLM or human understand R&D credits but does not automate claims.

### Additional Strong Open-Source Options

- **None identified.** The search results do not surface any production-grade open-source R&D tax credit automation platform. The two artifacts above are a model card and a reference matrix—neither replaces the professional judgment, documentation workflows, or audit liability that SaaS platforms and consultancies provide.

**Frameworks for building custom systems**: There is no coherent open-source stack for R&D tax credit automation. The closest starting points are the **Sovereign model card** for the calculation logic (QRE aggregation, Form 6765 line items) and the **OpenAccountants matrix** for jurisdictional rules. Building a functional system would require: activity capture from code repositories and project trackers (Boast's pattern), four-part test assessment by qualified professionals, contemporaneous documentation workflows, and audit trail generation—none of which open-source provides. Organizations with R&D credit exposure should treat this as a professional services engagement, not a software procurement.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Critical scope note**: No production-grade open-source R&D tax credit platform exists. The Sovereign model card is an experimental AI artifact , and the OpenAccountants matrix is reference documentation . Neither provides the four-part test assessment, documentation workflows, or audit defense that real R&D claims require. R&D tax credits are a **professional judgment domain**, not a pure calculation problem.
- **Acquisition status matters**: Clarus R+D was acquired by Arvo in 2025 . MainStreet was acquired by Employer.com and rebranded under Bench . Verify current product availability and support before committing.
- **Pricing and service models vary significantly**: Boast and Neo.Tax are technology platforms (quote-based) , while Fondo and Pilot are done-for-you services (Fondo caps fees at 20% of credits , Pilot produces a full R&D Study ). ADP integrates credits into its compliance platform . The "best" option depends on whether you want software, service, or both.
- **This list does not constitute tax, legal, or financial advice**; R&D tax credit eligibility and calculation must be evaluated by qualified professionals against your specific facts and jurisdiction.

---

**Made for startup founders, CFOs, and tax advisors evaluating R&D tax credit automation and service options.**  
Let's be honest about the limits of open-source in regulated, judgment-heavy tax domains.
