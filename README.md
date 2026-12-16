# Awesome-People-Analytics

# Top People Analytics Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Workforce Intelligence, Attrition Prediction & Self-Hosted Analytics Foundations*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **People Analytics**. These tools help HR, finance, and business leaders understand workforce composition, predict attrition risk, analyze compensation equity, and plan headcount—moving from static HR reports to continuous, evidence-based workforce intelligence.

**Examples** include ADP People Analytics, Visier, ChartHop, Culture Amp, Lattice, One Model, Crunchr, Orgnostic, Peakon, Qualtrics, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine but fragmented open-source presence**, concentrated in **attrition prediction pipelines and HRMS foundations** rather than full people analytics platforms. **Talent Risk Engine** is a notable MIT-licensed project with multi-factor flight risk scoring, skills intelligence, and succession planning support . The gap versus SaaS is **enterprise data integration, governance, and benchmarking**—ADP DataCloud unifies payroll, benefits, time, talent, and recruiting data with industry benchmarks , while open-source projects typically analyze a single HR dataset.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[ADP People Analytics (DataCloud)](https://www.adp.com/)**  
  Named a Leader in Everest Group's People Analytics Platforms PEAK Matrix® 2026 . **DataCloud** unifies people data across payroll, benefits, time, talent, and recruiting into a single source of truth, with curated dashboards and guided insights on headcount, turnover, span of control, and total workforce cost . **Key differentiator**: monthly-refreshed benchmarking engine with market compensation benchmarks, talent market insights, and a hybrid job construct for accurate mapping of non-standard roles . **Enhanced Insights** adds natural-language analytics via ADP Assist and is priced at **$3.00 per employee per month** (first payment 100% off); it is available only to clients who use People Analytics powered by ADP DataCloud—ask ADP for that price separately . **Best for**: ADP payroll clients wanting embedded analytics with peer benchmarking.

- **[Visier](https://www.visier.com/)**  
  People analytics platform with **Vee AI Agent** experiencing 40% customer adoption increase and 100% active user increase . **Model Context Protocol (MCP)** integration with OpenAI ChatGPT and Anthropic Claude opens a "single front door" for agentic platforms . **14 new extensions** released in 2025 including point-of-sale and travel expenses for finance teams—the POS extension provides insights into how staffing and onboarding relate to store-level efficiency and sales performance . **Roadmap**: skills-informed talent strategy with skill-fit calculation, planning models that push data via API to FP&A systems . **Best for**: enterprises wanting AI-driven people analytics with broad data integration and agentic intelligence.

- **[ChartHop](https://www.charthop.com/)**  
  AI-powered people operations platform connecting workforce, business, and financial data . **Ask ChartHop** now pulls from Salesforce pipeline metrics, Zendesk support tickets, and custom business datasets alongside HR data—Finance and People teams can ask questions like "Show me sales performance based on quotas by territory" without an analyst . **AI Pro** module adds agentic actions, custom agents with guardrails, Slack/Teams integration, per-user external tool connections (Salesforce, Notion, GitHub), MCP support for read/write access, and full audit trail . **Impact Dashboard** for Finance-ready headcount planning shows planned headcount, new roles, departures, and total cost change with waterfall charts and drillable pivot tables . **Nine Box** talent matrix in Data Explorer (scales to 12-box/16-box) runs on live people data . **Best for**: HR and Finance teams wanting shared headcount planning on a live organizational model with agentic AI.

- **[Culture Amp](https://www.cultureamp.com/)**  
  People Analytics module with **retention, comp ratio, promotion rate, and internal mobility** metrics; cross-platform data combining engagement, performance, and demographics . **Explore Data** natural-language interface helps HR teams ask questions without writing queries . **Scenarios** feature (coming soon) for headcount and turnover forecasting based on real trends . **Culture Intelligence** blends AI, people science, and organizational context for tailored insights . **Best for**: organizations wanting engagement data integrated with people analytics.

- **[Lattice](https://lattice.com/)**  
  **Lattice MCP** (early access) pulls reviews, 1:1 notes, feedback, goals, and updates into AI chat interfaces . **AI Agent in 1:1s** (summer 2026) captures recaps, action items, and talking points for personalized coaching . **Evidence-based review drafts** grounded in real performance context from 1:1s, goals, feedback, and prior reviews . **Auto-generated calibration groups** based on employee attributes and **Calibration Insights** flagging outlier ratings with suggested discussion questions . **Instant Data Visualization** lets the AI Agent pull charts on demand . **Best for**: teams wanting AI-assisted performance reviews and calibration grounded in real work data.

- **[One Model](https://www.onemodel.co/)**  
  People Data Cloud with **open architecture**—bring your own data models and methodologies . Adapts to changing priorities (e.g., adding badging systems or collaboration tools for flexible work analysis) without waiting on IT or starting from scratch . No cookie-cutter dashboards; the platform adapts to your strategy rather than the reverse . **Best for**: organizations wanting a flexible platform that evolves with changing workforce questions.

- **[Crunchr](https://www.crunchr.com/)**  
  People analytics with **400+ metric definitions** out of the box, **unlimited users at every tier**, and **field-level access control** . **Provenance**: every number's source and calculation route is visible, so teams spend less time reconciling figures . Built under European data protection requirements with audit trails, anonymization thresholds, and data residency choice . **Implementation**: typically live in weeks with a Crunchr data engineer from week one . **Best for**: European organizations wanting governed, traceable workforce numbers with unlimited user access.

- **[Orgnostic](https://www.orgnostic.com/)**  
  People analytics platform specializing in **strategic insights for HR leaders**—integrating HR data, generating predictive insights, facilitating data storytelling, consolidating scattered HR data, and producing automated reports and data health checks . Founded 2019, based in Belgrade, Serbia . **Best for**: HR leaders wanting data consolidation and storytelling support.

- **[Peakon (Workday)](https://www.workday.com/)**  
  Employee voice platform with engagement drivers and sub-drivers exposed via API for granular organizational analysis . **Best for**: organizations wanting engagement driver data integrated with broader people analytics.

- **[Qualtrics](https://www.qualtrics.com/)**  
  Employee experience platform with continuous listening across surveys, lifecycle moments, and feedback channels . **EX25 methodology** based on 32 million employee responses for benchmarked insights . **Automated topic analysis** surfaces themes and sentiment from open-text responses in minutes . **Personalized action recommendations** turn team feedback into manager-specific next steps . **Best for**: organizations wanting survey-driven engagement analytics with action planning.

## Open-Source GitHub Projects

- **[Talent Risk Engine (Prometheus)](https://github.com/Jojobeans1981/talent-risk-engine)**  
  MIT-licensed HR analytics platform using machine learning to flag employee retention risk and recommend interventions . **Flight Risk Prediction**: multi-factor analysis across 6 dimensions (tenure, performance, salary, engagement, promotion timeline, manager relationships) with real-time scoring and Low/Medium/High classification . **Skills Intelligence**: automated skill extraction, gap analysis, emerging skills tracking, and team skill distribution . **Vulnerability Assessment**: individual risk scoring, critical role analysis, and succession planning support . **Advanced Analytics**: team-level insights, trend analysis, executive dashboards, and export capabilities . **Tech stack**: Node.js 16+, CSV/JSON processing, statistical analysis . **Best for**: teams wanting a working flight-risk and skills-gap analytics engine with MIT licensing.

### Additional Strong Open-Source Options

- **Open-source people analytics repositories** — GitHub topic search surfaces numerous projects focused on employee attrition prediction with SHAP explainability, XGBoost models, and Streamlit dashboards. Quality and maturity vary widely; evaluate maintenance status and documentation before committing.
- **HRMS foundations with analytics** — Frappe HR, Horilla HRMS, and OrangeHRM provide employee data foundations that can feed custom people analytics pipelines, though they do not ship prebuilt analytics dashboards.

**Frameworks for building custom systems**: For **flight risk and skills intelligence**, **Talent Risk Engine** provides a working MIT-licensed reference with multi-dimensional risk scoring and succession planning support . For **attrition prediction pipelines**, open-source repositories on GitHub demonstrate SHAP explainability and XGBoost modeling patterns—use as reference architectures rather than production platforms. **No open-source project matches ADP DataCloud's payroll-based benchmarking , Visier's MCP integration and agentic intelligence , or ChartHop's Finance-ready headcount planning with live org data **—those are commercial differentiators.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Open-source people analytics is attrition-prediction-heavy**: GitHub topic search surfaces projects focused on employee attrition prediction with SHAP, XGBoost, and Streamlit dashboards. **No open-source project matches the breadth of ADP DataCloud's payroll-based benchmarking , Visier's agentic AI and MCP integration , or ChartHop's Finance-ready headcount planning **.
- **ADP pricing requires careful reading**: Enhanced Insights costs **$3.00 per employee per month** but is available only to clients who use People Analytics powered by ADP DataCloud—price both products together . Enhanced Insights is required for saving, exporting, and sharing data across the organization, and for Power BI/Tableau connectors .
- **Data ownership terms matter**: Under Enhanced Insights terms, customers have **no ownership interest in aggregated, anonymized data**; ask ADP in writing what happens to your data when the contract ends .
- **Open-source HRMS platforms model employees, not analytics**: Frappe HR, Horilla, and OrangeHRM provide employee data foundations but do not ship prebuilt people analytics dashboards—custom development is required.

---

**Made for HR analysts, people-ops teams, and developers evaluating people analytics and workforce intelligence infrastructure.**  
Let's be honest about the gap between enterprise people analytics platforms and open-source attrition prediction engines.
