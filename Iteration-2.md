ADR-016: Navigationsflöde och skyddade sidor

Status: Accepted

Datum/vecka: 2026-01-29 (v.5)

Context: Applikationen innehåller funktionalitet som kräver autentisering (ansöka om jobb, visa ansökningar). Användare kan navigera direkt till dessa sidor utan att vara inloggade.

Decision: Vi inför skyddade routes i frontend och motsvarande auktoriseringskontroller i backend. Om en användare försöker nå en skyddad sida utan att vara inloggad, omdirigeras den till login/registreringssidan och skickas därefter tillbaka till den ursprungligen begärda sidan efter lyckad autentisering.

Rationale: Detta följer use case 5.2 och ger ett sammanhängande användarflöde utan att duplicera vyer eller logik. Lösningen är enkel men tillräcklig för kurskraven.

Alternatives:
* Visa ett felmeddelande istället för omdirigering
* Låta backend neka anrop utan särskild frontend-hantering

Consequences:
* Tydlig separation mellan publika och skyddade sidor
* Kräver att frontend håller reda på “return URL” vid inloggning

---

ADR-017: Sign-up och Log-in

Status: Accepted

Datum/vecka: 2026-01-29 (v.5)

Context: Systemet kräver att applicants registrerar konto innan de kan lämna in en ansökan. Inloggning måste hantera felaktiga och ofullständiga inputs.

Decision: Registrering kräver: förnamn, efternamn, personnummer och e-postadress. Inloggning sker med användarnamn och lösenord. Både client- och server-side-validering används. Vid fel returneras tydliga felmeddelanden.

Rationale: Detta följer use case 5.1 och 5.2 samt uppfyller kraven på validering, säkerhet och användarfeedback utan att införa onödig komplexitet.

Alternatives:
* Bank-ID validering, säker och automatisk men det är dyrt och kräver avtal med IdP.
* One-time email/SMS länkar för passwordless inloggning.

Consequences:
* Förutsägbart beteende vid fel
* Något mer kod för formulärhantering i frontend

---

ADR-018: Skapande och inlämning av jobbansökan

Status: Accepted

Datum/vecka: 2026-01-29 (v.5)

Context: En inloggad sökande ska kunna skapa och lämna in en jobbansökan som består av kompetenser och tillgänglighet enligt use case 5.3.

Decision: Ansökan byggs stegvis i UI där kompetensprofiler och tillgänglighetsperioder kan läggas till, granskas och slutligen skickas in eller avbrytas. All data visas samlat innan submit.

Rationale: Detta speglar use case's flöde och gör det tydligt för användaren vad som kommer att sparas. Samtidigt blir persistens och transaktioner tydliga i backend.

Alternatives:
* Ett enda formulär utan sammanfattningssteg
* Spara deldata automatiskt utan explicit submit

Consequences:
* Tydlig användarupplevelse
* Kräver transaktioner vid persistens av ansökan

---

ADR-019: Ansökningsstatus och sortering

Status: Accepted

Datum/vecka: 2026-01-29 (v.5)

Context: Recruiter behöver kunna se och hantera ansökningar samt deras status: accepted, rejected eller unhandled.

Decision: Ansökningsstatus lagras som ett attribut i databasen. Recruiter-vyn visar en lista med alla ansökningar, där fullständigt namn och status visas. Listan kan sorteras efter relevanta attribut.

Rationale: Detta följer use case 5.4 och kräver minimal extra logik samtidigt som det uppfyller kraven för administrationsdelen.

Alternatives:
* Separata vyer per status
* Hårdkodad sorteringsordning

Consequences:
* Enkel och tydlig överblick för recruiter
* Kräver konsekvent statusmodell i backend

---

ADR-020: Visning och uppdatering av enskild ansökan

Status: Accepted

Datum/vecka: 2026-01-29 (v.5)

Context: Recruiter ska kunna öppna en specifik ansökan, se all information och uppdatera dess status. Samtidiga uppdateringar av samma ansökan kan förekomma.

Decision: När en recruiter väljer en ansökan visas en detaljerad vy med all data och aktuell status. Statusuppdateringar kontrolleras server-side för samtidighet. Om ansökan har ändrats sedan den laddades, avbryts uppdateringen och ett felmeddelande visas.

