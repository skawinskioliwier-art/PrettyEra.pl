# ORGANIC WINNER HUNTER — Architektura systemu (v2.0 — ZERO COST)

> Dokument projektowy. **Nic nie jest jeszcze zaimplementowane.**
> Cel systemu: odpowiedzieć na jedno pytanie — *„Na jaki produkt warto poświęcić mój czas w Polsce?”*
>
> **Zmiana względem v1.0:** budżet operacyjny = **0 zł/mies.** Kosztorys 600–1750 zł został odrzucony.
> Cel operacyjny: **3–5 kandydatów dziennie**, jeden użytkownik.

---

## 0. Co zmienia ograniczenie „zero kosztu”

Zerowy budżet nie zmienia tego, *jak system ocenia produkty*. Zmienia to, *ile danych może zobaczyć* i *skąd je bierze*.

| Warstwa | v1.0 (płatna) | v2.0 (zero cost) | Czy jakość spada? |
|---|---|---|---|
| Scoring, bramki, Confidence | deterministyczny kod | **bez zmian** | nie |
| Evidence Pack + walidator cytowań | walidator mechaniczny | **bez zmian** | nie |
| Schemat bazy | Postgres | **bez zmian** (lokalnie) | nie |
| Zbieranie danych | Apify, SERP API | darmowe API + lokalny Playwright | **tak — 15× mniejszy wolumen** |
| Pipeline AI | Haiku → Sonnet → Opus przez API | heurystyki → lokalny LLM → Claude Code | częściowo (rekompensowane) |
| Hosting | Vercel + Inngest + R2 | **Twój komputer** | nie |
| Kadencja | tygodniowa | **dzienna** | poprawa |

**Rekompensata za mniejszy wolumen** — trzy mechanizmy, które w v1.0 nie były potrzebne:

1. **Rolling Universe** (§2) — system nie ocenia „dzisiejszych filmów”, tylko utrzymuje rosnącą bazę śledzonych produktów i codziennie ją przelicza.
2. **Ostre zawężenie zasiewu** — 3–5 kategorii zamiast pełnego spektrum. Mniej danych o wszystkim, tyle samo danych o tym, co się liczy.
3. **Człowiek w pętli** — 10 minut dziennie z Twojej strony zastępuje warstwę automatycznej weryfikacji, która w v1.0 kosztowała pieniądze. Twoje werdykty od dnia 1 zasilają learning loop, co jest *cenniejsze* niż to, co kupowałeś za 1750 zł.

---

## 1. Uczciwa matematyka: czy „3–5 dziennie” jest realne?

Nie owijam: **przy zerowym koszcie system nie odkryje 3–5 *nowych* winnerów każdego dnia.** Nikt tego nie zrobi — tyle nowych, mocnych produktów po prostu nie powstaje dziennie na świecie. Gdyby system codziennie wypluwał 5 świeżych „winnerów”, to znaczyłoby, że obniża próg.

Ale **3–5 pozycji na dziennej tablicy jest w pełni realne i uczciwe** — pod warunkiem, że zdefiniujemy je poprawnie:

> **DAILY BOARD** = 5 produktów z całego śledzonego universum, **których dowody zmieniły się dzisiaj** na tyle, że zmieniły ich pozycję.

Produkt pierwszy raz zauważony 3 tygodnie temu, który **dzisiaj** przekroczył próg dowodu organicznego, jest dzisiejszym kandydatem — i to jest właśnie ten moment, na który czekasz. Odkrycie to zdarzenie, nie data pierwszego kontaktu.

**Realistyczny rozkład dziennej tablicy** (po okresie rozbiegu):

| Pozycja | Typowo dziennie | Co to znaczy |
|---|---|---|
| 🔥 HIGH-CONVICTION TEST | **0–2** | pełny Evidence Pack, gotowe do testu budżetem |
| 🟡 STRONG WATCH | 2–4 | mocny sygnał, brakuje 1–2 konkretnych dowodów (lista jawna) |
| Razem na tablicy | **5** | zawsze 5 pozycji albo mniej + uzasadnienie |

**Okres rozbiegu jest realny i muszę go zaznaczyć:** przez pierwsze ~10–14 dni tablica będzie chuda, bo `momentum` i `history_depth` wymagają historii, a Confidence bez nich nie przekroczy progu 70. **Pierwszy HIGH-CONVICTION realistycznie ok. dnia 10–14.** Nie obniżam progu, żeby to przyspieszyć — to byłoby dokładnie to, przed czym system ma chronić.

---

## 2. Rolling Universe — mechanizm dziennej tablicy

