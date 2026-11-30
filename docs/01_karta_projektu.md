# 1. Karta Projektu i Uzasadnienie Biznesowe

**Temat nr 11 — Platforma Wypożyczalni Sprzętu Budowlanego i Narzędzi**

## 1.1. Cel wdrożenia i korzyści biznesowe klienta

**Klient / odbiorca** — ogólnokrajowa sieć wypożyczalni sprzętu budowlanego i narzędzi obsługująca osoby prywatne i firmy. Odbiorcą biznesowym jest dział operacyjny. Proponowana osoba decyzyjna to dyrektor operacyjny sieci.

**Problem (stan obecny, założenie do potwierdzenia).** Klienci pytają o dostępność sprzętu telefonicznie lub w oddziale, a pracownicy sprawdzają terminy w oddziałowych ewidencjach. Jeśli wpis zostanie zaktualizowany z opóźnieniem, ten sam sprzęt może zostać obiecany dwóm klientom na pokrywające się terminy. Przy wydaniu i zwrocie pracownik ręcznie odszukuje rezerwację, informacje o stanie sprzętu i kwotę kaucji. Wydłuża to obsługę, a brak pełnego zapisu stanu sprzętu utrudnia wyjaśnianie sporów o potrącenia.

**Cel biznesowy.** Wdrożenie ma ograniczyć liczbę potwierdzonych rezerwacji, których oddział nie może zrealizować z powodu konfliktu terminów, oraz skrócić obsługę przy wydaniu i zwrocie sprzętu. Powiązanie protokołu uszkodzeń z wypożyczeniem i rozliczeniem kaucji ma ułatwić wyjaśnianie potrąceń.

### Mierniki sukcesu

Wartości bazowe zostaną ustalone przed wdrożeniem. Cele liczbowe są propozycjami zespołu do uzgodnienia z zamawiającym. Porównanie obejmie te same oddziały i dwa czterotygodniowe okresy pomiarowe: przed wdrożeniem oraz od początku trzeciego miesiąca pracy z systemem.

| ID | Miernik | Wartość obecna | Wartość docelowa | Sposób pomiaru |
|---|---|---|---|---|
| CEL-01 | Liczba niewykonanych rezerwacji z powodu konfliktu na 100 potwierdzonych rezerwacji | Do pomiaru | Spadek o co najmniej 80% względem wartości bazowej, a przy bazie 0 utrzymanie wyniku 0 | Rejestr potwierdzeń i zgłoszonych konfliktów. Każdą niewykonaną rezerwację liczy się raz. |
| CEL-02 | Średni czas obsługi wydania sprzętu | Do pomiaru | Spadek o co najmniej 25% względem wartości bazowej | Pomiar od rozpoczęcia obsługi klienta w oddziale do zarejestrowania wydania, przed wdrożeniem i po nim tą samą metodą. |
| CEL-03 | Średni czas obsługi zwrotu bez uszkodzeń | Do pomiaru | Spadek o co najmniej 25% względem wartości bazowej | Pomiar od przyjęcia sprzętu do kontroli do zamknięcia zwrotu wraz z rozliczeniem kaucji. |

## 1.2. Identyfikacja interesariuszy

| ID | Interesariusz | Typ | Rola wobec systemu | Potrzeby / oczekiwania | Wpływ | Zainteresowanie |
|---|---|---|---|---|:-:|:-:|
| INT-01 | Dyrektor operacyjny sieci | Wewnętrzny | Sponsor, zatwierdza zakres i przyjmuje wynik projektu | Mniej konfliktów rezerwacji, spójna obsługa w oddziałach, mierzalne wyniki | W | W |
| INT-02 | Klient indywidualny lub firmowy | Zewnętrzny | Sprawdza dostępność i rezerwuje sprzęt | Wiarygodna dostępność, potwierdzenie terminu, przejrzyste zasady kaucji | Ś | W |
| INT-03 | Pracownik oddziału | Wewnętrzny | Obsługuje wydanie, zwrot, protokół uszkodzeń i kaucję | Szybki dostęp do rezerwacji, stan sprzętu przy wydaniu i zwrocie, historia rozliczeń | Ś | W |
| INT-04 | Administrator systemu | Wewnętrzny | Zarządza kontami pracowników i uprawnieniami | Nadawanie dostępu zgodnie z rolą i oddziałem, możliwość odebrania dostępu | Ś | Ś |
| INT-05 | Zewnętrzny serwis sprzętu | Zewnętrzny | Może otrzymać opis uszkodzenia potrzebny do diagnozy poza platformą | Identyfikator egzemplarza i czytelny opis uszkodzeń | N | Ś |

N — niski, Ś — średni, W — wysoki. Udział zewnętrznego serwisu jest założeniem do potwierdzenia.

## 1.3. Zakres systemu

### In-Scope

| ID | Moduł / obszar | Opis |
|---|---|---|
| MOD-01 | Katalog i dostępność sprzętu | Klient przegląda sprzęt i sprawdza dostępność w wybranym oddziale i przedziale czasu. |
| MOD-02 | Rezerwacje | Klient składa rezerwację. System ponownie sprawdza dostępność przy jej potwierdzaniu i sygnalizuje konflikt, jeśli sprzętu nie można zarezerwować. |
| MOD-03 | Wydanie sprzętu | Pracownik odnajduje rezerwację i rejestruje wydany egzemplarz, jego stan oraz kwotę pobranej kaucji. |
| MOD-04 | Przyjęcie zwrotu | Pracownik rejestruje zwrot i stan sprzętu. W razie uszkodzenia sporządza protokół powiązany z wypożyczeniem i egzemplarzem. |
| MOD-05 | Rozliczenie wypożyczenia i kaucji | Pracownik zapisuje opłatę za wypożyczenie, kwotę zwróconej kaucji oraz ewentualne potrącenie z uzasadnieniem. |

