ADR-001: ADR-logg - format och placering 

Status: Accepted

Datum/vecka: 2026-01-29 (v.5)

Context: Kursen kräver att vi för en gemensam logg över arkitekturbeslut och att den hålls in order inför rapporter och redovisningar. Loggen ska vara lätt att uppdatera, spåra över tid och kopplad till projektets utveckling. 

Decision: Vi använder ADR-formatet (Title / Status / Context / Decision / Rationale / Alternatives / Consequences) för alla arkitekturbeslut, som lagras i projektets GitHub Wiki. Ändringar i redan accepterade beslut dokumenteras genom nya ADR:er som refererar till tidigare beslut.

Rationale: GitHub Wiki är versionshanterad, lättillgänglig för hela gruppen och naturligt kopplad till källkoden, och ADR-formatet ger en konsekvent struktur som gör besluten enkla att förstå och följa över tid. 

Alternatives: 
- Google Drive med delade dokument och manuell kopiering till rapport 
- En separat markdown-mapp i repo

Consequences: 
- Alla arkitekturbeslut dokumenteras på ett enhetligt och spårbart sätt 
- Besluten blir tydligare vid rapportskrivning och granskning 
- Kräver viss disciplin i gruppen att faktiskt uppdatera ADR-loggen löpande

---

ADR-002: Projektorganisation – backlog och ansvar

Status: Accepted

Datum/vecka: 2026-01-29 (v.5)

Context: Vi behöver en gemensam och tydlig planering som visar vem som gör vad och vad som är nästa steg.

Decision:
Vi använder en Discord channel med en mall för todo, in-progress och done för att hantera backlog och ansvar.

Rationale:
Discord är redan ett gemensamt verktyg och ger tillräcklig struktur.

Alternatives:
- Trello, men det saknar in-progress och är komplext för ett team på två personer..
- Ad hoc-planering via chatt utan fast struktur, snabbt men kan bli stökigt.

Consequences:
- Planeringen blir lättillgänglig och uppdateras i samma verktyg som daglig kommunikation.
- Lösningen saknar avancerade funktioner som historik och automatisering.

---

ADR-003: Kommunikation och mötesrutin

Status: Accepted

Datum/vecka: 2026-01-27 (v.5)

Context: Vi behöver en fast rutin för samordning och för att snabbt kunna fatta beslut när frågor uppstår.

Decision: Vi använder Discord för chat/röst och har regelbundna möten efter lunch (kl. 12-13), där nästa möte bokas i slutet av varje möte.

Rationale: Det ger låg friktion i kommunikationen och gör att beslut inte fastnar mellan möten.

Alternatives:
- Enbart chat, men riskerar att frågor drar ut på tiden.
- Endast fysiska möten, men blir svårt att få kontinuitet vid frånvaro.

Consequences:
- Färre blockerare eftersom vi har en tydlig kanal och rytm.
- Vi behöver dokumentera beslut direkt efter mötet i ADR-loggen.

---

ADR-004: Beslutsfattande och Definition of Done

Status: Accepted

Datum/vecka: 2026-01-27 (v.5)

Context: Vi behöver ett gemensamt sätt att avgöra när en uppgift är klar och hur vi tar beslut utan att fastna.

Decision: Beslut tas med majoritetsbeslut och en uppgift är Done när den är PR-granskad, tester är gröna och relevant dokumentation/ADR är uppdaterad.

Rationale: Det skapar förutsägbar kvalitet och minskar risken att arkitekturval händer verbally istället för i loggen.
Alternatives:
- Konsensus i alla frågor, men det blir långsammare när tidspress uppstår.
- Done = merge, men det ger ofta lägre kvalitet och fler regressions.

Consequences:
- Vi får jämnare kvalitet och färre sena omtag.
- Det kräver att vi faktiskt skriver ADR när vi gör arkitekturval.

---

ADR-005: Git-arbetsflöde – branchning och granskning

Status: Accepted

Datum/vecka: 2026-01-27 (v.5)

Context: Vi behöver ett arbetssätt som stödjer parallellt arbete och frekventa integrationer med låg risk.

Decision: Vi använder feature-branch per uppgift med namnstandard feature/<kort-beskrivning> och bugfix/<kort-beskrivning>, och merge sker via PR med minst en granskare.

Rationale: PR-flödet gör ändringar tydliga, förenklar kodgranskning och ger en naturlig plats för diskussion och spårbarhet.
Alternatives:
- Direkt-commit till main, men det ökar risken för konflikter.
- Gitflow med många permanenta brancher, men det blir onödigt tungt för ett litet team.