To jedyna prawdziwie nowa koncepcja względem v1.0.

```
UNIVERSE = wszystkie produkty kiedykolwiek wykryte (rośnie ~35/dzień → ~1000 po miesiącu)
   ↓ codziennie o 06:00
RE-POLL: odśwież metryki śledzonych materiałów (YouTube API: ~1 jednostka na 50 filmów)
   ↓
RE-SCORE: przelicz Winner + Confidence dla całego universum (koszt: 0, to czysty SQL + kod)
   ↓
DELTA: policz zmianę względem wczoraj dla każdego produktu
   ↓
KANDYDACI DNIA = produkty, gdzie zaszła istotna zmiana
   ↓
DAILY BOARD = TOP 5 wg (winner × confidence)
```

**Co kwalifikuje się jako „istotna zmiana”** (co najmniej jedna):

| Zdarzenie | Próg |
|---|---|
| `NEW_ENTRY` | produkt pierwszy raz przeszedł bramki G1–G4 |
| `TIER_UP` | zmiana kategorii: REJECT→WATCH albo WATCH→HIGH-CONVICTION |
| `SCORE_JUMP` | Winner Score +8 pkt lub więcej wobec wczoraj |
| `CONFIDENCE_JUMP` | Confidence +10 pkt — dowody dojrzały |
| `MOMENTUM_FLIP` | trend direction zmienił się na `ACCELERATING` lub `EMERGING` |
| `PL_URGENCY` | pojawił się pierwszy polski reklamodawca lub oferta → okno się zamyka |

**Reguły anty-powtórkowe** (żeby tablica nie pokazywała w kółko tego samego):
- produkt nie wraca na tablicę przez 7 dni, **chyba że** zmienił tier albo dostał `PL_URGENCY`;
- każdy produkt na tablicy niesie etykietę **dlaczego dziś** (`NEW_ENTRY`, `TIER_UP`, …), nie samo „wysoki score”;
- jeśli w danym dniu kwalifikuje się mniej niż 5 — tablica pokazuje mniej i mówi wprost dlaczego. Nigdy nie dobiera słabszych, żeby zapełnić miejsca.

---

## 3. Zasady konstrukcyjne (bez zmian z v1.0)

1. **LLM nigdy nie produkuje liczby, która staje się metryką.** Każda liczba pochodzi z kolektora, z `source_url` i `observed_at`. Scoring to deterministyczny kod.
2. **Każdy output LLM bez `evidence_refs` jest odrzucany przez walidator.** Mechanicznie, nie promptem.
3. **Selekcja na twardych bramkach, nie na średniej ważonej.**
4. **`UNKNOWN` ≠ `0`.** Brak pomiaru wypada ze średniej i obniża Confidence.

Zerowy koszt tych zasad nie rozluźnia. Wręcz przeciwnie — przy cieńszych danych to one są jedyną obroną przed fałszywym trafieniem.

---

## 4. Stack — wersja zerokosztowa

| Warstwa | Wybór | Koszt | Uwagi |
|---|---|---|---|
| Uruchomienie | **Lokalnie, Docker Compose na Twoim komputerze** | 0 zł | Rozwiązuje też problem IP: scraping z adresu domowego, bez proxy |
| Język | TypeScript, monorepo pnpm | 0 zł | bez zmian |
| Baza | **PostgreSQL 16 + pgvector + pg_trgm** w kontenerze | 0 zł | lokalnie = brak limitu rozmiaru |
| ORM | Drizzle | 0 zł | bez zmian |
| Kolejka zadań | **pg-boss** (kolejka oparta o Postgres) | 0 zł | zastępuje Inngest — zero dodatkowej infrastruktury, retry i cron w bazie |
| Scheduler | systemowy cron / Task Scheduler → `pnpm run daily` | 0 zł | zastępuje Inngest cron |
| Dashboard | Next.js 15, uruchamiany lokalnie na `localhost:3000` | 0 zł | zastępuje Vercel |
| Scraping | **Playwright** z trwałym profilem przeglądarki | 0 zł | tylko tam, gdzie nie ma darmowego API |
| Embeddingi | **`@xenova/transformers`** + `multilingual-e5-small` (ONNX, CPU, w Node) | 0 zł | ~120 MB, bez Pythona, bez Ollamy |
| Tani filtr AI | **Ollama** + `qwen3:4b-instruct` lub `llama3.2:3b` | 0 zł | opcjonalny — patrz §6, Tier 1 |
| Głęboka analiza | **Claude Code w trybie headless** (`claude -p`) | 0 zł dodatkowo | korzysta z Twojej istniejącej subskrypcji, nie z kredytów API |
| Dowody / snapshoty | lokalny katalog `./evidence/` | 0 zł | zastępuje Cloudflare R2 |
| Obserwowalność | tabela `pipeline_runs` + logi na dysku | 0 zł | Sentry niepotrzebny przy jednym użytkowniku |

