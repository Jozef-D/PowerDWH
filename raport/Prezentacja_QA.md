# PowerDWH — ściąga na obronę / prezentację

Przewidywane pytania prowadzącego i gotowe odpowiedzi. Pogrupowane wg tematu.
Na końcu: **rzeczy do poprawienia przed prezentacją** (znalezione niespójności).

> Kontekst: prezentacja bez demo na żywo (brak laptopa z Windows). Dlatego
> kluczowe są: (1) test poprawności na danych syntetycznych, (2) framework
> kontroli jakości, (3) zrzuty ekranu Power BI w raporcie.

---

## 0. „Pokażcie, że to działa” / „jak testujecie poprawność?”

To najważniejsze pytanie — i mamy na nie mocną odpowiedź.

- Skrypt **`sql_help/SyntheticData_test.sql`** wstrzykuje deterministyczne dane
  syntetyczne, sprawdza 16 asercji w 6 obszarach i **wszystko wycofuje
  (`ROLLBACK`)** — zero śladu w bazie. Wynik ostatniego uruchomienia: **16/16 PASS**.
- Obszary: SCD2, zmiana czasu (DST), idempotencja ładowania, integralność
  referencyjna (FK), kontrola jakości pozytywna (czyste → 0 naruszeń) i
  **negatywna** (wstrzyknięte błędy → wykryte).
- Test negatywny to puenta: dowodzi, że reguły jakości **faktycznie reagują na
  złe dane**, a nie tylko „przechodzą, bo danych nie ma”.
- Uzupełniająco: `DataQuality_checks.sql` (PASS/FAIL → `dq.CheckResults`),
  `PostLoad_checks.sql` (smoke test) i audyt biegów (`audit.EtlRun`/`EtlStep`).
- Uruchomienie: `sqlcmd -S localhost -d PowerDWH -i sql_help\SyntheticData_test.sql`.

Opis w raporcie: sekcja **„Test poprawności działania na danych syntetycznych”**.

---

## 1. SCD typu 2 (`DimPowerPlant`)

**P: Jak obsługujecie zmianę atrybutów elektrowni?**
- Klucz biznesowy = `PowerPlantName`; klucz sztuczny = `PowerPlantId` (IDENTITY).
- Zmiana `category` lub `installed_power` → procedura `etl.usp_Load_DimPowerPlant`
  zamyka starą wersję (`validTo` = TimeId dnia ładowania, `isValid=0`) i wstawia
  nową aktywną (`validTo=NULL`, `isValid=1`).
- `validFrom`/`validTo` przechowywane jako **TimeId** (spójność z `DimTime`).
- Zabezpieczenie przed wersjami zerowej długości: nie zamykamy wersji otwartej
  tego samego dnia (`validFrom <> @LoadTimeId`).
- Fakty wskazują na **konkretną wersję** elektrowni → analiza „jak było wtedy”.

**P: Czemu nie SCD1?** Bo tracilibyśmy historię mocy/kategorii — a chcemy
porównywać produkcję do mocy zainstalowanej obowiązującej w danym okresie.

---

## 2. Zmiana czasu letni/zimowy (DST)

**P: Co z godziną brakującą i powtórzoną?**
- Wiosna (brak godziny): dni i sloty oznaczone `isMissingHourDay`/`isMissingHour`
  w `DimTime` — tych slotów po prostu nie ma w lokalnym czasie.
- Jesień (godzina powtórzona): PSE dokleja literę **`'a'`** do `dtime`. Python
  (`extract_power_output.py`, `extract_poland_energy.py`) wykrywa `'a'`, ustawia
  `isExtraHour=1` i grupuje po `(slot, isExtraHour)`, by nie skleić dwóch kopii.
- `DimTime` ma osobny wiersz dla godziny powtórzonej — **ostatni bit `TimeId` = 1**
  (np. `2026102502001` vs `2026102502000`).
- W SSIS klucz czasu jest „solony”: `DATEADD(SECOND, isExtraHour, ts)` po obu
  stronach lookupu — wiersz extra trafia na swój `TimeId`, klucze pozostają
  unikalne. Offset +1 s jest **tylko w kluczu złączenia**, nie jest zapisywany.
- `FactWeather` (Meteostat) nie ma tego markera — źródło nie zwraca `'a'`.
- **Dowód działania:** asercje 5–7 w teście syntetycznym (dzień 2026-10-25).

---

## 3. Idempotencja / ponowne uruchomienia

**P: Co się dzieje przy ponownym biegu? Duplikaty?**
- Staging: pełny `TRUNCATE` + reload okna dat.
- Fakty: metoda **DELETE-okno + INSERT** → ponowny bieg tego samego okna nie
  tworzy duplikatów (asercja 8 w teście).
- Tryb `incremental` przeładowuje **kroczące 14 dni**, więc spóźnione dane
  Meteostatu i korekty PSE są dociągane bez duplikatów.

**P: Czemu okno kroczące, a nie czysty watermark?** Bo Meteostat publikuje z
kilkudniowym opóźnieniem — czysty watermark zostawiłby dziury. `INCREMENTAL_DAYS`
musi być > opóźnienia źródła.

---

## 4. Model wymiarowy

**P: Gwiazda czy płatek śniegu?** Konstelacja faktów — trzy fakty
(`FactWeather`, `FactPowerPlantOutput`, `FactPolandEnergy`) współdzielą `DimTime`,
a dwa pierwsze dodatkowo `DimPowerPlant`.

