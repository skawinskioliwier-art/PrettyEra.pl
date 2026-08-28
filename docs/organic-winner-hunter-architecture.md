# ORGANIC WINNER HUNTER — Architektura systemu (v1.0, do akceptacji)

> Dokument projektowy. **Nic nie jest jeszcze zaimplementowane.**
> Cel systemu: odpowiedzieć na jedno pytanie — *„Na jaki produkt warto poświęcić mój czas w Polsce?”*

---

## 0. Zasada konstrukcyjna nr 1 — skąd bierze się „quality > quantity”

Jakość nie bierze się z lepszego promptu. Bierze się z **trzech twardych decyzji architektonicznych**:

**1. Model językowy nigdy nie produkuje liczby, która staje się metryką.**
LLM robi wyłącznie: ekstrakcję encji produktu, generowanie aliasów, klasyfikację komentarzy, ocenę rubrykową creative/risk.
Wszystkie liczby (views, twórcy, oferty, ceny, daty) pochodzą z kolektorów i lądują w bazie z `source_url` + `observed_at`.
Scoring to **deterministyczny kod**, nie osąd modelu. Ten sam produkt = ten sam wynik, powtarzalnie.

**2. Każdy output LLM bez `evidence_refs` jest odrzucany przez walidator.**
Model musi wskazać `content_item_id` / `comment_id`, na których oparł twierdzenie. Brak referencji → output nie wchodzi do bazy (nie „ostrzeżenie” — odrzucenie).

**3. Selekcja odbywa się na bramkach, nie na średniej ważonej.**
Średnia ważona pozwala świetnemu Poland Gap uratować słaby dowód organiczny. Dlatego przed scoringiem działa zestaw **hard gates** (§7.2). Produkt, który ich nie przejdzie, nie może zostać HIGH-CONVICTION — niezależnie od tego, jak ładnie wygląda.

Konsekwencja: system domyślnie mówi **NIE**. Lejek §3.4 pokazuje, ile odpada na każdym etapie.

---

## 1. Proponowany stack

| Warstwa | Wybór | Dlaczego |
|---|---|---|
| Język | **TypeScript** (całość, monorepo pnpm + Turborepo) | Jeden język od kolektorów po dashboard. Python dałby ładniejszą analitykę, ale dokłada drugi runtime, drugi deploy i drugi zestaw zależności dla projektu prowadzonego przez jedną osobę. Ciężkie agregacje i tak robi Postgres. |
| Baza | **PostgreSQL 16** (Neon lub Supabase) + `pgvector` + `pg_trgm` | Jedna baza na fakty, wektory dedupu i wyszukiwanie tekstowe. Partycjonowanie miesięczne dla tabel szeregów czasowych. |
| ORM / migracje | **Drizzle ORM** | SQL-first, migracje w repo, typy generowane ze schematu. |
| Orkiestracja | **Inngest** (kroki, retry, cron, concurrency, durable state) | Pipeline to długi łańcuch kroków z retry i limitami kosztów. Inngest daje to bez utrzymywania Redisa i workerów. *Fallback:* BullMQ + Redis, jeśli chcesz pełny self-host. |
| Dashboard | **Next.js 15 (App Router)** + Tailwind + shadcn/ui + TanStack Table/Query | Znasz ten stack z obecnego repo. Server Components do ciężkich list, client tylko tam, gdzie trzeba. |
| AI | **Anthropic API** — Haiku 4.5 (tani filtr) → Sonnet 5 (analiza) → Opus 5 (deep + weryfikacja) | Trójstopniowy pipeline kosztowy (§9). Structured output przez tool-use z JSON Schema. |
| Embeddingi | `voyage-3-lite` lub `text-embedding-3-small`, 512–1024 dim | Wyłącznie do deduplikacji produktów. Tanie, wsadowe. |
| Scraping social | **Apify** (aktorzy IG / TikTok / YT) jako główny dostawca; **YouTube Data API v3** oficjalnie | Managed, pay-per-result, utrzymywany przez dostawcę. Nie piszemy własnych scraperów IG — to koszt utrzymania, nie przewaga. |
| SERP / Google | **Serper.dev** lub DataForSEO (SERP PL + globalny), Google Trends przez `google-trends-api` | Trends tylko jako sygnał kierunkowy, nigdy jako jedyny dowód. |
| Reklamy | **Meta Ad Library API** (oficjalne) | Sygnał komercyjny + wykrywanie konkurencji PL. |
| Marketplace PL | Allegro **Open API** (oficjalne, oferty + ceny), Ceneo/OLX przez SERP | Allegro to najtwardsze źródło saturacji PL. |
| Sourcing | AliExpress / CJdropshipping (dostępne endpointy lub SERP) | Weryfikacja sourceability i landed cost. |
| Storage dowodów | **Cloudflare R2** | Miniatury, screenshoty SERP, snapshoty ofert — dowód musi przeżyć skasowanie treści. |
| Hosting | Dashboard: Vercel. Worker/pipeline: Inngest + Vercel functions lub Railway | Minimalny ops. |
| Obserwowalność | Sentry + tabela `pipeline_runs` (koszt, tokeny, czas, błędy per etap) | Koszt AI musi być widoczny per run, inaczej wymknie się spod kontroli. |

**Świadomie NIE w V1:** własny ML, analiza klatek wideo, transkrypcja wszystkich filmów, Kafka, mikroserwisy, Elasticsearch.

---

## 2. Architektura modułowa

```
owh/
├─ apps/
│  ├─ dashboard/                 # Next.js — HOME / DISCOVER / PRODUCT / WATCHLIST / REJECTED / SOURCES / SETTINGS
│  └─ pipeline/                  # Inngest functions — orkiestracja etapów
├─ packages/
│  ├─ core/                      # typy domenowe, kontrakty, enumy powodów odrzucenia
│  ├─ db/                        # schema Drizzle, migracje, repozytoria, widoki
│  ├─ collectors/                # adaptery źródeł (wymienne)
│  │   ├─ instagram/ tiktok/ youtube/ serp/ trends/ allegro/ meta-ads/ marketplace/ supplier/
│  ├─ product-detection/         # LLM: film -> kandydat produktu
│  ├─ product-normalization/     # kanonizacja nazw, taksonomia, aliasy
│  ├─ deduplication/             # blocking + trigram + embedding + LLM tie-break
│  ├─ social-signals/            # agregaty organiczne, rollupy dzienne/tygodniowe
│  ├─ momentum/                  # szeregi czasowe, trend direction, akceleracja
│  ├─ comment-analysis/          # klasyfikacja intencji zakupowej
│  ├─ commercial-validation/     # sprzedawcy, ceny, reklamy, sourceability
│  ├─ poland-gap/                # saturacja PL + weryfikacja istnienia popytu
│  ├─ risk/                      # regulacje, IP, zwroty, logistyka
│  ├─ scoring/                   # bramki, subscore'y, Winner Score, Confidence Score
│  ├─ evidence/                  # builder Evidence Pack + walidator cytowań
│  ├─ ranking/                   # klasyfikacja HIGH-CONVICTION / WATCH / REJECT
│  ├─ alerts/                    # progi z histerezą
│  └─ llm/                       # router modeli, budżet, cache, walidacja schematów
└─ docs/
```

