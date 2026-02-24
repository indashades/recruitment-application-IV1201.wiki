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