Consequences:
- Main hålls stabilare och integration sker kontrollerat.
- Vi behöver hålla PR:ar små för att granskning ska vara snabb.

---

ADR-006: Repo-struktur - monorepo med tydlig uppdelning

Status: Accepted

Datum/vecka: 2026-01-27 (v.5)

Context: Vi vill kunna utveckla frontend och backend tillsammans men ändå hålla gränserna tydliga.

Decision: Vi använder ett gemensamt repo med separata mappar /client (React) och /server (Express), samt gemensam /docs.

Rationale: Det förenklar koordinering av API-ändringar och ger en samlad handover med en enda historik.

Alternatives:
- Två separata repos, men det ökar friktionen vid synk av API och versioner.
- Full monolith utan tydliga mappar, men det gör gränser otydliga över tid.

Consequences:
- Det blir lätt att köra och förstå projektet lokalt.
- Vi behöver vara konsekventa med gränser mellan klient och server.

---

ADR-007: Frontend-teknik - React med client-side rendering

Status: Accepted

Datum/vecka: 2026-01-27 (v.5)

Context: Vi behöver en webbaserad UI som kan byggas ut och fungerar bra i moderna webbläsare.

Decision: Vi bygger frontend i React med client-side rendering och kommunicerar med backend via HTTP/JSON.

Rationale: Gruppen har erfarenhet av React och det passar bra för formulärflöden och framtida utbyggnad.

Alternatives:
- Vue, men vi har mindre vana och sämre återanvändning av befintlig kunskap.
- Angular, men det blir tyngre och kräver mer ramverkskonventioner tidigt.

Consequences:
- Vi får snabb utvecklingstakt och många etablerade bibliotek vid behov.
- Vi behöver hantera CORS och API-fel tydligt i klienten.

---

ADR-008: Frontend-lager - MVP för struktur

Status: Accepted

Datum/vecka: 2026-01-27 (v.5)

Context: Vi vill undvika att UI-logik och domänlogik blandas i komponenter när projektet växer.

Decision: Vi använder MVP där View är React-komponenter, Presenter hanterar UI-flöde/validering och Model är data-/API-representation.

Rationale: MVP ger tydlig separation och gör logik enklare att testa och återanvända.

Alternatives:
- MVC, vyn och modellen binds ofta mer direkt, vilket kan leda till svårare underhåll och testning när applikationen växer.
- MVVM, men vi vill undvika extra abstrahering och bindings i ett litet projekt.

Consequences:
- Testbarheten förbättras genom att logik kan testas utanför komponenter.
- Vi behöver vara konsekventa med vad som får ligga i Presenter vs View.

---

ADR-009: Backend-teknik - Node.js med Express

Status: Accepted

Datum/vecka: 2026-01-27 (v.5)

Context: Vi behöver ett serverlager som kan hantera use cases via HTTP och prata med PostgreSQL.

Decision: Vi bygger backend i Node.js med Express och exposes en REST-liknande API-yta för klienten.

Rationale: Express är lättviktigt, välkänt i gruppen och passar bra för ett tydligt lagerupplägg.

Alternatives:
- NestJS, men det introducerar mer ramverk än vi behöver från start.
- Java/Spring, men det matchar inte teamets val av JS-stack och tempo.

Consequences:
- Vi kan iterera snabbt och hålla servern enkel att förstå.
- Vi måste sätta tydliga kodkonventioner för lager och felhantering.

---

ADR-010: Backend-lager - controller/service/repository

Status: Accepted

Datum/vecka: 2026-01-27 (v.5)

Context: Kursen kräver en lämpligt lagerindelad arkitektur och robust felhantering.

Decision: Vi delar backend i controller (HTTP), service (business logic) och repository/DAO (databas), där validering sker i översta serverlagret innan service-anrop:
* ett lager som tar emot och svarar på anrop från klienten (HTTP),
* ett lager där applikationens regler och flöden hanteras,
* ett lager som ansvarar för att läsa och spara data i databasen.

Rationale: Det minskar kopplingar, gör kod mer begriplig och förenklar testning per lager.

Alternatives:
- Lägga all logik direkt där anropen tas emot, men det blir snabbt rörigt och svårt att testa.
- Clean Architecture / Hexagonal, men det bedömdes för tungt för projektets storlek

Consequences:
- Varje lager får ett tydligt ansvar och kan testas separat.
- Vi behöver hålla gränssnitten stabila mellan lager för att undvika rundgång.

---

ADR-011: API-stil - REST/JSON och enkel versionering