### 2.1 Kontrakty między modułami (szkic)

```ts
// Źródło danych jest wymienne — pipeline nie wie, czy to Apify, API czy plik.
export interface Collector {
  readonly platform: Platform;
  readonly capabilities: CollectorCapabilities;   // czy daje komentarze, shares, saves, historię
  discover(q: DiscoveryQuery): AsyncIterable<RawContentItem>;
  refresh(ids: ExternalId[]): AsyncIterable<MetricObservation>;  // ponowny pomiar tego samego itemu
  fetchComments(id: ExternalId, limit: number): AsyncIterable<RawComment>;
}

export interface Stage<In, Out> {
  name: StageName;
  run(input: In, ctx: StageContext): Promise<StageResult<Out>>;  // + cost, tokens, warnings
}

export interface SubScorer {
  key: ScoreKey;                                   // 'organic_proof' | 'momentum' | ...
  // zwraca UNKNOWN zamiast zgadywać — brak danych NIE jest zerem
  score(p: ProductFeatureSet): { value: number | 'UNKNOWN'; reasons: Reason[]; evidence: EvidenceRef[] };
}
```

Jedna reguła obowiązuje wszędzie: **`UNKNOWN` ≠ `0`.** Zero to zmierzony brak. `UNKNOWN` to brak pomiaru — nie obniża Winner Score, obniża Confidence i zawęża zbiór wag (§8.3).

---

## 3. Przepływ danych

```mermaid
flowchart TD
    A[SEEDING<br/>hashtagi, frazy zakupowe, watchlist twórców,<br/>trendy marketplace] --> B[COLLECTION<br/>IG / TikTok / YT / SERP]
    B --> C[(content_items<br/>+ metric_observations<br/>surowe, ze znacznikiem czasu)]
    C --> D{CHEAP FILTER<br/>heurystyki + Haiku<br/>czy w ogóle jest produkt fizyczny?}
    D -->|~90% odpada| X1[log odrzuceń]
    D --> E[PRODUCT DETECTION<br/>Sonnet, structured output]
    E --> F[NORMALIZATION<br/>kanoniczna nazwa + taksonomia]
    F --> G[DEDUPLICATION<br/>blocking + trigram + embedding<br/>+ LLM tylko w szarej strefie]
    G --> H[(products<br/>product_aliases<br/>product_content_links)]
    H --> I[SIGNAL AGGREGATION<br/>rollupy dzienne i tygodniowe]
    I --> J[MOMENTUM<br/>trend direction, akceleracja]
    I --> K[CREATOR DIVERSITY<br/>HHI, niezależność, wykrywanie seedingu]
    I --> L[COMMENT INTENT<br/>Haiku, batch]
    H --> M[COMMERCIAL VALIDATION<br/>sprzedawcy, ceny, ads, sourcing]
    H --> N[POLAND GAP<br/>saturacja PL + test istnienia popytu]
    H --> O[RISK<br/>regulacje, IP, zwroty, logistyka]
    J & K & L & M & N & O --> P{HARD GATES}
    P -->|nie przechodzi| R1[REJECTED<br/>z kodem powodu — nie kasujemy]
    P --> Q[SCORING<br/>Winner Score + Confidence Score]
    Q --> S{TOP kandydaci?}
    S -->|nie| R2[WATCHLIST<br/>+ lista brakujących dowodów]
    S -->|tak, ~20/tydz| T[DEEP ANALYSIS<br/>Opus + weryfikacja krzyżowa]
    T --> U[EVIDENCE PACK<br/>walidator cytowań]
    U -->|brak źródła dla twierdzenia| R2
    U --> V[RANKING<br/>TOP 5 HIGH-CONVICTION TEST]
    V --> W[DASHBOARD + ALERTY]
```

### 3.1 Seeding — skąd biorą się kandydaci

Nie skanujemy „całego Instagrama”. Zasiew jest celowany:
- **Frazy intencji odkrycia:** „i didn't know i needed this”, „tiktok made me buy it”, „amazon finds”, „viral gadget”, „genius product”, „where can i buy” + odpowiedniki DE/FR/IT/ES.
- **Hashtagi kategorii** × geo (US/UK/CA/AU/DE/FR/IT/ES).
- **Watchlist twórców** — konta, które historycznie pokazywały produkty, które później sprzedawały.
- **Reverse-seed z marketplace'ów** — rosnąca liczba recenzji na Amazon/AliExpress → sprawdź, czy istnieje ruch organiczny.
- **Meta Ad Library (zagranica)** — długo działające reklamy jako sygnał wtórny do *sprawdzenia*, nigdy jako dowód organiczny.

### 3.2 Kadencja

| Zadanie | Częstotliwość |
|---|---|
| Discovery (nowe treści) | codziennie |
| Refresh metryk śledzonych itemów | co 24 h (potrzebne do Δviews) |
| Rollupy + momentum | codziennie |
| Poland Gap (kandydaci ≥ próg) | 2×/tydzień |
| Deep analysis (Opus) | 1×/tydzień, limit ~20 produktów |
| Re-scoring całej bazy | 1×/tydzień lub przy zmianie wag |

### 3.3 Świeżość danych

Każda obserwacja ma `observed_at`. Wszędzie, gdzie liczy się „teraz”, stosujemy wagę wykładniczą z **half-life 21 dni**. Produkt viralowy 8 miesięcy temu dostaje wagę ~0.03 — nie zero (historia jest dowodem, że kategoria działa), ale nie napędza momentum.
Dane starsze niż 90 dni bez odświeżenia są oznaczane `STALE` i obniżają Confidence.

### 3.4 Kształt lejka (założenie projektowe, do zmierzenia)

