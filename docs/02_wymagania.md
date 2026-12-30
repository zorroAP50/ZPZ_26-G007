# 2. Specyfikacja Wymagań Systemowych

Zakres roboczy `v0.1` obejmuje pięć wymagań Must Have dla tematu nr 11 — Platforma Wypożyczalni Sprzętu Budowlanego i Narzędzi.

## 2.1. Aktorzy systemu

| ID | Aktor | Kluczowe uprawnienia | Interesariusz |
|---|---|---|---|
| ACT-01 | Gość | Przegląda katalog i sprawdza dostępność sprzętu. | INT-02 |
| ACT-02 | Klient indywidualny lub firmowy | Sprawdza dostępność, składa rezerwację i widzi jej potwierdzenie. | INT-02 |
| ACT-03 | Pracownik oddziału | Obsługuje rezerwacje w swoim oddziale, rejestruje wydania i zwroty, sporządza protokoły i rozlicza kaucje w ramach nadanych uprawnień. | INT-03 |
| ACT-04 | Administrator systemu | Zarządza kontami pracowników oraz ich dostępem do oddziałów. | INT-04 |

## 2.2. Modele procesów biznesowych

Identyfikatory dla diagramów opracowywanych na etapie `v0.5`:

| ID | Proces | Powiązane wymagania |
|---|---|---|
| PROC-01 | Sprawdzenie dostępności i rezerwacja sprzętu | FR-01, FR-02 |
| PROC-02 | Wydanie, zwrot i rozliczenie kaucji | FR-03, FR-04, FR-05 |

## 2.3. Wymagania funkcjonalne (User Stories)

| ID | Tytuł | User Story | Priorytet | Proces | Moduł |
|---|---|---|---|---|---|
| FR-01 | Sprawdzenie dostępności | Jako klient chcę sprawdzić dostępność wybranego sprzętu w danym oddziale i terminie, aby zaplanować wypożyczenie. | Must | PROC-01 | MOD-01 |
| FR-02 | Rezerwacja sprzętu | Jako klient chcę potwierdzić rezerwację dostępnego sprzętu, aby mieć zagwarantowaną jego dostępność w wybranym terminie. | Must | PROC-01 | MOD-02 |
| FR-03 | Rejestracja wydania | Jako pracownik oddziału chcę zarejestrować wydanie sprzętu, aby ustalić, który egzemplarz i w jakim stanie przekazano klientowi. | Must | PROC-02 | MOD-03 |
| FR-04 | Rejestracja zwrotu | Jako pracownik oddziału chcę zarejestrować stan zwracanego sprzętu, aby udokumentować wynik kontroli przy zwrocie. | Must | PROC-02 | MOD-04 |
| FR-05 | Rozliczenie kaucji | Jako pracownik oddziału chcę rozliczyć kaucję po zwrocie sprzętu, aby zapisać, ile zwrócono klientowi i z jakiego powodu potrącono ewentualną kwotę. | Must | PROC-02 | MOD-05 |

### FR-01 — Sprawdzenie dostępności

- **Given:** W oddziale A jest jeden sprawny egzemplarz wybranego sprzętu. W podanym terminie egzemplarz nie jest objęty inną rezerwacją ani wypożyczeniem.
- **When:** Klient sprawdza dostępność tego sprzętu w oddziale A i podanym terminie.
- **Then:** System wyświetla informację o dostępności jednego egzemplarza.

**Brak dostępności**

- **Given:** Jedyny egzemplarz w oddziale A jest zajęty przez rezerwację, której termin pokrywa się częściowo z wybranym terminem.
- **When:** Klient sprawdza dostępność dla tego oddziału i terminu.
- **Then:** System wyświetla brak dostępności w oddziale A.

### FR-02 — Rezerwacja sprzętu

- **Given:** Klient wskazał oddział, sprzęt i prawidłowy termin, dla którego sprzęt jest dostępny.
- **When:** Klient potwierdza rezerwację.
- **Then:** System ponownie sprawdza dostępność, zapisuje rezerwację i wyświetla jej numer, oddział oraz termin.

**Konflikt rezerwacji**

- **Given:** Dwie osoby próbują jednocześnie zarezerwować ostatni dostępny egzemplarz w tym samym oddziale na pokrywające się terminy.
- **When:** Obie osoby potwierdzają rezerwację.
- **Then:** System potwierdza dokładnie jedną rezerwację. Druga osoba otrzymuje komunikat o braku dostępności, a system nie zapisuje dla niej potwierdzonej rezerwacji.

### FR-03 — Rejestracja wydania

- **Given:** Pracownik oddziału ma potwierdzoną rezerwację do wydania, a wybrany egzemplarz jest zgodny z rezerwacją i gotowy do wydania.
- **When:** Pracownik potwierdza wydanie, podając identyfikator egzemplarza, jego stan i kwotę faktycznie pobranej kaucji.
- **Then:** System zapisuje datę i godzinę wydania, egzemplarz, jego stan i kwotę kaucji pod numerem rezerwacji. Ponowna próba wydania w ramach tej samej rezerwacji nie tworzy kolejnego wydania.

### FR-04 — Rejestracja zwrotu

