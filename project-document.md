# Ayurvedic Herbal Supply Chain Traceability – Project Document

---

## 1. Overview
The Ayurvedic herbal supply chain in India is characterised by fragmented networks of smallholder farmers, wild collectors and multiple intermediaries, leading to challenges in ensuring consistent quality, authenticity and sustainable sourcing of medicinal plants. Variations in harvesting practices, environmental conditions and manual record-keeping introduce risks of mislabeling, adulteration and over-harvesting of vulnerable species, undermining consumer trust and compliance with regulatory standards.

A blockchain-based traceability system, augmented with geo-tagging technology, creates an immutable, decentralised ledger that records every step of the herb's journey—from on-site GPS-tagged collection events through processing, testing and formulation. Smart contracts on a permissioned network enforce sustainability criteria, while IoT devices capture real-time location and environmental data at remote collection points.  

---

## 2. Description
A permissioned blockchain network will immutably record every stage of an Ayurvedic herb's journey—from geo-tagged harvest events by farmers or wild collectors, through multi-stage processing and laboratory testing, to the finished product on retail shelves. At the point of collection, GPS-enabled mobile or IoT devices capture precise location, timestamp, collector identity, species identification and initial quality metrics as a **Collection Event**.

When formulation is complete, unique QR codes generated on-chain are affixed to product packaging. End customers scan these codes via a lightweight web or mobile portal to retrieve the full provenance record: farm coordinates, harvest conditions, custody chain, lab certificates, sustainability and fair-trade proofs.

---

## 3. Tech Stack

| Layer            | Tools & Frameworks |
|------------------|--------------------|
| Blockchain        | **Hyperledger Fabric** (or **Corda**), Chaincode (Go/Node.js) |
| Backend/API       | Node.js + Express (or NestJS), RESTful APIs |
| Database (Off-chain) | PostgreSQL / MongoDB for indexing, caching, analytics |
| IoT/Edge Devices  | Android (Kotlin) / Progressive Web App with GPS APIs, LoRaWAN/IoT Gateways |
| Frontend (Web)    | React.js / Next.js + Tailwind CSS |
| Mobile UI         | React Native / Flutter (offline mode + sync) |
| Hosting/Cloud     | AWS / Azure / GCP |
| QR & Identity     | On-chain QR generation, DID/PKI for users |
| Standards & Data Models | **FHIR-style** resource definitions (CollectionEvent, QualityTest, ProcessingStep) |
| Reporting & Visualization | Grafana / Metabase dashboards |
| DevOps            | Docker, Kubernetes, GitHub Actions |

---

## 4. Core Modules

1. **Identity & Access Management**
   - Role-based access (Farmers, Collectors, Labs, Processors, Admins)
   - PKI or decentralized identity support

2. **Collection Event Module**
   - GPS-tagging, timestamping, species & collector details
   - Offline-first mobile capture & SMS gateway sync

3. **Processing & Quality Module**
   - Drying, grinding, storage logs
   - Lab test upload (moisture, pesticide, DNA)

4. **Smart Contracts & Compliance**
   - Geo-fencing, seasonal restrictions, quality thresholds
   - Automatic rule validation

5. **QR Code & Consumer Portal**
   - Batch-level QR code generation
   - Public provenance lookup (maps, certificates)

6. **Analytics & Reporting**
   - Batch summaries, sustainability compliance
   - Farmer incentives, recall tracking

7. **ERP/External Integration**
   - REST APIs for ERP or export certification bodies
   - Data interoperability via FHIR-style JSON

---

## 5. Expected Solution Features
- Immutable ledger for every supply-chain transaction
- Geo-tagged proof of origin & sustainability compliance
- Consumer-facing QR code verification
- Offline-first mobile app for remote collection points
- APIs for reporting, dashboards & ERP integration

---

## 6. Project Phases

| Phase | Key Activities | Duration |
|-------|----------------|----------|
| **Phase 1 – Requirements & Design** | Stakeholder interviews, workflow mapping, architecture diagrams, metadata models | 2-3 weeks |
| **Phase 2 – Blockchain Network Setup** | Hyperledger Fabric deployment, node configuration, chaincode development | 4 weeks |
| **Phase 3 – Data Capture & Mobile DApp** | GPS-enabled offline-first app, SMS-over-blockchain integration | 4 weeks |
| **Phase 4 – Backend & API Layer** | Node.js APIs, off-chain DB schema, REST endpoints | 3 weeks |
| **Phase 5 – QR & Consumer Portal** | Frontend (React/Next.js), public provenance UI, interactive map | 3 weeks |
| **Phase 6 – Analytics & Reporting** | Dashboards, compliance metrics, farmer incentives module | 2 weeks |
| **Phase 7 – Pilot Deployment** | Ashwagandha or single herb pilot, testing, feedback loop | 4 weeks |
| **Phase 8 – Scale-up & Enhancements** | Add multi-herb support, AI-driven demand forecasting | Continuous |

---

## 7. Deliverables
- Permissioned blockchain network with geo-tagged collection logging
- Smart contracts enforcing sustainability and quality rules
- Mobile/web UIs for data capture, verification and consumer trust
- QR-based provenance lookup portal
- API layer and reporting dashboards
- Pilot demonstration with one herb species

---

## 8. Future Enhancements
- Machine learning for yield prediction & risk alerts
- Integration with satellite imagery for habitat monitoring
- Tokenized farmer incentive model linked to verified harvests
- Global interoperability for export compliance

---
