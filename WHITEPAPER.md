# Biashara Commons

## Sovereign AI and open business data infrastructure for African small enterprises

**Your business. Your data. Your intelligence.**

Version 0.1 | December 2, 2026 | Public design proposal | Kenya-first

**Project status:** Concept and architectural proposal. This is based off of a self-hosted Odoo business services company. Biashara Commons itself has no verified production release, pilot results, benchmark or public demo at the time of writign. All specifications, metrics and delivery dates below are proposed, not archived.

## 01. Executive summary

Small enterprises shouldn't have to surrender control of their economic information to participate in the digital economy. Yet receipts, mobile payments, invoices, stock records and point-of-sale transactions can remain scattered across paper and incompatible software. Digitizing these records is only part of the problem: businesses also need to be able to interpreet, protect, recover and transfer them.

Biashara commons proposes an open-source infrastructure layer that connects reliable business records with affordable independently deployable AI. Beginning with small retailers and wholesalers in Kenya, it will establish an open business data specification, a document extraction service, privacy and recovery controls and lightweight operational analytics. Odoo Community Edition will be the first reference integration, not a mandatory dependency of the specification or AI services.

This project treats data portability and provider independence as technical requirements rather than promises. A merchant should be able to export essential records, restore them in a new environment and continue deriving insights without the original provider. The proposed **Digital Independence Test** will make those properties observable and repeatable.

The commons is shared code, specifications, evaluation methods and maintenance knowledge, not a shared warehouse of private merchant data. Its public interest contribution is a reusable foundation on which independent developers, cooperatives, hosting providers and businesses can build services without exclusive access to customer records.

this project is designed as a 12-month research and engineering programme, with a small Kenya-based pilot, documented costs and limitations, and a publicly usable reference release. Its ambition is regional, its first implementation is deliberately local.

**Core hypothesis:** Businesses are more likely to sustain digital record-keeping when it delivers immediate operational value and can benefit from that value without giving up meaningful control of their information.

## 02. Why this matters

### From digitization to economic agency
A merchant may have a POS system but still be unable to reconcile purchases against sales, identify slow-moving stock or retrieve records after a hosting service closes. Maintaining records can be especially burdensome when the benefits are delayed or difficult to understand. In many cases, a new software subscription merely adds another place where information is stored.

Research provides a concrete reason to connect record-keeping with intelligence. A 2026 International Growth Center policy brief reports that roughly 2 in 5 SMEs in sub-Saharan Africa keep records infrequently or not at all. In a randomized Nairobi experiment, adding automated summaries to a smartphone POS application increased daily record-keeping by 7 to 9 percentage points, compared with the same application without analytics [1]. These findings motivate the design, they don't establish that Biashsara Commons will produce similar effects.

### The infrastructure gap

Large organizations can invest in specialist teams for security, data residency, disaster recovery and analytics. Small enterprises need many of the same protections, but cannot necessarily sustain the complexity or cost of enterprise infrastructure. Affordable software that cannot be migrated, recovered or independently operated leaves a significant gap.

AI introduces another layer of dependency if merchants must send invoices and transaction histories to outside services simply to understand their own businesses. The project prioritizes processing on merchant-selected infrastructure, using existing models and statistical methods where practical, rather than building a centralized AI platform.

### Starting in Kenya

Initial discovery will focus on small retailers and wholesalers in Nairobi. The project will investigate existing document formats, mobile payment records, stock workflows, shared devices, intermittent connectivity, language needs and the real cost of maintaining digital systems. English and Swahili will be initial evaluation languages. Kenya's Data Protection Act and the ODPC's MSME guidance will inform the design [2,3]. Local hosting alone is not proof of privacy or legal compliance.

## 03. Design principles and scope

