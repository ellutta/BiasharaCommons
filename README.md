# Biashara Commons

**Sovereign Ai and open business data infrastructure for African small enterprises.**
*Your business. Your data. Your intelligence.*

[Read the whitepaper (PDF)](WHITEPAPER.pdf) - [Editable whitepaper](WHITEPAPER.md)

## Why Biashara Commons?

Small businesses shouldn't have to surrender control of their economic data to participate in the digital economy. Receipts, invoices, mobile payment records, inventory and sales often live in different systems, while the ability to turn those records into useful insights can be expensive or dependent on external platforms.

Biashara commons is a proposed open-source infrastructure layer for capturing, organizing, protecting, transfering and understanding business information. Starting with retailers and wholesalers in Kenya, it aims to make reliable digital records and useful AI affordable, independently deployable and maintainable.



## What we intend to build

| Component | Purpose | Initial public deliverable |
| --- | --- | --- |
| **Biashara Data** | Interoperable business records | Versioned schemas, API, validation and portable exports |
| **Biashara Capture** | Document intelligence | Local receipt/invoice extraction with human confirmation |
| **Biashara Shield** | Privacy and operational resilience | Deployment, isolation, residency checks, audit and recovery tools |
| **Biashara Insights** | Sovereign business intelligence | Sales/stock summaries, expense categorization and evaluated lightweight models |
| **Reference integration** | Real-world adoption | Odoo community adapter and independent schema consumer |

### Design principles
- Open specifications and independently usable software.
- Merchant control, data portability and provider choice.
- No mandatory external AI processing of raw merchant records.
- Human verification of extracted financial information.
- Resource-efficient computing and low-bandwidth-aware workflows.
- English and Swahili evaluation, transparent limitations and maintainability.
- Respect for the personal data rights of customers and empolyees.

## Proposed architecture

```mermaid
flowchart TD
    R[Receipts and invoices] --> C[Biashara Capture]
    P[POS and business applications] --> A[Reference adapters]
    subgraph B[Merchant-selected hosting environment]
      C --> H[Human review]
      H --> D[Biashara Data: schema and API]
      A --> D
      D <--> S[(Isolated business records)]
      S --> I[Biashara Insights]
      S --> X[Portable export and restore]
      SH[Biashara Shield: policy, access, audit, backups] -. protects .-> D
      SH -. protects .-> S
      SH -. protects .-> I
    end
    I --> M[Merchant insights]
    X --> N[Independent compatible deployment]
```

Capture, Data, Shield and Insights are intended to be modules within a single maintainable project initially, not four independent products. The initial reference stack will explore Python, PostgreSQL, JSON Schema/OpenAPI, Odoo Community and containerized deployment. Dependencies and model licenses will be evaluated before release.

### A typical merchant workflow

1. Photograph a supplier invoice and review extracted fields.
2. Confirm the record and update a compatible inventory workflow.
3. Retain structured, validated records within the selected hosting environment.
4. Generate sales, expense and inventory insights without mandatory external AI calls.
5. Export or restore essential records and migrate to a compatible provider.

## Digital Independence Test

The project's proposed acceptance suite will demonstrate whether a business can access and export essential records, validate them in an independent implementation, inspect residency configuration, verify isolation and audit controls, restore a clean deployment, run supported AI without mandatory external calls, and resume a representative workflow without the original provider.

Tests will begin with synthetic data. Results, assumptions and limitations will be published; passing the suite will not constitute legal compliance certification.
