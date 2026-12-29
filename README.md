# Manufacturing ERP / MES

**An ERP and shop-floor system for construction-materials manufacturing: PVC, HDPE and PPR pipes, fittings and polymer products.**

`Django` `Django REST Framework` `PostgreSQL` `Redis` `Celery` `Next.js` `Docker`

> **Status: architecture complete, implementation in progress.** The platform is specified in a six-part blueprint and partially implemented. Core domains such as inventory, manufacturing, formulations, costing, accounting and audit have service layers. This page documents the design. The source code is private, and walkthroughs are available on request.

## Why it exists

Pipe and polymer plants run continuous extrusion with tight quality tolerances, volatile resin prices and patchy connectivity on the factory floor. Off-the-shelf ERPs treat stock as a number and cost as an afterthought. A plant needs to answer questions like *which resin batch went into which pipe, what did it cost per metre, and why did this lot fail QC?*

## Scope

| Domain | What it covers |
|---|---|
| **Inventory** | An append-only transaction ledger with derived balances, reservations, transfers and adjustments, lot tracking and FIFO / FEFO allocation |
| **Procurement** | Requisition → RFQ → purchase order → goods receipt, supplier scorecards, landed cost |
| **Formulations and BOMs** | Versioned, effective-dated formulas and bills of materials, pinned to each production order |
| **Manufacturing** | Production orders, batches, outputs and scrap with recoverable-value tracking, atomic completion |
| **MES** | Production lines, machines, work centers, shifts, downtime events, OEE and energy consumption |
| **Quality** | Specifications, incoming / in-process / final inspection, quality holds and release, forward and backward lot traceability |
| **Planning** | MRP with demand explosion through the active BOM version |
| **Sales and distribution** | Orders, price lists, delivery orders, dispatch and proof of delivery |
| **Finance** | Chart of accounts, balanced idempotent journal entries, customer and supplier invoices, costing and variance analysis, fixed assets, tax engine |
| **People** | Employees, attendance, shift schedules, piece-rate and incentive payroll |
| **Platform** | Role-based access scoped by company, plant and branch, workflow and approvals, audit log, notifications, documents |

## Architecture

```mermaid
flowchart TD
    CL["Web, factory-floor terminals,<br/>mobile scanners"] --> GW["Nginx / API gateway<br/>TLS, rate limiting"]
    GW --> APP["Django + DRF<br/>thin views, versioned API"]
    APP --> SVC["Service layer<br/>Inventory · Production · Costing · Quality<br/>MRP · Accounting · Workflow · Audit"]
    SVC --> PG[("PostgreSQL<br/>transactions, row locks")]
    SVC --> RD[("Redis<br/>cache, broker, pub/sub")]
    RD --> CW["Celery workers<br/>MRP, KPI / OEE, reports"]
    SVC --> OBJ["Object storage<br/>QC certificates, documents"]
    SVC --> INT["Integration adapters<br/>bank, SMS, barcode, PLC / SCADA,<br/>energy meters"]
```

### Design commitments

1. **Inventory is a ledger, not a number.** There is no `quantity` field. Every movement is an immutable, append-only transaction and balances are derived and cached as a maintained projection.
2. **Money is `Decimal`, never `float`.** Costing, pricing and accounting use fixed-precision fields, and amounts are stored in both transaction and base currency, so history never needs FX recalculation.
3. **Nothing traceable is overwritten.** BOMs, formulas, prices and charts of accounts are versioned and effective-dated. History is queried against the version active at the time.
4. **State machines, not free-form status fields.** Every lifecycle entity has an explicit transition table enforced in the service layer.
5. **Concurrency correctness over convenience.** Shared-state writes run in `transaction.atomic()` with `select_for_update()` and an idempotency key, so retries and double-clicks are safe.
6. **Offline factory floor.** Shop-floor terminals write to a local outbox and sync through idempotent API calls when the connection returns.
7. **Strict module boundaries.** Domains depend only downward on a small shared kernel. Peer domains talk through service interfaces, never each other's tables.
8. **AI is advisory.** Forecasting, predictive maintenance and anomaly detection write recommendations. They can never post inventory, accounting or quality records.

## Worked example: from resin to pipe

The blueprint traces one complete scenario and the exact database consequences of each step:

1. A supplier delivers 5,000 kg of PVC resin. The goods receipt creates a ledger entry, and the stock lands in **quarantine**
2. Incoming QC records melt-flow and moisture results, then releases the stock to **available**
3. A customer orders 10,000 m of pipe. MRP explodes the order through the pinned BOM version into raw-material demand
4. A production order reserves resin lots. Shifts, machines and energy are recorded against it
5. In-process QC checks diameter, wall thickness and ovality, and scrap is tracked with recoverable value
6. Completion runs as a single atomic transaction: it consumes materials, books finished goods, computes cost per metre and posts balanced journal entries
7. Finished-goods QC releases the lot. Delivery decrements stock through the same service layer
8. A forward or backward traceability query can follow any pipe back to its resin batch, or any resin batch to every customer who received it

## Delivery plan

| Phase | Scope |
|---|---|
| 1 | Identity, organizations, master data, products, inventory ledger and warehouse |
| 2 | Suppliers, procurement and the incoming quality gate |
| 3 | Formulations, manufacturing and MES |
| 4 | Full quality and traceability |
| 5 | Sales, distribution and logistics |
| 6 | Accounting, costing, fixed assets and tax |
| 7 | HR and payroll |
| 8 | MRP, OEE, maintenance, BI dashboards, IoT and AI |

Each phase is scoped to be usable on its own.

## My role

Architected the platform and wrote the blueprint (domain model, service-layer engines, API layer, security / testing / deployment strategy and roadmap), and built the Django implementation and the Next.js client.

**Contact:** [Tilahun Goitom](https://github.com/tilahungoito) · [Portfolio](https://tilahungoitomg.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/tilahun-goitom-559401302/) · [Email](mailto:tilahun1goitomg@gmail.com)
