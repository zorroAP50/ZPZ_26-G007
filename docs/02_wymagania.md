# 2. Specyfikacja Wymagań Systemowych

Rozdział opisuje aktorów, procesy i wymagania dla tematu nr 11 — Platforma Wypożyczalni Sprzętu Budowlanego i Narzędzi.

## 2.1. Aktorzy systemu

| ID | Aktor | Kluczowe uprawnienia | Interesariusz |
|---|---|---|---|
| ACT-01 | Gość | Przegląda katalog i sprawdza dostępność sprzętu. | INT-02 |
| ACT-02 | Klient indywidualny lub firmowy | Sprawdza dostępność, składa rezerwację i przegląda własne rezerwacje. | INT-02 |
| ACT-03 | Pracownik oddziału | Obsługuje rezerwacje w swoim oddziale, rejestruje wydania i zwroty, sporządza protokoły i rozlicza kaucje w ramach nadanych uprawnień. | INT-03 |
| ACT-04 | Administrator systemu | Zarządza kontami pracowników oraz ich dostępem do oddziałów. | INT-04 |

### Macierz uprawnień

| Operacja | Gość (ACT-01) | Klient (ACT-02) | Pracownik oddziału (ACT-03) | Administrator (ACT-04) |
|---|---|---|---|---|
| Przegląd katalogu i sprawdzenie dostępności (FR-01) | Tak | Tak | Tak | Tak |
| Filtrowanie katalogu według kategorii (FR-12) | Tak | Tak | Tak | Tak |
| Złożenie rezerwacji (FR-02) | Brak | Na własnym koncie | Brak | Brak |
| Odczyt rezerwacji i jej statusu (FR-06) | Brak | Własne rezerwacje | Oddziały przypisane do konta | Brak |
| Wyszukanie rezerwacji po numerze (FR-08) lub filtrowanie po statusie (FR-11) | Brak | Brak | Oddziały przypisane do konta | Brak |
| Wydanie sprzętu (FR-03) | Brak | Brak | Oddziały przypisane do konta | Brak |
| Zwrot i protokół uszkodzeń (FR-04) | Brak | Brak | Oddziały przypisane do konta | Brak |
| Odczyt protokołu uszkodzeń w systemie (FR-09) | Brak | Brak | Oddziały przypisane do konta | Brak |
| Rozliczenie kaucji (FR-05) | Brak | Brak | Oddziały przypisane do konta. Potrącenie wymaga wcześniejszego zatwierdzenia według reguły z #5. | Brak |
| Odczyt rozliczenia kaucji (FR-10) | Brak | Brak | Oddziały przypisane do konta | Brak |
| Nadanie i odebranie dostępu pracownikowi do oddziału (FR-07) | Brak | Brak | Brak | Tak |

System sprawdza uprawnienie przy każdym odczycie i zapisie chronionych danych. Własność rezerwacji wynika z konta klienta, a dostęp pracownika z oddziału zapisanego przy rezerwacji lub wypożyczeniu. Pracownik bez przypisanego oddziału ma dostęp do publicznego katalogu. Zmiana numeru rezerwacji lub oddziału w żądaniu nie zmienia zakresu dostępu. Przy odmowie system nie ujawnia danych i nie zapisuje zmian.

## 2.2. Modele procesów biznesowych

Identyfikatory dla diagramów opracowywanych na etapie `v0.5`:

| ID | Proces | Powiązane wymagania |
|---|---|---|
| PROC-01 | Sprawdzenie dostępności i rezerwacja sprzętu | FR-01, FR-02, FR-06, FR-08, FR-11, FR-12 |
| PROC-02 | Wydanie, zwrot i rozliczenie kaucji | FR-03, FR-04, FR-05, FR-09, FR-10 |

### PROC-01 — Sprawdzenie dostępności i rezerwacja sprzętu

