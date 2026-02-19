ADR-032: Molnbaserad drift och CI/CD för backend

Status: Accepted
Datum/vecka: 2026-02-07 (v.6)

 Context

Kursen kräver att systemet körs i molnmiljö med automatiserad CI/CD. Lokala beroenden (t.ex. manuell start eller lokal databas i drift) är inte tillåtna i slutlig lösning. Backend är en Node.js/Express-applikation som ska kunna deployas reproducerbart vid kodändringar.

 Decision

Backend körs i molnmiljö med container- eller PaaS-baserad Node.js runtime. En CI/CD-pipeline införs som:

* triggas vid push till main
* installerar dependencies
* kör build
* deployar backend automatiskt till molnplattform
* använder befintlig molndatabas (ingen automatisk DB-reset eller migrering)

 Rationale

* Uppfyller kurskrav på deploybar backend och CI/CD
* Minskar risken för manuella deploy-fel
* Säkerställer spårbarhet och reproducerbarhet
* Möjliggör snabb iteration under utveckling

 Alternatives

* Manuell deploy (strider mot kurskrav)
* CI utan deploy-steg (lägre automationsgrad)

 Consequences

* Fel i CI/CD-pipeline blockerar deploy
* Databasmigreringar får inte köras okontrollerat i pipeline
* Pipeline och deployflöde måste dokumenteras tydligt

---

 ADR-033: Managed PostgreSQL i moln med scriptbaserad initiering och reset

Status: Accepted
Datum/vecka: 2026-02-07 (v.6)

 Context

Systemet kräver PostgreSQL och migrering av existerande legacy-data. Databasen ska köras i moln som managed tjänst, vara kostnadsfri för studentprojekt och tillåta extern åtkomst från backend. Managed databaser tillåter inte full administrativ kontroll (t.ex. drop/create av hela databasen) eller manuell, interaktiv initiering.

 Decision

Vi använder Neon som managed PostgreSQL-tjänst. Databashanteringen utformas enligt följande:

* Applikationen ansluter via DATABASE_URL med TLS (sslmode=require)
* Databasinitiering och migrering sker via Node.js-skript som kör psql
* Initflödet:

  1. Skapa legacy schema
  2. Importera legacy dump
  3. Skapa nytt schema i public
  4. Kopiera data till nya tabeller
  5. Hasha legacy-lösenord
* Ett separat reset-script (db-reset-cloud) införs som:

  * rensar schemas och tabeller via SQL
  * tar bort genererade migreringsfiler
  * kör full initiering på nytt

 Rationale

* Full PostgreSQL-kompatibilitet i managed miljö
* Gratis tier räcker för kursprojekt
* Reproducerbar och versionskontrollerad databasinitiering
* Möjliggör upprepade tester av migreringsflödet utan manuell handpåläggning

 Alternatives

* Supabase (större plattform, mer komplex än nödvändigt)
* Manuell initiering via SQL-editor (ej reproducerbart)
* Lokalt hostad Postgres i container (mer driftansvar)
* Skapa ny databas vid varje test (onödigt komplext)

 Consequences

* Kräver psql i utvecklings- och CI-miljö
* Reset är destruktivt och får aldrig köras i produktion
* Script måste vara idempotenta eller köras via kontrollerad reset
* Legacy-roller och users från dump måste hanteras explicit

---

 ADR-034: Konfiguration via environment variables enligt tolv-faktorsprincipen

Status: Accepted
Datum/vecka: 2026-02-07 (v.6)

 Context

Applikationen körs i molnmiljö där .env-filer inte är tillgängliga. Samma container/image ska kunna deployas till flera miljöer (dev/test/prod) via CI/CD utan kodändringar. Säker hantering av secrets är ett krav.

 Decision

All driftkonfiguration sker via environment variables:

* DATABASE_URL
* PORT
* JWT_SECRET

Lokala .env-filer används endast för lokal utveckling och checkas aldrig in.

 Rationale