**Uczciwe dopowiedzenie do „głębokiej analizy”:** to nie jest magicznie darmowe — to jest **już opłacone** Twoją subskrypcją Claude i nie generuje nowego wydatku. Zużywa natomiast Twój limit użycia, dlatego liczba głębokich analiz jest jawnym pokrętłem (`DEEP_ANALYSIS_DAILY_LIMIT`), domyślnie **5/dzień na planie Pro**, do 15 na wyższym planie.

**Czego już nie ma:** Vercel, Inngest, Cloudflare R2, Apify, Serper/DataForSEO, Sentry, Anthropic API billing, Neon/Supabase.

---

## 5. Darmowe źródła danych i budżet limitów

### 5.1 Oficjalne, darmowe API — kręgosłup systemu

| Źródło | Darmowy limit | Co daje | Rola |
|---|---|---|---|
| **YouTube Data API v3** | **10 000 jednostek/dobę** (darmowe na zawsze) | wyszukiwanie, statystyki, komentarze, daty publikacji | **główny motor odkrywania i momentum** |
| **Allegro REST API** | darmowe dla danych publicznych (rejestracja aplikacji + OAuth client credentials) | oferty, sprzedawcy, ceny, kategorie | **kręgosłup Poland Gap** |
| **eBay Browse API** | darmowe, ~5 000 wywołań/dobę | liczba ofert i sprzedawców globalnie, pasma cen | commercial validation |
| **Meta Ad Library API** | darmowe (wymaga weryfikacji tożsamości) | aktywne reklamy PL i zagraniczne, daty startu | konkurencja PL + długowieczność reklam |
| **Reddit API** | darmowe, ~100 zapytań/min (użytek niekomercyjny) | identyfikacja produktów, język klientów, intencja zakupowa | detection + buying intent |
| **Google Trends** | darmowe, nieoficjalne, agresywnie limitowane | kierunkowy popyt PL i globalny | tylko jedna z 4 przesłanek popytu |

> **Zadanie Fazy 0:** każdy z tych limitów trzeba zweryfikować empirycznie przy zakładaniu kluczy — dostawcy zmieniają progi. Kolektor musi mieć twardy licznik i zatrzymywać się przed limitem, a nie dostawać 429.

### 5.2 Budżet dobowy YouTube — realny rozpis 10 000 jednostek

To jest najważniejsza liczba całej architektury zerokosztowej.

| Operacja | Koszt jednostkowy | Ile dziennie | Zużycie | Efekt |
|---|---|---|---|---|
| `search.list` (odkrywanie) | 100 j. | 50 zapytań | **5 000 j.** | do **2 500 nowych filmów** |
| `videos.list` (statystyki, 50 ID naraz) | 1 j. | 110 wywołań | **110 j.** | 5 500 filmów: 2 500 nowych + **3 000 śledzonych** |
| `commentThreads.list` (100 komentarzy) | 1 j. | 500 wywołań | **500 j.** | do **50 000 komentarzy** |
| Rezerwa na retry i dobiegi | — | — | **~4 400 j.** | bufor bezpieczeństwa 44% |

**Wniosek:** darmowa quota YouTube wystarcza na 2 500 nowych filmów **i** codzienne odświeżenie 3 000 śledzonych **i** 50 000 komentarzy — dziennie, za 0 zł. To znacznie więcej, niż sugerowałaby intuicja.

**Efekt uboczny, który jest przewagą v2.0 nad v1.0:** codzienny re-poll za ~110 jednostek oznacza, że **tracked velocity** (Δviews tych samych filmów, §10) startuje po 2–3 dniach, a nie po 2–3 tygodniach. Momentum w wersji darmowej jest **dokładniejsze** niż w wersji płatnej, bo tygodniowa kadencja v1.0 dawała 4 punkty pomiarowe na miesiąc, a dzienna daje 30.

### 5.3 Źródła bez darmowego API — lokalny Playwright

Zbieranie z własnego adresu IP, w tempie zbliżonym do ludzkiego, wyłącznie dane publiczne.