- **Given:** Wypożyczenie jest otwarte, a pracownik przyjmuje odpowiadający mu egzemplarz.
- **When:** Pracownik rejestruje zwrot i oznacza sprzęt jako sprawny.
- **Then:** System zapisuje datę i godzinę zwrotu oraz stan sprzętu. Wypożyczenie można przekazać do rozliczenia kaucji.

**Zwrot uszkodzonego sprzętu**

- **Given:** Pracownik stwierdza uszkodzenie zwracanego egzemplarza.
- **When:** Pracownik podaje opis uszkodzenia i zatwierdza zwrot.
- **Then:** System zapisuje protokół powiązany z egzemplarzem i wypożyczeniem oraz wyklucza uszkodzony egzemplarz z dostępnej puli.

### FR-05 — Rozliczenie kaucji

- **Given:** Sprzęt zwrócono bez uszkodzeń, a pobrana kaucja wynosi 500 zł i pozostaje nierozliczona.
- **When:** Pracownik rejestruje zwrot kaucji.
- **Then:** System zapisuje kwotę zwrotu 500 zł, kwotę potrącenia 0 zł i oznacza kaucję jako rozliczoną.

**Zatwierdzone potrącenie**

- **Given:** Pobrano 500 zł kaucji, zwrot ma protokół uszkodzeń, a zgodnie z regułą biznesową zatwierdzono potrącenie 120 zł.
- **When:** Uprawniony pracownik zatwierdza rozliczenie.
- **Then:** System zapisuje 120 zł potrącenia, 380 zł do zwrotu oraz powiązanie z protokołem. Kolejna próba rozliczenia tej samej kaucji nie tworzy drugiego rozliczenia.

### Reguły do uzgodnienia z zamawiającym

- Czy klient rezerwuje konkretny egzemplarz, czy typ sprzętu, a egzemplarz przydziela oddział?
- Po jakim czasie wygasa rezerwacja, jeśli klient nie odbierze sprzętu?
- Kto może zatwierdzić potrącenie z kaucji i jak postępować, gdy koszt szkody jest wyższy niż kaucja?

## 2.4. Wymagania niefunkcjonalne (ISO/IEC 25010)


| Robocze ID | Obszar | Kryterium | Jak sprawdzić |
|---|---|---|---|
| NFR-01 | Wydajność | 95% odpowiedzi na sprawdzenie dostępności sprzętu w oddziale w czasie do 2 s przy 30 jednoczesnych użytkownikach. | Test obciążeniowy przez 10 minut na środowisku testowym z 1000 egzemplarzy sprzętu. |
| NFR-02 | Niezawodność | Po awarii bazy danych można wznowić obsługę w ciągu 60 minut. Odtworzone dane mogą być opóźnione o maksymalnie 15 minut względem chwili awarii. | Symulacja awarii na środowisku testowym. Zmierzyć czas do wznowienia obsługi i sprawdzić znaczniki czasu ostatnich odtworzonych rezerwacji i rozliczeń. |
| NFR-03 | Zdolność do interakcji | Co najmniej 4 z 5 osób, które wcześniej nie korzystały z systemu, zarezerwują sprzęt w ciągu 3 minut bez podpowiedzi. | Obserwacja pięciu sesji na prototypie z tym samym zadaniem i danymi startowymi. |
| NFR-04 | Kompatybilność | Scenariusze sprawdzenia dostępności, rezerwacji, wydania i zwrotu przechodzą w Chrome i Firefox w wersjach zapisanych w planie testów. | Uruchomić te same cztery scenariusze na obu przeglądarkach i zapisać wyniki. |
| NFR-05 | Bezpieczeństwo – poufność | System odmawia dostępu w 100% prób odczytu rezerwacji należących do innego klienta, bez ujawniania jej danych ani potwierdzania jej istnienia. | Przeprowadzić 20 prób odczytu cudzych rezerwacji z wykorzystaniem dwóch kont klientów. Porównać odpowiedzi z próbami odczytu nieistniejących rezerwacji. |
| NFR-06 | Bezpieczeństwo – kontrola dostępu | System blokuje 100% niedozwolonych prób odczytu i zapisu danych rezerwacji, wypożyczeń, protokołów uszkodzeń oraz rozliczeń kaucji poza oddziałami przypisanymi pracownikowi. Odebranie dostępu obowiązuje od następnego żądania, również w aktywnej sesji. | Przeprowadzić testy z kontami pracowników dwóch oddziałów. Sprawdzić wszystkie chronione operacje z macierzy uprawnień przed zmianą i po zmianie przypisania do oddziału. |
| NFR-07 | Bezpieczeństwo – rozliczalność | Dla 100% zatwierdzonych rozliczeń kaucji system zapisuje identyfikator pracownika, identyfikator wypożyczenia, datę i godzinę operacji, kwotę zwrotu oraz kwotę potrącenia. W przypadku potrącenia zapisuje również powiązanie z protokołem uszkodzeń. | Przeprowadzić 20 testowych rozliczeń, w tym 10 pełnych zwrotów i 10 rozliczeń z zatwierdzonym potrąceniem. Sprawdzić kompletność zapisów oraz zgodność kwot. |

