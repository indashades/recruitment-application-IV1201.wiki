ADR-043: Cross-browser-testning inför iteration demo

Status: Accepted

Datum/vecka: 2026-02-24 (v.9)

Context: Klienten ska visas upp vid varje iterationspresentation. UI-beteende och rendering kan skilja sig mellan webbläsare. Efter större redesigns i klienten ökar risken för regressionsfel i layout, navigation och formulärflöden.

Decision: Vi inför en återkommande cross-browser-testcheck för klienten i Chrome, Firefox, Edge och Safari. Testning genomförs:

* före varje iterationspresentation
* efter större redesigns/refaktoreringar i klientens UI

Testningen fokuserar på huvudflöden (login/sign-up, navigation, skapa/skicka ansökan, recruiter-vyer) samt grundläggande responsivitet, formulärvalidering och visuella regressionsfel.

Rationale: Detta minskar risken för demo-blockerande problem och säkerställer att centrala use cases fungerar konsekvent i de vanligaste webbläsarna utan att införa tung E2E-automation för hela testytan.

Alternatives:

* Testa endast i en primär utvecklarwebbläsare (t.ex. Chrome)
* Full automatiserad cross-browser E2E-svit i varje commit

Consequences:

* Bättre kvalitet och färre överraskningar vid demo
* Kräver återkommande manuell testtid och enkel testchecklista per huvudflöde

---

ADR-044: README för överlämning och driftstart

Status: Accepted

Datum/vecka: 2026-03-02 (v.10)

Context: Projektet behöver kunna lämnas över utan muntlig genomgång, så nya utvecklare eller examinatorer snabbt kan förstå hur klienten startas, byggs och testas. I exporten finns en README i klienten samt etablerade script för start, test och build, vilket pekar på behovet av en samlad ingång för handover-readiness.

Decision: Vi använder en README som primär överlämningsdokumentation för projektets klientdel, med fokus på installation, körning, testning och grundläggande orientering i lösningen. README:n ska hållas nära koden och uppdateras när utvecklarflödet eller viktiga beroenden ändras.

Rationale: En README i repot är det mest direkta stället att börja för en ny mottagare och minskar beroendet av muntlig kunskapsöverföring. Den knyter ihop praktiska kommandon och projektets struktur på ett sätt som stödjer både snabb uppstart och framtida underhåll.

Alternatives:

* Separat överlämningsdokument i Google Drive
* Dokumentation endast i kursrapport eller wiki

Consequences:

* Överlämning blir snabbare och mindre personberoende
* Start-, test- och byggflöden blir lättare att hitta för nya utvecklare
* README:n måste hållas uppdaterad när projektets arbetsflöde ändras

---

ADR-045: MailerSend för automatiserad återställningsmail

Status: Accepted

Datum/vecka: 2026-02-24 (v.9)

Context: Kontåterställning kräver att systemet kan skicka säkra och automatiserade e-postmeddelanden med återställningslänk utan manuellt ingripande. I exporten finns ett separat `emailService` för MailerSend, koppling från `authController` till recovery-flödet, miljövariabelstyrd konfiguration och tester som verifierar payload, felhantering och lyckade svar.

Decision: Vi använder MailerSend som extern e-postleverantör för account recovery och kapslar integrationen i en separat server-side service. Recovery-flödet genererar token och länk internt, medan själva utskicket sker via `sendRecoveryEmail` med miljövariabelbaserad konfiguration.

Rationale: Ett isolerat e-postlager ger tydlig ansvarsfördelning mellan affärslogik och tredjepartsintegration, vilket gör lösningen enklare att testa, konfigurera och byta ut vid behov. MailerSend passar särskilt bra här eftersom återställningsmejl kan skickas via ett enkelt HTTP-API och verifieras genom tydlig responskod och message-id.

Alternatives:

* SMTP-baserad egen implementation
* Manuell återställning utan automatisk e-post
* Annan transaktionell e-posttjänst, till exempel SendGrid

Consequences:

* Återställningsflödet blir automatiserat och användbart i praktiken
* E-posthanteringen blir konfigurerbar och testbar utan att blandas in i controllers
* Lösningen får ett beroende till en extern tjänst och korrekt miljökonfiguration

---

ADR-046: Lagerbaserad teststrategi för klienten

Status: Accepted

Datum/vecka: 2026-03-03 (v.10)

Context: Klienten innehåller flera olika ansvarsnivåer, bland annat modell, API-anrop, asynkrona hjälpfunktioner, presenters, views och root-routing. Exporten visar separata testfiler för exempelvis `EmploymentModel`, `api`, `asyncThings`, auth/apply/recovery/recruitment-presenters, views och `ReactRoot`, samt CI-anpassat testscript i klientens package-konfiguration.