Rationale: Detta uppfyller use case 5.5 inklusive alternativflöde 2a och ger extra poäng utan att införa avancerad låsningslogik.

Alternatives:
* Ignorera samtidighet
* Databaslås på hela posten

Consequences:
* Robust hantering av race conditions
* Något mer komplex service-logik

---

ADR-021: Validering och loggning av huvudflöden

Status: Accepted

Datum/vecka: 2026-01-29 (v.5)

Context: Kursen kräver både klient- och serverside-validering samt loggning av systemets huvudhändelser.

Decision: All användarinmatning valideras i frontend för snabb feedback och i backend i det översta serverlagret. Följande huvudflöden loggas server-side:
* Inloggningsförsök
* Skapande av konto
* Inlämning av ansökan
* Ändring av ansökningsstatus

Rationale: Detta uppfyller kraven i både application-description och tasks-affecting-grade samt ger tydlig spårbarhet.

Alternatives:
* Endast logga fel
* Endast serverside-validering

Consequences:
* Bättre felsökning och robusthet
* Kräver medvetenhet kring loggnivåer och känslig data

---

ADR-022: Autentisering – token-baserad auth för web + framtida mobil

Status: Accepted

Datum/vecka: 2026-01-31 (v.5)

Context: Use case 5.2 kräver autentisering för både Applicant och Recruiter. Framtida mobilapp ska kunna använda samma backend parallellt med webben. 

Decision: Vi använder token-baserad autentisering (access token) och skickar token i Authorization: Bearer. Rollen (Applicant/Recruiter) representeras i server-side user context efter tokenvalidering.

Rationale: Fungerar väl för både SPA och framtida mobilklient utan sessionsdelning och förenklar horisontell skalning.

Alternatives: 
- Server-side session cookies
- Basic Auth (ej acceptabelt).

Consequences: 
- Kräver token-valideringsmiddleware token-expiry-hantering och tydlig logout/refresh-strategi.

---

ADR-023: Auktorisering – RBAC via middleware

Status: Accepted

Datum/vecka: 2026-01-31 (v.5)

Context: Task 6 kräver authorization och use cases skiljer recruiter/applicant. 

Decision: Vi implementerar authorize(requiredRole) middleware på skyddade endpoints (t.ex. recruiter-endpoints).

Rationale: Låg komplexitet, tydligt och testbart.

Alternatives: 
- Kontroll i varje controller (risk för duplicering).

Consequences: 
- Kräver en konsekvent rollmodell i DB och token/session payload.

---

ADR-024: Felhantering – typed errors + central mapping

Status: Accepted

Datum/vecka: 2026-01-31 (v.5)

Context: Task 12 kräver hantering av alla slags fel och “appropriate error message”. 

Decision: Vi inför egna feltyper och en central Express error handler som mappar till HTTP status + stabila felkoder.

Rationale: Förutsägbara responses, enklare tester, ingen läckage av intern info.

Alternatives: 
- Endast try/catch i controllers
- alltid 500.

Consequences: 
- Kräver gemensam felkonvention i hela backend.

---

ADR-025: Transaktioner – applikationslagret använder withTransaction för BEGIN/COMMIT/ROLLBACK

Status: Accepted

Datum/vecka: 2026-01-31 (v.5)

Context: Task 10 kräver transaktioner för alla use cases. 5.3 kräver atomicitet över flera inserts.

Decision: Transaktioner hanteras via withTransaction(fn) i databaslagret. Controllers/use-case handlers kapslar flerstegsflöden i withTransaction, anropar repositories med samma client, och commit/rollback sker centralt i helpern.

Alternatives:
- Införa explicit service-lager som äger transaktioner.

Consequences:
- Controllers/use-case handlers får transaktionsansvar för flerstegsflöden.
- Repositories måste acceptera client som parameter.

---

ADR-026: Samtidighet – optimistic locking med version-fält

Status: Accepted

Datum/vecka: 2026-01-31 (v.5)

Context: Task 11 / use case 5.5 alt flow 2a kräver att "user two" inte får skriva över "user one". 