```mermaid
flowchart TD
  A([Start]) --> B["Klient wybiera sprzęt, oddział i termin"]
  B --> C{"System: dane poprawne?"}
  C -->|Nie| D["System wskazuje błędne pola"]
  D --> B
  C -->|Tak| E{"System: sprzęt dostępny?"}
  E -->|Nie| F["System pokazuje brak dostępności"]
  F --> B
  E -->|Tak| G["Klient potwierdza rezerwację na swoim koncie"]
  G --> H{"System: udało się potwierdzić dostępność i zapisać rezerwację?"}
  H -->|Konflikt terminu| F
  H -->|Błąd zapisu| I["System pokazuje błąd bez potwierdzenia rezerwacji"]
  I --> B
  H -->|Tak| J["System pokazuje numer, oddział, termin i status rezerwacji"]
  J --> K([Koniec])
```

Do potwierdzenia pozostają przedmiot rezerwacji (typ sprzętu lub konkretny egzemplarz, [#3](https://github.com/zorroAP50/ZPZ_26-G007/issues/3)) oraz termin wygaśnięcia nieodebranej rezerwacji ([#4](https://github.com/zorroAP50/ZPZ_26-G007/issues/4)).

### PROC-02 — Wydanie, zwrot i rozliczenie kaucji

```mermaid
flowchart TD
  A([Start]) --> B["Pracownik otwiera rezerwację w swoim oddziale"]
  B --> C{"Rezerwacja i egzemplarz gotowe do wydania?"}
  C -->|Nie| D["System odmawia wydania i podaje przyczynę"]
  D --> Z([Koniec próby])
  C -->|Tak| E["Pracownik zapisuje wydanie, stan egzemplarza i pobraną kaucję"]
  E --> F["Przy zwrocie pracownik identyfikuje wypożyczenie i egzemplarz"]
  F --> G{"Egzemplarz odpowiada otwartemu wypożyczeniu?"}
  G -->|Nie| H["System odmawia zapisu zwrotu. Pracownik weryfikuje dane."]
  H --> F
  G -->|Tak| I{"Czy sprzęt jest uszkodzony?"}
  I -->|Nie| J["Pracownik zapisuje zwrot bez uszkodzeń"]
  J --> K["Uprawniony pracownik zapisuje zwrot pełnej kaucji"]
  I -->|Tak| L["Pracownik zapisuje zwrot i protokół. System wyklucza egzemplarz z dostępnej puli."]
  L --> M{"Czy jest zatwierdzona decyzja o rozliczeniu szkody?"}
  M -->|Nie| N([Rozliczenie oczekuje na decyzję])
  M -->|Tak| O["Uprawniony pracownik rejestruje rozliczenie zgodnie z zatwierdzoną decyzją"]
  K --> P([Kaucja rozliczona])
  O --> P
```

Do potwierdzenia pozostają uprawnienia do zatwierdzania potrącenia oraz zasady postępowania, gdy szkoda przekracza wysokość kaucji ([#5](https://github.com/zorroAP50/ZPZ_26-G007/issues/5)).

## 2.3. Wymagania funkcjonalne (User Stories)

| ID | Tytuł | User Story | Priorytet | Proces | Moduł |
|---|---|---|---|---|---|
| FR-01 | Sprawdzenie dostępności | Jako osoba szukająca sprzętu chcę sprawdzić dostępność wybranego sprzętu w danym oddziale i terminie, aby zaplanować wypożyczenie. | Must | PROC-01 | MOD-01 |
| FR-02 | Rezerwacja sprzętu | Jako klient chcę potwierdzić rezerwację dostępnego sprzętu, aby mieć zagwarantowaną jego dostępność w wybranym terminie. | Must | PROC-01 | MOD-02 |
| FR-03 | Rejestracja wydania | Jako pracownik oddziału chcę zarejestrować wydanie sprzętu, aby ustalić, który egzemplarz i w jakim stanie przekazano klientowi. | Must | PROC-02 | MOD-03 |
| FR-04 | Rejestracja zwrotu | Jako pracownik oddziału chcę zarejestrować stan zwracanego sprzętu, aby udokumentować wynik kontroli przy zwrocie. | Must | PROC-02 | MOD-04 |
| FR-05 | Rozliczenie kaucji | Jako pracownik oddziału chcę rozliczyć kaucję po zwrocie sprzętu, aby zapisać, ile zwrócono klientowi i z jakiego powodu potrącono ewentualną kwotę. | Must | PROC-02 | MOD-05 |
| FR-06 | Podgląd własnej rezerwacji | Jako klient chcę zobaczyć szczegóły i status własnej rezerwacji, aby wiedzieć, kiedy i gdzie odebrać sprzęt. | Must | PROC-01 | MOD-02 |
| FR-07 | Zarządzanie dostępem do oddziału | Jako administrator chcę nadawać i odbierać pracownikowi dostęp do określonych oddziałów, aby mógł obsługiwać właściwe rezerwacje i wypożyczenia. | Must | Przekrojowe | Wszystkie |
| FR-08 | Wyszukanie rezerwacji po numerze | Jako pracownik oddziału chcę wyszukać rezerwację po numerze, aby szybko odnaleźć właściwy wpis przy obsłudze klienta. | Should | PROC-01 | MOD-02 |
| FR-09 | Podgląd protokołu uszkodzeń | Jako pracownik oddziału chcę otworzyć protokół dla zwróconego egzemplarza, aby wyjaśnić odnotowany przy zwrocie stan sprzętu. | Should | PROC-02 | MOD-04 |
| FR-10 | Podgląd rozliczenia kaucji | Jako pracownik oddziału chcę sprawdzić zapisane rozliczenie, aby wyjaśnić klientowi pobraną kwotę, zwrot i podstawę potrącenia. | Should | PROC-02 | MOD-05 |
| FR-11 | Filtrowanie rezerwacji po statusie | Jako pracownik oddziału chcę przefiltrować rezerwacje swojego oddziału według statusu, aby szybko znaleźć oczekujące na odbiór. | Could | PROC-01 | MOD-02 |
| FR-12 | Filtrowanie katalogu według kategorii | Jako osoba przeglądająca katalog chcę zawęzić listę do kategorii sprzętu, aby szybciej znaleźć potrzebne narzędzie. | Could | PROC-01 | MOD-01 |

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

### FR-06 — Podgląd własnej rezerwacji

- **Given:** Zalogowany klient ma potwierdzoną rezerwację w oddziale A.
- **When:** Otwiera ją na swoim koncie.
- **Then:** System pokazuje numer, wybrany sprzęt, oddział, termin i status rezerwacji.

**Próba odczytu cudzej rezerwacji**

- **Given:** Zalogowany klient zna numer rezerwacji należącej do innego konta.
- **When:** Próbuje otworzyć jej szczegóły.
- **Then:** System odmawia dostępu bez ujawniania szczegółów lub potwierdzania istnienia tej rezerwacji.

### FR-07 — Zarządzanie dostępem do oddziału

- **Given:** Zalogowany administrator ma aktywne konto pracownika przypisane do oddziału A, a oddział B obsługuje własne rezerwacje i wypożyczenia.
- **When:** Administrator odbiera pracownikowi dostęp do oddziału A i nadaje dostęp do oddziału B.
- **Then:** Przy następnym żądaniu pracownik może odczytywać dane i wykonywać dozwolone operacje w oddziale B. System odmawia odczytu i zapisu danych oddziału A, także w już otwartej sesji.

**Próba zmiany uprawnień bez roli administratora**

- **Given:** Zalogowany pracownik nie ma roli administratora.
- **When:** Próbuje zmienić przypisanie do oddziału na dowolnym koncie pracowniczym.
- **Then:** System odmawia dostępu, a przypisanie pozostaje bez zmian.

### Reguły do uzgodnienia z zamawiającym

- Czy klient rezerwuje konkretny egzemplarz, czy typ sprzętu, a egzemplarz przydziela oddział? Zgłoszenie #3.
- Po jakim czasie wygasa rezerwacja, jeśli klient nie odbierze sprzętu? Zgłoszenie #4.
- Kto może zatwierdzić potrącenie z kaucji i jak postępować, gdy koszt szkody jest wyższy niż kaucja? Zgłoszenie #5.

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