```
~50 000  surowych materiałów / tydzień
   ↓ cheap filter (brak produktu, śmieci, treści nieprodukowe)
~ 5 000  materiałów z produktem
   ↓ product detection
~ 1 200  kandydatów produktowych
   ↓ deduplikacja
~   300  kanonicznych produktów
   ↓ hard gates (organic proof, recency, dywersyfikacja)
~    60  produktów wchodzi do scoringu pełnego
   ↓ próg Winner + Confidence
~    20  deep analysis (Opus)
   ↓ Evidence Pack + walidacja
     3–5 HIGH-CONVICTION TEST
```

Jeżeli w danym tygodniu wychodzi **zero** HIGH-CONVICTION — dashboard pokazuje zero i uzasadnienie. To poprawne działanie systemu, nie awaria.

---

## 4. Źródła danych

### 4.1 Organiczne (rdzeń systemu)

| Źródło | Dostęp | Co daje | Ograniczenie |
|---|---|---|---|
| **TikTok** | Apify | views, likes, comments, shares, autor, data, opis, hashtagi | brak oficjalnego API do discovery; jakość zależy od aktora |
| **YouTube Shorts** | oficjalne API v3 + Apify | views, likes, comments, kanał, data, opis — najstabilniejsze dane | limity quota |
| **Instagram / Reels** | Apify | views/plays, likes, comments, autor, data | **najtrudniejsze źródło** — brak publicznego API, brak saves/shares, największa awaryjność |
| **Komentarze** (wszystkie 3) | Apify | tekst + autor + data → intencja zakupowa | limity ilościowe per item |

> **Uwaga do Twojego założenia.** Piszesz „najczęściej Instagram”. Zgoda co do tego, gdzie *Ty* szukasz — ale danymi IG jest najsłabszym źródłem (brak API, brak shares/saves, najwyższy koszt i awaryjność). Projekt zakłada: **TikTok + YouTube jako motor objętości, Instagram jako źródło potwierdzające i weryfikujące.** Produkt, który działa organicznie, prawie zawsze widać na wszystkich trzech — a wymóg „≥2 platformy” jest sam w sobie dobrym filtrem jakości (`crossplat` w §7.3).

### 4.2 Popyt i rynek

Google Trends (globalny + PL, kierunkowo), Google SERP (globalny + PL), Allegro Open API, Ceneo/OLX/Erli przez SERP, Amazon/AliExpress (liczba sprzedawców, recenzje, tempo recenzji), sklepy Shopify/WooCommerce wykryte z SERP.

### 4.3 Sygnały wtórne

Meta Ad Library (globalnie + PL), TikTok Creative Center (jeśli dostępne), dostawcy (AliExpress/CJ) — cena, MOQ, czas wysyłki, liczba zamówień.

Każde źródło implementuje ten sam interfejs `Collector` i deklaruje `capabilities`. Scoring pyta o capabilities zanim policzy metrykę — brak `shares` na IG nie psuje wyniku, tylko zawęża zbiór dostępnych cech i obniża pokrycie.

---

## 5. Product detection, normalizacja i deduplikacja

### 5.1 Detection (Sonnet, structured output)

Wejście: opis + hashtagi + OCR z miniatury/pierwszej klatki + top 20 komentarzy (komentarze często *nazywają* produkt lepiej niż autor).

Wyjście (walidowany JSON Schema):
```jsonc
{
  "has_physical_product": true,
  "product_name_raw": "bladeless neck fan",
  "canonical_guess": "wearable bladeless neck fan",
  "category_path": ["home", "climate", "personal cooling"],
  "problem_solved": "przegrzewanie się w upale poza domem, bez zajmowania rąk",
  "use_cases": ["dojazdy", "praca fizyczna", "festiwale"],
  "variants_seen": ["biały", "czarny", "3 prędkości"],
  "aliases": ["neck fan","portable neck air conditioner","mini neck fan","hands-free fan"],
  "brand_visible": null,
  "confidence": 0.86,
  "evidence_refs": ["ci_8812","cm_44190"]
}
```
`confidence < 0.6` lub brak `evidence_refs` → kandydat trafia do kolejki niepewnych, nie do produktów.

### 5.2 Normalizacja

Lowercase → usunięcie przymiotników marketingowych (`amazing`, `viral`, `2025`, `must-have`) ze słownika stop-modyfikatorów → lematyzacja → mapowanie na taksonomię kategorii (drzewo ~200 węzłów, stałe) → generacja wariantów morfologicznych.

### 5.3 Deduplikacja — kaskada, nie jedno podejście

1. **Blocking** — porównujemy tylko w obrębie tej samej gałęzi kategorii (redukcja par o ~99%).
2. **Leksykalnie** — `pg_trgm` similarity ≥ 0.55 → kandydat na parę.
3. **Wektorowo** — cosine na embeddingu `canonical + aliases + problem_solved`.
   - `≥ 0.92` → automatyczny merge
   - `0.75 – 0.92` → **szara strefa** → rozstrzyga LLM (Sonnet), pytanie zamknięte: „ten sam artykuł do kupienia, czy dwa różne?”
   - `< 0.75` → osobne produkty
4. **Merge log** — każde scalenie zapisane odwracalnie (`product_merges`), z powodem i progiem. Błędny merge da się cofnąć bez utraty danych.

Kryterium akceptacji przed wdrożeniem: ręcznie oznaczony zbiór **200 par** — wymagana **precyzja ≥ 0.95** (fałszywy merge jest groźniejszy niż fałszywy podział, bo sztucznie pompuje dowód organiczny).

---

## 6. Momentum — jak faktycznie go liczymy

### 6.1 Problem, którego nie da się obejść prompotem

Platformy zwracają **licznik skumulowany**, nie przyrost. Żeby policzyć „wzrost wyświetleń”, trzeba zmierzyć ten sam materiał dwa razy. Dlatego momentum ma **dwa niezależne wejścia**:

**(A) Cohort velocity — działa od pierwszego dnia.**
Grupujemy materiały po `published_at` (tydzień publikacji) i liczymy per tydzień:
`new_items`, `distinct_creators`, `sum_views_of_items_published_that_week`, `median_views`.
To daje pełny szereg 8-tygodniowy **z jednego crawla** — bo daty publikacji już są w danych.

**(B) Tracked velocity — dostępne po 2–3 tygodniach działania.**
Δviews tych samych `content_item_id` między `metric_observations`. Dokładniejsze, ale wymaga historii.

V1 opiera się na (A), a (B) wchodzi automatycznie, gdy uzbiera się historia — i podnosi Confidence, nie Winner Score.

### 6.2 Obliczenia

Dla każdej serii (8 tygodni, wagi z half-life 21 dni):

```
slope        = regresja liniowa na log10(1 + wartość) po tygodniach
accel        = slope(ostatnie 4 tyg.) - slope(poprzednie 4 tyg.)
wow_recent   = mediana tygodniowych zmian log10 z ostatnich 3 tygodni
concentration_of_growth = udział wzrostu pochodzący od 1 twórcy
```

