# Hi, I'm Vinayak Jha 👋

**Staff Consultant at Oracle Financial Services Software** — I build and support core banking software: Java backend services, Oracle SQL/PLSQL, and L3 production support on FLEXCUBE banking applications.

3+ years in banking technology (since June 2023), promoted to Staff Consultant in November 2026. My day job sits exactly where most systems actually break: the database, the integration layer, and live production incidents.

## What I do

- **Backend development** — Java, Spring Boot, REST & SOAP integrations for banking applications
- **Database engineering** — Oracle SQL & PL/SQL: performance tuning, explain-plan diagnosis, data fixes on live systems
- **L3 production support** — incident triage and root-cause analysis, permanent fixes (not just workarounds), enhancements, and client-site delivery

## Featured projects

### [banking-rest-api](https://github.com/Vinayakj1/banking-rest-api)
A Spring Boot banking service: accounts, atomic money transfers built on an append-only double-entry ledger, idempotency keys so a retried transfer never double-posts, account status transitions, and a consistent error model. H2 by default for zero-setup runs, Oracle profile via Docker. Unit + MockMvc tests included.

### [plsql-performance-lab](https://github.com/Vinayakj1/plsql-performance-lab)
Oracle PL/SQL performance tuning, shown the way it happens in production: slow query → explain plan → diagnosis → fix → verify.

Four cases on synthetic banking data, each fully reproducible:
1. **Missing index** — a full table scan hiding in a routine lookup
2. **Function on an indexed column** — how `UPPER(column)` silently defeats a B-tree index, and the two ways to fix it
3. **Row-by-row processing** — cursor loops vs `BULK COLLECT` + `FORALL`, with a timing harness you run on your own database
4. **Implicit type conversion** — when comparing the wrong types turns a slow query into an `ORA-01722` error

No fabricated benchmarks — every case ships with the scripts and the measurement method, so the numbers are yours to reproduce.

### [prod-support-toolkit](https://github.com/Vinayakj1/prod-support-toolkit)
How L3 production support actually works, packaged: a Python log analyser (with unit tests) that groups errors by signature and timelines an incident, five Oracle diagnostic scripts (long-running sessions, blocking locks, invalid objects, tablespace usage, top SQL), and runbook templates for Sev-2 incidents, database slowness, failed batch jobs, and rollbacks. All sample data synthetic and sanitised.

## Tech I work with

`Java` · `Spring Boot` · `Oracle SQL` · `PL/SQL` · `REST APIs` · `SOAP` · `FLEXCUBE` · `Oracle Database` · `Git` · `Production Support / L3`

## Open to

Java Backend, Database/Backend Engineering, and Production Support / SRE-type roles — Mumbai, Pune, Bangalore, or Hyderabad. Remote roles welcome.

## Reach me

- LinkedIn: [linkedin.com/in/vinayak-jha](https://www.linkedin.com/in/vinayak-jha)
- Email: jhavinayak591@gmail.com
- Location: Mumbai, India
