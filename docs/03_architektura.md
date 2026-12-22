# 3. Architektura Systemu i Decyzje Technologiczne


## 3.1. Architektura wysokopoziomowa — C4 Context (system w otoczeniu)

```mermaid
flowchart TB
    klient["👤 Klient<br/>[Osoba]<br/>Wypożycza sprzęt budowlany"]
    pracownik["👤 Pracownik obsługi<br/>[Osoba]<br/>Obsługuje wypożyczenia i zwroty<br/>w oddziałach firmy"]
    sys["System wypożyczania sprzętu budowlanego<br/>[System — projektowany]<br/>Zarządza kontami, katalogiem i dostępnością,<br/>rezerwacjami, wypożyczeniami, zwrotami<br/>oraz rozliczeniami opłat i kaucji"]
    email["System e-mail<br/>[System zewnętrzny]<br/>Dostarcza wiadomości weryfikacyjne<br/>i powiadomienia o rezerwacjach"]
    platnosci["Bramka płatności<br/>[System zewnętrzny]<br/>Obsługuje płatności elektroniczne<br/>i zwroty środków"]

    klient -- "Zakłada i weryfikuje konto, sprawdza dostępność,<br/>rezerwuje lub wypożycza sprzęt,<br/>zgłasza zwrot i opłaca wypożyczenie<br/>[HTTPS]" --> sys
    pracownik -- "Akceptuje lub odrzuca rezerwacje i zwroty,<br/>rejestruje wydanie sprzętu i incydenty,<br/>pobiera i rozlicza kaucję<br/>[HTTPS]" --> sys
    sys -- "Wysyła wiadomości weryfikacyjne<br/>i powiadomienia o rezerwacjach<br/>[SMTP/TLS]" --> email
    sys -- "Inicjuje płatności i zwroty środków<br/>[REST/HTTPS]" --> platnosci

    classDef person fill:#08427b,color:#fff,stroke:#052e56
    classDef system fill:#1168bd,color:#fff,stroke:#0b4884
    classDef external fill:#999999,color:#fff,stroke:#6b6b6b
    class klient,pracownik person
    class sys system
    class email,platnosci external
```

**Opis:** Z systemu korzystają klienci, którzy przeglądają katalog, rezerwują i wypożyczają sprzęt, zgłaszają zwroty oraz opłacają wypożyczenia, a także pracownicy obsługi, którzy zarządzają rezerwacjami, wydaniem i zwrotem sprzętu oraz rozliczają kaucje i zgłaszają incydenty. System integruje się z zewnętrzną usługą e-mail w celu wysyłania wiadomości weryfikacyjnych i powiadomień o rezerwacjach oraz z bramką płatności w celu obsługi płatności elektronicznych i zwrotów środków.

## 3.2. Architektura komponentowa — C4 Container

