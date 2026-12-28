# BTCUSD „RENTGEN VISION” — MASTER HUB: ARCHITEKTURA SYSTEMU I KSIĘGA ZJAWISK

> **Rola dokumentu:** Wspólny dokument referencyjny przypięty do Projektu **BTCUSD Rentgen Vision**. Definiuje fundamentalną tezę, zasady pracy koncepcyjnej, docelowy ekosystem strumieni danych, żywą **Księgę Zjawisk Mikrostruktury**, granice **8 Wątków Badawczych** oraz format **Karty Specyfikacji Modułu** do syntezy narzędzi i hybryd w Wątku Głównym (Wątek 0).

---

## 1. Wizja, Fundamentalna Teza i Zasady Pracy w Projekcie

### Sedno problemu: Iluzja płynności vs. Inżynieria Wsteczna Procesów HFT
* W okresach podwyższonej zmienności **90–95% komunikatów aktualizujących książkę L2 na rynkach krypto to nie realna chęć zawarcia transakcji, lecz szum algorytmiczny** (migotanie zleceń *flickering*, masowe anulowania i repozycjonowanie w oknach sub-50ms).
* Algorytmy HFT, Market Makerzy (MM) oraz instytucjonalne silniki egzekucyjne nie działają jednak w próżni — operują w **ciągłej pętli sprzężenia zwrotnego z innymi algorytmami**. Ponieważ są to procesy oparte na kodzie (timerach, kwantowaniu paczek, limitach ryzyka inwentarza, arbitrażu opóźnień), zostawiają **powtarzalne ślady behawioralne (*behavioral fingerprints*)**, które można odtworzyć matematycznie, zanim ich skutek pojawi się na świecy cenowej.
* **Podwójna natura szumu L2:** zamiast ślepo „kasować” 90–95% aktywności, rozszczepiamy mikrostrukturę na trzy komplementarne warstwy:
  1. **Twardy Rdzeń (*Sticky Book*):** realny kapitał pasywny, który przetrwa próbę czasu oraz próbę zbliżenia ceny (*proximity survival*).
  2. **Ciemna Masa (*Dark / Hidden Liquidity*):** płynność celowo ukryta przed gołym okiem w L2 (icebergi natywne i API z jitterem, elastyczne poduszki strefowe, snajperzy IOC, bariery arbitrażowe i opcyjne).
  3. **Warstwa Behawioralna MM (*Ephemeral / Churn Layer*):** migotanie i ucieczki płynności wykorzystywane jako wyprzedzający barometr strachu, toksyczności przepływu (*adverse selection*) i przejść fazowych książki.

### Filozofia narzędzia
* Budujemy **modularny arsenał wyspecjalizowanych narzędzi i estymatorów quant**, które można testować pojedynczo na danych historycznych oraz łączyć w **hybrydy wyższego rzędu**.
* System **nie podejmuje automatycznych decyzji za tradera** — tworzy na wykresie cTradera **„Rentgen Vision”** (zakotwiczone w osi ceny i czasu nakładki tomograficzne, pola prawdopodobieństwa poziomów cenowych i zsynchronizowany HUD), odsłaniając stan faktyczny kreujący cenę w krótkim okresie.

### Zasady obowiązujące w wątkach fazy koncepcyjnej (Wątki 1–8)
1. **Brak przedwczesnego kodu i sztywnych schematów klas:** najpierw wypracowujemy głęboką matematykę, fizykę zjawisk i nieszablonowe estymatory.
2. **Tryb eksploracji przed selekcją:** w pierwszej fazie otwieramy szerokie spektrum kreatywnych rozwiązań; rygorystyczną falsyfikację przeprowadzamy na etapie walidacji statystycznej.
3. **Granica infrastruktury:** nie zajmujemy się WebSocketami, scraperami ani bazami danych — zakładamy pełną dostępność potrzebnych strumieni sub-sekundowych (>10–1000 Hz, bieżących i historycznych) z wielu giełd jednocześnie.

---

## 2. Docelowy Ekosystem Strumieni Danych („Bill of Materials”)

### Strumienie bazowe (Multi-Venue: Spot + Perpetual / Futures, z `exchange_ts` i `sequence_id`)
1. **`depth` (L2 diffs + snapshoty kontrolne):** pełna dynamika zmian na poziomach książki.
2. **`bookTicker` (unthrottled BBO):** każda zmiana najlepszego Bid/Ask w rozdzielczości sub-10ms.
3. **`trade` (surowe pojedyncze matchowania):** cena, wolumen, strona agresora (`isBuyerMaker`), `trade_id` — kluczowe dla bilansu *Cancel vs. Fill* i tomografii granulacji kolejki FIFO.
4. **`markPrice`, `indexPrice`, `fundingRate` / `predictedFunding`:** wycena referencyjna derywatów, wyzwalacze likwidacji i koszt lewara.
5. **`openInterest` oraz `forceOrder`:** stan zaangażowania lewarowanego i publiczne flagi likwidacji.

