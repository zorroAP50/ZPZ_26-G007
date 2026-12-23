# 3. Architektura Systemu i Decyzje Technologiczne

<!--
Właściciel wiodący: Architekt Systemu. Termin: v0.9 (48 h przed Zjazdem 3); szkic na Zjeździe 2.
Minimum: C4 Context + C4 Container; stos technologiczny z uzasadnieniem; ≥ 3 ADR (w docs/adr/).
Typowe błędy: brak opisów relacji (strzałka bez etykiety i protokołu); "kontener" mylony z Dockerem;
stos wybrany "bo znamy" bez odniesienia do NFR; ADR bez alternatyw; aktorzy inni niż w rozdz. 2.1.
C4 rysujemy w Mermaid jako flowchart (stabilne renderowanie na GitHubie); składnia C4Context jest eksperymentalna.
-->

## 3.1. Architektura wysokopoziomowa — C4 Context (system w otoczeniu)

```mermaid
flowchart TB
    klient["👤 Klient<br/>[Osoba]<br/>Rezerwuje usługi"]
    pracownik["👤 Pracownik obsługi<br/>[Osoba]<br/>Obsługuje rezerwacje"]
    sys["[Nazwa systemu]<br/>[System — projektowany]<br/>Umożliwia …"]
    email["System e-mail<br/>[System zewnętrzny]<br/>np. usługa SMTP"]
    platnosci["Bramka płatności<br/>[System zewnętrzny]"]

    klient -- "Przegląda ofertę, rezerwuje<br/>[HTTPS]" --> sys
    pracownik -- "Zarządza rezerwacjami<br/>[HTTPS]" --> sys
    sys -- "Wysyła powiadomienia<br/>[SMTP]" --> email
    sys -- "Inicjuje płatność<br/>[REST/HTTPS]" --> platnosci

    classDef person fill:#08427b,color:#fff,stroke:#052e56
    classDef system fill:#1168bd,color:#fff,stroke:#0b4884
    classDef external fill:#999999,color:#fff,stroke:#6b6b6b
    class klient,pracownik person
    class sys system
    class email,platnosci external
```

**Opis:** [kto korzysta z systemu, z jakimi systemami zewnętrznymi się integruje i po co]

## 3.2. Architektura kontenerów — C4 Container

```mermaid
flowchart TB
    klient["👤 Klient [Osoba]"]
    pracownik["👤 Pracownik obsługi [Osoba]"]

    subgraph granica["System wypożyczania sprzętu budowlanego"]
        web["Aplikacja webowa<br/>[Kontener: React + TypeScript, SPA]<br/>Panel klienta i pracownika"]
        api["API aplikacji<br/>[Kontener: NestJS + TypeScript]<br/>Modularny monolit: konta, sprzęt, oddziały,<br/>dostępność, rezerwacje, wypożyczenia,<br/>zwroty, incydenty i rozliczenia"]
        db[("Baza danych<br/>[Kontener: PostgreSQL]<br/>Dane domenowe i transakcje")]
        queue["Kolejka powiadomień<br/>[Kontener: RabbitMQ]<br/>Buforowanie zadań wysyłki e-mail"]
        worker["Usługa powiadomień<br/>[Kontener: Node.js + TypeScript]<br/>Przetwarzanie zadań i wysyłka e-mail"]
    end

    email["System e-mail [System zewnętrzny]"]
    platnosci["Bramka płatności [System zewnętrzny]"]

    klient -- "Używa [HTTPS]" --> web
    pracownik -- "Używa [HTTPS]" --> web
    web -- "Wywołuje REST API [JSON/HTTPS]" --> api
    api -- "Odczyt/zapis [SQL/TLS]" --> db
    api -- "Publikuje zadania [AMQP/TLS]" --> queue
    worker -- "Pobiera i potwierdza zadania [AMQP/TLS]" --> queue
    worker -- "Wysyła wiadomości [SMTP/TLS]" --> email
    api -- "Inicjuje płatności i zwroty [REST/HTTPS]" --> platnosci
    platnosci -- "Przekazuje statusy transakcji [Webhook/HTTPS]" --> api

    classDef person fill:#08427b,color:#fff,stroke:#052e56
    classDef container fill:#438dd5,color:#fff,stroke:#2e6295
    classDef external fill:#999999,color:#fff,stroke:#6b6b6b
    class klient,pracownik person
    class web,api,db,queue,worker container
    class email,platnosci external
```

Diagram przedstawia osobną aplikację SPA i jeden backend podzielony na moduły, zgodnie z ADR-001. Usługa powiadomień jest osobnym procesem pomocniczym, a nie mikroserwisem realizującym główną logikę biznesową.