```mermaid
flowchart TB
    klient["👤 Klient<br/>[Osoba]"]
    pracownik["👤 Pracownik obsługi<br/>[Osoba]"]

    subgraph granica["System wypożyczania sprzętu budowlanego"]
        web["Aplikacja webowa<br/>[Kontener: React + TypeScript]<br/>Panel klienta i pracownika"]
        api["API aplikacji<br/>[Kontener: NestJS + TypeScript]<br/>Konta, katalog, dostępność, rezerwacje,<br/>wypożyczenia, zwroty i rozliczanie kaucji"]
        db[("Baza danych<br/>[Kontener: PostgreSQL]<br/>Użytkownicy, sprzęt, oddziały, rezerwacje,<br/>wypożyczenia, zwroty, incydenty, kaucje i płatności")]
        queue["Kolejka powiadomień<br/>[Kontener: RabbitMQ]<br/>Buforowanie zadań wysyłki e-mail"]
        worker["Usługa powiadomień<br/>[Kontener: Node.js + TypeScript]<br/>Przetwarzanie zadań i wysyłka e-mail"]
    end

    email["System e-mail<br/>[System zewnętrzny]<br/>Dostarcza wiadomości weryfikacyjne<br/>i powiadomienia o rezerwacjach"]
    platnosci["Bramka płatności<br/>[System zewnętrzny]<br/>Obsługuje płatności elektroniczne<br/>i zwroty środków"]

    klient -- "Używa panelu klienta [HTTPS]" --> web
    pracownik -- "Używa panelu pracownika [HTTPS]" --> web
    web -- "Wywołuje REST API [JSON/HTTPS]" --> api
    api -- "Odczytuje i zapisuje dane [SQL/TLS]" --> db
    api -- "Publikuje zadania powiadomień [AMQP/TLS]" --> queue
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

| Kontener | Odpowiedzialność | Technologia | Komunikacja |
|---|---|---|---|
| Aplikacja webowa | Panel klienta i pracownika: przeglądanie katalogu, rezerwacje, wypożyczenia, zwroty i rozliczenia. | React + TypeScript | HTTPS z użytkownikami; REST API — JSON/HTTPS z API aplikacji. |
| API aplikacji | Obsługa kont i uprawnień, katalogu, dostępności, oddziałów, rezerwacji, wypożyczeń, zwrotów, incydentów, kaucji i płatności. | NestJS + TypeScript | JSON/HTTPS z aplikacją webową; SQL/TLS z bazą danych; AMQP/TLS z kolejką; REST/HTTPS i webhooki HTTPS z bramką płatności. |
| Baza danych | Trwałe przechowywanie danych o użytkownikach, sprzęcie, oddziałach, rezerwacjach, wypożyczeniach, zwrotach, incydentach, kaucjach i płatnościach. | PostgreSQL | SQL/TLS z API aplikacji. |
| Kolejka powiadomień | Buforowanie zadań wysyłki wiadomości e-mail i obsługa potwierdzeń ich przetworzenia. | RabbitMQ | AMQP/TLS z API aplikacji i usługą powiadomień. |
| Usługa powiadomień | Przetwarzanie zadań z kolejki i wysyłanie wiadomości weryfikacyjnych oraz powiadomień o rezerwacjach. | Node.js + TypeScript | AMQP/TLS z kolejką powiadomień; SMTP/TLS z zewnętrznym systemem e-mail. |


## 3.3. Stos technologiczny i uzasadnienie wyboru

Poniższy stos jest propozycją zgodną z diagramem kontenerów. Uzasadnienia odwołują się do potrzeb jakościowych opisowo — identyfikatory NFR należy uzupełnić po zatwierdzeniu wymagań niefunkcjonalnych. Uwierzytelnianie i hosting wymagają zatwierdzenia, ponieważ nie zostały określone na diagramie. Odnośniki ADR wskazują planowane dokumenty decyzji.

| Warstwa | Wybór | Uzasadnienie (odwołanie do NFR / ograniczeń) | Rozważane alternatywy | ADR |
|---|---|---|---|---|
| Frontend | React + TypeScript, aplikacja SPA | Utrzymywalność: komponenty współdzielone przez panel klienta i pracownika. Typowanie ułatwia wykrywanie błędów podczas rozwoju. Interaktywny interfejs wspiera przeglądanie dostępności i obsługę rezerwacji. | Angular, Vue + TypeScript | ADR-001 |
| Backend / API | NestJS + TypeScript, modularny monolit na Node.js | Utrzymywalność i ograniczenie złożoności wdrożenia: moduły porządkują logikę rezerwacji, wypożyczeń i rozliczeń bez konieczności wdrażania mikroserwisów. Wspólny język z frontendem ogranicza liczbę technologii w projekcie. | Spring Boot, ASP.NET Core, FastAPI | ADR-001 |
| Baza danych | PostgreSQL | Spójność danych: transakcje ACID, klucze obce i ograniczenia wspierają poprawne rozliczanie kaucji oraz powiązania danych. Transakcje i odpowiednie ograniczenia lub blokady pozwalają zapobiegać rezerwacjom tego samego egzemplarza w nakładających się terminach. | MySQL, MariaDB, MongoDB | ADR-002 |
| Uwierzytelnianie | Propozycja: sesje po stronie serwera przechowywane w PostgreSQL; identyfikator sesji w ciasteczku HttpOnly, Secure i SameSite; hasła haszowane przez Argon2id; role KLIENT i PRACOWNIK | Bezpieczeństwo: możliwość unieważnienia sesji, ograniczenie dostępu JavaScript do identyfikatora sesji i kontrola uprawnień w API. Wymagane są również ochrona CSRF, weryfikacja adresu e-mail i ograniczanie prób logowania. Wykorzystanie PostgreSQL nie wymaga dodatkowego magazynu sesji. | Zewnętrzny dostawca tożsamości przez OpenID Connect, samodzielnie utrzymywany Keycloak | ADR-003 |
| Protokoły / formaty | REST + JSON, OpenAPI 3; HTTPS; SQL/TLS; AMQP/TLS; SMTP/TLS | Interoperacyjność i testowalność: REST i JSON upraszczają integrację frontendu z API, a OpenAPI dokumentuje kontrakt. AMQP umożliwia asynchroniczne powiadomienia. TLS chroni dane w transmisji. Integracja płatnicza wykorzystuje REST/HTTPS i webhooki HTTPS. | GraphQL, gRPC; synchroniczna wysyłka e-mail bez kolejki | Do utworzenia |
| Hosting / uruchomienie | Propozycja: obrazy Docker dla aplikacji webowej, API i usługi powiadomień; zarządzane PostgreSQL i RabbitMQ w regionie UE; Docker Compose lokalnie | Powtarzalność środowisk i utrzymywalność: obrazy ujednolicają uruchamianie usług, a usługi zarządzane ograniczają obowiązki administracyjne. Region UE wspiera wymagania lokalizacji danych, ale sam nie zapewnia zgodności z RODO. Dostawca, koszty, kopie zapasowe i parametry dostępności wymagają ustalenia. | Serwer VPS z Docker Compose, platforma PaaS, Kubernetes | Do utworzenia |


## 3.4. Kluczowe decyzje architektoniczne (ADR)

Pełna treść decyzji w katalogu [`adr/`](adr/README.md). Zestawienie:

| ID | Decyzja | Status | Powiązane wymagania |
|---|---|---|---|
| [ADR-001](adr/ADR-001-styl-architektury.md) | Modularny monolit w NestJS + TypeScript oraz frontend React + TypeScript zamiast architektury mikroserwisowej. | proponowana | Utrzymywalność, ograniczenie złożoności wdrożenia, wspólny język frontendu i backendu; obsługa rezerwacji, wypożyczeń i rozliczeń. |
| [ADR-002](adr/ADR-002-baza-danych.md) | PostgreSQL jako relacyjna baza danych; wykorzystanie transakcji i ograniczeń zapewniających spójność danych. | proponowana | Zapobieganie rezerwacjom tego samego egzemplarza w nakładających się terminach; poprawność rozliczeń kaucji i płatności; integralność powiązań danych. |
| [ADR-003](adr/ADR-003-uwierzytelnianie.md) | Sesje po stronie serwera w PostgreSQL, ciasteczka HttpOnly, Secure i SameSite, haszowanie haseł Argon2id oraz kontrola dostępu na podstawie ról KLIENT i PRACOWNIK. | proponowana | Bezpieczeństwo kont, możliwość unieważnienia sesji, rozdzielenie uprawnień klienta i pracownika, weryfikacja adresu e-mail i ochrona operacji przed CSRF. |

> Status „proponowana” oznacza, że decyzja wymaga zatwierdzenia. Wymagania opisano słownie, ponieważ ich identyfikatory nie zostały jeszcze ustalone. Linki zakładają utworzenie odpowiednich plików w katalogu `adr/`.