| Źródło | Wolumen dobowy | Rola | Ryzyko |
|---|---|---|---|
| **TikTok** (wyszukiwanie + hashtagi) | ~300–400 filmów | drugi motor odkrywania | umiarkowane, bez logowania |
| **TikTok Creative Center** | ~200 rekordów | darmowe publiczne dane o trendujących produktach i hashtagach | niskie |
| **Instagram** | **~10 zapytań** | **wyłącznie weryfikacja** produktów z krótkiej listy, nigdy odkrywanie | wymaga konta — patrz §16 |
| **Ceneo / OLX / Erli** | ~25 produktów | saturacja PL poza Allegro | niskie |
| **AliExpress** | ~25 produktów | landed cost, liczba zamówień, sourceability | niskie |
| **DuckDuckGo HTML** | ~50 zapytań | zamiennik płatnego SERP API dla wyników PL | niskie |

**Warstwa uprzejmości** (jeden wspólny moduł dla wszystkich scraperów): losowe opóźnienia 3–8 s, limit równoległości = 1 na domenę, respektowanie `robots.txt`, backoff wykładniczy przy 429, twardy dzienny limit per domena, przerwa nocna. Scraper przekraczający limit jest zatrzymywany przez kod, nie przez dostawcę.

### 5.4 Zasada przydziału: drogie źródła tylko dla krótkiej listy

To jest sedno oszczędności. Kosztowne w limitach źródła (Instagram, Trends, Ceneo, AliExpress, Meta Ads) **nigdy nie dotykają 3 500 materiałów**. Dotykają wyłącznie ~25 produktów dziennie, które przeszły bramki G1–G4 na danych z YouTube i TikToka.

---

## 6. Pipeline AI bez API — cztery warstwy

| Tier | Narzędzie | Koszt | Wolumen dobowy | Zadanie |
|---|---|---|---|---|
| **T0** | czyste heurystyki (regex, słowniki, progi, statystyka) | 0 zł | 3 500 | odsiew ~75%: brak sygnału produktowego, śmieci, zły język, za niskie views |
| **T1** | **Ollama, model lokalny 3–4B** | 0 zł | ~900 | binarna bramka: „czy jest tu fizyczny produkt do kupienia?” + zgrubna kategoria |
| **T2** | **lokalne embeddingi** (`multilingual-e5-small`, ONNX) | 0 zł | ~250 | deduplikacja i mapowanie na Rolling Universe |
| **T3** | **Claude Code headless** (`claude -p --output-format json`) | subskrypcja | **5–15 produktów** | product detection na trudnych przypadkach, creative potential, risk, Evidence Pack, weryfikacja końcowa |
| **T4** | **Ty** | 10 min/dzień | 5 | werdykt na dziennej tablicy → learning loop |

**Dlaczego to działa mimo słabszego modelu w T1.** Zadanie T1 jest binarne i łatwe — „czy w tym materiale występuje fizyczny produkt do kupienia?”. Mały model lokalny radzi sobie z tym dobrze. Wszystko, co niejednoznaczne (`confidence < 0.7`), nie jest zgadywane — **awansuje o poziom wyżej**, do T3. Rozkład kosztu przenosi się tam, gdzie faktycznie potrzeba jakości.

**Jeśli Twój komputer nie uciągnie modelu lokalnego** (poniżej ~16 GB RAM): T1 wypada, T0 dostaje ostrzejsze progi, a wolumen wejściowy spada do ~1 500/dzień. System nadal działa, ale zawęź kategorie do trzech. To jest realna decyzja do podjęcia w Fazie 0, nie założenie.

**Dyscyplina tokenowa T3:** brief dla Claude Code to skompresowany zestaw faktów (~10–15 tys. tokenów), nigdy surowe dane. Autor i audytor to nadal dwa osobne wywołania — audytor widzi tylko twierdzenia i dane, nie widzi uzasadnień autora.

---

## 7. Dzienny lejek

```
~3 500  materiałów dziennie
        YouTube 2 500 · TikTok 350 · Creative Center 200 · Reddit 450
   ↓ T0 — heurystyki (0 zł, 0 AI)
~900    z sygnałem produktowym
   ↓ T1 — lokalny LLM, bramka binarna
~250    kandydatów produktowych
   ↓ T2 — dedup + mapowanie na Rolling Universe
~35     NOWYCH produktów  +  aktualizacja ~1 000 śledzonych
   ↓ bramki G1–G4 na CAŁYM universum (nie tylko na nowych)
~25     produktów kwalifikuje się do walidacji rynkowej
   ↓ Allegro · eBay · Meta Ads · Trends · Ceneo · AliExpress (tylko te 25)
   ↓ bramki G5–G9
~10     produktów do głębokiej analizy
   ↓ T3 — Claude Code: Evidence Pack + weryfikacja krzyżowa
   ↓ walidator cytowań
DAILY BOARD: 5 pozycji  (0–2 HIGH-CONVICTION + reszta STRONG WATCH)
```