### Strumienie mnożników przewagi (Alpha Streams)
6. **Powierzchnia opcji BTC i ekspozycja Gamma (Deribit 0DTE/1DTE GEX + taśma opcyjna):** przeliczanie wymuszonego delta-hedgingu animatorów opcyjnych na niewidoczne w L2 ściany stabilizujące (*Positive Gamma*) lub strefy akceleracji kaskad (*Negative Gamma*).
7. **Krzywa terminowa kontraktów datowanych (*Quarterly Futures*) oraz kontrakty CME:** czysty barometr instytucjonalnego popytu na bazę (*Cash & Carry*) i przepływów sesji makro/ETF.
8. **Mikrostruktura czystego USD i par stablecoinowych (`BTC/USD`, `BTC/USDC`, `BTC/FDUSD` vs `BTC/USDT` + pegi `USDT/USD`, `USDC/USD`):** oddzielenie realnego kapitału fiat od szumu bezprowizyjnych pętli MM.
9. **Taśma transakcji blokowych (`Block Trades / RFQ Prints`):** wczesne wykrywanie dużych pozycji pozagiełdowych przed uderzeniem ich hedgingu w publiczny arkusz L2.
10. **Referencyjny strumień pełnego L3 (*Market-by-Order*, np. Coinbase / Bitstamp / Kraken):** soczewka kalibracyjna z prawdziwymi `order_id` do strojenia modeli „syntetycznego L3” na giełdach L2.

---

## 3. Księga Zjawisk Mikrostruktury (22 Zjawiska w 4 Domenach)

### Domena I: Gry pasywne, iluzje i manipulacje kolejką ( głównie Wątek 1 )
1. **Deceptive Spoofing & Dynamic Layering** — jednostronne schodkowe nawisy wypychające Microprice pod egzekucję z drugiej strony, wycofywane bez zewnętrznego impulsu cenowego.
2. **Phantom Pull (Obronna ewakuacja MM)** — nagłe wyparowanie płynności na ticki przed kontaktem wywołane skokiem toksyczności przepływu.
3. **Vacuum-Assisted Ignition (*Flipping / Podpalenie przez wycofanie*)** — utrzymywanie dużej ściany hamującej cenę, po czym jej anulowanie w tej samej milisekundzie co własny agresywny sweep w otwartą próżnię.
4. **Queue Jumping / Sub-tick Pennying** — narastanie drobnych zleceń o 1–2 ticki przed ścianą (potwierdzenie jej wiarygodności przez inne boty) vs ich paniczna ucieczka (wczesny zwiastun przełamania).
5. **Quote Stuffing / Flicker Jamming** — bombardowanie poziomów zmianami sub-50ms zaburzające estymatory zmienności u konkurencyjnych automatów.
6. **Corridor Pinning (Korytarzowanie ceny)** — dwie zsynchronizowane ściany Bid i Ask jednego podmiotu trzymające cenę w wąskim kanale (np. pod wygasanie opcji lub settlement fundingu).

### Domena II: Ukryta płynność i mechaniki obrony ( głównie Wątek 2 )
7. **Native & Jittered API Icebergs** — natywne dolewki silnikowe (`0 ms`) oraz syntetyczne algorytmy API losujące czas i rozmiar odświeżenia po egzekucji.
8. **Elastic Zone Cushioning (Strefowa poduszka absorpcyjna)** — rozproszona, sprężysta absorpcja w pasie cenowym bez pojedynczego widocznego muru.
9. **IOC Counter-Sniper Barrier** — pusta książka L2 broniona niewidzialnie za pomocą deterministycznych kontrataków zleceniami agresywnymi IOC po przekroczeniu progu.
10. **Arbitrage-Backed Synthetic Wall** — pozorna niewidzialna obrona na Perpie napędzana przez boty arbitrażowe hedgujące się o realną ścianę na Spocie.
11. **Stepping-Up / Stepping-Down Absorption** — ściana, która po przyjęciu uderzenia odbudowuje się i przesuwa za ceną (agresywna akumulacja pasywna).
12. **Hollow Wall Survival (Ściana-wydmuszka)** — poziom formalnie obroniony, lecz wewnętrznie wydrenowany z rezerwy i gotowy do pęknięcia przy kolejnym teście.