- **Merchant agency:** access, export, correction, provider choice and recovery must remain practical i.e. personal data rights of employees and customers are respected.
- **Open by design:** public specifications, documented interfaces, reproducible releases and independent implementations. No paid ERP account should be necessary to use core outputs.
- **Privacy by defaults:** collect only necessary fields, restrict privileged access, protect backups and do not transmit raw records to external AI services by default.
- **Useful before complex:** prioritize receipt capture, trustworthy records, expense categorization and inventory summaries over general-purpose assistants.
- **Resource-aware:** benchmark CPU, memory, latency, storage, bandwidth and support costs.
- **Human oversight:** AI suggestions are reviewable, traceable and reversible. Uncertain outputs are flagged, not silently accepted as facts.
- **Maintainability:** versioned interfaces, documented upgrades, vulnerability response and restoration exercises are first-class deliverables.

### Scope boundary

The first release is a reference architecture and a small set of interoperable modules not a replacement ERP, payment network, tax filing service, credit score platform or foundation model. It won't collect all merchants' records in one central data pool. Direct payment and tax-platform integrations may be explored after understanding access conditions, legal obligations and technical feasibility.

The pilot will be limited to selected transaction, purchase, expense and inventory workflows. English/Swahili support will be measured on explicitly defined document types rather than promised for every document or dialect. Advanced demand forecasting and cross-merchant intelligence are stretch objectives, contingent on data quality and adequate safeguards.

## 04. Reference architecture

Four modules form one maintainable project. They communicate through a versioned data contract and are intended to run within a merchant-selected deployment boundary, on-premise or with a trusted hosting provider. The first integration uses Odoo Community Edition, which is distributed under LGPLv3[4]. Other applications can implement the same interface.

### Biashara Data | interoperability

A canonical data model and API for sales, purchases, expenses, payments and inventory movements. Versioned JSON schemas, CSV/JSON exports, stable identifiers, provenance, validation, currency-aware decimal amounts and explicit time zones will enable consistent interpretation. Adapters map app-specific records without silently discarding unsupported fields. Full blown tests will check whether essential recordsd survive migration.

### Biashara Capture | document intelligence

Receipts and invoices are ingested as images or PDFs. OCR and lightweight extraction produces candidate fields with confidence indicators and source references. Validation checks dates, currency, arithmetic and likely duplicates. A merchant reviews uncertain fields before committing records. The service will not automatically post unverified financial entries.

### Biashara Shield | sovereignty and resilience

A reproducible deployment profile provides isolated businesses data environments, authorization, encrypted transport and backups, residency configuration, audit logs, export and restore tooling. A proposed starting profile uses a separate database and credentials per merchant - a separate application instance or host may be needed where threat or regulatory requirements demand stronger isolation. Residency verification covers data, attachments, backup destinations, logs and model inputs, subject to the evidence available from the infrastructure provider.

### Biashara Insights | sovereign intelligence

SQL-based sales, expense and stock summaries provide transparent baselines. Lightweight classifiers may suggest expense categories. Insights include relevant assumptions, uncertainity and data coverage. The project will compare AI-assisted approaches with rule-based baselines and avoid recommending actions where the records are incomplete.

**Reference stach (subject to testing):** Python, PostgreSQL, JSON Schema/OpenAPI, Odoo Community, containerized deployment, open OCR/model tooling and automated integration tests. Specific model weights and dependencies will be selected after licensing and performance evaluation.

## 05. Interoperability and a merchant workflow

### An open data contract

The first specification will define a minimum exchange profile, not attempt to replace accounting standards. A versioned record envelope will carry a stable ID, tenant context (enforced by authorization, not trusted from the payload), record type, occurrence time, currency, source and schema version. The payload will include type-specific fields such as line items, tax amounts where applicable and inventory references.
Corrections should preserve an audit trail. Import tools must reject invalid records, make duplicates safe to retry and report mapping losses explicitly.

The specification will review existing standards and schemas before creating new terminology. It will not claim legal equivalence to tax invoices or statutory records. A simple OpenAPI contract and conformance fixtures will let another implementation validate compatibility without installing Odoo.

### Example: an electronics retailer

