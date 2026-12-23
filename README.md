# Indus Hospital | Healthcare Relational Database & SQL Reporting

**SQL Server · Relational database modeling · Primary/foreign keys · Multi-table reporting**

An independent healthcare-themed SQL portfolio exercise. It models common hospital entities and demonstrates operational reporting questions using relational queries. It is not an official hospital database, medical dataset or production system.

![Healthcare database project preview](https://github.com/user-attachments/assets/06a18410-fd3a-4cd5-b851-3ef39ff71100)

## Project files

- [Hospital database SQL](./Hospital_database.sql) — schema, example records and queries.
- [Entity relationship diagram](./EERD%20%28Relational%20Model%29.PNG) — relational design.
- [Project PDF](./Hospital_database.pdf) — reference document.

## Data model

The script defines departments, workers, doctors, staff, cafeterias, patients, bills, medications, prescriptions, diagnoses, tests and doctor-patient relationships. Primary and foreign keys illustrate entity integrity; a linking table supports doctor-patient associations.

## Reporting questions

- Associate practitioners with diagnoses and departments using joins.
- Review prescribed-medication relationships while preserving patients without medication records via LEFT JOIN.
- Summarize recorded worker salaries.
- Explore cafeteria staff assignments and food-service categories.
- Calculate descriptive patient age summaries in the demonstration database.

## SQL techniques

`CREATE TABLE`, foreign keys, constraints, `INNER JOIN`, `LEFT JOIN`, `WHERE`, `SUM` and `AVG`.

## Data quality and safe review

The diagnosis table uses illness as its primary key, which cannot naturally accommodate multiple diagnoses of the same illness. A production design should use a distinct diagnosis-event identifier. Similarly, the composite doctor-patient key models the relationship, not repeated visit events. The original design is educational. Use aggregate or de-identified reporting; do not expose patient contact details or any real identifiable health information.

Review the schema in an isolated SQL Server instance before executing it. Inspect constraints, sample inserts and join cardinalities; run sections in dependency order. No execution or production deployment is asserted. 

---
**Khurram Naveed** · [Portfolio](https://khurraminsights.github.io/Portfolio-/) · [LinkedIn](https://www.linkedin.com/in/khurram-naveed-0083851aa/) · [GitHub](https://github.com/khurraminsights)