**Porównanie wolumenu z v1.0:** 3 500/dzień ≈ 24 500/tydzień wobec 50 000/tydzień w wersji płatnej. To **połowa**, nie 1/15 — bo darmowa quota YouTube okazuje się hojna, a zawężenie kategorii podnosi gęstość sygnału. Największa realna strata to Instagram jako źródło odkrywania.

### 7.1 Harmonogram doby

| Godzina | Zadanie | Czas trwania |
|---|---|---|
| 06:00 | re-poll śledzonych materiałów (YouTube API) | ~5 min |
| 06:10 | discovery: YouTube 50 zapytań | ~15 min |
| 06:30 | discovery: TikTok + Creative Center (Playwright) | ~40 min |
| 07:10 | T0 + T1 + T2: filtr, detekcja, dedup | ~25 min |
| 07:35 | agregaty, momentum, bramki G1–G4 | ~5 min |
| 07:40 | walidacja rynkowa dla ~25 produktów | ~30 min |
| 08:10 | T3: Claude Code dla ~10 produktów | ~15 min |
| 08:25 | Daily Board gotowa | — |
| **Twoje 10 minut** | przegląd tablicy + werdykty | dowolna pora |

Cały cykl: **~2,5 godziny pracy komputera**, w tle. Jeśli komputer był wyłączony, kolejka pg-boss wznawia od miejsca przerwania przy najbliższym starcie.

---

## 8. Scoring — bez zmian, z dwiema korektami

Wagi, wzory, bramki G1–G9, Winner Score i Confidence Score pozostają dokładnie takie jak w v1.0. Były projektowane niezależnie od źródła danych i ta decyzja się teraz zwraca.

**Korekta 1 — próg `qualified` zależny od platformy.** Próg 25 000 views był kalibrowany pod TikToka. YouTube Shorts ma inny rozkład zasięgów, więc próg kwalifikacji materiału jest liczony jako **percentyl 75 w danej kategorii i na danej platformie**, a nie jako sztywna liczba. Wyliczany raz w tygodniu z własnych danych.

**Korekta 2 — `commercial_validation` z darmowych źródeł.** eBay Browse API + Allegro + Meta Ad Library + scrape AliExpress pokrywają: liczbę sprzedawców, pasma cen, długowieczność reklam i sourceability. Nie pokrywają Amazona. Efekt: `coverage` tego komponentu spada o ~20%, co **poprawnie** obniża Confidence, zamiast fałszować wynik. Progu 70 nie ruszam.

**Progi decyzyjne bez zmian:**
- 🔥 HIGH-CONVICTION TEST: winner ≥ 75 **i** confidence ≥ 70 **i** wszystkie bramki **i** Poland Gap ≥ 60 **i** risk ≤ 40
- 🟡 WATCH: winner ≥ 55, albo winner ≥ 75 przy confidence < 70 — z jawną listą `promotion_requirements`
- ❌ REJECT: reszta, z kodem powodu, nigdy kasowane

---

## 9. Poland Gap na darmowych źródłach

Moduł zachowuje pełną logikę z v1.0 (podaż → popyt → transferowalność → wynik). Zmienia się tylko warstwa pozyskania danych — i akurat tutaj **strata jest minimalna**, bo najważniejsze polskie źródło, Allegro, ma darmowe API.

| Sygnał | v1.0 (płatnie) | v2.0 (0 zł) | Strata |
|---|---|---|---|
| Oferty i sprzedawcy PL | Allegro API | **Allegro API** | brak |
| Ceny PL | Allegro + Ceneo | **Allegro API + scrape Ceneo** | brak |
| Reklamodawcy PL | Meta Ad Library | **Meta Ad Library** | brak |
| Wyniki wyszukiwania PL | Serper / DataForSEO | **DuckDuckGo HTML, 50 zapytań/dzień** | mniejsza dokładność rankingu |
| Twórcy PL | Apify | **YouTube API z `regionCode=PL` + ręczny TikTok** | umiarkowana |
| Popyt PL | Google Trends | **Google Trends** (30 zapytań/dzień z backoffem i cache) | brak |

**Test istnienia rynku (§krok 3 z v1.0) zostaje bez zmian** — cztery przesłanki, wystarczą dwie, a przy `pl_supply < 10` i mniej niż dwóch dowodach popytu wynik jest twardo cięty do 45 z flagą `NO_MARKET_RISK`. To najważniejszy bezpiecznik systemu i darmowe źródła w pełni go obsługują.