1. The retailer photographs a supplier invoice - Capture suggests product names, quantities, unit prices and dates.
2. The merchant corrects ambiguous product names and confirms the purchase. The confirmed record is validated and mapped to inventory and expense workflows.
3. Data retains provenance, consistent identifiers and essential fields that can be exported independently of the source application.
4. Shield limits access, records privileged actions and creates protected backups. A document image may be removed when its retention period expires, subject to applicable obligations.
5. Insights summarizes sales, stock movement and operating expenses where forecasting is withheld if there is insufficient history.
6. The retailer can request an export and import it into a compatible alternative environment, without relying on a paid account with the original provider.

### Reliability in low-bandwidth environments

The first release will test existing POS offline behavior and safe resynchronization rather than promise full offline ERP functionality. Import and upload flows should use resumable or safe to retry operations, explicit sync states and duplicate detection. The deployment guide will describe which functions remain available during outages, and which require connectivity. Recovery tests will include both the database and attachment store, not only transaction exports.

## 06. Privacy, security and responsible AI

### Threat model and controls

- **Cross-merchant access:** enforce tenant authorization at the service layer and use separate credentials.
- **Privileged access:** least privilege, time-limited administrative access where feasible, authenticated audit trails and separation of backup credentials. A host administrator remains a trust dependency unless additional controls demonstrably constrain access.
- **Loss and ransomware:** encrypted, versioned backups, restricted deletion privileges, protected recovery keys and periodic restoration in a clean environment.
- **Data leakage:** explicit outbound network policy for document and AI services i.e. scrub logs, trace attributes and errors of sensitive payloads - verify that backups and telementry follow declared residency settings.
-**Malicious documents and unsafe outputs:** restrict file types and sizes, sandbox parsing, patch dependencies, treat document text as untrusted input, validate outputs and require human approval for record creation.
-**Supply-chain risk:** pin dependencies, record component licenses, publish release hashes and maintain a vulnerability reporting and remediation process.

### Data governance and legal review

Merchant control doesn't override the rights of customers and employees whose personal data appears in records. Before a live pilot, determine controller and processor roles, lawful bases, retention obligations, applicable registration requirements, cross-border safeguards and incident procedures. Conduct a data protection impact assessment where required or appropriate. Document subcontractors and access boundaries. This is a technical design, not a certification of compliance [2,3].

### AI boundaries

Private recordds will not be used to train shared models by default. Public evaluation artifacts will use synthetic, properly licensed or carefully assessed de-identified samples. No private records should be placed in GitHub issues or public datasets. Model performance will be reported by document type and language (The project will disclose failure modes, human correction rates and computational costs). Financial or inventory suggestions remain advisory and require merchant judgement.

## 07. Digital Independence Test

A proposed public acceptance test will evaluate the real freedom of a business to operate beyond its original service provider. It will begin with a reproducible fixture of synthetic records, then be repeated in authorized pilot environments. Each check will publish pass/fail criteria, environment assumptions and evidence.

| Check | Evidence required |
| --- | --- |
| Access and export | Authorized merchant exports all supported records, attachments where applicable and a manifest. |
| Interoperability | Independent importer validates te exchange schema (totals, IDs, counts and relationship reconcile) |
| Residency | Configuration and provider evidence identify primary storage, backups, telemetry and AI processing destinations. |
| Privacy | Cross-tenant acces attempts fail, privileged actions are attributable, logs exclude raw records. |
| Recovery | A clean installation restores database and attachments, checksums and records counts match. |
| AI autonomy | Supported extraction and insights execute without mandatory external AI calls, verified by egress tests. |
| Provider exit | An independent operator restores/imports records and resumes the supported workflow without the original provider. |

A successful migration requires more than a CSV download. The independent operator must be able to interpret records, reconcile balances where supported, regain access to necessary attachments and perform representative workflows. Any supported functionality or data loss must be documented. Encryption is not sufficient without a workable key-recovery process.

The test suite is itself a public deliverable: other software hosting providers should be able to reuse the fixtures and adapt the tests to their own products. This gives the project value even where the reference ERP is not adopted.

## 08. Pilot, evaluation and delivery plan

The proposed 12-month programme begins with discovery and a limited technical release, followed by a small pilot. Recruitment is voluntary and no purchase will be required. A merchant advisory group will help shape the privacy requirements, workflow priorities and usability criteria. Independent developers will be invited to validate the specification and deployment instructions.