| Kontener | Odpowiedzialność | Technologia | Komunikacja |
|---|---|---|---|
| Aplikacja webowa | Panel klienta i pracownika: katalog, dostępność, rezerwacje, wypożyczenia, zwroty i rozliczenia. | React + TypeScript, SPA | HTTPS z użytkownikami; REST + JSON przez HTTPS z API. |
| API aplikacji | Modularny monolit obsługujący konta, uprawnienia, sprzęt, oddziały, dostępność, rezerwacje, wypożyczenia, zwroty, incydenty i rozliczenia. Moduły współpracują wewnątrz jednej aplikacji backendowej. | NestJS + TypeScript na Node.js | REST + JSON przez HTTPS z frontendem; SQL/TLS z bazą; AMQP/TLS z kolejką; REST/HTTPS i webhooki HTTPS z bramką płatności. |
| Baza danych | Trwałe przechowywanie danych domenowych, integralność relacji i transakcyjny zapis powiązanych zmian. | PostgreSQL | SQL/TLS z API. |
| Kolejka powiadomień | Buforowanie zadań wysyłki e-mail i obsługa potwierdzeń ich przetworzenia. | RabbitMQ | AMQP/TLS z API i usługą powiadomień. |
| Usługa powiadomień | Przetwarzanie zadań i wysyłka wiadomości weryfikacyjnych oraz powiadomień o rezerwacjach. Nie realizuje reguł rezerwacji ani rozliczeń. | Node.js + TypeScript | AMQP/TLS z kolejką; SMTP/TLS z systemem e-mail. |

## 3.3. Stos technologiczny i uzasadnienie wyboru

Stos ma status proponowany. Wymagania niefunkcjonalne opisano słownie, ponieważ ich identyfikatory NFR nie zostały jeszcze zatwierdzone. Uwierzytelnianie i hosting wymagają odrębnych decyzji.

| Warstwa | Wybór | Uzasadnienie (odwołanie do NFR / ograniczeń) | Rozważane alternatywy | ADR |
|---|---|---|---|---|
| Frontend | React + TypeScript, SPA | Utrzymywalność: komponentowy interfejs klienta i pracownika. Wspólny język z backendem ogranicza liczbę technologii. Wymagania SEO katalogu wymagają osobnej weryfikacji. | Angular, Vue + TypeScript | ADR-001 |
| Backend / API | NestJS + TypeScript na Node.js; modularny monolit | Jedna aplikacja wdrożeniowa ogranicza złożoność operacyjną. Jawne granice modułów ułatwiają rozwój i testowanie. Brak potwierdzonej potrzeby niezależnego wdrażania i skalowania modułów. | Mikroserwisy; Spring Boot; ASP.NET Core; FastAPI | ADR-001 |
| Baza danych | PostgreSQL | Transakcje i ograniczenia wspierają spójność rezerwacji, wypożyczeń i rozliczeń. Zapobieganie konfliktom wymaga dodatkowo poprawnej kontroli współbieżności opisanej w ADR-002. | MySQL, MariaDB, MongoDB | ADR-002 |
| Uwierzytelnianie | Propozycja: sesje serwerowe w PostgreSQL; ciasteczka HttpOnly, Secure i SameSite; hasła haszowane przez Argon2id; role KLIENT i PRACOWNIK | Kontrola dostępu w API i możliwość unieważnienia sesji. Wymagane są również ochrona CSRF, weryfikacja adresu e-mail i ograniczanie prób logowania. | Zewnętrzny dostawca tożsamości przez OpenID Connect; Keycloak | ADR-003 |
| Protokoły / formaty | REST + JSON, OpenAPI 3, HTTPS; SQL/TLS; AMQP/TLS; SMTP/TLS | Udokumentowany kontrakt API wspiera interoperacyjność i testowanie. AMQP obsługuje zadania asynchroniczne, SMTP wysyłkę e-mail, a TLS chroni transmisję. | GraphQL, gRPC; kolejka zadań w PostgreSQL zamiast RabbitMQ | ADR-001 w zakresie REST, JSON, HTTPS i OpenAPI 3; szczegóły pozostałej komunikacji — do zatwierdzenia |
| Hosting / uruchomienie | Propozycja: Docker dla aplikacji webowej, API i usługi powiadomień; zarządzane PostgreSQL i RabbitMQ w regionie UE; Docker Compose lokalnie | Powtarzalność środowisk i ograniczenie prac administracyjnych. Dostawca, koszty, kopie zapasowe i parametry dostępności wymagają ustalenia. Region UE sam nie zapewnia zgodności z RODO. | VPS z Docker Compose, platforma PaaS, Kubernetes | Do utworzenia |

## 3.3. Stos technologiczny i uzasadnienie wyboru

| Warstwa | Wybór | Uzasadnienie (odwołanie do NFR / ograniczeń) | Rozważane alternatywy | ADR |
|---|---|---|---|---|
| Frontend | [ ] | [ ] | [ ] | ADR-001 |
| Backend / API | [ ] | [ ] | [ ] | ADR-001 |
| Baza danych | [ ] | [np. NFR-05 spójność transakcji → relacyjna] | [ ] | ADR-002 |
| Uwierzytelnianie | [ ] | [ ] | [ ] | ADR-003 |
| Protokoły / formaty | [REST + JSON, OpenAPI 3] | [ ] | [GraphQL, gRPC] | |
| Hosting / uruchomienie | [np. kontenery Docker w chmurze UE] | [ ] | [ ] | |

## 3.4. Kluczowe decyzje architektoniczne (ADR)

Pełna treść decyzji w katalogu [`adr/`](adr/README.md). Zestawienie:

| ID | Decyzja | Status | Powiązane wymagania |
|---|---|---|---|
| ADR-001 <!-- zamień na link, np. [ADR-001](adr/ADR-001-styl-architektury.md) --> | [np. Monolit modularny zamiast mikroserwisów] | przyjęta | [NFR-05, OGR-01] |
| ADR-002 | [ ] | [ ] | [ ] |
| ADR-003 | [ ] | [ ] | [ ] |