```
momentum_raw =
    0.35 * norm(slope_items)        // przyrost liczby materiałów
  + 0.25 * norm(slope_views)        // przyrost zasięgu
  + 0.25 * norm(slope_creators)     // przyrost liczby twórców  <- najważniejszy jakościowo
  + 0.15 * norm(accel)              // przyspieszenie
momentum = 100 * clamp01(momentum_raw) * (1 - 0.5 * concentration_of_growth)
```

### 6.3 Trend direction (etykieta jawna w UI)

| Etykieta | Warunek |
|---|---|
| `EMERGING` | slope > 0, wolumen wciąż niski, ≥3 tygodnie wzrostu, rosnąca liczba twórców |
| `ACCELERATING` | slope > 0 **i** accel > 0 |
| `PLATEAU` | \|slope\| ≈ 0 przy wysokim wolumenie |
| `DECLINING` | slope < 0 |
| `SPIKE_AND_DIE` | jeden tydzień > 5× mediany, potem spadek — **karane osobno**, to sygnatura pojedynczego virala |
| `INSUFFICIENT_HISTORY` | < 4 tygodnie danych → momentum = `UNKNOWN`, **nie 0** |

Twój przykład z prompta rozstrzyga się poprawnie: 50k→150k→600k→2.1M daje `ACCELERATING` z rosnącym `slope_creators`; 5M→4.8M→2M→800k daje `DECLINING` i jest odrzucane bramką recency, mimo wyższych liczb bezwzględnych.

---

## 7. Scoring

### 7.1 Kolejność

```
HARD GATES  →  SUBSCORE'Y  →  WINNER SCORE  →  MODYFIKATOR RYZYKA  →  CONFIDENCE  →  DECYZJA
```

Bramki są pierwsze. Produkt odrzucony na bramce nie dostaje pełnej (drogiej) analizy.

### 7.2 Hard gates

| # | Bramka | Warunek | Skutek niespełnienia |
|---|---|---|---|
| G1 | Dowód wieloźródłowy | ≥ 8 różnych twórców, z których każdy ma ≥1 materiał ≥ 25k views | max WATCH |
| G2 | Aktualność | ≥ 40% kwalifikowanych materiałów opublikowanych w ostatnich 60 dniach | max WATCH |
| G3 | Anty-jeden-viral | udział najmocniejszego twórcy w sumie views ≤ 60% | REJECT `SINGLE_CREATOR_VIRAL` |
| G4 | Niezależność | ≥ 3 niezależnych twórców w ostatnich 30 dniach; brak sygnatury kampanii (§7.3) | max WATCH |
| G5 | Regulacje | brak blokera: kosmetyki z roszczeniami, suplementy, wyroby medyczne, żywność, elektryka bez CE/GPSR | REJECT `REGULATORY_BLOCKER` |
| G6 | Sourceability | znaleziony ≥1 dostawca z ceną i czasem wysyłki | max WATCH + `economics = UNKNOWN` |
| G7 | Ekonomia | cena docelowa PL ≥ 3× landed cost | REJECT `MARGIN_TOO_LOW` |
| G8 | Nie-saturacja PL | Poland Gap ≥ 60 | max WATCH |
| G9 | Istnienie rynku | test popytu PL (§7.6) nie zwraca `NO_MARKET` | max WATCH + flaga |

### 7.3 Subscore'y — konkretne wzory

Wszystkie normalizacje logarytmiczne i przycięte do [0,1], żeby jeden film z 10M views nie zdominował wyniku.

**ORGANIC PROOF (waga 25%)**
```
breadth   = clamp01( log10(1+creators_qualified) / log10(31) )        // 30 twórców = maks
volume    = clamp01( log10(1+items_qualified)    / log10(121) )
altitude  = clamp01( log10(1+median_views_qual)  / log10(250001) )
peaks     = clamp01( (1*items_100k + 2*items_500k + 4*items_1M) / 20 )
crossplat = clamp01( (platforms_confirming - 1) / 2 )                 // 3 platformy = maks
hhi_pen   = clamp01( (hhi_views - 0.25) / 0.45 )                      // koncentracja twórców

organic_proof = 100 * clamp01(
    0.32*breadth + 0.22*volume + 0.18*altitude + 0.18*peaks + 0.10*crossplat - 0.25*hhi_pen )
```
`qualified` = materiał ≥ 25 000 views.

**MOMENTUM (15%)** — §6.2.

**CREATOR DIVERSITY (10%)**
Składowe: liczba niezależnych twórców, rozrzut wielkości kont (nano/micro/mid/mega — produkt pokazywany *wyłącznie* przez duże konta to sygnał opłaconego seedingu), liczba krajów, odsetek twórców z ≥2 udanymi materiałami (`repeat_success`), 1 − HHI.
**Detektor kampanii:** ≥60% materiałów w oknie 5 dni + ten sam audio/format + zbliżone opisy → materiały klastrowane jako *jeden* sygnał + flaga `PAID_SEEDING_SUSPECTED`.

**BUYING INTENT (10%)**
Klasyfikacja komentarzy (Haiku, wsadowo) na: `WHERE_TO_BUY`, `PRICE_Q`, `SHIPPING_Q`, `NEED_IT`, `TAG_FRIEND`, `ALREADY_BOUGHT`, `NEGATIVE`, `IRRELEVANT`.
```
intent_rate = Σ(waga_klasy × liczba) / liczba_sklasyfikowanych
wagi: WHERE_TO_BUY 1.0 | ALREADY_BOUGHT 1.0 | PRICE_Q 0.8 | SHIPPING_Q 0.7 | NEED_IT 0.6 | TAG_FRIEND 0.35
```
Wynik normalizowany jako **z-score względem mediany kategorii** — w każdej kategorii ludzie piszą „link?”, liczy się nadwyżka ponad normę.
Minimum **150 sklasyfikowanych komentarzy z ≥5 różnych materiałów**, inaczej `UNKNOWN`.
Komentarze to **purchase intent**, nigdy dowód sprzedaży — w Evidence Pack są w osobnej sekcji.

**COMMERCIAL VALIDATION (10%)** — krzywa odwrócone U, nie „im więcej tym lepiej”:
0 sprzedawców = ryzyko sourcingu; 3–40 = zdrowo; >200 = `COMMODITIZED`.
Dodatkowo: rozpiętość cen, obecność dedykowanych sklepów jednoproduktowych, liczba i **długowieczność** reklam w Meta Ad Library (reklama działająca 60+ dni ≈ rentowna), tempo przyrostu recenzji na marketplace.
Przechowywane w **osobnej kategorii** — `commercial_validation ≠ organic_proof`, nigdy się nie mieszają.

