ADR-016: Navigationsflöde och skyddade sidor

Status: Proposed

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

Status: Proposed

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

Status: Proposed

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

Status: Proposed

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

Status: Proposed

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

Status: Proposed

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