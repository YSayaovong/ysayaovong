# Yengkong Sayaovong

## CAD Application Support & Engineering Systems Portfolio

Milwaukee, Wisconsin · [Portfolio website](https://ysayaovong.github.io/ysayaovong/) · [Résumé](https://ysayaovong.github.io/ysayaovong/resume.html) · [LinkedIn](https://www.linkedin.com/in/yengkongsayaovong/)

I’m a Mechanical Designer at GE Vernova pursuing **CAD Application Support** and **Engineering Configuration Analyst** roles.

## Professional experience

- **Creo Parametric troubleshooting** — Investigate model dependencies, missing parameters, and regeneration failures. Guide designers through troubleshooting and train new team members on detailing standards.
- **Engineering release and configuration** — Review drawings, revisions, and bills of materials (BOMs). Use SAP S/4HANA Engineering Change Management and TDMS to check engineering records and verify nameplate data.
- **Manufacturing support** — Investigate dimensional, material, assembly, and documentation discrepancies with manufacturing teams.

## CAD support and engineering configuration projects

These independent projects use synthetic data and illustrative assumptions.

- **[Creo CAD Configuration Validation Toolkit](https://github.com/YSayaovong/Creo-CAD-Application-Support-Toolkit)** — Validates synthetic Creo-style CSV metadata for missing parameters, unresolved model references, and reported regeneration problems. Generates a JSON report with issue severity and suggested investigation steps.
- **[Engineering Change & Revision Tracker](https://github.com/YSayaovong/Engineering-Change-Revision-Tracker)** — Models change requests from draft through release. A Python CLI enforces approval transitions, stores timestamped revision history in SQLite, and supports analysis of approval delays.
- **[Engineering BOM Validation System](https://github.com/YSayaovong/Engineering-BOM-Validation-System)** — Compares engineering and manufacturing BOM exports for missing parts, duplicates, revision mismatches, and quantity differences. Produces an Excel exception report for review.
- **[Transformer BOM Quality Analytics](https://github.com/YSayaovong/Transformer-BOM-Quality-Analytics)** — Checks synthetic BOM error and revision records and reconciles dashboard KPIs against the source data.

## Manufacturing analytics projects

- **[Manufacturing Station Capacity Simulation](https://github.com/YSayaovong/Manufacturing-Station-Capacity-Simulation)** — Uses Monte Carlo simulation to estimate station capacity and identify likely bottlenecks under assumed cycle times and downtime.
- **[Manufacturing Scrap Rate Analytics](https://github.com/YSayaovong/Manufacturing-Scrap-Rate-Analytics)** — Reconciles production and scrap totals and calculates weighted scrap rates without counting production quantities multiple times across defect records.
- **[Manufacturing Operations Analytics Portfolio](https://github.com/YSayaovong/manufacturing-operations-analytics-portfolio)** — Collects six case studies on downtime, production KPIs, defects, inventory, capacity planning, and engineering change orders.

## Experience and education

**Mechanical Designer — GE Vernova (October 2020–present)**  
Engineering design, release checking, configuration/documentation validation, CAD support, and manufacturing collaboration. Previous Mechanical Design Intern role in 2020.

**Arizona State University** — Bachelor's degree in Liberal Studies, *expected December 2027*  
**Milwaukee Area Technical College** — AAS, Mechanical Design Technology, April 2021

Run `python check_portfolio.py` to verify the portfolio’s local assets, navigation, and featured project links.

## Engineering systems practice labs

AI-assisted independent labs using synthetic inputs. These are learning artifacts; hands-on execution and personal verification are pending.

| Lab | Competency | Evidence to collect |
|---|---|---|
| [CAD support desk](https://github.com/YSayaovong/Creo-CAD-Application-Support-Toolkit/blob/main/labs/support-desk.html) | Incident triage and resolution | Exported ticket history |
| [PowerShell diagnostics](https://github.com/YSayaovong/Creo-CAD-Application-Support-Toolkit/blob/main/labs/Get-CadDiagnostics.ps1) | Configuration inspection | Diagnostic JSON report |
| [SQL reconciliation](https://github.com/YSayaovong/Engineering-BOM-Validation-System/blob/main/labs/reconcile.sql) | Duplicate and revision analysis | Query results |
| [PLM configuration control](https://github.com/YSayaovong/Engineering-Change-Revision-Tracker/blob/main/labs/plm-practice.md) | Change lifecycle and audit | Workflow history and negative tests |

These labs do not establish production Windchill, ServiceNow or Jira administration experience.