Decision: application får ett version-fält. Statusuppdatering kräver att klienten skickar version och UPDATE sker med WHERE id=? AND version=?, annars 409 Conflict.

Rationale: Enkel, DB-vänlig, ingen tung låsning.

Alternatives: 
- Pessimistic locking
- ignorera race conditions.

Consequences: 
- API måste returnera version i GET och kräva version i PATCH.

---

ADR-027: Applikationsloggning – strukturerad eventlogg för huvudhändelser

Status: Accepted

Datum/vecka: 2026-01-31 (v.5)

Context: Systemet kräver loggning av main events; task 9 ger poäng och framework/access logs räcker inte. 

Decision: Vi loggar domän-events (login attempt, account created, application submitted, status changed) som strukturerad JSON-logg med request-id.

Rationale: Spårbarhet, felsökning, underlag för non-repudiation (task 30).

Alternatives: 
- Endast console.log eller endast access logs.

Consequences: 
- Kräver loggnivåer och maskning av känslig data.

---

ADR-028: Validering – schemas i controller + integration checks i repository

Status: Accepted

Datum/vecka: 2026-01-31 (v.5)

Context: Task 25/29 kräver server-side validering i topmost layer samt validation i integrationslagret. 

Decision: Controllers validerar request med ett schema. Repositories gör format-/range-checks innan SQL.

Rationale: Tidig feedback + skydd mot felaktig data nära DB.

Alternatives: 
- Endast DB constraints
- Endast frontendvalidering.

Consequences: 
- Kräver gemensamma scheman och enhetliga felmeddelanden.

---

ADR-029: Databas-migreringar – migrationsverktyg + reproducerbar seed/migration

Status: Accepted

Datum/vecka: 2026-01-31 (v.5)

Context: Task 28 kräver att all data i gamla DB finns i nya DB, detta behöver en reproducerbar process. 

Decision: Vi använder ett migrationsverktyg och skapar en migreringspipeline: create schema -> import old data -> verify counts/integrity.

Rationale: Reproducerbart, reviewbart, passar handover-kravet.

Alternatives: 
- Manuella SQL-körningar utan versionshantering.

Consequences: 
- Kräver dokumentation och CI-stöd för migration.

---

ADR-030: Password hashing – scrypt med saltad hash i databasen

Status: Accepted

Datum/vecka: 2026-02-05 (v.6)

Context: Task 7 kräver att lösenord lagras hashade i databasen, inte i klartext.

Decision: Vi hashar lösenord med Node.js crypto.scrypt vid registrering och vid migrering av legacy-konton som har lösenord. Hash lagras i user_account.password_hash i formatet
`scrypt$N$r$p$salt$hash`.
Verifiering sker med timing-safe jämförelse vid login.

Rationale: Uppfyller säkerhetskravet i Task 7 och minskar risk vid dataläckage jämfört med klartextlagring.

Alternatives:
- Lagra lösenord i klartext (förkastat)
- Bcrypt/Argon2 (möjliga alternativ, men scrypt valdes för nuvarande implementation)

Consequences:
- Alla autentiseringsflöden måste använda samma hash/verify-funktioner.
- Parametrar för scrypt behöver versionshanteras om de ändras senare.

---

ADR-031: CORS-konfiguration för klientrenderad frontend mot API

Status: Accepted

Datum/vecka: 2026-02-05 (v.6)

Context: Task 8 kräver CORS när frontend (client-side rendering) anropar backend via HTTP.

Decision: Backend använder Express middleware `cors()` globalt i app-lagret för API-anrop.
Nuvarande konfiguration är öppen för utvecklingsmiljö (default cors-beteende) och auth sker via Bearer-token i Authorization-header (inte cookies/sessions).

Rationale: Enkel och stabil integration mellan frontend och backend under utveckling, uppfyller Task 8 och möjliggör snabb felsökning.

Alternatives:
- Ingen CORS (frontend-anrop blockeras)
- Hård allowlist direkt i utveckling (striktare men mindre flexibel)

Consequences:
- För produktionssättning bör CORS begränsas till explicit allowlist av origins.
- CORS-policyn måste dokumenteras tillsammans med auth-strategin.