* Följer tolv-faktorsprincipen
* Krävs av de flesta PaaS- och molnplattformar
* Möjliggör säker hantering och rotation av secrets
* Gör applikationen miljöagnostisk

 Alternatives

* Hårdkodade värden (ej acceptabelt)
* Incheckade .env-filer (säkerhetsrisk)
* Plattformsspecifik konfiguration i kod

 Consequences

* Applikationen måste faila tydligt om nödvändiga variabler saknas
* Alla required env vars måste dokumenteras
* Secrets rotation hanteras utanför applikationen

---

ADR-035: Validering i integrationslagret med Joi-middleware

Status: Accepted

Datum/vecka: 2026-02-13 (v.7)

Context: API:et tar emot JSON och query-parametrar från flera klienter. Vi behöver konsekvent format och tydliga felmeddelanden innan data når controllers och repositories.

Decision: Vi använder en gemensam validate()-middleware med Joi för body, params och query. Vi strippar okända fält, konverterar typer och returnerar ett standardiserat VALIDATION_ERROR med issues.

Rationale: En central validering ger samma beteende på alla endpoints och minskar fel längre ner i koden.
Alternatives:
* Validera i varje controller manuellt
* Låta databasen hantera fel och returnera generiska 500
  
Consequences:
* Mindre duplicerad kod och jämnare felformat i API:et
* Kräver att alla routes kopplar på rätt schema för att undvika glipor

---

ADR-036: CORS med allowlist från miljövariabler

Status: Accepted

Datum/vecka: 2026-02-13 (v.7)

Context: Klienten kör på en annan origin än servern (lokalt och i produktion). Vi behöver begränsa vilka origins som får göra browser-anrop mot API:et.

Decision: Vi använder cors-paketet med en allowlist (CORS_ORIGINS) och en säker fallback-lista. Vi tillåter requests utan Origin (t.ex. curl) och exponerar x-request-id för felsökning.

Rationale: En allowlist minskar risken för oönskad åtkomst och gör deployment enkel att konfigurera.

Alternatives:
* Tillåta alla origins (*)
* Hårdkoda en origin i koden utan env-stöd
  
Consequences:
* Bättre säkerhet och tydlig kontroll per miljö
* Felkonfigurerad allowlist kan blockera legitima klienter

---

ADR-037: Central felhantering med normalisering och stabilt felformat

Status: Accepted

Datum/vecka: 2026-02-13 (v.7)

Context: Systemet behöver ge förutsägbara fel till klienten och samtidigt logga detaljer för utvecklare. Vi måste hantera både förväntade fel (t.ex. validering) och oväntade fel (t.ex. buggar).

Decision: Vi använder en global errorHandler som normaliserar alla fel till AppError och returnerar ett standardiserat JSON-format. För 5xx döljer vi interna detaljer och sätter alltid x-request-id för spårning.

Rationale: En gemensam pipeline gör det lättare att testa, felsöka och hålla samma kontrakt i hela API:et.

Alternatives:
* Hantera fel lokalt i varje route/controller
* Returnera raw stack traces i svaren under utveckling
  
Consequences:
* Klienten får konsekventa felkoder och meddelanden
* Kräver disciplin att kasta domänfel (t.ex. ValidationError, AuthError) istället för slumpmässiga strings

---

ADR-038: Händelselogg i databas och åtkomst via skyddad logg-endpoint

Status: Accepted

Datum/vecka: 2026-02-13 (v.7)

Context: Vi behöver kunna följa viktiga händelser över tid och över flera instanser av servern. Loggar ska vara sökbara och kunna ses av rekryterare utan serveråtkomst.

Decision: Vi sparar strukturerade event i tabellen event_log och erbjuder GET /api/v1/logs för att lista loggar med filter och paging. Vi loggar även till console som komplement, men DB är källan för “oberoende av instans”.

Rationale: Databasen gör loggarna centrala och åtkomliga även vid flera serverinstanser.

