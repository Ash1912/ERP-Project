# SAP S/4HANA Implementation Design: Tata Motors

ERP assignment: a design-level SAP S/4HANA implementation for **Tata Motors** (Indian operations). It covers business understanding, module selection, enterprise structure, an end-to-end process, master data design and a CEO dashboard mockup.

> **Note:** This is a design exercise. No SAP system was configured. All master data entries are **sample data** (fictional names and dummy GSTINs).

## Contents

| Part | Topic | Summary |
| --- | --- | --- |
| A | Business understanding | Company overview, industry, products, locations and key challenges |
| B | SAP module selection | 9 modules with a 2-3 line justification each |
| C | Enterprise structure | Client, company, company codes, plants, storage locations, purchasing and sales structure |
| D | End-to-end process | Procure-to-Pay (P2P) flowchart with T-codes, modules, departments and outputs |
| E | Master data design | Vendor (3), customer (3) and material (5) sample records |
| F | Management dashboard | CEO dashboard mockup with 5 KPIs (design only, no data) |

## Company chosen

**Tata Motors**: automotive manufacturer (commercial vehicles, passenger vehicles, EVs, spare parts). Plants considered: Pune, Jamshedpur, Lucknow and Sanand.

## SAP modules selected

| Requirement | Module |
| --- | --- |
| Procurement | MM (Materials Management) |
| Sales | SD (Sales and Distribution) |
| Accounting | FI (Financial Accounting) |
| Cost control | CO (Controlling) |
| Manufacturing | PP (Production Planning) |
| Warehouse | EWM (Extended Warehouse Management) |
| Quality | QM (Quality Management) |
| Human resources | SuccessFactors |
| Analytics | SAC (SAP Analytics Cloud) |

## Enterprise structure (summary)

```
Client 100 · Tata Motors
└── Company TM01 · Tata Motors Ltd
    ├── CC 1000 · Commercial Vehicles
    │   ├── P100 Pune
    │   ├── P200 Jamshedpur
    │   └── P300 Lucknow
    └── CC 2000 · Passenger Vehicles
        └── P400 Sanand

Storage locations (every plant): RM01, WP01, FG01, SP01

Purchasing: PO 1000 Central Purchasing
            PG 101 Steel and raw material
            PG 102 Electronics and batteries
            PG 103 Spares and consumables

Sales:      SO 1000 CV Sales (Div 01 Trucks, 02 Buses)
            SO 2000 PV Sales (Div 03 Cars and SUVs, 04 EVs)
            DC 10 Dealer network · DC 20 Fleet and institutional · DC 30 Spares and aftermarket
```

## Procure-to-Pay flow

```
PR (ME51N) → RFQ/Quotation (ME41, ME49) → PO (ME21N) → Goods Receipt (MIGO)
→ Invoice Verification (MIRO) → 3-way match OK?
      ├── No  → invoice blocked, vendor queried, back to Invoice Verification
      └── Yes → Vendor Payment (F110)
```

**Expected output:** material in stock, vendor paid on time, FI and CO updated automatically.

## Dashboard KPIs

Revenue (SD, FI) · Procurement Cost (MM, FI) · Inventory Value (MM, EWM) · Customer Satisfaction (SD, feedback) · Production Efficiency (PP, QM)

## Repository structure

```
.
├── README.md
└── ERP_REPORT_ASHISH KUMAR MISHRA_PGP27071.pdf     # full assignment (add your exported file here)
```

## Author

- **Name:** Ashish Kumar Mishra
- **Roll no.:** PGP27071
- **Subject:** ERP