### Domena III: Drapieżna egzekucja i ślady wielorybów ( głównie Wątek 2 )
13. **Ping-then-Pounce (Sondowanie płynności)** — mikro-zlecenia testujące czas reakcji MM lub obecność iceberga na 5–50 ms przed głównym uderzeniem.
14. **Notional / POV Algorithmic Slicing** — programy instytucjonalne (TWAP/VWAP/POV) zdradzające się kwantowaniem w okrągłych kwotach USD lub stałym udziałem w obrocie.
15. **Multi-Venue SOR Sweep Constellation** — zsynchronizowany ostrzał kilku giełd jednocześnie przez instytucjonalny Smart Order Router.
16. **Engineered Stop-Run (Polowanie na płynność)** — celowe przepchnięcie ceny małym kosztem przez próżnię w klaster Stop-Lossów, aby użyć wywołanej lawiny do zajęcia dużej pozycji przeciwnej.
17. **MM Inventory Unwind Skew** — wymuszone przekoszenie kwotowań przez przeciążonych towarem market makerów po jednostronnym impulsie.

### Domena IV: Sprzężenia międzyrynkowe, lewar i pamięć strukturalna ( Wątki 3, 4, 5 )
18. **Spot-Led Accumulation vs. Perp-Led Hollow Move** — ruch napędzany kapitałem bazowym vs kruchy rajd lewarowany przy pasywnej dystrybucji na Spocie.
19. **Basis Arbitrage Flow Masking** — zsynchronizowane przeciwstawne uderzenia Spot/Perp będące neutralnym deltowo otwieraniem/zamykaniem bazy, a nie zakładem kierunkowym.
20. **Mark–Last Dislocation & Cascade Loop** — rozszczepienie ceny transakcyjnej i `markPrice` napędzające samopodtrzymującą się pętlę likwidacji.
21. **Gamma Pinning vs. Negative-Gamma Squeeze** — tłumienie lub gwałtowne przyspieszanie ruchu ceny przez mechaniczny delta-hedging rynku opcji.
22. **Funding Settlement Gaming & Microstructure Scars** — manipulacje wokół okien 8h fundingu oraz trwałe blizny / niedokończone aukcje po ekstremalnych dyslokacjach płynności.

---

## 4. Zasada „Fizyki Rozbieżności” (*Divergence Physics*)

W nieliniowej mikrostrukturze pokrewne wielkości fizyczne (prędkość ceny, pęd delty, częstotliwość uderzeń paczek, tempo drenażu głębi, prędkość anulowań, ciśnienie statyczne vs kinetyczne) **nie są redundantnymi synonimami**. Choć przez 85% czasu są skorelowane, największa przewaga informacyjna pojawia się w **15% momentów, gdy zaczynają się od siebie rozchodzić** (np. ekstremalna prędkość delty przy zerowej prędkości ceny = ukryta absorpcja; ekstremalna prędkość ceny przy małej delcie = próżnia/ucieczka MM; gwałtowny skok entropii anulowań przy zamrożonej cenie = przed-wybiciowe wrzenie książki).

---

## 5. Katalog 12 Warstw Probabilistycznych i Tomograficznych „Rentgen Vision”

1. **Tomografia Prawdy vs. Iluzji $P_{\text{real}}(p)$** — rozdział widocznej książki na twardy rdzeń i mgłę HFT.
2. **Mapa Ciemnej Masy $\widehat{M}\sb{\text{dark}}(p)$** — rekonstrukcja ukrytych icebergów, poduszek, snajperów IOC i ścian Gammy.
3. **Asymetryczny Stożek Kosztu Ruchu (*Path of Least Resistance*)** — stosunek realnego kapitału potrzebnego na ruch $+\Delta P$ względem $-\Delta P$.
4. **Chmura Prawdopodobieństwa Dotarcia $P_{\text{reach}}(p, \tau)$** — gęstość pierwszego przejścia, tunele szybkiego przelotu i strefy lepkości.
5. **Trójstanowy Rozkład Kontaktu ($P_{\text{bounce}}$ / $P_{\text{break}}$ / $P_{\text{pin}}$)** — dynamiczne szanse zachowania ceny przy interakcji z barierą lub blizną.
6. **Horyzont Wyczerpania Impulsu $P_{\text{exhaustion}}(p, t)$** — teoretyczny zasięg wygaśnięcia trwającej fali (szczyty i dołki pędu).
7. **Mapa Zapalników Kaskadowych $P_{\text{cascade}}(p)$** — szacowane klastry wymuszonej płynności agresywnej (likwidacje i Stop-Lossy).
8. **Wektory Migracji Płynności (*Orderflow Optical Flow*)** — wizualizacja ruchu dużych bloków kapitału po drabince cenowej.
9. **Radar Przejść Fazowych MM (*Pre-Breakout Boil Gauge*)** — detektor przejścia książki ze stanu krystalicznego we wrzenie przed wybiciem.
10. **Kompas Przewodnictwa i Lead–Lag (*Driver Attribution HUD*)** — atrybucja sterowania ceną (Spot USD vs Perp USDT vs CME/Opcje vs Arbitraż).
11. **Ślad Aktywnych Programów Wielorybów (*Parent-Order Footprint*)** — kierunek, rytm i tempo (`$/min`) pracujących w tle algorytmów TWAP/VWAP/POV.
12. **Mapa Pamięci i Polaryzacji Blizn (*Scar Polarity Overlay*)** — zakotwiczone strefy historycznych anomalii z polaryzacją (*magnes* vs *bariera*) i stopniem rozładowania.