Alternatives:
* Endast console-loggar på varje serverinstans
* Skicka loggar till extern loggtjänst (t.ex. ELK/Splunk)
  
Consequences:
* Loggar kan granskas i efterhand och filtreras per requestId/event
* Om DB är nere kan persistens misslyckas och endast console finns kvar

---

ADR-039: Datamigrering med nytt schema och e-postbaserad kontåterställning

Status: Accepted

Datum/vecka: 2026-02-13 (v.7)

Context: Vi måste migrera data från en gammal databas till ett nytt schema utan att tappa användare och ansökningar. Vissa importerade konton saknar lösenord och måste få ett säkert sätt att komma in.

Decision: Vi inför SQL-migreringar som skapar nytt schema och kopierar legacy-data in i nya tabeller. För konton utan lösenord sätter vi needs_password_reset och erbjuder återställning via e-post med engångstoken.

Rationale: Detta bevarar all data och löser “saknad data” på ett säkert och användarvänligt sätt.

Alternatives:

* Kräva manuell admin-åtgärd för varje importerat konto
* Migrera och sätta ett default-lösenord för alla
  
Consequences:
* Migreringen blir reproducerbar (lokalt och i moln) och kan köras om vid behov
* Kräver fungerande e-postkonfiguration och att användare har korrekt e-post lagrad

---

ADR-040: prefix search

Status: Accepted

Datum/vecka: 2026-02-17 (v.8)

Context: Då man söker skapade vi det från början så att den bara matchade om en string fanns i ett namn.

Decision: Vi ändrar så att en sökning visar alternativet som börjar på den sökta stringen först.

Rationale: Om man i stället skapar sök funktionen så att den matchar dessa men även visar namn som börjar på den stringen först så blir det enklare att hitta det man söker.

Alternatives:

* Att söka bara ord som innehåller matchande string i ordning från databasen
* Att söka bara de ansökningar som matchar helt med det man söker på
  
Consequences:
* Det blir enklare att hitta specifika ansökningar
* Man behöver fortfarande även välja status för att få upp ansökningar med annan status

---

ADR-041: error handling by try catch and preventing errors

Status: Accepted

Datum/vecka: 2026-02-15 (v.7)

Context: Vi måste hantera errors var de än kan förekomma eller inte förekomma.

Decision: Vi både hanterar errors med try catch och förebygger dem med bland annat if och else statements.

Rationale: Genom att ha try catch på nödvändiga ställen samt förebygga errors genom att till exempel ha else statements som omvandlar fel innehållande variabler till accepterade sådana så kan error både hanteras och förebyggas även om de inte borde kunna inträffa både i clienten och servern.

Alternatives:

* ha bara try catch på övertäckande ställen
* att förvänta sig att problem verkligen stoppas där de borde stoppas
  
Consequences:
* errors tvingar bara användaren att skriva in rätt värden i stället för att krasha programmet
* Om något oväntat inträffar kan man fortsätta

---

ADR-042: status sparad som accepted, rejected eller unhandled strings

Status: Accepted

Datum/vecka: 2026-02-13 (v.7)

Context: Om vi vill ändra så att man kan använda flera olika språk eller byta språk kan strings som dessa bli mindre tydliga.

Decision: Vi sätter status som accepted, rejected eller unhandled i koden så att den eventuellt kan ändras genom att man fortsätter använda engelska för att skicka vilken status den har men sedan eventuellt kan ändra vad som skrivs ned i databasen och på vilket språk det står i på webbsidan.

Rationale: även då vi i från början lagrade det på inkonsistenta vis kan det vara bättre om det lagras på samma sätt överallt istället för att på ett ställe lagra det som 1,2 och 3 medan man på ett annat har det som accepted, rejected och unhandled.

Alternatives:

* att spara den som ett index i siffror
* att spara den på något annat språk än engelska
  
Consequences:
* Om det hanteras rätt när vi gör det möjligt att ändra språk blir det inga konsekvenser men man måste eventuellt hantera det.