**POLAND GAP (15%)** — §7.6.

**CREATIVE POTENTIAL (10%)** — rubryka 0–5 na wymiar: visual hook, before/after, jasność problem→rozwiązanie, demonstrowalność, wow/ciekawość, zrozumiałość bez dźwięku, powtarzalność w UGC/AI-video, liczba odrębnych kątów reklamowych *znalezionych w istniejących materiałach*.
Ocenia LLM, ale **musi zacytować ≥3 konkretne materiały** i opisać ich hook. Ocena bez cytatów jest odrzucana.

**ECONOMICS (5%)** — landed cost (cena dostawcy + wysyłka), cena docelowa PL z pasma cenowego, marża brutto, gabaryt/waga, ryzyko baterii litowej (ograniczenia wysyłki), liczba wariantów, przydatność do COD. Brak dostawcy → `UNKNOWN` (nie 0).

### 7.4 Winner Score

```
winner_base = Σ(w_i × s_i) / Σ(w_i)     // tylko po komponentach ≠ UNKNOWN
winner      = winner_base × (1 − 0.4 × risk/100)
```

| Komponent | Waga domyślna |
|---|---|
| Organic Proof | 25% |
| Organic Momentum | 15% |
| Poland Gap | 15% |
| Creator Diversity | 10% |
| Buying Intent | 10% |
| Commercial Validation | 10% |
| Creative Potential | 10% |
| Economics | 5% |

**Odstępstwo od Twojej propozycji (świadome):** Risk nie jest komponentem wagowym, tylko **bramką (G5) + mnożnikiem**. Powód: jako 5–10% wagi, poważne ryzyko regulacyjne dałoby się „przegłosować” dobrym wynikiem gdzie indziej. Jako mnożnik — nie da się.

Wagi żyją w tabeli `score_weights` (wersjonowanej). Zmiana wag = nowa wersja + przeliczenie; historyczne wyniki zostają nietknięte, więc widać, co zmiana zrobiła.

### 7.5 Confidence Score — osobna oś

Confidence **nie patrzy na to, czy produkt jest dobry**. Patrzy, czy ocena jest wiarygodna.

| Wymiar | Waga | Co mierzy |
|---|---|---|
| Coverage | 20% | odsetek komponentów scoringu ≠ UNKNOWN |
| Sample size | 20% | liczba materiałów, twórców, komentarzy, ofert PL — wobec progów minimalnych |
| Freshness | 15% | średni wiek obserwacji ważony half-life |
| Source independence | 15% | liczba niezależnych źródeł potwierdzających kluczowe twierdzenia |
| Extraction certainty | 10% | pewność detekcji + czystość klastra dedupu + zgodność 3 przebiegów LLM |
| History depth | 10% | liczba tygodni realnej historii (momentum na (A) czy na (A)+(B)) |
| Contradictions | −20% (kara) | sprzeczne sygnały, nieudane zapytania kolektorów, `STALE` |

```
confidence = clamp( Σ(waga × wymiar) − 15 × liczba_krytycznych_UNKNOWN , 0, 100 )
```
Krytyczne pola: organic proof, momentum, poland gap, sourcing.

Ranking sortuje po `winner`, ale **HIGH-CONVICTION wymaga obu progów**. Twój przykład: A (94/91) trafia do TOP; B (96/42) trafia do WATCH z listą brakujących dowodów.

### 7.6 Poland Gap — jak odróżniamy LOW COMPETITION od NO MARKET

To najważniejszy i najbardziej zawodny moduł, więc jest zbudowany jako **dwa niezależne pomiary**.

**Krok 1 — polskie zapytania.**
LLM generuje kandydatów nazw PL (tłumaczenie + nazwy potoczne + opis problemu, np. `wentylator na szyję`, `mini wentylator przenośny`, `wiatrak na szyję`), następnie **każde zapytanie jest walidowane empirycznie** — jeśli zwraca wyniki o innym intencie, jest odrzucane. Nie zgadujemy, jak Polacy to nazywają — sprawdzamy.

**Krok 2 — PODAŻ PL (saturacja).**
Allegro: liczba ofert, liczba sprzedawców, pasmo cenowe, czy jest dominująca marka.
SERP PL: ile z TOP20 to realne sklepy sprzedające **ten** produkt (nie kategorię).
Sklepy PL Shopify/Woo: wykrywane z SERP.
Meta Ad Library PL: liczba aktywnych reklamodawców na te frazy.
Social PL: liczba polskich twórców i materiałów o produkcie.
```
pl_supply = 100 * clamp01( 0.35*norm(oferty) + 0.25*norm(sprzedawcy) + 0.20*norm(reklamodawcy_PL)
                          + 0.20*norm(tworcy_PL) )
```

**Krok 3 — POPYT PL (test istnienia rynku).** Bez tego kroku „brak wyników = winner” jest błędem.
Cztery niezależne przesłanki, wystarczą ≥2:
1. Google Trends PL dla frazy produktowej **lub problemowej** > szumu.
2. Popyt kategorii istnieje na Allegro (produkty sąsiednie mają realne oferty i sprzedaż).
3. **Transferowalność** — analiza rubrykowa: klimat, język (czy produkt wymaga angielskiego), rozmiar mieszkań/aut, wrażliwość cenowa, sezon, regulacje. Produkt do amerykańskiego pickupa nie przenosi się do PL.
4. Precedens analogiczny — podobny produkt w tej kategorii już się w PL sprzedawał.

```
if pl_supply < 10 and pl_demand_evidence < 2:
    poland_gap = min(poland_gap, 45)
    flag NO_MARKET_RISK          // to nie jest luka, to pustka
```

**Krok 4 — wynik.**
```
poland_gap = 100 * clamp01( 0.55*(1 - pl_supply/100)
                          + 0.25*global_demand_strength
                          + 0.20*transferability )
```
Etykieta saturacji: `VIRGIN` (<10) / `EARLY` (10–35) / `CONTESTED` (35–70) / `SATURATED` (>70) + lista nazwanych konkurentów i pasmo cen.

---

## 8. Evidence Pack

### 8.1 Zasada

Każde istotne twierdzenie to rekord, nie zdanie:

```ts
type Claim = {
  key: string;                 // "organic.creators_qualified"
  value: number | string | 'UNKNOWN';
  unit?: string;
  source_type: 'platform_api' | 'scraper' | 'serp' | 'marketplace_api' | 'ad_library' | 'llm_judgement';
  source_url?: string;
  snapshot_key?: string;       // R2: screenshot / miniatura — dowód przeżywa usunięcie treści
  observed_at: string;
  collector_run_id: string;
  confidence: number;
};
```

**Walidator:** builder przechodzi po liście `required_claims` dla poziomu HIGH-CONVICTION. Brakuje źródła dla choćby jednego → produkt **nie może** dostać HIGH-CONVICTION, spada na WATCH z listą braków. To jest mechaniczna blokada halucynacji, nie instrukcja dla modelu.

### 8.2 Struktura paczki

1. **Product** — nazwa kanoniczna, aliasy, kategoria, opis, rozwiązywany problem, warianty
2. **Organic evidence** — liczba materiałów i twórców, rozkład views, engagement, TOP 10 przykładów (link + views + data + autor + miniatura), szereg tygodniowy, trend direction
3. **Commercial evidence** — sprzedawcy zagraniczni, pasma cen, sklepy jednoproduktowe, reklamy (liczba + długowieczność), dostawcy + landed cost
4. **Poland evidence** — oferty Allegro, sprzedawcy, ceny, wyniki SERP PL, reklamodawcy PL, twórcy PL, etykieta saturacji, dowody popytu
5. **Purchase intent** — rozkład klas komentarzy + 15 dosłownych cytatów z linkami (osobno od sprzedaży!)
6. **Risks** — ryzyko produktowe, regulacyjne (CE/GPSR), IP/znaki towarowe, zwroty, logistyka, sezonowość, ryzyko polityk reklamowych
7. **Unknowns** — jawna lista tego, czego **nie** udało się ustalić (widoczna w UI, nie schowana)
8. **Final** — Winner Score + rozbicie na komponenty, Confidence + rozbicie, rekomendacja, 3–5 zdań uzasadnienia, pierwsze kroki testu

Eksport: strona dashboardu + Markdown + PDF.

### 8.3 Obsługa UNKNOWN

Nigdy nie podstawiamy wartości domyślnej. Komponent `UNKNOWN` wypada ze średniej, wagi są renormalizowane po dostępnych komponentach, a `coverage` spada — co obniża Confidence. Dzięki temu brak danych **obniża pewność**, a nie fałszuje atrakcyjność w żadną stronę.

---

## 9. Pipeline AI i kontrola kosztu

| Etap | Model | Wejście | Odsiew |
|---|---|---|---|
| 0. Heurystyki (bez AI) | — | reguły: min. views, długość opisu, blacklisty, język | ~40% |
| 1. Cheap filter | Haiku 4.5, batch, 1 wywołanie na ~20 materiałów | „czy jest fizyczny produkt do kupienia?” | ~85% reszty |
| 2. Product detection | Sonnet 5, structured output | opis + OCR + top komentarze | — |
| 3. Dedup tie-break | Sonnet 5, tylko szara strefa 0.75–0.92 | dwie karty produktu | — |
| 4. Comment intent | Haiku 4.5, batch po 50 komentarzy | klasyfikacja | — |
| 5. Deep analysis | **Opus 5**, ~20 produktów/tydzień | pełny feature set + surowe dowody | — |
| 6. Final verification | Opus 5, osobny przebieg | „czy każde twierdzenie ma pokrycie w danych?” — audytor, nie autor | — |

Zabezpieczenia: cache po hashu promptu, hard budget cap per run (przekroczenie = zatrzymanie i alert, nie ciche degradowanie), koszt logowany per etap w `pipeline_runs`, każdy output walidowany JSON Schema z jednym retry.

Krok 6 jest celowo oddzielony od kroku 5: **autor i audytor to dwa różne wywołania**, audytor widzi tylko twierdzenia i dane, nie widzi uzasadnień autora.

---

## 10. Schemat bazy danych