**P: Różne ziarna faktów — jak je łączycie?**
- `FactPolandEnergy` i `FactPowerPlantOutput`: ziarno **kwadrans**.
- `FactWeather`: ziarno **godzina** (Meteostat godzinowy).
- W Power BI zależność produkcji od pogody liczy autorska miara DAX
  `Średnia moc wg pogody` z **`TREATAS`** — przenosi kontekst (`TimeId`,
  `PowerPlantId`) z `FactWeather` na wymiary, mimo relacji jednokierunkowych.

**P: Klucze sztuczne czy naturalne?** `DimPowerPlant` ma sztuczny `PowerPlantId`
(potrzebny do SCD2). `DimTime` ma **deterministyczny** `TimeId` (format
`YYYYMMDDHHmmX`) — czytelny i stabilny.

---

## 5. Integralność i jakość danych

- Klucze obce: każdy fakt → `DimTime` (i `DimPowerPlant` tam, gdzie dotyczy).
  Baza **odrzuca** fakt z nieistniejącym kluczem (asercja 9).
- 5 wymiarów jakości: Kompletność, Unikalność, Poprawność, Spójność, Aktualność.
- Reguły m.in.: unikalność kluczy faktów, integralność referencyjna, poprawność
  SCD2 (brak nakładania, `validFrom<validTo`), zakresy fizyczne pogody, świeżość.
- **Niuans dziedzinowy:** ujemna produkcja jest POPRAWNA dla elektrowni
  szczytowo-pompowych (kategoria „Woda”, tryb pompowania) — reguła to uwzględnia
  (błąd tylko poza tą kategorią).

---

## 6. Orkiestracja, audyt, harmonogram

- Orkiestrator `load_range.py`: tryby `range` / `incremental` / `backfill`,
  poprawna kolejność zależności (DimPowerPlant przed pogodą, bo pogoda czyta
  współrzędne z wymiaru).
- **Odporność (gating):** pakiet faktu rusza tylko, gdy jego ekstrakt się
  powiódł → spóźniony/nieudany ekstrakt nie nadpisze faktu pustym staging.
  Status biegu: `SUCCESS` / `PARTIAL` / `FAILED`.
- Audyt: `audit.EtlRun` / `audit.EtlStep` (czas, liczby wierszy, błędy),
  widok `audit.vLastRun`.
- Harmonogram: zadanie Windows „PowerDWH ETL” codziennie 06:00 (`run_etl.ps1`).

---

## 7. Pytania techniczne „w bok”

- **Czemu Python + SSIS, nie jedno?** Python: elastyczna ekstrakcja JSON,
  paginacja, czyszczenie. SSIS: deklaratywne ładowanie wymiarowe (SCD2, lookupy),
  zgodne z wymaganiem przedmiotu o użyciu SSIS.
- **Paginacja PSE?** Pętla po polu `nextLink` aż do wyczerpania.
- **Przenośność?** Parametry projektu SSIS (`ServerName`, `DatabaseName`,
  `PythonExe`, `ScriptsDir`) + zmienne środowiskowe Pythona — zero ścieżek w kodzie.
- **Wydajność?** Indeksy nieklastrowane na kluczach obcych faktów
  (`TimeId`, `PowerPlantId`); wstawianie wsadowe `fast_executemany`.
- **Bezpieczeństwo?** Uwierzytelnianie Windows (SSPI, brak haseł w kodzie);
  klucz `RAPIDAPI_KEY` w zmiennej środowiskowej, nie w repo.
- **Power BI — tryb?** Import z SQL Server; tabele pomocnicze `Paliwa`
  i `Czynnik pogodowy` (miary DAX).

---

## 8. Możliwe słabe punkty / „future work” (lepiej powiedzieć samemu)

- `FactWeather` w ziarnie godzinowym (źródło), reszta kwadransowa — świadomy
  kompromis, obsłużony w DAX (`TREATAS`).
- Metadane elektrowni (`powerplant_meta.csv`) aktualizowane ręcznie — kategorie
  `unknown` to brak metadanych (kontrola informacyjna, nie błąd).
- Brak słupków błędu na wykresie kosztowym w PBI (ograniczenie narzędzia przy
  legendzie) — miary odchylenia są przygotowane.
- Możliwe rozszerzenia: partycjonowanie faktów wg czasu, przejście OLEDB
  `SQLNCLI11` → `MSOLEDBSQL`, walidacja schematu odpowiedzi API.

---

## 9. ⚠️ Do poprawienia / sprawdzenia PRZED prezentacją

1. **`DimTime.csv` był niepełny w repo** — kończył się na 2024-06-07 (brak dni
   DST i większości okresu analizy). **Zregenerowano** do pełnego zakresu
   2024-01-01 … 2026-12-31 (`python DimTimeloader.py`, 105 216 wierszy, 3 dni
   jesiennej i 3 wiosennej zmiany czasu). Plik jest teraz spójny z raportem.
   - *Uwaga:* generator (`END = 2027-01-01`) tworzy dane **do końca 2026**, a nie
     przez cały 2027. Raport mówi „2024–2027” — albo dociągnąć `END=2028-01-01`,
     albo opisywać jako „2024–2026”. Drobiazg, ale prowadzący może spytać.
2. **Schemat live ≠ DDL w repo:** w działającej bazie `FactPolandEnergy` ma
   wszystkie miary `NOT NULL`, a `00_Create_PowerDWH_empty.sql` deklaruje je jako
   `NULL`. Warto ujednolicić (albo zaktualizować DDL do `NOT NULL`, albo
   przeładować bazę z DDL). Test syntetyczny działa na obu wariantach.
3. **PDF raportu wymaga przekompilowania** — `.tex` zaktualizowany o nową sekcję
   i tabelę wyników; brak lokalnego LaTeX-a → skompilować (np. Overleaf).
