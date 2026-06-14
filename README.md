# PowerDWH — hurtownia danych rynku energii a pogoda w Polsce

Kompletny system **DW/BI** analizujący **wpływ warunków pogodowych na rynek energii elektrycznej w Polsce**.
Integruje dane PSE (produkcja jednostek, ceny, bilans, zapotrzebowanie KSE) oraz dane pogodowe Meteostat
w jednym modelu wymiarowym w Microsoft SQL Server, zasila go hybrydowym procesem ETL (Python + SSIS),
kontroluje jakość danych i udostępnia analizę w warstwie Power BI.

> Projekt akademicki — autorzy: **Józef Dubois**, **Stefan Gajda**.
> Pełny opis projektowy: [`raport/KM2_Dubois_Gajda_Sprawozdanie.tex`](raport/KM2_Dubois_Gajda_Sprawozdanie.tex).
> Instrukcja uruchomienia krok po kroku: [`README_uruchomienie.md`](README_uruchomienie.md).

---

## Spis treści

- [Cel biznesowy](#cel-biznesowy)
- [Architektura rozwiązania](#architektura-rozwiązania)
- [Model hurtowni danych](#model-hurtowni-danych)
- [Stos technologiczny](#stos-technologiczny)
- [Struktura repozytorium](#struktura-repozytorium)
- [Szybki start](#szybki-start)
- [Proces ETL i orkiestracja](#proces-etl-i-orkiestracja)
- [Jakość danych i audyt](#jakość-danych-i-audyt)
- [Warstwa raportowa (BI)](#warstwa-raportowa-bi)
- [Pokrycie wymagań projektowych](#pokrycie-wymagań-projektowych)

---

## Cel biznesowy

System pozwala analizować zależności między pogodą (temperatura, wiatr, opady, ciśnienie) a pracą
krajowego systemu elektroenergetycznego (KSE):

- identyfikacja czynników pogodowych wpływających na zapotrzebowanie na energię,
- analiza zależności pogoda ↔ produkcja poszczególnych elektrowni,
- porównanie prognozowanego i rzeczywistego obciążenia KSE (jakość prognoz),
- monitorowanie cen energii i bilansu mocy w powiązaniu z pogodą,
- ocena sezonowości i ryzyka pogodowego.

**Źródła danych**

| Źródło | Dane | Format | Odświeżanie | Cel w modelu |
|---|---|---|---|---|
| **PSE API** (`api.raporty.pse.pl`) | produkcja jednostek, ceny, bilans, zapotrzebowanie, lista elektrowni | JSON/REST | dziennie (okno dat) | `FactPowerPlantOutput`, `FactPolandEnergy`, `DimPowerPlant` |
| **`powerplant_meta.csv`** | kategoria, moc, współrzędne, województwo | CSV (kuratorowany) | rzadko / ręcznie | atrybuty + SCD2 w `DimPowerPlant` |
| **Meteostat API** (RapidAPI) | pogoda godzinowa dla punktu | JSON/REST | dziennie (z lagiem źródła) | `FactWeather` |

---

## Architektura rozwiązania

Architektura warstwowa: ekstrakcja i transformacja w Pythonie → warstwa staging (`stg`) →
ładowanie wymiarów i faktów pakietami SSIS → hurtownia w SQL Server → raporty Power BI.

```mermaid
flowchart TD
    A["Źródła danych<br/>PSE API · powerplant_meta.csv · Meteostat API"]
    B["Ekstrakcja + transformacja — Python<br/>requests · pandas · pyodbc<br/>parsowanie, czyszczenie, agregacja do kwadransa, obsługa DST"]
    C["Warstwa staging — schemat stg (SQL Server)<br/>TRUNCATE + reload okna dat"]
    D["Ładowanie — SSIS + SQL<br/>SCD2 wymiaru elektrowni · lookup TimeId/PowerPlantId · godzina zdublowana"]
    E["Hurtownia danych — SQL Server<br/>DimTime · DimPowerPlant · FactWeather · FactPowerPlantOutput · FactPolandEnergy"]
    F["Warstwa raportowa — Power BI<br/>ceny · zapotrzebowanie · produkcja · pogoda · jakość prognoz"]
    A --> B --> C --> D --> E --> F
```

Orkiestracja całego biegu (ekstrakty → SSIS, w poprawnej kolejności zależności) realizowana jest
skryptem [`Python_scripts/load_range.py`](Python_scripts/load_range.py); alternatywnie pakietem
SSIS `Master.dtsx`. Konfiguracja maszynowo-zależna jest sparametryzowana (parametry projektu SSIS
oraz zmienne środowiskowe Pythona) — przenosiny nie wymagają edycji kodu.

---

## Model hurtowni danych

Schemat **konstelacji faktów**: trzy tabele faktów współdzielą wymiar czasu `DimTime`, a dwie z nich
dodatkowo wymiar elektrowni `DimPowerPlant` (SCD typu 2).

```mermaid
erDiagram
    DimTime ||--o{ FactWeather : TimeId
    DimTime ||--o{ FactPowerPlantOutput : TimeId
    DimTime ||--o{ FactPolandEnergy : TimeId
    DimPowerPlant ||--o{ FactWeather : PowerPlantId
    DimPowerPlant ||--o{ FactPowerPlantOutput : PowerPlantId

    DimTime {
        bigint TimeId PK "format YYYYMMDDHHmmX"
        datetime timestamp
        bit isExtraHour "godzina zdublowana (DST)"
        bit isMissingHour "godzina brakująca (DST)"
    }
    DimPowerPlant {
        int PowerPlantId PK
        varchar PowerPlantName "klucz biznesowy"
        varchar category
        int installed_power
        bigint validFrom "SCD2"
        bigint validTo "SCD2"
        bit isValid "SCD2"
    }
    FactWeather {
        bigint FactWeatherId PK
        int PowerPlantId FK
        bigint TimeId FK
        decimal temp
        decimal wind_speed
    }
    FactPowerPlantOutput {
        bigint FactPowerId PK
        int PowerPlantId FK
        bigint TimeId FK
        float Power
    }
    FactPolandEnergy {
        bigint FactNationwideDataId PK
        bigint TimeId FK
        decimal rce_cost
        decimal load_fcst
        decimal load_actual
    }
```

| Tabela | Typ | Ziarno | Opis |
|---|---|---|---|
| `DimTime` | wymiar | kwadrans | kalendarz 2024–2027 z flagami weekendu i zmiany czasu; `TimeId` deterministyczny `YYYYMMDDHHmmX` |
| `DimPowerPlant` | wymiar **SCD2** | wersja elektrowni | nazwa, kategoria, moc, współrzędne, województwo, zakres ważności |
| `FactWeather` | fakt | godzina × elektrownia | pogoda Meteostat dla lokalizacji elektrowni |
| `FactPowerPlantOutput` | fakt | kwadrans × elektrownia | produkcja elektrowni (`Power`) |
| `FactPolandEnergy` | fakt | kwadrans (kraj) | ceny, bilans mocy, prognoza vs wykonanie KSE |

Pełny DDL (tabele, klucze obce, indeksy, procedura SCD2):
[`sql_help/00_Create_PowerDWH_empty.sql`](sql_help/00_Create_PowerDWH_empty.sql).

**Obsługa zmiany czasu (DST).** PSE oznacza zdublowaną godzinę jesiennej zmiany czasu literą `'a'`.
Python ustawia bit `isExtraHour` w staging i grupuje po `(slot, isExtraHour)`; w SSIS klucz czasu jest
„solony” wyrażeniem `DATEADD(SECOND, isExtraHour, ts)` po obu stronach lookupu, dzięki czemu wiersz
godziny dodatkowej trafia na własny `TimeId`. Godziny brakujące (wiosenna zmiana) niosą flagi
`isMissingHourDay`/`isMissingHour`.

---

## Stos technologiczny

- **Baza / hurtownia:** Microsoft SQL Server 2017+
- **Ekstrakcja + transformacja:** Python 3.11 (`pandas`, `pyodbc`, `requests`, `tzdata`)
- **Ładowanie / orkiestracja:** SSIS (pakiety `.dtsx`, `dtexec`), orkiestrator `load_range.py`
- **Jakość danych / audyt:** skrypty T-SQL (`dq.CheckResults`, `audit.EtlRun`/`EtlStep`)
- **BI / raporty:** Power BI Desktop (`business.pbix`) + GeoJSON województw
- **Automatyzacja:** Harmonogram zadań Windows (`run_etl.ps1`, codziennie 06:00)

---

## Struktura repozytorium

```
Power_DWH/
├── README.md                     ← ten plik (przegląd projektu)
├── README_uruchomienie.md        ← instrukcja uruchomienia krok po kroku
├── requirements.txt              ← zależności Python
├── business.pbix                 ← raport Power BI
├── poland_voivodeships*.geojson  ← granice województw (mapy w BI)
│
├── sql_help/                     ← model danych + jakość + audyt (T-SQL)
│   ├── 00_Create_PowerDWH_empty.sql   ← DDL: schematy, Dim/Fact/stg, FK, indeksy, proc SCD2
│   ├── SCD_2_DimPowerPlant.sql        ← aktualna procedura SCD2
│   ├── Audit_setup.sql                ← schemat audytu ETL (audit.EtlRun / EtlStep)
│   ├── DataQuality_checks.sql         ← framework jakości (5 wymiarów → dq.CheckResults)
│   ├── PostLoad_checks.sql            ← szybki smoke test po załadowaniu
│   └── *_stg.sql                      ← pomocnicze definicje staging
│
├── Python_scripts/               ← warstwa ekstrakcji i transformacji
│   ├── load_range.py                  ← ORKIESTRATOR (ekstrakty + SSIS + audyt)
│   ├── extract_powerplant.py          ← lista elektrowni → stg.PowerPlant
│   ├── extract_power_output.py        ← generacja jednostek → stg.PowerPlantOutput
│   ├── extract_poland_energy.py       ← ceny/bilans/load → stg.PolandEnergy
│   ├── extract_weather.py             ← pogoda Meteostat → stg.Weather
│   ├── DimTimeloader.py               ← generator DimTime.csv (kalendarz 2024–2027)
│   ├── run_etl.ps1                    ← wrapper dla Harmonogramu zadań Windows
│   ├── powerplant_meta.csv            ← kuratorowane metadane elektrowni
│   ├── DimTime.csv / geo_cache.json   ← dane referencyjne
│
├── Power_DWH/                     ← projekt SSIS (.dtproj)
│   ├── Master.dtsx                    ← orkiestracja pakietów SSIS
│   ├── Load_DimTime.dtsx
│   ├── Load_DimPowerPlant.dtsx        ← Execute Process + SCD2
│   ├── Load_FactPolandEnergy.dtsx
│   ├── Load_FactPowerPlantOutput.dtsx
│   ├── Load_FactWeather.dtsx
│   └── Project.params                 ← parametry przenośności (ServerName, PythonExe, ...)
│
└── raport/
    └── KM2_Dubois_Gajda_Sprawozdanie.tex  ← pełne sprawozdanie projektowe
```

---

## Szybki start

Pełna lista wymagań i konfiguracji: **[`README_uruchomienie.md`](README_uruchomienie.md)**. W skrócie:

```powershell
# 1. Utworzenie bazy i modelu
sqlcmd -S localhost -i sql_help\00_Create_PowerDWH_empty.sql
sqlcmd -S localhost -d PowerDWH -i sql_help\SCD_2_DimPowerPlant.sql
sqlcmd -S localhost -d PowerDWH -i sql_help\Audit_setup.sql

# 2. Zależności Python
pip install -r requirements.txt

# 3. Zmienne środowiskowe (klucz Meteostat + opcjonalnie serwer/baza)
setx RAPIDAPI_KEY "twoj_klucz_rapidapi"

# 4. Uruchomienie ETL (ekstrakty + SSIS, z audytem)
cd Python_scripts
python load_range.py                       # range: 2 mies. wstecz .. wczoraj
python load_range.py --incremental         # incremental: ostatnie 14 dni
python load_range.py 2025-06-01 2026-06-13 # backfill: własny zakres

# 5. Kontrola jakości po biegu
sqlcmd -S localhost -d PowerDWH -i sql_help\PostLoad_checks.sql
sqlcmd -S localhost -d PowerDWH -i sql_help\DataQuality_checks.sql
```

Następnie otwórz `business.pbix` w Power BI Desktop i przepnij źródło na swój serwer SQL.

---

## Proces ETL i orkiestracja

- **Ekstrakcja + transformacja (Python):** obsługa paginacji PSE, parametryzowany zakres dat,
  agregacja do wspólnego ziarna kwadransowego (średnia miar, suma dla `balance_power`),
  mapowanie nazw jednostek, obsługa DST.
- **Staging (`stg`):** pełne odświeżenie okna dat (`TRUNCATE` + reload), zapis wsadowy
  (`fast_executemany`).
- **Ładowanie (SSIS):** SCD2 wymiaru elektrowni (`etl.usp_Load_DimPowerPlant`), lookup kluczy
  `TimeId`/`PowerPlantId`, ładowanie faktów metodą *DELETE-okno + INSERT* (idempotentne,
  odporne na spóźnione dane Meteostatu i korekty PSE).
- **Orkiestracja:** `load_range.py` uruchamia kroki w kolejności zależności i loguje każdy bieg/krok
  do `audit.EtlRun` / `audit.EtlStep`. Automatyzacja: Harmonogram zadań Windows „PowerDWH ETL”
  (codziennie 06:00, tryb `--incremental`).

---

## Jakość danych i audyt

Dwupoziomowa kontrola jakości:

- **`DataQuality_checks.sql`** — framework reguł w pięciu wymiarach jakości: **Kompletność,
  Unikalność, Poprawność, Spójność, Aktualność**. Każda reguła liczy `FailCount`; wynik (PASS/FAIL)
  trafia do tabeli `dq.CheckResults` z numerem `RunId`. Reguły obejmują m.in. unikalność kluczy
  faktów, integralność referencyjną `TimeId`/`PowerPlantId`, poprawność SCD2 (brak nakładających się
  wersji), zakresy fizyczne miar pogodowych i świeżość danych.
- **`PostLoad_checks.sql`** — szybki smoke test po biegu: liczby wierszy, zakres i kompletność dni,
  świeżość każdego faktu, elektrownie ze staging niedopasowane do wymiaru.
- **Audyt ETL** — `audit.EtlRun` / `audit.EtlStep` (status, liczby wierszy, błędy per krok);
  podgląd ostatniego biegu: `SELECT * FROM audit.vLastRun;`.

---

## Warstwa raportowa (BI)

`business.pbix` (model importowany z SQL Server) udostępnia analizy przekrojowe według czasu,
elektrowni, kategorii i województwa. Zakładane raporty:

1. Pogoda a zapotrzebowanie na energię
2. Prognoza vs wykonanie obciążenia KSE (błąd prognozy)
3. Produkcja elektrowni według kategorii i regionu (Capacity Utilization)
4. Ceny energii i bilans systemu
5. Mapa elektrowni i warunki pogodowe (GeoJSON województw)
6. Jakość danych i kompletność ładowań (`dq.CheckResults`)

---

## Pokrycie wymagań projektowych

| Wymaganie | Realizacja w repozytorium |
|---|---|
| **Zaprojektowanie struktur danych** | konstelacja faktów (2 wymiary + 3 fakty), SCD2, indeksy — `sql_help/00_Create_PowerDWH_empty.sql`, `SCD_2_DimPowerPlant.sql` |
| **Konfiguracja procesów ETL/ELT** | hybryda Python (`extract_*.py`, `DimTimeloader.py`) + SSIS (`Load_*.dtsx`, `Master.dtsx`), parametryzacja przenośności |
| **Zasilanie struktur hurtowni danymi** | orkiestrator `load_range.py` (range/incremental/backfill), `run_etl.ps1`, harmonogram Windows |
| **Ocena jakości danych** | `DataQuality_checks.sql` (5 wymiarów → `dq.CheckResults`), `PostLoad_checks.sql`, audyt `audit.EtlRun/EtlStep` |
| **Analiza danych w systemie klasy BI** | Power BI `business.pbix` + mapy GeoJSON województw |