---

## 6. Siatka i Granice 8 Wątków Badawczych (+ Wątek 0)

| Wątek | Nazwa Wątku | Ścisła granica odpowiedzialności |
| :--- | :--- | :--- |
| **Wątek 0** | **Master Hub & Księga Zjawisk** | Spójność całego systemu, katalog zjawisk, zbieranie Kart Specyfikacji z Wątków 1–8 i łączenie narzędzi w hybrydy. |
| **Wątek 1** | **Tomografia L2/L3, Odsiew Iluzji i Gry Kolejkowe** | Widoczna płynność pasywna, rozdział Sticky/Ephemeral, syntetyczne L3, Cancel vs Fill, Proximity Survival, migracja ścian (Optimal Transport), spoofing/layering/pulls/flipping. |
| **Wątek 2** | **Ukryta Masa, Icebergi i Algorytmy Wielorybów** | 7 klas ukrytej płynności, wyczerpanie rezerwy iceberga, DNA programów TWAP/VWAP/POV, konstelacje SOR, Ping-then-Pounce, Stop-Runs, przekoszenie inwentarza MM. |
| **Wątek 3** | **Fizyka, Termodynamika i Mechanika Rozbieżności** | Wielopoziomowy nacisk, Real Cost-to-Move, próżnie, wielokanałowa kinematyka, temperatura/entropia i przejścia fazowe książki, pełna macierz Fizyki Rozbieżności. |
| **Wątek 4** | **Ekologia Międzyrynkowa — Spot, Perp, Gamma i Kaskady** | Driver Attribution, Lead–Lag multi-venue, separacja arbitrażu bazy i par zero-fee, macierz OI/Basis/Funding, rekonstrukcja kaskad likwidacji, wpływ opcji (GEX i Block Trades). |
| **Wątek 5** | **Reżimy Adaptacyjne Rynku i Pamięć Strukturalna (Blizny)** | Ciągły tensor Reżimu Rynku, dynamiczny bucketing i asymetryczne ważenie Bid/Ask, fizyka powstawania Blizn, polaryzacja (magnes vs bariera) i prawa wygaszania pamięci. |
| **Wątek 6** | **Pola Prawdopodobieństwa, Kontakt i Ekstrema** | Stochastyczne modele ruchu w niejednorodnej książce, matematyka pól $P_{\text{reach}}$, $P_{\text{bounce/break/pin}}$, $P_{\text{cascade}}$ oraz teoretycznych ekstremów $P_{\text{exhaustion}}$. |
| **Wątek 7** | **Fuzja Wieloczęstotliwościowa i Laboratorium Walidacji** | Łączenie ms z 1s/5s w czasie ciągłym, kompensacja jittera/out-of-order, dynamiczny Basis Alignment na wykres cTradera, protokół testów historycznych i ewolucji hybryd. |
| **Wątek 8** | **Architektura Wizualna „Rentgen Vision” i HUD (cTrader)** | Semantyka wizualna zakotwiczonych nakładek na osi ceny/czasu, projekt kokpitu HUD, przełączalne soczewki tematyczne, higiena poznawcza i płynność renderowania. |

---

## 7. Szablon „Karty Specyfikacji Modułu” (do wklejenia z powrotem do Wątku 0)

Po zakończeniu etapu koncepcyjno-matematycznego w dowolnym wątku (1–8), poproś w tamtym czacie o wygenerowanie podsumowania według poniższego wzoru:

1. **Nazwa Wątku / Modułu i wybrane narzędzia (estymatory):** ...
2. **Wymagane wejścia (strumienie surowe oraz wyjścia z niższych wątków):** ...
3. **Kluczowe formuły koncepcyjne i mechanizmy detekcji (esencja matematyczna):** ...
4. **Wyjścia modułu (wektory stanu / pola przekazywane wyżej):** ...
5. **Kandydaci na Hybrydy (z którymi narzędziami z innych wątków warto to skrzyżować):** ...
6. **Hipotezy falsyfikacyjne dla Laboratorium Walidacji (Wątek 7):** ...

---

## 8. Standard Formatowania Wzorów LaTeX (Synchronizacja GitHub ↔ PC)

> [!IMPORTANT]
> **Kluczowa uwaga przy `push` / `pull` między GitHubem a PC:** GitHub Flavored Markdown (GFM) parsuje znaki Markdowna (`_`, `*`, `\`, `|`, `)$)`) **zanim** przekaże treść do MathJax. Lokalne edytory na PC (Obsidian, VS Code, Typora, Pandoc) mają inne priorytety parsowania i mogą wyświetlać dany wzór poprawnie lokalnie, mimo że na GitHubie się rozpadnie — i odwrotnie (składnia specyficzna dla GitHuba `` $`...`$ `` / ```` ```math ```` nie jest natywnie obsługiwana np. w Obsidianie). Trzymaj się poniższej tabeli przy każdej edycji i synchronizacji.

| Zjawisko / element | Niebezpieczne (psuje się na GitHubie lub PC) | Bezpieczny standard w repozytorium | Zgodność |
| :--- | :--- | :--- | :--- |
| Indeks po `}`, `)`, `]`, `+`, `-` w `$...$` | `$\widehat{M}_{\text{dark}}$`, `$\mathbf{R}_t$` (GFM otwiera `<em>`) | `$\widehat{M}\sb{\text{dark}}$`, `$\mathbf{R}\sb{t}$` | GitHub + PC |
| Gwiazdka / sprzężenie w `$...$` | `$p^* + j^*$` (GFM otwiera `<em>`) | `$p^{\ast} + j^{\ast}$`, `$\ast$` | GitHub + PC |
| Cienkie/średnie odstępy i brakujący `\!` | `\,`, `\;`, `\:`, `\!` (GFM ucina `\`) | `\thinspace`, `\thickspace`, `\medspace` (usuwać `\!`) | GitHub + PC |
| Klamry, norma, podkreślenie w tekście wzoru | `\{`, `\}`, `\|`, `\_` (GFM ucina `\`) | `\lbrace`, `\rbrace`, `\Vert`, `\textunderscore` | GitHub + PC |
| Zakończenie wzoru `)$)` w nawiasie | `($\sigma(t)$)` (bug parsera GFM) | `($\sigma(t){}$)` (niewidoczna pusta grupa) | GitHub + PC |
| Kursywa otaczająca wzór `$...$` | `*tekst $x$ tekst*` | `*tekst* $x$ *tekst*` | GitHub + PC |
| Pionowe kreski w tabelach Markdown | `\| $\|x\| \mid y$ \|` (rozbija kolumny) | `\| $\lvert x \rvert \mid y$ \|` | GitHub + PC |
| Samodzielny wzór blokowy | jednolinijkowy `$$...$$` z `\,`/`\{` | wielolinijkowy `$$` z pustymi liniami przed i po | GitHub + PC |
| Wzór blokowy wewnątrz listy punktowanej | wcięty wielolinijkowy `   $$` (nie działa w GFM) | wcięty jednolinijkowy `   $$...$$` z pustymi liniami przed/po (z `\sb`, `\thinspace` itd.) | GitHub + PC |
| Kwoty i jednostki z dolarem `$` | `\$50k`, `(\$/min)` (GFM łączy w wzór) | `` `$50k` ``, `` `$/min` `` | GitHub + PC |
| Wzór zawierający `\%`, `\&` lub macierz `\\` | zwykłe `$...$` / `$$...$$` (GFM ucina `\` — `%` staje się komentarzem) | inline `` $`...`$ `` lub blok ```` ```math ```` (**nie cofać do `$...$` przy edycji na PC!**) | GitHub 100% (uwaga na PC) |

### Weryfikacja renderowania GitHuba przed `push`
Przed wypchnięciem zmian z wzorami warto sprawdzić plik przez oficjalne API renderera GitHuba (wymaga zalogowanego `gh`):

```bash
gh api /markdown -X POST -f mode=gfm -F text=@sciezka/do/pliku.md | grep -n '\$'
```

Wynik nie powinien zawierać surowych znaków `$` poza znacznikami `<math-renderer>`, `<code>` oraz `<pre>`. Analogiczna przypominajka znajduje się na początku [`chats/watek_0_master_hub.md`](chats/watek_0_master_hub.md).