```sql
-- ŹRÓDŁA I ZBIERANIE ------------------------------------------------------
platforms(id, code, name, capabilities jsonb)                      -- czy daje shares/saves/historię
sources(id, platform_id, kind, config jsonb, enabled, last_run_at)
collector_runs(id, source_id, started_at, finished_at, status,
               items_fetched, cost_usd, error jsonb)

creators(id, platform_id, external_id, handle, follower_count,
         country, tier, first_seen_at, last_seen_at,
         UNIQUE(platform_id, external_id))

content_items(id, platform_id, external_id, creator_id, url,
              caption text, hashtags text[], language,
              published_at timestamptz, discovered_at timestamptz,
              thumbnail_key, ocr_text text, has_product boolean,
              filter_stage text, raw jsonb,
              UNIQUE(platform_id, external_id))

-- SZEREGI CZASOWE (partycjonowane miesięcznie) ---------------------------
metric_observations(content_item_id, observed_at, views, likes, comments,
                    shares, saves, collector_run_id,
                    PRIMARY KEY(content_item_id, observed_at)) PARTITION BY RANGE(observed_at)

comments(id, content_item_id, external_id, author_handle, text,
         like_count, published_at, collected_at)
comment_intents(comment_id, intent_class, confidence, model, analyzed_at)

-- PRODUKTY ---------------------------------------------------------------
product_candidates(id, content_item_id, raw_name, canonical_guess,
                   category_path text[], problem_solved, aliases text[],
                   detection_confidence, model, evidence_refs jsonb, created_at)

products(id, canonical_name, slug, category_path text[], description,
         problem_solved, embedding vector(1024),
         first_seen_at, last_signal_at, status, created_at)

product_aliases(id, product_id, alias, lang, source, confidence,
                UNIQUE(product_id, alias, lang))

product_content_links(product_id, content_item_id, link_confidence,
                      linked_by, PRIMARY KEY(product_id, content_item_id))

product_merges(id, kept_product_id, merged_product_id, method,
               similarity, decided_by, decided_at, reversible boolean)

-- AGREGATY ---------------------------------------------------------------
product_daily_signals(product_id, day, new_items, distinct_creators,
                      views_sum, views_median, engagement_rate,
                      items_10k, items_50k, items_100k, items_500k, items_1m,
                      PRIMARY KEY(product_id, day))

product_weekly_signals(product_id, week_start, ... , PRIMARY KEY(product_id, week_start))

momentum_snapshots(id, product_id, computed_at, slope_items, slope_views,
                   slope_creators, acceleration, trend_direction,
                   momentum_score, history_weeks, input_mode)  -- 'cohort' | 'cohort+tracked'

-- RYNEK ------------------------------------------------------------------
commercial_signals(id, product_id, country, signal_type, value numeric,
                   value_text, currency, source_type, source_url,
                   snapshot_key, observed_at, collector_run_id)

poland_market_signals(id, product_id, signal_type, value numeric, value_text,
                      query_used, source_type, source_url, snapshot_key,
                      observed_at, collector_run_id)

suppliers(id, product_id, platform, url, unit_price, shipping_cost,
          moq, ship_days, order_count, observed_at)

-- OCENY I DOWODY ---------------------------------------------------------
score_weights(id, version, weights jsonb, thresholds jsonb, active, created_at)

scores(id, product_id, weights_version, computed_at,
       organic_proof, momentum, creator_diversity, buying_intent,
       commercial_validation, poland_gap, creative_potential, economics,
       risk_score, winner_score, confidence_score,
       coverage numeric, gates_passed jsonb, component_reasons jsonb)
       -- IMMUTABLE: nowy wynik = nowy wiersz

evidence_claims(id, product_id, score_id, claim_key, value_num, value_text,
                unit, source_type, source_url, snapshot_key,
                observed_at, collector_run_id, confidence)

evidence_packs(id, product_id, score_id, built_at, model, payload jsonb,
               validation_status, missing_claims text[])

analyses(id, product_id, stage, model, prompt_hash, input_tokens,
         output_tokens, cost_usd, latency_ms, status, output jsonb, created_at)

-- DECYZJE ----------------------------------------------------------------
rankings(id, product_id, score_id, tier, rank, period_start, period_end)
   -- tier: 'high_conviction' | 'watch' | 'rejected'

rejections(id, product_id, score_id, reason_code, reason_text,
           winner_score, confidence_score, rejected_at)
   -- reason_code ENUM: SINGLE_CREATOR_VIRAL | DECLINING_MOMENTUM | PL_SATURATED
   --   | NO_MARKET_SIGNAL | MARGIN_TOO_LOW | REGULATORY_BLOCKER | IP_RISK
   --   | FRAGILE_HIGH_RETURNS | NOT_SOURCEABLE | INSUFFICIENT_EVIDENCE
   --   | NOT_TRANSFERABLE_PL | COMMODITIZED | PAID_SEEDING_SUSPECTED

watchlist(id, product_id, added_at, promotion_requirements jsonb, note)
   -- promotion_requirements = CZEGO KONKRETNIE BRAKUJE, żeby awansować

alerts(id, product_id, alert_type, payload jsonb, created_at, seen_at)

-- LEARNING LOOP (schemat gotowy w V1, wypełniany od Fazy 3) --------------
experiments(id, product_id, started_at, ended_at, channel, budget, status, notes)
experiment_results(id, experiment_id, day, impressions, clicks, ctr, cpc,
                   spend, orders, revenue, cvr, cpa, roas, returns, margin)

settings(key, value jsonb, updated_at)
pipeline_runs(id, kind, started_at, finished_at, status,
              stage_stats jsonb, total_cost_usd)
```

**Indeksy:** `content_items(published_at DESC)`, `content_items(creator_id)`, `product_content_links(product_id)`, `products USING ivfflat(embedding vector_cosine_ops)`, `products USING gin(canonical_name gin_trgm_ops)`, `metric_observations` partycje + `(content_item_id, observed_at DESC)`, `scores(product_id, computed_at DESC)`, `evidence_claims(product_id, claim_key)`, `poland_market_signals(product_id, signal_type, observed_at DESC)`.

**Zasada niezmienności:** `scores`, `evidence_claims`, `metric_observations`, `rejections` są append-only. Nic się nie nadpisuje — historia ocen jest tym, co pozwoli później zmierzyć, czy system się poprawia.

---

## 11. Dashboard

| Widok | Zawartość |
|---|---|
| **HOME** | TOP WINNERS TODAY — karty: nazwa, Winner, Confidence, Organic Proof, Momentum + trend direction, Poland Gap + etykieta saturacji, Risk. Nad listą: „przeanalizowano N sygnałów, odrzucono M, zakwalifikowano K”. Zero wyników = jawny komunikat z uzasadnieniem. |
| **DISCOVER** | Wszystkie produkty, filtry (kategoria, kraj, trend, score, saturacja), sortowanie, wyszukiwanie po aliasach. |
| **PRODUCT** | Pełny Evidence Pack: rozbicie score'ów z uzasadnieniami, wykres tygodniowy, TOP materiały z miniaturami, cytaty komentarzy, tabela rynku PL, ryzyka, **sekcja UNKNOWNS**, eksport MD/PDF. |
| **WATCHLIST** | Produkty z jawną listą „czego brakuje do awansu” (np. „potrzeba 3 kolejnych niezależnych twórców” / „brak dostawcy”). |
| **REJECTED** | Baza odrzuceń z kodem powodu, filtrowalna. Nic nie znika. |
| **SOURCES** | Stan każdego kolektora: ostatni run, sukces/porażka, pobrane itemy, koszt, awarie. |
| **SETTINGS** | Wagi (z podglądem: „jak zmieni się ranking”), progi bramek, kraje, kategorie, budżet AI, kadencja. |

---

## 12. Alerty

Trzy typy, z **histerezą** (warunek musi utrzymać się przez 2 kolejne przebiegi — inaczej szum):
1. `THRESHOLD_CROSSED` — produkt przekroczył próg HIGH-CONVICTION.
2. `ACCELERATION` — z-score tygodniowego wzrostu > 2 w ostatnich 72 h.
3. `PL_COMPETITOR_APPEARED` — pojawił się polski reklamodawca lub oferta na obserwowany produkt (to alert *pilności*: okno się zamyka).

Limit: max 3 alerty dziennie, priorytetyzowane po Winner × Confidence.

---

## 13. Plan MVP — kolejność implementacji i kryteria odbioru

Po każdej fazie: testy + przegląd realnych danych + raport dla Ciebie. Faza nie jest „zrobiona”, dopóki kryterium odbioru nie jest zmierzone.

### FAZA 1 — Fundament i dowód organiczny (~2–3 tygodnie)
| # | Zakres | Kryterium odbioru |
|---|---|---|
| 1.1 | Monorepo, DB, migracje, seed taksonomii | migracje przechodzą w obie strony |
| 1.2 | Interfejs `Collector` + adapter YouTube (najstabilniejszy) | 1 000 realnych materiałów w bazie z metrykami |
| 1.3 | Adaptery TikTok + Instagram (Apify) | ≥90% skuteczność pobrań na próbce 500 |
| 1.4 | Cheap filter + product detection | ręczna kontrola 100 sztuk: precyzja detekcji ≥ 0.85 |
| 1.5 | Normalizacja + deduplikacja | **zbiór 200 oznaczonych par: precyzja ≥ 0.95** |
| 1.6 | Agregacja sygnałów + rollupy | wyniki zgodne z ręcznym przeliczeniem na 10 produktach |
| 1.7 | Organic Proof + Creator Diversity + bramki G1–G4 | ranking TOP 20 zgodny z Twoją intuicją w ≥70% |
| 1.8 | Evidence Pack v1 + walidator cytowań | 0 twierdzeń bez `source_url` |
| 1.9 | Dashboard: HOME + PRODUCT + REJECTED | działa na realnych danych |