---

## 10. Momentum — lepsze niż w wersji płatnej

Bez zmian koncepcyjnie (cohort velocity + tracked velocity), ale dzienna kadencja zmienia jakość danych na korzyść:

| | v1.0 (tygodniowo) | v2.0 (dziennie) |
|---|---|---|
| Punkty pomiarowe / miesiąc | 4 | **30** |
| Start tracked velocity | ~2–3 tygodnie | **2–3 dni** |
| Wykrycie akceleracji | opóźnienie do 7 dni | **opóźnienie do 24 h** |
| Koszt re-pollu | opłata za scrape | **~110 jednostek quoty = 0 zł** |

Dzienna rozdzielczość pozwala też realnie zaimplementować alert `ACCELERATION` w oknie 72 h — w v1.0 przy kadencji tygodniowej było to naciągane.

---

## 11. Evidence Pack — bez zmian

Struktura `Claim`, walidator `required_claims`, 8 sekcji paczki, jawna lista `unknowns` — wszystko jak w v1.0. Jedyna zmiana: `snapshot_key` wskazuje na plik w lokalnym katalogu `./evidence/YYYY-MM-DD/`, a nie na obiekt w Cloudflare R2. Screenshoty stron ofert i SERP robi Playwright, który i tak jest już uruchomiony.

---

## 12. Baza danych — różnice względem v1.0

Schemat z v1.0 zostaje w całości. Dochodzą trzy tabele obsługujące Rolling Universe i budżety limitów:

```sql
-- Śledzenie dziennych zmian — źródło Daily Board
product_daily_deltas(
  product_id, day,
  winner_score, winner_delta,
  confidence_score, confidence_delta,
  tier, tier_changed_from,
  change_events text[],          -- NEW_ENTRY | TIER_UP | SCORE_JUMP | CONFIDENCE_JUMP
                                 -- | MOMENTUM_FLIP | PL_URGENCY
  board_eligible boolean,
  PRIMARY KEY(product_id, day))

-- Zawartość tablicy z danego dnia (historia decyzji)
daily_boards(
  id, day, slot, product_id, score_id, tier,
  reason_label,                  -- „dlaczego dziś”
  user_verdict,                  -- TEST | SKIP | LATER | null
  user_note, verdict_at,
  UNIQUE(day, slot))

-- Twarde liczniki darmowych limitów — pilnowane przez kod, nie przez dostawcę
api_quota_ledger(
  id, provider, day, units_used, units_limit,
  calls_made, last_call_at, throttled_until,
  UNIQUE(provider, day))
```

Indeksy dodatkowe: `product_daily_deltas(day, board_eligible)`, `daily_boards(day)`, `api_quota_ledger(provider, day)`.

`user_verdict` w `daily_boards` to **learning loop działający od dnia 1** — praktycznie darmowy, a to najcenniejsze dane, jakie ten system może zbierać.

---

## 13. Dashboard i dzienny rytuał 10 minut

Widoki z v1.0 zostają. HOME zmienia się w **DAILY BOARD**:

- 5 kart, każda z etykietą **„dlaczego dziś”** (`NEW_ENTRY`, `TIER_UP`, `PL_URGENCY`…)
- Winner, Confidence, Organic Proof, Momentum z trend direction, Poland Gap z etykietą saturacji, Risk
- trzy przyciski werdyktu: **TESTUJĘ / POMIJAM / OBSERWUJĘ** — jedno kliknięcie zapisuje do `daily_boards.user_verdict`
- nagłówek: „przeanalizowano 3 500 sygnałów, odrzucono 3 475, na tablicy 5”
- gdy kwalifikuje się mniej niż 5 — jawny komunikat, nigdy dobieranie słabszych

Dochodzi widok **QUOTA** (rozszerzenie SOURCES): zużycie każdego darmowego limitu dzisiaj, prognoza wyczerpania, ostatnie błędy. Przy zerowym budżecie limity API są zasobem krytycznym i muszą być widoczne.

---

## 14. Plan MVP — przeprojektowany pod zero kosztu

Kolejność zmieniona: **najpierw jedno źródło, które daje najwięcej za darmo** (YouTube), pełna pętla end-to-end na nim, dopiero potem rozszerzanie. Dzięki temu działający system masz po ~10 dniach, a nie po 6 tygodniach.