Decision: Vi testar klienten lager för lager i stället för att enbart förlita oss på fullständiga end-to-end-flöden. Varje lager får riktade tester utifrån sitt ansvar: modellogik, integrationsgränser mot API, UI-beteende i views och interaktionslogik i presenters.

Rationale: En lagerbaserad teststrategi ger snabbare felsökning eftersom fel kan lokaliseras till rätt abstraheringsnivå direkt. Den ger också bättre balans mellan testbarhet och underhållbarhet i en React-klient där routing, UI-tillstånd och modelloperationer annars lätt blandas ihop.

Alternatives:

* Endast manuella tester i webbläsaren
* Endast några få smoke tests för centrala flöden
* Tung end-to-end-testning utan separata enhetstester

Consequences:

* Fel i klienten upptäcks tidigare och blir lättare att avgränsa
* Ändringar i presenters, views och modell kan verifieras oberoende av varandra
* Testsviten blir större och kräver löpande underhåll när klientstrukturen förändras

---

ADR-047: Lagerbaserad teststrategi för servern

Status: Accepted

Datum/vecka: 2026-03-03 (v.10)

Context: Servern är uppbyggd i flera lager med routes, middleware, controllers, repositories, services och utilities, och exporten visar att samtliga dessa nivåer täcks av både unit- och integrationstester. Det finns till exempel integrationstester för auth, applications, competences, logs, errors och health, samt enhetstester för controllers, middleware, repositories, `emailService` och centrala utilities.

Decision: Vi använder en kombinerad teststrategi för servern där varje lager testas separat med unit tests och de viktigaste API-flödena verifieras med integrationstester. Integrationstesterna ska bekräfta att routes, middleware, controllerlogik och felhantering fungerar tillsammans, medan unit tests isolerar affärslogik och datalager.

Rationale: Serverarkitekturen tjänar på att testas både i isolering och i samspel, eftersom många fel uppstår i övergångarna mellan lager, till exempel validering, auth, repository-anrop och shared error handling. Den här uppdelningen ger högre förtroende för API:t utan att varje scenario måste testas mot en full produktionsmiljö.

Alternatives:

* Endast integrationstester mot hela API:t
* Endast unit tests med mockar
* Manuell verifiering av endpoints med Postman

Consequences:

* Serverns ansvarsfördelning blir enklare att verifiera och regressionssäkra
* Fel i middleware, controllers och repositories kan fångas innan de når produktion
* Testmiljön blir mer omfattande och kräver tydliga mocknings- och setup-mönster

---

ADR-048: JSDoc för publika definitioner

Status: Accepted

Datum/vecka: 2026-03-08 (v.10)

Context: Projektet innehåller många publika definitioner som används mellan lager, till exempel controllers, repositories, utilities, router-exporter och vissa klientpresenters. Exporten visar JSDoc-kommentarer för bland annat `app`, controllers, repositories, `asyncHandler`, databasfunktioner, recovery utilities och recovery-presenters, vilket tyder på en medveten satsning på att dokumentera publika kontrakt i koden.

Decision: Vi dokumenterar publika definitioner med JSDoc direkt i källkoden, särskilt funktioner och exporter som fungerar som kontrakt mellan moduler eller lager. Kommentarerna ska beskriva ansvar, parametrar, returvärden och i relevanta fall fel eller route-koppling.

Rationale: JSDoc nära implementationen gör det lättare att förstå modulernas avsedda användning utan att läsa hela implementationen eller jaga information i extern dokumentation. Det förbättrar läsbarhet, onboarding och säkrare ändringar, särskilt i ett projekt där flera filer exponerar funktioner över tydliga lagergränser.

Alternatives:

* Ingen inline-dokumentation, endast självdokumenterande kod
* Separat teknisk dokumentation utanför repot
* Kommentarer endast i särskilt komplexa filer

Consequences:

* Publika gränssnitt blir tydligare för utvecklare och granskare
* Kodbasen blir lättare att navigera och underhålla över tid
* Kommentarerna måste hållas synkroniserade med implementationen för att behålla sitt värde

---

ADR-049: i18next for internationalization

Status: Accepted

Datum/vecka: 2026-03-03 

Context: Det behövs något vis för att ändra språk på all eventuell text som visas utan att behöva ändra i kod för själva applicationen

Decision: Vi använder i18next eftersom vi då kan skriva alla översättningar i en fil som ej interagerar med kod som bestämmer hur applicationen fungerar

Rationale: i18next är relativt enkel och den fungerar med react vilket vi har använt i projektet sedan start

Alternatives:

* andra internationalization extensions
* att använda invecklade variabler för internationalisering

Consequences:

* all text som en användare kan se är på det språk de har som föredraget på sin webbläsare så länge det är svenska eller engelska
* det blir enkelt att lägga till ytterligare språk genom i18next filen