**Wynik fazy 1:** system realnie znajduje produkty z twardym dowodem organicznym i potrafi uzasadnić każdą liczbę.

### FAZA 2 — Momentum, Polska, decyzja (~2–3 tygodnie)
2.1 Momentum (cohort velocity) + trend direction · 2.2 Refresh metryk → tracked velocity · 2.3 Comment intent + kalibracja bazowej stopy per kategoria · 2.4 Commercial validation + sourcing/landed cost · 2.5 **Poland Gap** (Allegro API + SERP PL + Ads PL + social PL + test popytu) · 2.6 Risk + bramki G5–G9 · 2.7 Creative Potential · 2.8 Winner + Confidence + pełne bramki · 2.9 Deep analysis (Opus) + final verification · 2.10 Dashboard: DISCOVER, WATCHLIST, SOURCES, SETTINGS

**Kryterium odbioru fazy 2 — backtest:** 15 produktów, które w PL faktycznie sprzedawały w latach 2024–2025, i 15, które padły. System przetwarza dane z okna *sprzed* ich sukcesu. Wymóg: **mediana Winner Score winnerów istotnie wyższa niż flopów, przy ≤2 flopach w TOP 10.** Bez tego wagi są tylko zgadywaniem — z tym mamy punkt odniesienia do kalibracji.

### FAZA 3 — Automatyzacja i uczenie (~2 tygodnie)
3.1 Alerty z histerezą · 3.2 Cron + budżety + monitoring kosztów · 3.3 `experiments` / `experiment_results` + ręczny wpis wyników (CTR/CPC/CVR/CPA/ROAS/zwroty/marża) · 3.4 Raport „cechy produktów, które faktycznie sprzedawały” · 3.5 Adaptacyjne wagi — **dopiero po ≥20 realnych testach**, jako propozycja do Twojej akceptacji, nie automat.

Bez ML w V1. Najpierw dobre dane.

---

## 14. Ryzyka i ograniczenia

**Techniczne**
- **Instagram** to najsłabsze ogniwo: brak publicznego API, brak `saves`/`shares`, największa awaryjność scrapingu. Mitygacja: TikTok+YT jako motor objętości, IG jako potwierdzenie, adapter wymienny (zmiana dostawcy = jeden plik).
- **Momentum wymaga historii.** Cohort velocity daje sensowny sygnał od dnia 1, ale pełna dokładność przychodzi po 3–4 tygodniach zbierania. To okres rozbiegu, nie wada.
- **Views ≠ organiczność.** Boostowane posty i spark ads wyglądają jak organik. Mitygacja: wymóg dywersyfikacji twórców, detektor sygnatury kampanii, flaga `PAID_SEEDING_SUSPECTED`.
- **Google Trends** dla niszowych fraz PL zwraca szum. Dlatego jest jedną z czterech przesłanek popytu, nigdy jedyną.
- **Zmiany po stronie platform** popsują kolektory — stąd widok SOURCES i alarmowanie o cichych awariach (kolektor zwracający 0 wyników to błąd, nie „brak produktów”).

**Merytoryczne**
- Poland Gap ma **najwyższą niepewność** z całego systemu — dane o polskim rynku są rozproszone. Dlatego ma osobny test istnienia popytu i mocno wpływa na Confidence.
- Backtest z fazy 2 opiera się na małej próbce (30). Da kierunek kalibracji, nie statystyczny dowód.
- System szacuje **prawdopodobieństwo**, nie pewność. Stąd `HIGH-CONVICTION TEST` — najwyższy uczciwy poziom to „to zasługuje na Twój budżet testowy”, a nie „to jest winner”.

**Prawne i kosztowe**
- Zbieramy wyłącznie dane publiczne, minimalizujemy dane osobowe (publiczny handle + liczniki, bez profilowania osób), respektujemy limity dostawców.
- Sprzedaż w EU: **GPSR** (od XII 2024) nakłada obowiązki na importera — dokumentacja bezpieczeństwa, dane producenta, oznaczenia. To realny filtr, dlatego jest bramką G5, a nie przypisem.
- Szacunkowy koszt miesięczny przy pełnym pipeline: scraping ~350–1000 PLN, LLM ~150–500 PLN, infrastruktura ~120–250 PLN. **Razem ~600–1750 PLN/mies.** Główny driver to objętość scrapingu — regulowana kadencją i liczbą hashtagów.

---

## 15. Czego system celowo NIE robi

- Nie generuje listy 500 produktów.
- Nie ocenia produktu na podstawie jednego wiralnego filmu (bramka G3).
- Nie traktuje reklam jako dowodu organicznego (osobne kategorie sygnałów).
- Nie traktuje komentarzy jako dowodu sprzedaży (osobna sekcja Evidence Pack).
- Nie zakłada, że brak wyników w PL = okazja (test popytu, §7.6 krok 3).
- Nie wypełnia braków szacunkami — `UNKNOWN` / `INSUFFICIENT EVIDENCE`.
- Nie mówi „to jest winner”. Mówi: `HIGH-CONVICTION TEST` / `WATCH` / `REJECT`.

---

## 16. Pytania do decyzji przed startem implementacji

1. **Budżet miesięczny na źródła danych** — determinuje objętość zasiewu (ile hashtagów × ile krajów × jaka kadencja).
2. **Kategorie startowe** — pełne spektrum czy 3–5 kategorii (dom, gadżety, akcesoria auto, zwierzęta, sport)? Zawężenie znacząco poprawia trafność w V1.
3. **Instagram na starcie czy w drugiej kolejności?** Sugeruję YT+TikTok w fazie 1, IG w 1.3 — inaczej najbardziej awaryjne źródło blokuje cały fundament.
4. **Hosting bazy** — Neon czy Supabase (jeśli chcesz od razu auth i storage).
5. **Backtest** — czy dasz listę 15 produktów, które w PL sprzedawały, i 15, które padły? To najmocniejsza rzecz, jaką można zrobić dla kalibracji wag.

---

**Status: czekam na akceptację architektury. Implementacji nie rozpoczynam.**
