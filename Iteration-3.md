## ADR-032: Driftmiljö – molnhostad backend + managed Postgres

Status: Accepted

Datum/vecka: 2026-02-07 (v.6)

Context:
Kursen kräver att systemet körs i molnmiljö med CI/CD-stöd. Lokala beroenden (localhost Postgres, manuell start) är inte tillåtna i slutlig lösning. Backend är en Node.js/Express-app och databasen är PostgreSQL.

Decision:
Backend körs i molnmiljö (container-/PaaS-baserad Node.js runtime) och databasen körs som managed PostgreSQL i molnet. Applikationen ansluter till databasen via `DATABASE_URL` med TLS.

Rationale:

* Minskar driftansvar (backup, patchning, tillgänglighet)
* Samma kodbas kan köras lokalt och i moln
* Uppfyller kursens krav på deploybar backend och extern DB

Alternatives:

* Egen VM med lokal Postgres
* In-memory DB eller SQLite (ej acceptabelt för kurskrav)

Consequences:

* All DB-konfiguration måste ske via environment variables
* Lokala `.env`-filer får inte användas i moln
* Applikationen måste hantera TLS-anslutningar korrekt

---

## ADR-033: Databas i moln – Neon PostgreSQL som managed DB

Status: Accepted

Datum/vecka: 2026-02-07 (v.6)

Context:
Systemet kräver PostgreSQL och migrations av existerande data. Lösningen måste vara kostnadsfri för studentprojekt och tillåta extern åtkomst från backend i moln.

Decision:
Vi använder Neon som managed PostgreSQL-tjänst. Applikationen ansluter via `DATABASE_URL` med `sslmode=require`.

Rationale:

* Gratis tier räcker för kursprojekt
* Full PostgreSQL-kompatibilitet
* Stöd för TLS, connection pooling och externa klienter
* Inga lokala DB-beroenden i drift

Alternatives:

* Supabase (större plattform, mer komplex)
* Lokalt hostad Postgres i container (mer drift)

Consequences:

* SQL-skript måste vara kompatibla med managed Postgres
* Roller/users från legacy-dump måste hanteras (eller tas bort)
* All DB-init sker via script, inte via web UI

---

## ADR-034: Databasinitiering i moln – scriptbaserad bootstrap via psql

Status: Accepted

Datum/vecka: 2026-02-07 (v.6)

Context:
Task 28 kräver att existerande data migreras reproducerbart till ny databas. Molndatabasen tillåter inte manuell interaktiv initiering via transaktioner i SQL-editor.

Decision:
Databasinitiering och migrering sker via Node.js-skript som kör `psql` mot `DATABASE_URL`. Flödet är:

1. Skapa `legacy` schema
2. Importera legacy dump
3. Skapa nytt schema i `public`
4. Kopiera data till nya tabeller
5. Hasha legacy-lösenord

Rationale:

* Reproducerbart och versionskontrollerat
* Samma flöde lokalt och i CI
* Undviker problem med öppna transaktioner i web editors

Alternatives:

* Manuell körning i Neon SQL editor (ej reproducerbart)
* Fullt migrationsverktyg (för tungt för kursprojekt)

Consequences:

* Kräver `psql` i utvecklings-/CI-miljö
* Fel måste hanteras explicit (ROLLBACK, schema-scope)
* Script måste vara idempotenta eller köras via reset

---

## ADR-035: Databas-reset i moln – explicit reset + rebuild-script

Status: Accepted

Datum/vecka: 2026-02-07 (v.6)

Context:
Utveckling och test kräver att databasen kan återställas till ett känt initialt tillstånd. Managed DB tillåter inte drop/create av hela databasen.

Decision:
Vi inför ett separat `db-reset-cloud`-script som:

* Kör `00_reset.sql` (drop tables + schemas)
* Tar bort genererade migreringsfiler
* Kör full `db-init-cloud` igen

Rationale:

* Förutsägbart utvecklingsflöde
* Möjliggör test av migrering flera gånger
* Undviker manuell rensning i moln-DB

Alternatives:

* Manuella DROP TABLE-kommandon
* Skapa ny Neon-databas vid varje test

Consequences:

* Reset är destruktivt och får inte köras i produktion
* Kräver tydlig separation mellan dev/test/prod DB
* Script måste dokumenteras tydligt

---

## ADR-036: Konfiguration – environment variables som enda källa i drift

Status: Accepted

Datum/vecka: 2026-02-07 (v.6)

Context:
Applikationen körs i moln där `.env`-filer inte är tillgängliga. CI/CD kräver att samma image kan deployas till flera miljöer.

Decision:
All driftkonfiguration sker via environment variables:

* `DATABASE_URL`
* `PORT`
* `JWT_SECRET`

Lokala `.env` används endast för lokal utveckling.

Rationale:

* Tolv-faktorsprincipen
* Krävs av de flesta PaaS-plattformar
* Möjliggör säker hantering av secrets

Alternatives:

* Hårdkodade värden (ej acceptabelt)
* Incheckade `.env`-filer (säkerhetsrisk)

Consequences:

* Appen måste faila tydligt om variabler saknas
* Dokumentation krävs för alla nödvändiga env vars
* Secrets rotation måste hanteras externt

---

## ADR-037: CI/CD – automatiserad build + deploy vid push

Status: Accepted

Datum/vecka: 2026-02-07 (v.6)

Context:
Kursen kräver CI/CD där systemet automatiskt byggs och deployas vid kodändringar.

Decision:
CI/CD-pipeline:

* Trigger vid push till main
* Installerar dependencies
* Kör build
* Deployar backend till molnplattform
* Använder befintlig moln-DB (ingen auto-reset)

Rationale:

* Uppfyller kurskrav
* Minskar manuella deploy-fel
* Ger spårbarhet i ändringar

Alternatives:

* Manuell deploy
* CI utan deploy-steg

Consequences:

* DB-migrationer får inte köras automatiskt utan kontroll
* Pipeline måste dokumenteras och vara reproducerbar
* Fel i pipeline blockerar deploy