### FAZA 0 — Fundament i weryfikacja limitów (2–3 dni)
Docker Compose (Postgres + pgvector), schemat i migracje, pg-boss, `api_quota_ledger` z twardym licznikiem, rejestracja kluczy: YouTube, Allegro, eBay, Meta Ad Library, Reddit.
**Odbiór:** każdy klucz zweryfikowany empirycznie realnym wywołaniem; rzeczywiste limity zapisane w konfiguracji; decyzja o Ollamie na podstawie testu wydajności na Twoim sprzęcie.

### FAZA 1 — Pełna pętla na samym YouTube (~5 dni)
Kolektor YouTube z menedżerem quoty → T0 heurystyki → T1 lokalny LLM → detection → T2 dedup i Rolling Universe → Organic Proof + Creator Diversity → bramki G1–G4 → Daily Board v1 (bez Poland Gap) → minimalny dashboard.
**Odbiór:** 2 500 filmów dziennie w bazie przy zużyciu < 6 000 jednostek; deduplikacja: **precyzja ≥ 0,95 na 200 ręcznie oznaczonych parach**; tablica generuje się codziennie automatycznie.

### FAZA 2 — Momentum i drugie źródło (~4 dni)
Dzienny re-poll → tracked velocity → trend direction i akceleracja; kolektor TikTok (Playwright) z warstwą uprzejmości; TikTok Creative Center; Reddit; comment intent na T1.
**Odbiór:** tracked velocity liczone na ≥3 punktach pomiarowych; TikTok zbiera ~350/dzień bez blokad przez 7 dni z rzędu.

### FAZA 3 — Polska i walidacja rynkowa (~5 dni)
Allegro API → eBay Browse → Meta Ad Library → Trends z cache → DuckDuckGo → Ceneo/AliExpress dla krótkiej listy; Poland Gap z testem istnienia rynku; Risk, Economics; bramki G5–G9.
**Odbiór:** Poland Gap policzony dla 25 produktów dziennie w ramach limitów; ręczna kontrola 10 produktów potwierdza, że `pl_supply` zgadza się z tym, co widzisz na Allegro.

### FAZA 4 — Głęboka analiza i Evidence Pack (~4 dni)
Integracja Claude Code headless, brief kompresujący fakty, autor + audytor jako osobne wywołania, walidator cytowań, pełny Evidence Pack, Daily Board z werdyktami, widok QUOTA.
**Odbiór:** zero twierdzeń bez `source_url` w wygenerowanych paczkach; pełny cykl dobowy przechodzi bez ingerencji przez 5 dni z rzędu.

### FAZA 5 — Dopięcie (~3 dni)
Instagram jako weryfikacja krótkiej listy; alerty z histerezą; backtest; raport z werdyktów.
**Odbiór — backtest:** 15 produktów, które w PL faktycznie sprzedawały w latach 2024–2025, i 15, które padły; system przetwarza dane z okna sprzed ich sukcesu; wymóg: mediana Winner Score winnerów istotnie wyższa niż flopów, przy maksymalnie 2 flopach w TOP 10.

**Razem: ~23 dni roboczych.** Pierwsza działająca tablica po Fazie 1, czyli po ~8 dniach.

---

## 15. KOSZTORYS — 0 zł/miesiąc

| Pozycja | v1.0 | **v2.0** | Czym płacisz zamiast pieniędzy |
|---|---|---|---|
| Scraping social | 350–1000 zł | **0 zł** | limit quoty YouTube; czas pracy komputera; utrzymanie scraperów |
| SERP API | w powyższym | **0 zł** | 50 zapytań DuckDuckGo dziennie zamiast nieograniczonego SERP |
| LLM API | 150–500 zł | **0 zł** | limit użycia Twojej subskrypcji Claude; jakość T1 niższa niż Haiku |
| Baza danych | 60–120 zł | **0 zł** | miejsce na dysku (~2 GB po roku) |
| Hosting aplikacji | 40–80 zł | **0 zł** | komputer musi być włączony w oknie 06:00–08:30 |
| Storage dowodów | 20–50 zł | **0 zł** | miejsce na dysku (~5 GB/rok screenshotów) |
| Monitoring | 0–60 zł | **0 zł** | logi na dysku zamiast Sentry |
| **RAZEM** | **600–1750 zł/mies.** | **0 zł/mies.** | **~10 min dziennie Twojego czasu + prąd** |

**Koszty jednorazowe:** 0 zł. Wszystkie potrzebne konta (Google Cloud dla YouTube API, Allegro Developer, eBay Developer, Meta for Developers, Reddit) są bezpłatne. Meta wymaga weryfikacji tożsamości — bezpłatnej, ale zajmuje kilka dni, więc warto złożyć w Fazie 0.