Status: Accepted

Datum/vecka: 2026-01-27 (v.5)

Context: Klienten behöver ett förutsägbart sätt att skapa konto, logga in och hantera ansökningar.

Decision: Vi använder REST-liknande endpoints med JSON och en enkel versioneringsstrategi via URL-prefix (e.g. /api/v1).

Rationale: Det är lätt att testa, dokumentera och integrera, och versionering minskar risk vid framtida ändringar.

Alternatives:
- GraphQL, men det kräver mer setup och disciplin än vi behöver nu.
- Oversionerat API, men det blir svårare att ändra utan att bryta klienten.

Consequences:
- Det blir tydligt vilka kontrakt som gäller mellan klient och server.
- Vi behöver dokumentera request/response-format i /docs.

---

ADR-012: Databas - PostgreSQL och migrering av befintlig data

Status: Accepted

Datum/vecka: 2026-01-27 (v.5)

Context: Data från den befintliga databasen får inte gå förlorad och applikationen ska kunna hantera hög belastning av ansökningar.

Decision: Vi använder PostgreSQL och tar fram ett migreringsflöde som återskapar befintlig data i vår nya schema, dokumenterat i /docs.

Rationale: PostgreSQL är stabilt, passar relationsdata bra och underlättar kontrollerad migrering med SQL.

Alternatives:
- NoSQL, men det gör migrering och relationsfrågor mer komplexa för detta domänproblem.
- SQLite, men det passar sämre för driftsättning i moln och samtidighet.

Consequences:
- Vi kan modellera ansökningar, kompetenser och tillgänglighet med tydliga relationer.
- Migrering blir en explicit del av leveransen och måste testas tidigt.

---

ADR-013: Testning - Jest som standard

Status: Accepted

Datum/vecka: 2026-01-27 (v.5)

Context: Vi behöver enhetstester för att visa robusthet och för att våga refaktorera lagerindelningen.

Decision: Vi använder Jest för både backend- och frontendtester och prioriterar tester för service-/presenter-logik samt validering.

Rationale: Ett gemensamt testverktyg i JS-stacken minskar tröskeln och gör testkörning enhetlig.

Alternatives:
- Mocha/Chai, men det kräver mer val av extra verktyg och konventioner.
- Enbart manuell testning, men det ger sämre spårbarhet och högre regressionsrisk.

Consequences:
- Vi får snabb feedback vid ändringar och kan hålla kvalitet över tid.
- Vi behöver skriva tester löpande, inte som en slutinsats.

---

ADR-014: Driftsättning - enkel deployment i molnmiljö

Status: Proposed

Datum/vecka: 2026-01-27 (v.5)

Context:
Applikationen ska kunna köras i molnmiljö och det ska finnas ett reproducerbart sätt att bygga och verifiera systemet inför leverans.

Decision:
Vi använder en enkel molnplattform för driftsättning av applikationen. Bygg och tester körs automatiskt via plattformens egna mekanismer eller en enkel CI-lösning kopplad till repo.

Rationale:
En enkel molnplattform minskar komplexitet och gör det lätt att köra systemet utan lokal konfiguration. Grundläggande CI säkerställer att tester körs konsekvent utan att införa onödig verktygstyngd.

Alternatives:
- Manuellt från local environment, men det är svårare att reproducera och verifiera.
- Avancerad CI/CD-pipeline, men det bedöms som överdrivet för kursens omfattning.

Consequences:
- Applikationen kan köras och demonstreras på ett tillförlitligt sätt.
- Vi behöver dokumentera hur build, test och deploy fungerar i README.

---

ADR-015: Loggning och säkerhet - applikationslogg, roller och hashade lösenord

Status: Accepted

Datum/vecka: 2026-01-27 (v.5)

Context: Krav finns på loggning av huvudhändelser och att användare ska logga in med rätt behörighet.

Decision: Vi loggar applikationshändelser (e.g. inloggningsförsök och statusändringar) med en serverlogg, använder rollbaserad auktorisering (Applicant/Recruiter) och lagrar lösenord hashade med bcrypt.

Rationale: Det uppfyller grundkrav för spårbarhet och minskar risk vid dataläckor genom att inte lagra lösenord i klartext.

Alternatives:
- Endast accessloggar från webbserver, men det räcker inte för main events i applikationen.
- Egna hashfunktioner, men det är osäkert jämfört med etablerade lösningar som bcrypt.

Consequences:
- Vi kan felsöka produktion och visa spårbarhet vid incidenter.
- Vi behöver tänka på loggnivåer och att inte logga känslig data.