# Hi, I'm Brian Contreras 👋

Full Stack Software Engineer based in Houston, TX. CS grad from UT Dallas with professional experience building Java Spring Boot backends, RESTful APIs, and data-driven applications at General Motors and ConocoPhillips. Currently deepening expertise in system design, encryption, and production-grade application development.

---

## 🛠️ Tech Stack

**Languages**
`Java` `JavaScript` `SQL` `Python`

**Frameworks & Libraries**
`Spring Boot` `Spring Data JPA` `Angular` `RESTful APIs`

**Databases**
`PostgreSQL` `MySQL` `Snowflake` `Teradata` `H2`

**Cloud & DevOps**
`Microsoft Azure` `Azure DevOps` `CI/CD Pipelines` `Git`

**Tools & Platforms**
`Power BI` `Spotfire` `Informatica` `JIRA`

**Concepts**
`OOP` `System Design` `Data Normalization` `Agile/Scrum` `AES-256 Encryption`

---

## 💼 Experience

**ConocoPhillips** — Software Developer / Data Analyst *(Contract, 2024–2025)*
Engineered a Spring Boot data orchestration tool to automate field reporting across proprietary databases. Led large-scale data migrations from Teradata to Snowflake and built Power BI dashboards for reservoir pressure analytics.

**General Motors** — Software Developer *(Full-Time, 2022–2023)*
Contributed to a full-stack risk quantification platform built on Spring Boot and Angular within Azure Cloud. Developed backend APIs following a four-layer architecture and wrote complex SQL for Power BI reporting used by global stakeholders. Earned Microsoft Azure Fundamentals (AZ-900) certification.

---

## 🚀 Projects

### Personal Finance Manager API
*Java, Spring Boot, Spring Data JPA, PostgreSQL, AES-256*

- Architected a production-grade REST API applying all four OOP pillars — an abstract `BaseEntity` class centralizes shared fields and `@PrePersist`/`@PreUpdate` lifecycle hooks across all entities, eliminating boilerplate; `Transactable` and `Auditable` interfaces enforce consistent contracts across the domain
- Designed a JPA inheritance hierarchy using `@Inheritance(strategy = JOINED)` with `Account` as the abstract base and `CheckingAccount`, `SavingsAccount`, and `CreditAccount` as concrete subclasses — each mapped to its own table with only its unique columns
- Implemented AES-256 encryption on sensitive financial fields (account balance, transaction amount, description) using a custom `EncryptionUtil`, encrypted before DB write and decrypted in the service layer
- Separated service layer into interface and implementation (`UserService` / `UserServiceImpl`) following production conventions — logic coded against the interface for clean dependency inversion
- Applied full DTO separation per operation: `CreateRequest`, `UpdateRequest` (PUT), `PatchRequest` (PATCH), `Response`, and `SummaryResponse` per entity — decoupling API contract from database schema
- Designed a four-entity data model (`User`, `Account`, `Transaction`, `AuditLog`) with `AuditLog` storing `userId` as a plain `Long` rather than a foreign key — intentional architectural decision to preserve audit history through user deletion

### Practice API Portfolio
*Java, Spring Boot, Spring Data JPA, H2*

A series of REST APIs built from scratch without scaffolding tools to sharpen understanding of application architecture, JPA relationships, DTO patterns, and service layer design.

| Project | Description |
|---------|-------------|
| [Smart Home Device Manager](https://github.com/BContreras29/smart-home-manager) | Manages smart devices organized into rooms with real-time power consumption tracking and user-scoped endpoints |
| [Fitness Tracker](https://github.com/BContreras29/fitness-tracker) | Workout session logging with exercise tracking, calorie calculations, and date range filtering |
| [Warehouse Shelf Monitor](https://github.com/BContreras29/shelf-monitor) | Inventory tracking for distribution centers with case-insensitive search and full CRUD |

---

## 🎓 Education & Certifications

**B.S. Computer Science** — University of Texas at Dallas, 2021

**Microsoft Azure Fundamentals (AZ-900)** — Microsoft, 2023

---

## 📫 Let's Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/brian-contreras-78a029214/)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:contregba29@gmail.com)