**Realny koszt ukryty, który muszę nazwać:** zużycie prądu przy ~2,5 h pracy komputera dziennie to rząd 3–6 zł miesięcznie. Jeśli traktujemy to dosłownie, „zero” to w praktyce „poniżej 10 zł miesięcznie”.

---

## 16. Ryzyka specyficzne dla wersji zerokosztowej

**Ryzyko konta na Instagramie — jedyne, które traktuję poważnie.**
IG nie ma darmowego API do odkrywania. Scraping wymaga zalogowanej sesji, a nadużycie kończy się blokadą konta. Dlatego w v2.0 Instagram:
- **nie jest źródłem odkrywania** — tylko weryfikacją produktów już wybranych,
- wykonuje **~10 zapytań dziennie**, w tempie ludzkim,
- działa na **osobnym koncie**, nie na Twoim głównym,
- jest **całkowicie opcjonalny** — wyłączenie go obniża `crossplat` w Organic Proof i lekko Confidence, ale nie psuje systemu.

To świadome odwrócenie Twojego pierwotnego założenia („najczęściej Instagram”). Przy zerowym budżecie IG jest źródłem o najgorszym stosunku wartości do ryzyka.

**Zależność od włączonego komputera.** Cykl wymaga ~2,5 h dziennie. pg-boss czyni pipeline wznawialnym, więc pominięty dzień nie psuje danych — tworzy lukę w szeregu czasowym, którą momentum interpretuje jako brak pomiaru, nie jako zero. Trzy dni z rzędu bez uruchomienia zaczynają obniżać Confidence przez `freshness`.

**Kruchość scraperów.** TikTok zmieni strukturę strony i scraper padnie — to kwestia czasu, nie prawdopodobieństwa. Mitygacja: YouTube (oficjalne API) jest głównym motorem i sam wystarcza do działania systemu; TikTok jest wzmocnieniem. Kolektor zwracający 0 wyników podnosi alarm jako **awaria**, nigdy jako „brak produktów”.

**Zmiany darmowych limitów.** Dostawcy mogą je obniżyć. `api_quota_ledger` z konfigurowalnymi progami pozwala zareagować zmianą jednej wartości, bez przepisywania kolektora.

**Jakość modelu lokalnego.** Model 3–4B myli się częściej niż Haiku. Mitygacja strukturalna: T1 rozstrzyga wyłącznie pytanie binarne, a wszystko poniżej `confidence 0.7` awansuje do T3 zamiast być zgadywane.

**Mniejszy wolumen = wolniejsze zapełnianie universum.** Po miesiącu ~1 000 śledzonych produktów zamiast ~4 000. Konsekwencja: przez pierwsze 2 tygodnie tablica bywa niepełna. Nie jest to powód do obniżenia progów.

---

## 17. Kiedy zero przestaje wystarczać

Nie namawiam — podaję progi, żebyś rozpoznał moment sam:

- chcesz obsłużyć **więcej niż 5 kategorii** naraz → wąskim gardłem staje się quota YouTube,
- potrzebujesz **ponad 1 000 materiałów TikToka dziennie** → lokalny scraping przestaje być bezpieczny,
- chcesz, żeby system działał **gdy komputer jest wyłączony**.

Pierwsza rzecz warta zapłacenia w takiej sytuacji to **nie** API do AI, tylko **wolumen TikToka** (Apify, ~80–150 zł/mies.). Warstwa AI zostaje darmowa najdłużej.

---

## 18. Pytania do decyzji przed startem

1. **Kategorie startowe** — teraz to decyzja krytyczna, nie kosmetyczna. Przy zerowym budżecie zawężenie do **3–5 kategorii** (np. dom i organizacja, gadżety, akcesoria samochodowe, zwierzęta) jest tym, co rekompensuje mniejszy wolumen. Które?
2. **Sprzęt** — ile RAM ma maszyna, na której to pobiegnie? Poniżej 16 GB rezygnujemy z Ollamy i zaostrzamy heurystyki (§6).
3. **Plan Claude** — Pro czy wyższy? Ustawia `DEEP_ANALYSIS_DAILY_LIMIT` na 5 albo 15.
4. **Instagram** — akceptujesz wariant „osobne konto, 10 zapytań dziennie, tylko weryfikacja”, czy wolisz całkowicie go pominąć w V1?
5. **Backtest** — czy dasz listę 15 produktów, które w PL sprzedawały, i 15, które padły? Przy cieńszych danych kalibracja wag jest ważniejsza niż w wersji płatnej.

---

**Status: czekam na akceptację architektury v2.0. Implementacji nie rozpoczynam.**
