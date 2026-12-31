# AZ-305 Cheatsheets · Azure Solutions Architect Expert

![AZ-305](https://img.shields.io/badge/Microsoft-AZ--305-0078D4?logo=microsoftazure&logoColor=white)
![Aligned](https://img.shields.io/badge/Microsoft%20Learn-Aligned%20Study%20Guide-0b3d91)
![Languages](https://img.shields.io/badge/languages-EN%20%7C%20ES-success)
![PDFs](https://img.shields.io/badge/PDFs-40-informational)
![Anki](https://img.shields.io/badge/Anki%20Flashcards-349%20EN%20%7C%20349%20ES-blueviolet)
![License](https://img.shields.io/badge/license-CC%20BY--NC%204.0-lightgrey)

> 🇬🇧 English below · 🇪🇸 [Versión en español](#-español)

High-density, **exam-ready architecture cheatsheets** for the **AZ-305: Designing Microsoft Azure Infrastructure Solutions** certification — available in **English** and **Spanish**, complete with **Anki flashcard decks**, **searchable web study portal**, and **editable HTML/CSS sources**.

---

## 🇬🇧 English

### What's inside?

Each topic fits in **2 or 3 crisp A4 pages** engineered for architectural decision-making and last-minute review:
- **19 topic cheatsheets** (`00` through `16` + two deep-dive SQL sheets) covering 100 % of the four official AZ-305 exam domains, including **Exam Strategy, CAF Enterprise-Scale Landing Zones, Well-Architected Framework (WAF), and Cloud Design Patterns**.
- **One Complete 52-page Study Compendium PDF** featuring a **Cover + Interactive Clickable Table of Contents** grouped by official exam domain, **2-level PDF Bookmarks/Outlines**, `[↑ TOC]` quick return links, and running page numbers.
- **349 Native Anki Flashcards** ([AZ-305-Flashcards-EN.apkg](anki/AZ-305-Flashcards-EN.apkg) & [TSV](anki/AZ-305-Flashcards-EN.tsv)) auto-generated from every *"Signals → Answer"* row and *"Mistakes to Avoid"* trap.
- **Interactive Searchable Web App** ([docs/index.html](docs/index.html)) ready for GitHub Pages with instant `Ctrl+K` full-text search, `EN / ES` toggle, Dark Mode, and mobile-responsive tables.
- **Source-as-Code (`src/`, `styles/`, `scripts/`)** validated by GitHub Actions CI so community architects can submit clean Pull Requests.

### Quick Downloads

- **📘 Complete PDF (52 pages, interactive TOC & bookmarks):** [en/AZ-305-cheatsheets-complete-EN.pdf](en/AZ-305-cheatsheets-complete-EN.pdf)
- **🗂 Anki Spaced-Repetition Deck (349 cards):** [anki/AZ-305-Flashcards-EN.apkg](anki/AZ-305-Flashcards-EN.apkg)

### Study Roadmap by Official AZ-305 Domain

| Exam Domain & Weight | Cheatsheets to Study |
|---|---|
| **00 · Exam Strategy & Frameworks** | `00` (In-exam Microsoft Learn tactics, CAF Landing Zones, WAF 5 Pillars, Design Patterns) |
| **Domain 1 · Identity, Governance & Monitoring (25–30 %)** | `01` (Entra ID), `04` (Policy/ABAC/RBAC/Stacks), `05` (OAuth/Key Vault/App Config/APIM), `07` (Monitor/Prometheus/Grafana), `14` (Defender/Sentinel/External ID) |
| **Domain 2 · Data Storage Solutions (20–25 %)** | `03` (Storage & Azure NetApp Files), `09` (Azure SQL, Cosmos DB, PostgreSQL/MySQL HA), `15` (ADF, Fabric, Databricks, AI Search, Purview), `★ SQL PaaS` |
| **Domain 3 · Business Continuity, Migration & FinOps (15–20 %)** | `10` (Backup/RSV vs Backup Vault/ASR/Hybrid), `11` (RI vs Savings Plan & Composite SLAs), `12` (Azure Migrate & Storage Mover), `★ SQL VM` |
| **Domain 4 · Infrastructure Solutions (30–35 %)** | `02` (Load Balancers, Front Door, AppGW, vWAN), `06` (Service Bus, Event Grid, Event Hubs, Logic Apps), `08` (VMs, App Service, Functions Flex, Container Apps, AKS), `13` (Advanced Networking), `16` (AVD, Batch, Arc, Bicep/Stacks) |

### Full Topic Index

| # | Topic | 🇬🇧 PDF | 🇪🇸 PDF |
|---|-------|---------|---------|
| 00 | Exam Strategy, CAF Landing Zones, WAF & Design Patterns | [EN](en/cheatsheet-00-exam-strategy-caf-waf.pdf) | [ES](es/cheatsheet-00-estrategia-examen-caf-waf.pdf) |
| 01 | Identity: Microsoft Entra ID licensing and governance | [EN](en/cheatsheet-01-identity-licensing-governance.pdf) | [ES](es/cheatsheet-01-identidad-licencias-gobernanza.pdf) |
| 02 | Load balancers and Virtual WAN | [EN](en/cheatsheet-02-load-balancers-virtual-wan.pdf) | [ES](es/cheatsheet-02-balanceadores-virtual-wan.pdf) |
| 03 | Azure Storage & Azure NetApp Files complete | [EN](en/cheatsheet-03-storage.pdf) | [ES](es/cheatsheet-03-storage.pdf) |
| 04 | Governance: Policy, Deployment Stacks, ABAC, RBAC & MGs | [EN](en/cheatsheet-04-governance-policy-blueprints-rbac.pdf) | [ES](es/cheatsheet-04-gobernanza-policy-blueprints-rbac.pdf) |
| 05 | OAuth, workload identities, Key Vault, App Config & APIM | [EN](en/cheatsheet-05-oauth-app-identities-keyvault-apim.pdf) | [ES](es/cheatsheet-05-oauth-identidades-keyvault-apim.pdf) |
| 06 | Messaging and events | [EN](en/cheatsheet-06-messaging-events.pdf) | [ES](es/cheatsheet-06-mensajeria-eventos.pdf) |
| 07 | Monitoring, Prometheus, Grafana & observability | [EN](en/cheatsheet-07-monitoring.pdf) | [ES](es/cheatsheet-07-monitorizacion.pdf) |
| 08 | Compute and containers | [EN](en/cheatsheet-08-compute-containers.pdf) | [ES](es/cheatsheet-08-computo-contenedores.pdf) |
| 09 | Azure SQL, Cosmos DB, PostgreSQL/MySQL and data platforms | [EN](en/cheatsheet-09-azure-sql-cosmos-data.pdf) | [ES](es/cheatsheet-09-azure-sql-cosmos-datos.pdf) |
| 10 | Backup, business continuity, DR and hybrid networking | [EN](en/cheatsheet-10-backup-dr-hybrid-networking.pdf) | [ES](es/cheatsheet-10-backup-dr-redes-hibridas.pdf) |
| 11 | Costs, purchasing models and composite SLAs | [EN](en/cheatsheet-11-costs-sla.pdf) | [ES](es/cheatsheet-11-costes-sla.pdf) |
| 12 | Azure Migrate, Storage Mover and migration strategies | [EN](en/cheatsheet-12-azure-migrate-migration.pdf) | [ES](es/cheatsheet-12-azure-migrate-migracion.pdf) |
| 13 | Advanced networking | [EN](en/cheatsheet-13-advanced-networking.pdf) | [ES](es/cheatsheet-13-redes-avanzadas.pdf) |
| 14 | Security: Defender, Sentinel, Key Vault, Entra External ID & encryption | [EN](en/cheatsheet-14-security.pdf) | [ES](es/cheatsheet-14-seguridad.pdf) |
| 15 | Data platforms, Microsoft Fabric, Databricks & AI Search | [EN](en/cheatsheet-15-data-integration-analytics.pdf) | [ES](es/cheatsheet-15-datos-integracion-analitica.pdf) |
| 16 | Additional compute, Azure Arc and Infrastructure as Code | [EN](en/cheatsheet-16-additional-compute-arc-iac.pdf) | [ES](es/cheatsheet-16-computo-adicional-arc-iac.pdf) |
| ★ | Azure SQL (PaaS): high availability and DR | [EN](en/cheatsheet-azure-sql-paas-ha-dr.pdf) | [ES](es/cheatsheet-azure-sql-paas-ha-dr.pdf) |
| ★ | SQL Server on VMs (IaaS): Always On, DR and migration | [EN](en/cheatsheet-sql-server-vm-alwayson.pdf) | [ES](es/cheatsheet-sql-server-vm-alwayson.pdf) |

---

## 🇪🇸 Español

### ¿Qué vas a encontrar?

Apuntes de arquitectura en formato **cheatsheet** de alta densidad para preparar la certificación **AZ-305: Designing Microsoft Azure Infrastructure Solutions**. Cada tema cabe en **2 o 3 páginas A4**, va directo al grano y está diseñado tanto para entender los criterios de diseño como para repasar los días previos al examen:

- **19 cheatsheets temáticas** (`00` a `16` + dos monográficos de SQL PaaS e IaaS) alineadas con los 4 dominios oficiales de Microsoft Learn, incluyendo la nueva **`Cheatsheet 00` de Estrategia de Examen (uso de Microsoft Learn dentro del examen), CAF Landing Zones, Well-Architected Framework y Patrones de Diseño**.
- **Un PDF completo de 52 páginas** con **Portada + Índice Interactivo Clicable por Dominio Oficial**, **marcadores laterales PDF (Bookmarks)** de 2 niveles, botón `[↑ Índice]` en cada tema y numeración completa.
- **349 Flashcards nativas para Anki** ([AZ-305-Flashcards-ES.apkg](anki/AZ-305-Flashcards-ES.apkg) y [TSV](anki/AZ-305-Flashcards-ES.tsv)) generadas automáticamente a partir de todas las tablas *"Señales → Respuesta"* y *"Errores a evitar"*.
- **Portal Web Buscable** ([docs/index.html](docs/index.html)) listo para GitHub Pages con búsqueda instantánea (`Ctrl+K`), selector `EN / ES`, modo oscuro y tablas adaptadas a móvil.
- **Fuentes editables (`src/`, `styles/`, `scripts/`)** para que cualquier arquitecto de la comunidad pueda proponer mejoras mediante *Pull Requests*.

> 💡 **¿Por qué las señales entre comillas (`"Señales → respuesta"`) están en inglés en la versión en español?**
> Es una decisión pedagógica deliberada: gran parte de los candidatos hispanohablantes realizan el examen AZ-305 en inglés para evitar ambigüedades de traducción de Pearson VUE, y quienes se examinan en español siguen necesitando identificar al instante la terminología oficial de Microsoft Learn (*"standing permissions"*, *"without administrative intervention"*, *"minimize administrative effort"*). Las expresiones idiomáticas no técnicas incluyen su glosa en español entre paréntesis, y todas las respuestas y explicaciones están íntegramente en castellano.

### Descargas rápidas

- **📘 Todo en un PDF (52 págs., con índice clicable y marcadores):** [es/AZ-305-cheatsheets-completo.pdf](es/AZ-305-cheatsheets-completo.pdf)
- **🗂 Mazo Anki de repetición espaciada (349 tarjetas):** [anki/AZ-305-Flashcards-ES.apkg](anki/AZ-305-Flashcards-ES.apkg)

### Ruta de estudio por Dominio Oficial AZ-305

| Dominio Oficial y Peso | Cheatsheets del bloque |
|---|---|
| **00 · Estrategia y Marcos de Arquitectura** | `00` (Cómo usar Microsoft Learn en el examen, CAF Landing Zones, 5 Pilares WAF, Patrones Cloud) |
| **Dominio 1 · Identidad, Gobernanza y Monitorización (25–30 %)** | `01` (Entra ID), `04` (Policy/ABAC/RBAC/Stacks), `05` (OAuth/Key Vault/App Config/APIM), `07` (Monitor/Prometheus/Grafana), `14` (Defender/Sentinel/External ID) |
| **Dominio 2 · Almacenamiento de Datos y Analítica (20–25 %)** | `03` (Storage y Azure NetApp Files), `09` (Azure SQL, Cosmos DB, PostgreSQL/MySQL HA), `15` (ADF, Fabric, Databricks, AI Search, Purview), `★ SQL PaaS` |
| **Dominio 3 · Continuidad, Migración y Costes/SLA (15–20 %)** | `10` (Backup/RSV vs Backup Vault/ASR/Híbrido), `11` (RI vs Savings Plan y SLA compuesto), `12` (Azure Migrate y Storage Mover), `★ SQL VM` |
| **Dominio 4 · Infraestructura, Cómputo y Redes (30–35 %)** | `02` (Balanceadores, Front Door, AppGW, vWAN), `06` (Service Bus, Event Grid, Event Hubs, Logic Apps), `08` (VMs, App Service, Functions Flex, Container Apps, AKS), `13` (Redes avanzadas), `16` (AVD, Batch, Arc, Bicep/Stacks) |

---

## 🛠 Repository Layout & Building from Source

```text
.
├── en/        40 English PDFs (19 topic cheatsheets + 52-page complete edition)
├── es/        40 Spanish PDFs (19 topic cheatsheets + 52-page complete edition)
├── anki/      Native Anki decks (.apkg) and TSV imports (349 EN + 349 ES cards)
├── docs/      Self-contained bilingual searchable web app (GitHub Pages ready)
├── src/       Editable HTML sources (src/en/*.html & src/es/*.html)
├── styles/    Shared A4 print stylesheet (cheatsheet.css)
└── scripts/   Build & verification scripts (build.py, build_anki.py, build_web.py)
```

To validate `EN ↔ ES` structural parity and rebuild everything locally (requires Python 3.10+, `pymupdf`, and Google Chrome / Chromium):

```bash
python3 scripts/build.py --verify-only   # Validate HTML & EN/ES section/table parity
python3 scripts/build.py                 # Render all individual + complete PDFs
python3 scripts/build_anki.py            # Regenerate Anki (.apkg & .tsv) flashcard decks
python3 scripts/build_web.py             # Regenerate docs/index.html searchable web app
```

### Disclaimer / Aviso

This is **unofficial** community study material, not affiliated with or endorsed by Microsoft. Azure services, SKUs, and SLAs evolve continuously — always verify production designs against [Microsoft Learn](https://learn.microsoft.com/azure/). Found an error or want to improve an explanation? Open an issue or submit a Pull Request editing `src/en/` and `src/es/`!

### License / Licencia

- 🇬🇧 **[CC BY-NC 4.0](LICENSE)** — You are free to copy, redistribute, and adapt this material for any **non-commercial** purpose, as long as you give credit. Commercial use is not permitted.
- 🇪🇸 **[CC BY-NC 4.0](LICENSE)** — Puedes copiar, redistribuir y adaptar libremente este material para cualquier uso **no comercial**, siempre que cites la fuente. No está permitido su uso con fines comerciales.