| Phase | Deliverable and gate |
| --- | --- |
| Q1 | Interview 30 merchants, publish draft schema - requirements, threat model and governance charter. Validate a synthetic end to end fixture. |
| Q2 | Release first data API, Odoo adapter, export/import, backup/restore and extraction prototype. Complete baseline security tests before live data. |
| Q3 | Pilot with 15 - 20 merchants where we will evaluate extraction, basic analytics, expense classification, reliability, costs and language coverage. |
| Q4 | Run independent deployment and exit tests, resolve critical findings, publish reference release, evaluation report and maintenance plan. |

### Proposed acceptance targets

| Measure | Target and evaluation method |
|---|---|
| Extraction | ≥90% exact normalized field accuracy on selected fields - report sample size, language, document type and correction rate. |
| Utility | ≥70% of pilot respondents report at least one useful insight - compare record-keeping frequency with pre-pilot baseline. |
| Portability | 100% of supported fixture records reconcile after export/import - demonstrate merchant export with each pilot participant. |
| Recovery | Demonstrate recovery within 4 hours and a backup recovery point of 24 hours or less under defined conditions. |
| Independence | Three independent deployments - at least one non-Odoo schema consumer or importer. |
| Affordability | Explore a basic managed deployment below US$10/month per business, excluding hardware (publish full cost assumptions). |
| Safety | No known unresolved critical vulnerabilities at release - report residual risks and test coverage. |

The pilot is a feasibility study, not a representative or causal impact evaluation. Report recruitment, attrition, missing data, language-specific performance and negative results. Accuracy and cost targets may be revised with public rationale after discovery, they are not current benchmarks.

## 09. Governance, sustainability and public benefit

### A commons, not a data pool

The project will publish core software, schemas, sample data, evaluation tools and documentation under appropriate open licenses. A proposed licensing approach is Apache-2.0 for standalone code, LGPL-compatible licensing for Odoo-dependent modules, and CC BY 4.0 for original documentation and specifications, subject to dependency, model and rights-holder review. No code license is asserted for unreleased software.

### Commercial separation

The founder's registered company may provide optional managed Odoo hosting, support, implementation and maintenance. Biashara Commons must remain usable without purchasing those services. The company will not have exclusive access to fellowship-funded outputs. Competing providers may use the same public infrastructure under its licenses. Separate project budgets, disclosed commercial interests and transparent procurement will help protect the public purpose. Core privacy, record export and recovery will not be treated as premium features of the commons.


## 10. Conclusion and references

Biashara Commons starts with a simple test: can a small business use digital records and AI today, then leave its provider tomorrow without losing its economic history or the ability to understand it?

By uniting open business data, resource-efficient AI, practical security and independent deployment, the project aims to turn that question into reproducible infrastructure. A Kenya-first implementation will test whether the design delivers operational value at a realistic cost, while creating openly reusable tools for communities elsewhere.

The next step is a public specification, synthetic fixtures, a minimal reference workflow and an invitation to merchants and developers to help shape the project. A successful commons will not be defined by how much private business data it accumulates, but by how many people can use, maintain and adapt the infrastructure without surrendering control of their information.

### References

[1] Ashraf, A. and Lyons, E. (2026). *Data without insight: Why small businesses under-invest in record-keeping — evidence from Kenya.* International Growth Centre, 11 August 2026. https://www.theigc.org/publications/data-without-insight-why-small-businesses-under-invest-record-keeping-evidence-kenya

[2] Office of the Data Protection Commissioner, Kenya. *Data Protection Laws Kenya* (including Data Protection Act, 2019). https://www.odpc.go.ke/data-protection-laws-kenya/

[3] Office of the Data Protection Commissioner, Kenya. *Guidelines* (including Guidance Notes on Processing by MSMEs). https://odpc.go.ke/guidelines-2/

[4] Odoo. *Odoo 19.0 documentation: Licenses.* https://www.odoo.com/documentation/19.0/legal/licenses.html