### Out-of-Scope

| ID | Wyłączenie | Uzasadnienie |
|---|---|---|
| OUT-01 | Transport sprzętu między oddziałami | Projekt obejmuje rezerwację, wydanie i zwrot w obrębie wybranego oddziału. |
| OUT-02 | Płatności online | System rejestruje rozliczenia dokonane w oddziale. Integracja z operatorem płatności może powstać w kolejnym etapie. |
| OUT-03 | Planowanie przeglądów i zlecanie napraw | MVP obejmuje zapis stanu sprzętu i protokół uszkodzeń. Organizacja napraw pozostaje procesem oddziału. |

### Założenia i ograniczenia

| ID | Rodzaj | Treść | Status |
|---|---|---|---|
| ZAL-01 | Założenie | Każdy egzemplarz ma unikalny identyfikator i przypisany oddział. Wydanie i zwrot odbywają się w tym samym oddziale. | Do potwierdzenia z zamawiającym |
| ZAL-02 | Założenie | Model rezerwacji określi zamawiający. Do ustalenia, czy klient rezerwuje konkretny egzemplarz, czy typ sprzętu z późniejszym przydziałem egzemplarza. | Do potwierdzenia z zamawiającym |
| ZAL-03 | Założenie | Do ustalenia pozostają termin wygaśnięcia nieodebranej rezerwacji, uprawnienia do zatwierdzania potrąceń i postępowanie przy szkodzie przekraczającej kaucję. | Do potwierdzenia z zamawiającym |
| OGR-01 | Ograniczenie | Prace w tym semestrze obejmują dokumentację projektu. Przykładowe dane są fikcyjne. | Wynika z materiałów kursu |

### Ryzyka projektowe

| ID | Ryzyko | Prawdopodobieństwo | Wpływ | Reakcja | Właściciel |
|---|---|:-:|:-:|---|---|
| R-01 | Opóźniona decyzja o rezerwacji egzemplarza lub typu sprzętu prowadzi do przeróbek procesu i modelu danych. | Ś | W | Zgłosić pytanie w GitHub Issues na początku etapu i powiązać odpowiedź z wymaganiami. | Analityk Biznesowy |
| R-02 | Równoczesne rezerwacje powodują potwierdzenie większej liczby wypożyczeń niż pozwala dostępność. | Ś | W | Zaprojektować atomową kontrolę dostępności przy potwierdzaniu i opisać kryterium akceptacji dla równoczesnych rezerwacji. | Architekt Systemu |
| R-03 | Brak uzgodnionych zasad potrąceń prowadzi do niespójnych protokołów i rozliczeń. | Ś | W | Uzgodnić przykłady pełnego zwrotu kaucji, częściowego potrącenia i szkody przekraczającej kaucję. | Analityk Biznesowy |

## 1.4. Skład zespołu projektowego i macierz odpowiedzialności (RACI)

| Imię i nazwisko | Rola wiodąca | Login GitHub | Zastępstwo |
|---|---|---|---|
| Artur (nazwisko do uzupełnienia) | Project Manager | @zorroAP50 | Do ustalenia |
| Kinga Rypińska | Analityk Biznesowy | @Kinga043 | Do ustalenia |
| Ireneusz Wyszomirski | Architekt Systemu | @irakis | Do ustalenia |
| Ireneusz Sulowski | Projektant Danych i Bezpieczeństwa | Do uzupełnienia | Do ustalenia |
| Grzegorz Słabik | QA / Tech Writer | @gregleonidas35 | Do ustalenia |

**Macierz RACI.** R wykonuje zadanie, A odpowiada za wynik, C jest konsultowany, I jest informowany. W każdym wierszu jest jedno A. Proponowany podział według ról należy przypisać do osób po ustaleniu składu.

| Zadanie / produkt | Artur (PM) | Kinga (Analityk) | Ireneusz Wyszomirski (Architekt) | Ireneusz Sulowski (Dane i Bezpieczeństwo) | Grzegorz (QA / Tech Writer) |
|---|:-:|:-:|:-:|:-:|:-:|
| Rozdz. 1 — Karta projektu | A/R | C | I | I | C |
| Rozdz. 2 — Wymagania (FR) | C | A/R | C | I | R |
| Rozdz. 2 — Wymagania (NFR) | I | R | C | C | A |
| Rozdz. 2 — Diagramy procesów | I | A/R | C | I | C |
| Rozdz. 3 — Architektura i ADR | I | C | A/R | C | C |
| Rozdz. 4 — ERD i słownik danych | I | C | C | A/R | I |
| Rozdz. 4 — Sekwencje i API | I | C | A/R | R | C |
| Rozdz. 5 — Bezpieczeństwo i eksploatacja | I | I | C | A/R | C |
| Rozdz. 6 — Macierz śledzenia | I | C | C | C | A/R |
| Integracja dokumentu i PDF | C | I | I | I | A/R |
| Harmonogram, Issues, kontakt z zamawiającym | A/R | I | I | I | I |
| Prezentacja i obrona | A | R | R | R | R |

**Zasady współpracy zespołu.** Zadania, ustalenia i pytania do zamawiającego zapisujemy w GitHub Issues. Zmiany dokumentacji trafiają do `main` przez Pull Request zatwierdzony przez co najmniej jedną osobę spoza autorów zmiany. Proponowany czas na pierwszą recenzję to 48 godzin. Kanał bieżącej komunikacji i stały termin spotkań ustalimy na pierwszym spotkaniu zespołu. W razie braku zgody PM zapisuje decyzję organizacyjną w Issue, a pytania o zakres i reguły biznesowe kieruje do zamawiającego.
