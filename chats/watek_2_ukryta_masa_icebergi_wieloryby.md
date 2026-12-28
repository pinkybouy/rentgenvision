# Wątek 2: Ukryta Masa, Anatomia Icebergów i Algorytmy Wielorybów

- **Data eksportu:** 2026-12-28
- **Zakres:** Tury 1–6 (pełny, dosłowny zapis 1:1 bez kompresji kontekstu)

---

## Tura 1 — Użytkownik

# TRYB PRACY: FAZA KONCEPCYJNO-MATEMATYCZNA (WĄTEK 2 Z 8)
Jesteś moim partnerem koncepcyjnym i architektem quant (badacz mikrostruktury rynku HFT + specjalista od algorytmów egzekucyjnych instytucji). Nie pisz jeszcze kodu i nie ograniczaj się do jednego gotowego wzoru. Pracujemy w trybie kreatywnej eksploracji — szukamy nieszablonowych metod inżynierii wstecznej, które odsłaniają na rynku BTC to, co duzi gracze celowo ukrywają przed gołym okiem.

## KONTEKST CAŁEGO SYSTEMU („RENTGEN VISION” BTCUSD)
Tworzymy modularny zestaw narzędzi quant na danych sub-sekundowych (>10–1000 Hz, multi-venue Spot i Perp: pełne L2, L3 z wybranych rynków, bookTicker, surowe pojedyncze transakcje `trade`). System ma odsłaniać realne zaangażowanie kapitału i intencje dużych graczy na wykresie cTradera. Zakładamy pełną dostępność potrzebnych strumieni danych.

## ŚCISŁY ZAKRES TEGO WĄTKU (WĄTEK 2: CIEMNA MASA, ICEBERGI I ODCISK PALCA ALGORYTMÓW WIELORYBÓW)
Ten wątek koncentruje się wyłącznie na wykrywaniu ukrytej płynności (pasywnej i aktywnej) oraz dekodowaniu zautomatyzowanych programów egzekucyjnych wielorybów i instytucji. (Odsiew podstawowego migotania L2 i spoofing mamy w Wątku 1, a relacje derywatów/opcji w Wątku 4).

Chcę, abyśmy rozwinęli i pogłębili tu następujące obszary:
1. Pełna taksonomia i detekcja 7 klas ukrytej płynności („Ciemnej Masy”):
   - Natywne icebergi silnikowe (zero-latency refill, stały kwant),
   - Syntetyczne icebergi API z celowym jitterem czasu i wielkości paczki (jak je łapać np. przez procesy samowzbudne Hawkesa i warunkową intensywność dolewek po egzekucji),
   - Elastyczne poduszki strefowe (Elastic Zone Cushioning — rozproszona absorpcja w pasie cenowym bez pojedynczego muru, anomalie lokalnej oporności cenowej względem norm średniookresowych),
   - Ukryte ściany agresywne (IOC Counter-Sniper Floors/Ceilings — pusta książka L2, ale deterministyczne kontrataki zleceniami rynkowymi/IOC po przekroczeniu progu),
   - Syntetyczne icebergi międzygiełdowe (pozorna niewidzialna obrona na Perpie napędzana przez boty arbitrażowe hedgujące się o realną ścianę na Spocie),
   - Tomografia ukrytych wielorybów w głębi kolejki FIFO z samej sekwencji rozmiarów pojedynczych matchowań w `trade`.
2. Cykl życia i wyczerpanie ukrytej rezerwy (Iceberg Depletion Hazard): jak szacować, ile towaru „zostało jeszcze pod wodą”, jak odróżniać agresywną akumulację pasywną (Stepping-Up/Down Absorption — przesuwanie odbudowywanej ściany za ceną) od ściany-wydmuszki (Hollow Wall Survival), która ledwo przetrwała i pęknie przy kolejnym teście.
3. Behavioral Fingerprinting („DNA Algorytmów Egzekucyjnych”): jak wykrywać w strumieniu transakcji pracujące w tle duże programy TWAP, VWAP, POV (Percentage of Volume) oraz Implementation Shortfall — kwantowanie po okrągłym nominale USD zamiast BTC, ukryte rytmy czasowo-wolumenowe, identyfikacja tych samych paczek na kolejnych poziomach.
4. Konstelacje Multi-Venue SOR (Smart Order Router) i agregacja Sweepów (Trade Burst Clustering): odróżnianie zsynchronizowanego ostrzału wielu giełd jednocześnie przez instytucjonalny router od lokalnych ruchów na jednej giełdzie.
5. Drapieżne pętle mikrostruktury i cykl inwentarza MM: wykrywanie sekwencji sondowania płynności (Ping-then-Pounce), celowych polowań na płynność (Engineered Stop-Runs pod zajęcie przeciwnej pozycji) oraz rekonstrukcja przymusowego rozładowywania towaru przez przeciążonych market makerów (Aggregate MM Inventory Unwind Skew).

Zaproponuj szeroki wachlarz koncepcji matematycznych, sygnatur statystycznych i pomysłów na dedykowane detektory dla każdego z tych punktów.

## Tura 1 — Asystent

Wchodzimy w **Wątek 2 z 8** zgodnie z architekturą zdefiniowaną w [MASTER_HUB_Architektura_i_Ksiega_Zjawisk.md](file:///home/antigravity/upload/MASTER_HUB_Architektura_i_Ksiega_Zjawisk.md). Zakładamy, że Wątek 1 dostarcza nam już oczyszczony **Twardy Rdzeń** widocznej książki $V_{\text{sticky}}(p, t)$ oraz atrybucję `Cancel vs. Fill`, a kwestie wyceny opcji (GEX) i globalnego napędu derywatów zostawiamy w Wątku 4.

Poniżej otwieram szerokie spektrum koncepcji matematycznych, nieoczywistych sygnatur mikrostrukturalnych i kandydatów na estymatory dla wszystkich 5 obszarów Ciemnej Masy i inżynierii wstecznej wielorybów.

---

## 1. Taksonomia i Detekcja 7 Klas Ukrytej Płynności („Ciemnej Masy” $\widehat{M}\sb{\text{dark}}(p, t){}$)

Punktem wyjścia dla całej tomografii Ciemnej Masy jest **zasada zachowania masy na poziomie cenowym $p$**. W jawnej książce bez ukrytych dolewek każde agresywne uderzenie $V_{\text{trade}}(p)$ musi spełniać nierówność drenażu względem stanu sprzed transakcji. Każde złamanie tej zasady — w czasie zerowym, z opóźnieniem przyczynowym, przestrzennie w pasie cenowym, kontratakiem agresywnym lub międzygiełdowo — demaskuje jedną z **7 klas ukrytej płynności** *(uzupełniam listę o brakującą siódmą klasę mikrostrukturalną: warunkową płynność „Just-in-Time” / Shadow Pegs, domykającą pełną siatkę 7 klas bez wchodzenia w ściany Gammy z Wątku 4)*.

### Klasa 1: Natywne Icebergi Silnikowe i Zlecenia `True Hidden` (*Zero-Latency Engine Refill*)
* **Fizyka silnika giełdy:** Występują tu dwa podtypy:
  1. **Peak-Replenished Iceberg:** Silnik przechowuje całkowity rozmiar $Q_{\text{tot}}$ i eksponuje wierzchołek $q_0$. Gdy agresor wyzeruje bieżący wierzchołek, silnik **atomowo** (w tym samym cyklu matchowania, $\Delta t_{\text{exchange}} = 0$, w obrębie jednego lub sąsiedniego `sequence_id`) wstawia kolejne $q_0$ **na koniec kolejki FIFO** na poziomie $p$.
  2. **True Zero-Display Hidden (np. Bitfinex, Deribit, Coinbase):** $q_0 = 0$. Transakcje w `trade` drukują się wewnątrz spreadu BBO lub na poziomie $p$, podczas gdy widoczne `depth` na tym poziomie wynosi zero lub w ogóle nie maleje po transakcji.
* **Koncepcje detektorów:**
  * **Atomowy Nadmiar Egzekucji (*Atomic Fill-to-Depth Surplus*):** Dla pojedynczej paczki uderzeniowej $\mathcal{B}\sb{k}$ (zgrupowanej po wspólnym `exchange_ts` agresora):

    $$S_{\text{native}}(p, \mathcal{B}\sb{k}) = \max\left(0,\thickspace \sum_{i \in \mathcal{B}\sb{k}} v_i^{\text{trade}}(p) - \Big(V_{\text{L2}}(p, t_{\mathcal{B}\sb{k}}^-) - V_{\text{L2}}(p, t_{\mathcal{B}\sb{k}}^+)\Big)\right)$$

    Każde $S_{\text{native}} > 0$ bez zewnętrznego zdarzenia `add` spoza pętli matchowania to twardy dowód ukrytej masy silnikowej.
  * **Spektralny Grzebień Modułowy (*Fourier Comb / Dirichlet Phase Coherence*):** Gdy duży agresor „przewierca” poziom z natywnym icebergiem, wierzchołek $q_0$ cyklicznie wraca na koniec kolejki i jest wielokrotnie matchowany w tej samej milisekundzie. Zamiast szukać dokładnych równości, przepuszczamy sekwencję rozmiarów pojedynczych matchowań $\lbrace v_j\rbrace$ przez filtr koherencji fazowej:

    $$\Phi(\omega) = \frac{1}{N} \left| \sum_{j=1}^N \exp\left(i \frac{2\pi v_j}{\omega}\right) \right|^2$$

    Ostry pik rezonansowy w $\omega^{\ast} = q_0$ (wraz z harmonicznymi) natychmiast identyfikuje dokładny kwant wierzchołka iceberga nawet w tłumie drobnych zleceń.

### Klasa 2: Syntetyczne Icebergi API z Celowym Jitterem Czasu i Rozmiaru
* **Fizyka procesu:** Instytucjonalne serwery egzekucyjne (Talos, FalconX, desk własny wieloryba) unikają natywnych icebergów giełdowych, aby nie zdradzać stałego $q_0$. Serwer nasłuchuje potwierdzenia `Fill` (opóźnienie pętli sieciowej $\tau_{\text{RTT}} \in [1\text{ ms}, 35\text{ ms}]$) i wysyła nowe zlecenie `Limit` z losowym opóźnieniem $\Delta t_k = \tau_{\text{RTT}} + \varepsilon_k^{(t)}$ oraz zaburzonym rozmiarem $q_k = \bar{q}(1 + \varepsilon_k^{(q)})$.
* **Koncepcje detektorów:**
  * **Dwuwymiarowy Proces Hawkesa z Martwym Oknem Latencji (*Shifted-Kernel Cross-Excitation Hawkes*):** Modelujemy warunkową intensywność dolewek pasywnych $\lambda_{\text{add}}(t)$ na poziomie $p$ (lub $p \pm 1\text{ tick}$) wzbudzaną przez strumień agresywnych egzekucji $dN_{\text{fill}}(s)$:

    $$\lambda_{\text{add}}(t \mid \mathcal{H}\sb{t}) = \mu_{\text{add}}(t) + \int_0^t g_{21}(t - s)\thinspace dN_{\text{fill}}(s)$$

    Kluczowy detal HFT: klasyczne jądro wykładnicze $e^{-\beta \tau}$ zawodzi, bo maksymalizuje gęstość w $\tau = 0^+$, gdzie bot API fizycznie nie może jeszcze odpowiedzieć! Stosujemy **jądro przesuniętej Gammy / Log-Normalne z martwym czasem pętli $\tau_0$**:

    $$g_{21}(\tau) = \alpha \cdot \frac{(\tau - \tau_0)^{\kappa - 1} e^{-(\tau - \tau_0)/\theta}}{\Gamma(\kappa)\thinspace\theta^\kappa} \mathbf{1}\sb{\lbrace\tau > \tau_0\rbrace}$$

    Całka $\eta_{21} = \int_0^\infty g_{21}(\tau)\thinspace d\tau$ daje prawdopodobieństwo odświeżenia po egzekucji, a ważony wolumenem współczynnik rozgałęzienia $\eta_{21}^{(V)}$ mówi, czy bot dolewa w skali 1:1, czy dogęszcza obronę ($>1$).
  * **Test Odwróconej Selekcji Negatywnej (*Adverse-Selection Polarity Inversion*):** W normalnych warunkach w oknie `[2 ms, 150 ms]` bezpośrednio po agresywnym sweepie zwykli Market Makerzy uciekają (jądro Hawkesa `Fill -> Add` dla MM jest **hamujące**, $\alpha_{\text{MM}} < 0$, a `Fill -> Cancel` dodatnie). Syntetyczny iceberg ma **odwróconą polaryzację strachu**: systematycznie *dodaje* płynność dokładnie w najbardziej toksycznym oknie czasowym, w którym 95% rynku anuluje zlecenia. Iloraz wiarygodności (Log-Likelihood Ratio) między modelem wzbudzającym ($\alpha > 0$) a tłem uciekających MM ($\alpha_{\text{MM}} < 0$) wykrywa iceberga nawet przy $`\pm 40\%`$ szumie rozmiaru paczki.
  * **Inwariant Pod-Dyfuzyjnej Sumy Częściowej (*Anti-Drift Jitter Detector*):** Jeśli algorytm losuje paczki $q_k$, ale musi trzymać się harmonogramu blokowego (np. każda para lub czwórka paczek sumuje się do `2.00 BTC` metodą *stick-breaking*), wariancja sumy skumulowanej rośnie wolniej niż liniowo: $\text{Var}(\sum_{j=1}^k q_j) \ll k\thinspace\text{Var}(q)$, a autokorelacja opóźnienia 1 rozmiarów dolewek jest istotnie ujemna ($\text{Corr}(q_k, q_{k+1}) < 0$, wykładnik Hursta serii rozmiarów $H < 0.35$).

### Klasa 3: Elastyczne Poduszki Strefowe (*Elastic Zone Cushioning*)
* **Fizyka procesu:** Zamiast bronić pojedynczego ticka, algorytm rozkłada w pasie $\mathcal{Z} = [p_0 - \Delta, p_0]$ dynamiczną chmurę drobnych zleceń (gęsty mikro-grid absorpcyjny), na bieżąco dosiewając wewnętrzne poziomy w miarę wbijania się ceny. W L2 nie widać żadnej ściany (niska koncentracja Giniego/Herfindahla w pasie).
* **Koncepcje detektorów:**
  * **Anomalia Impedancji Przestrzennej (*Dark Cushion Amplification Ratio — DCAR*):** Mierzymy efektywną oporność cenową pasma $\mathcal{Z}$ (odwrotność lokalnej lambdy Kyle’a) i dzielimy ją przez oporność oczekiwaną z widocznego Twardego Rdzenia $V_{\text{sticky}}$ (z Wątku 1) oraz średniookresowej normy reżimowej $\bar{R}\sb{\text{regime}}$:

    $$\text{DCAR}(\mathcal{Z}, t) = \log \left( \frac{\int_{t-\Delta t}^t |dV_{\text{aggr}}(\mathcal{Z})| / \max(\epsilon, |\Delta P_{\text{mid}}|)}{R_{\text{expected}}\big(V_{\text{sticky}}(\mathcal{Z}),\thinspace \bar{R}\sb{\text{regime}}\big)} \right)$$

    Wysokie $\text{DCAR} \gg 0$ przy płaskim profilu L2 oznacza wjazd ceny w niewidzialną gąbkę kapitałową.
  * **Asymetria Współczynnika Restytucji (*Viscoelastic Rebound Ratio*):** Poduszka strefowa działa jak ściśnięta sprężyna: podczas wbijania się agresora pochłania ogromną deltę na każdy tick spadku, natomiast w ułamku sekundy po ustaniu agresji bot odtwarza wyczyszczone wyższe szczeble siatki, wypychając BBO z powrotem na krawędź strefy $p_0$ niemal zerowym kosztem wolumenu kupna:

    $$\mathcal{K}\sb{\text{spring}}(\mathcal{Z}) = \frac{|\Delta P_{\text{rebound}}| / V_{\text{aggr, rebound}}}{|\Delta P_{\text{penetration}}| / V_{\text{aggr, penetration}}} \gg 1$$

### Klasa 4: Ukryte Ściany Agresywne (*IOC Counter-Sniper Floors / Ceilings*)
* **Fizyka procesu:** Książka L2 wokół bariery $p^{\ast}$ jest celowo pusta (ochrona przed *Sub-tick Pennyingiem* innych botów). Gdy tylko cena transakcyjna lub BBO przekroczy próg $p^{\ast}$, snajper wystrzeliwuje agresywne zlecenia `IOC` / `FOK` z limitem $p^{\ast} \pm \delta$, zbijając cenę z powrotem za barierę i nie zostawiając żadnego wiszącego ogona w L2.
* **Koncepcje detektorów:**
  * **Hazard Kontrataku Brzegowego z Warunkiem Zerowego Ogona L2:** Śledzimy momenty $\tau_m$ naruszenia kandydującego progu $p^{\ast}$ i mierzymy impuls przeciwstawnej agresji w oknie $\delta t \in [0.5\text{ ms}, 40\text{ ms}]$:

    $$\mathcal{I}\sb{\text{IOC}}(p^{\ast}) = \mathbb{E}\left[ \frac{V_{\text{counter-aggr}}(\tau_m, \tau_m + \delta t)}{V_{\text{breach}}(\tau_m)} \cdot \mathbf{1}\sb{\lbrace\Delta V_{\text{L2, post}}(p^{\ast}) \approx 0\rbrace} \thinspace\middle|\thinspace P_{\tau_m} \text{ przekracza } p^{\ast} \right]$$

    Czynnik $\mathbf{1}\sb{\lbrace\Delta V_{\text{L2, post}}(p^{\ast}) \approx 0\rbrace}$ odróżnia zlecenie `IOC` (które czyści arkusz do $p^{\ast}$ i natychmiast anuluje niezrealizowaną resztę) od zwykłego zlecenia `Limit`, które zostawiłoby nawis w `depth`.
  * **Klif Czasu Przebywania (*Skorokhod Reflection Cliff*):** Empiryczna gęstość czasu przebywania ceny $f_{\text{occ}}(p) = \frac{1}{T}\int_0^T \delta(P_t - p)\thinspace dt$ wykazuje ostre urwanie (schodkową nieciągłość jak na ścianie odbijającej Skorochoda) dokładnie na $p^{\ast}$, mimo braku widocznej płynności pasywnej w L2.

### Klasa 5: Syntetyczne Icebergi Międzygiełdowe (*Arbitrage-Backed Synthetic Walls*)
* **Fizyka procesu:** Pozorna niewidzialna ściana na Perpie (np. Binance/Bybit BTCUSDT), za którą nie stoi żaden wieloryb na Perpie — stoi za nią potężny, realny mur na Spocie (np. Coinbase BTC-USD) przesunięty o bazę $b_t$. Każde uderzenie w Perpa rozszerza lokalny spread Spot–Perp o ułamek ticka, co zmusza kilkanaście botów latency-arbitrage do natychmiastowego kupna Perpa i zrzucenia ryzyka agresywnym uderzeniem w ścianę na Spocie.
* **Koncepcje detektorów:**
  * **Kowariancja Konwersji Pasywno-Agresywnej z Opóźnieniem Światłowodowym:** Niech $V_{\text{fill}, A}^{\text{passive}}(t)$ oznacza zaskakującą absorpcję na Perpie $A$, a $V_{\text{hit}, B}^{\text{aggr}}(t + \tau_{AB})$ agresywne uderzenia tego samego kierunku w ścianę na Spocie $B$ po czasie propagacji między silnikami $\tau_{AB} \in [1\text{ ms}, 20\text{ ms}]$ (lub $\sim 80\text{ ms}$ między Azją a US-East):

    $$\mathcal{C}\sb{A \to B}(\tau_{AB}) = \frac{\text{Cov}\left(V_{\text{fill}, A}^{\text{passive}}(t),\thickspace V_{\text{hit}, B}^{\text{aggr}}(t + \tau_{AB})\right)}{\text{Var}\left(V_{\text{fill}, A}^{\text{passive}}(t)\right)} \approx 1$$

  * **Dlaczego ta separacja jest krytyczna:** Taka ściana na Perpie jest **ścianą na uwięzi (*tethered wall*)** — może wyparować w `0 ms` bez ani jednej transakcji na Perpie, jeśli wieloryb na Spocie wycofa swój mur albo zapcha się limit depozytowy arbitrażystów. Jej wyczerpanie musimy więc liczyć na arkuszu źródłowym $B$, nie na cieniu $A$!

### Klasa 6: Tomografia Ukrytych Wielorybów w Głębi Kolejki FIFO z Granulacji `trade`
* **Fizyka silnika matchującego:** Na giełdach L2 widzimy tylko sumę `120 BTC` na poziomie $p$. Jednak silniki giełdowe (Binance, Bybit, OKX, Coinbase) przy matchowaniu **jednego dużego agresora** przeciwko $K$ spoczywającym w kolejce FIFO zleceniom Maker generują **$K$ osobnych rekordów `trade`** (każdy z kolejnym `trade_id`, tym samym `exchange_ts` i stałym `isBuyerMaker`)!
* **Koncepcje detektorów:**
  * **Dekonwolucja Sekwencji Matchowań + Estymator Prawostronnie Ocenzurowanego Głazu (*Right-Censored Boulder Estimator*):**
    Gdy agresor uderza za `15 BTC` i widzimy w tej samej milisekundzie ciąg printów: `0.10, 0.25, 0.05, 0.40, 14.20 BTC`, a na poziomie w L2 nadal zostaje `90 BTC` — pierwsze cztery printy to dokładne rozmiary zabitych drobnych zleceń z czoła kolejki, natomiast ostatni print $v_K = 14.20\text{ BTC}$ jest **obserwacją prawostronnie ocenzurowaną** ($Q_{\text{whale}} > 14.20\text{ BTC}$)!
  * Jeśli kolejne agresywne zlecenia uderzające w ten poziom (`5.5 BTC`, `8.1 BTC`, `3.0 BTC`) drukują się jako **pojedyncze, niepokawałkowane rekordy `trade_id`**, oznacza to, że wszystkie gryzą wciąż ten sam gigantyczny głaz wieloryba! Dolne ograniczenie rośnie na żywo: $Q_{\text{whale}} > \sum_{m} v_{K, m}$, a rozkład a posteriori jej całkowitego rozmiaru aktualizujemy z rozkładu Pareto/Log-Normalnego skalibrowanego na referencyjnym strumieniu L3 (Coinbase/Bitstamp):

    $$\mathbb{P}(Q_{\text{whale}} > q \mid Q_{\text{whale}} > C_{\text{eaten}},\thinspace Q_{\text{whale}} \le C_{\text{eaten}} + V_{\text{L2, rem}})$$

    Moment, w którym kolejny sweep nagle rozpada się na `4.12 BTC` + serię drobnicy `0.08, 0.15 BTC`, wyznacza z dokładnością do pojedynczego satoshi **śmierć ukrytego w kolejce zlecenia wieloryba**.

### Klasa 7: Warunkowa Płynność „Just-in-Time” i Cieniowe Pegowanie (*Triggered Dark & Reactive Post-Only Pegs*)
* **Fizyka procesu:** Kapitał trzymany poza arkuszem L2 (w silniku warunkowym giełdy `Stop-Limit` / `Take-Profit Limit` wyzwalanym przez `markPrice`/`indexPrice` lub w lokalnej pamięci bota `Post-Only Shadow Peg`), który wstrzykuje płynność pasywną na 1–2 ticki przed pędzącą ceną **dopiero wtedy**, gdy dystans $|P_t - p|$ spadnie poniżej progu aktywacji, i wycofuje ją z powrotem w ciemność, jeśli cena odbije bez kontaktu.
* **Koncepcja detektora:** **Odwrócona Podatność Zbliżeniowa (*Inverted Proximity Susceptibility*)**: podczas gdy `Phantom Pull` (Wątek 1) cechuje ucieczka płynności przy zbliżeniu ceny ($\partial V_{\text{L2}}/\partial |P_t - p| > 0$), Klasa 7 wykazuje skokową materializację zleceń `Post-Only` w funkcji malejącego dystansu:

  $$\chi_{\text{JIT}}(p) = -\frac{\partial V_{\text{add}}(p, t)}{\partial |P_t - p|}\Big|\sb{|P_t - p| \to \epsilon^+} \gg 0$$

---

## 2. Cykl Życia i Wyczerpanie Ukrytej Rezerwy (*Iceberg Depletion Hazard*)

Samo wykrycie iceberga to połowa sukcesu — kluczowe pytanie tradera brzmi: **czy pod wodą zostało jeszcze 80% towaru, czy właśnie dojadane są ostatnie 2 BTC przed wodospadem?**

### A. Wielomodalny Bayesowski Filtr Przeżycia ze Skwantowanymi Priorami Instytucjonalnymi
Wieloryby nie uruchamiają zleceń nadrzędnych na losowe kwoty w rodzaju `37.419 BTC`. Mandaty komitetów inwestycyjnych i desków OTC są silnie skwantowane na **dwóch kratach atraktorów**:
1. Okrągłe bloki BTC: $\mathcal{A}\sb{\text{BTC}} = \lbrace25, 50, 100, 200, 250, 500, 1000, \dots\rbrace\text{ BTC}$,
2. Okrągłe bloki nominału USD: $\mathcal{A}\sb{\text{USD}} = \lbrace1\text{M}, 2\text{M}, 5\text{M}, 10\text{M}, 25\text{M}, 50\text{M}, \dots\rbrace\text{ USD}$ (przeliczone przez bieżące $p$).

Budujemy rozkład a priori całkowitej masy $Q_{\text{tot}}$ jako mieszaninę ostrych pików Diraca/Gaussa na obu kratach $\mathcal{A}\sb{\text{BTC}} \cup (\mathcal{A}\sb{\text{USD}}/p)$ oraz ciągłego ogona Pareto. Gdy skumulowany wolumen pochłonięty przez iceberga $C(t)$ zbliża się np. do równowartości `9.6 mln -> 9.9 mln USD`, warunkowa funkcja hazardu wyczerpania:

$$
h_{\text{depl}}(C) = \frac{f_{Q_{\text{tot}}}(C)}{1 - F_{Q_{\text{tot}}}(C)}
$$

gwałtownie wystrzeliwuje w górę (strefa czerwonego alertu pęknięcia!). Jeśli jednak iceberg bez zająknięcia pochłania `10.3 mln USD`, masa prawdopodobieństwa a posteriori automatycznie przeskakuje na kolejne węzły kraty (`20 mln / 25 mln USD`), obniżając hazard!

### B. Mikro-Telemetria Agonii Rezerwy (*End-of-Reserve Signatures*)
Niezależnie od priora rozmiaru, serwery egzekucyjne zdradzają wyczerpywanie budżetu trzema mikro-sygnałami:
1. **Kompresja Końcowego Kwantu (*Terminal Clip Tapering*):** Gdy pozostała rezerwa spada poniżej $2\text{–}3\thinspace\bar{q}$, wiele algorytmów API proporcjonalnie zmniejsza rozmiar dolewki ($q_k / \bar{q}\sb{1..k-5} < 0.6$) lub wyłącza generator szumu, odsłaniając nietypową resztkę.
2. **Rozciąganie Latencji Dolewek (*Refill Hesitation Drift*):** Pod koniec puli zlecenia nadrzędnego serwer wykonuje synchronizację sald między subkontami/giełdami — estymowane opóźnienie odpowiedzi $\Delta t_k$ w jądrze Hawkesa przesuwa się w prawo ($\Delta t_k > \mu_\tau + 2\sigma_\tau$), a współczynnik rozgałęzienia $\eta_{21}(t)$ zaczyna słabnąć.
3. **Dezercja Pasożytów Kolejkowych (*Front-Runner Exodus*):** Inne boty HFT ustawiające się o `+1 tick` przed icebergiem (*Sub-tick Pennying* z Wątku 1) traktują go jak darmowy parasol ochronny. Ich synchroniczna ucieczka (masowy `Cancel` na $p \pm 1\text{ tick}$ i natychmiastowy zwrot w stronę agresji *przeciwko* icebergowi) to wczesny sygnał, że kolokowane automaty wykryły już zadyszkę dolewek.

### C. Separacja Fazowa: *Stepping-Up/Down Absorption* vs. *Hollow Wall Survival*
Po obronie poziomu $p_0$ przed falą uderzeniową $V_{\text{attack}}$ klasyfikujemy stan ściany w przestrzeni trójwymiarowej:
* **Agresywna Akumulacja Pasywna (*Stepping-Up / Stepping-Down Absorption*):**
  * Ukryty kupujący nie czeka biernie na kolejny test $p_0$. W oknie `50 ms – 3 s` po wygaśnięciu podaży sygnatura Hawkesa $\eta_{21}$ lub poduszka $\text{DCAR}$ **migruje w górę za ceną** ($p_0 \to p_0 + k\thinspace\delta p$).
  * Miara: dodatnia **Prędkość Adwekcji Ciemnej Masy** $u_{\text{dark}} = \text{sgn}(\text{side}) \cdot \frac{d\bar{p}\sb{\text{dark}}(t)}{dt} > 0$ połączona ze współczynnikiem odbudowy $\mathcal{E}\sb{\text{refill}} = V_{\text{rebuilt}} / V_{\text{drained}} \ge 1$. Oznacza to wysoką pilność instytucji (np. opóźnienie względem benchmarku VWAP/IS).
* **Ściana-Wydmuszka (*Hollow Wall Survival* — „Pyrrusowa Obrona”):**
  * Na zwykłym wykresie świecowym poziom $p_0$ „wytrzymał i odbił”. Tomograficznie jednak poziom jest **martwy w środku**, gdy zachodzi koniunkcja trzech warunków (tworząca indeks kruchości $\text{HSVI} \in [0, 1]$):
    1. **Zapaść Hawkesa w Ogonie Ataku:** Współczynnik dolewek $\eta_{21}(t)$ spadł pod koniec uderzenia z $>0.8$ w okolice $0$ (cena odbiła wyłącznie dlatego, że sprzedającemu zabrakło amunicji o ułamek sekundy wcześniej niż obrońcy!).
    2. **Brak Regeneracji Pasywnej:** Współczynnik odbudowy po odbiciu $\rho_{\text{rec}} = \Delta V_{\text{add, post}} / V_{\text{attack}} < 0.15$.
    3. **Podmiana Rdzenia na Pianę HFT (*Sticky-to-Chaff Substitution*):** Nawet jeśli słupek L2 na $p_0$ optycznie wrócił do `50 BTC`, dekompozycja z Wątku 1 pokazuje, że stary głaz `Sticky/Dark` został zjedzony, a jego miejsce zajęły migoczące kwotowania MM o zerowym wieku. Przy kolejnym dotknięciu $P_{\text{break}}(p_0) \to 1$.

---

## 3. Behavioral Fingerprinting („DNA Algorytmów Egzekucyjnych”)

Duży program instytucjonalny (np. `50–300 mln USD`) to układ automatycznej regulacji, który przekształca czas, obrót rynkowy i ścieżkę ceny w strumień zleceń potomnych (*child orders*). Odwracając prawo sterowania, odczytujemy klasę i parametry algorytmu pracującego w tle.

### A. Inwariant Kwantowania w Nominale Fiat USD vs. BTC
* Detal i boty krypto-natywne kwantują zlecenia w BTC (`0.1, 0.5, 1.0 BTC`). Instytucje TradFi, AP funduszy ETF i prime-brokerzy kwantują paczki w **okrągłych kwotach USD** (`25 000 USD`, `50 000 USD`, `100 000 USD`, `250 000 USD`). Gdy BTC porusza się z `94 100` na `95 800`, paczka `50 000 USD` zmienia swój rozmiar w BTC z `0.531349 BTC` na `0.521920 BTC`, wyglądając w surowej taśmie BTC jak biały szum!
* **Detektor Nachylenia Skalującego (*Log-Price Scaling Invariant*):** Dla zrekonstruowanych uderzeń agresora $N_k = P_k \cdot V_k^{\text{sweep}}$ sprawdzamy dwa kryteria:
  1. Rezonans grzebienia gęstości jądrowej na kracie $\mathcal{G}\sb{\text{USD}}$ względem $\mathcal{G}\sb{\text{BTC}}$.
  2. Dla spójnego podciągu paczek kandydującego programu regresja $\log V_k^{\text{BTC}}$ względem $\log P_k$ dla algorytmu dolarowego ma **dokładne nachylenie $\beta = -1.0$** ($\log V_k + \log P_k = \log N_0 = \text{const}$)! Wykrycie w szumie podciągu transakcji dryfującego po hiperboli $V \propto P^{-1}$ bezbłędnie izoluje silnik rozliczany w USD.

### B. Odwracanie Prawa Sterowania: TWAP vs. POV vs. VWAP vs. Implementation Shortfall

| Algorytm | Naturalny „Zegar” Procesu | Sygnatura Matematyczna i Dedykowany Detektor |
| :--- | :--- | :--- |
| **TWAP** *(Time-Weighted)* | **Czas fizyczny $t$** | Nawet z losowym jitterem $t_k = k T_0 + \xi_k$ ($\xi_k \in [-0.3 T_0, 0.3 T_0]$) proces jest **zaburzoną kratą**, a nie błądzeniem losowym! Odstępy $\Delta t_k = T_0 + \xi_k - \xi_{k-1}$ mają charakterystyczną **autokorelację $\rho_1 \approx -0.5$**, czynnik Fano zliczeń $F = \text{Var}(N_T)/\mathbb{E}[N_T] \ll 1$ (proces pod-Poissonowski), a periodogram Lomba-Scargle’a oraz statystyka kołowa von Misesa względem zegara NTP (`:00`, `:15`, `:30` s) pokazują ostry pik w $f_0 = 1/T_0$. |
| **POV** *(Percentage of Volume)* | **Czas wolumenowy $\nu(t)$** | W czasie fizycznym POV wygląda chaotycznie (przyspiesza w impulsach, milknie w ciszy). **Trik zmiany zegara (Subordynacja Wolumenowa):** przechodzimy z czasu $t$ na skumulowany wolumen rynku $\nu(t) = \int_0^t dV_{\text{mkt}}(s)$. **W zegarze wolumenowym $\nu$ algorytm POV($\gamma$) staje się idealnie okresowym TWAP-em o okresie $\Delta \nu_0 = \bar{q} / \gamma$!** Periodogram Lomba-Scargle’a liczony w dziedzinie $\nu$ bezpośrednio odczytuje stopę partycypacji $\widehat{\gamma}$ (np. `8% obrotu rynku`). |
| **VWAP** *(Schedule-Driven)* | **Historyczny profil sezonowy $w_{\text{hist}}(t)$** | Jak odróżnić VWAP od POV? Badamy pochodną tempa egzekucji po **nieoczekiwanym szoku wolumenowym** $V_{\text{shock}}(t) = V_{\text{mkt}}(t) - \mathbb{E}[V_{\text{mkt}}(t)]$: reaktywny **POV natychmiast przyspiesza** ($\partial \dot{V}\sb{\text{algo}} / \partial V_{\text{shock}} \approx \gamma > 0$), podczas gdy harmonogramowy **VWAP pozostaje niewzruszony** na lokalny wyskok wolumenu ($\partial \dot{V}\sb{\text{algo}} / \partial V_{\text{shock}} \approx 0$), podążając za gładką krzywą sesyjną (otwarcia USA/CME/Azji). |
| **IS** *(Implementation Shortfall / Almgren-Chriss)* | **Czas + Odchylenie od $P_{\text{arrival}}$** | Optymalna trajektoria Almgrena-Chrissa daje **hiperbolicznie/wykładniczo malejące tempo bicia** (*front-loading*): $\dot{V}\sb{\text{IS}}(t) \approx \dot{V}\sb{0} e^{-\kappa(t - t_0)}$, gdzie $\kappa = \sqrt{\lambda_{\text{risk}}\sigma^2/\eta}$ mierzy **pilność (awersję do ryzyka)** wieloryba. Dodatkowo adaptacyjne IS zdradza asymetrię względem ceny startu $P_{\text{arrival}} = P(t_0)$: kupujący przyspiesza agresywnie, gdy $P_t < P_{\text{arrival}}$ (cena promocyjna), i dławi tempo pasywnie, gdy sam wypchnął cenę zbyt wysoko ($P_t \gg P_{\text{arrival}}$). |

### C. Łączenie Paczek Między Poziomami (*Multi-Hypothesis Whale Tracker — MHT*)
Aby śledzić te same programy wędrujące po różnych poziomach cenowych, traktujemy strumień zrekonstruowanych uderzeń jako mieszaninę szumu tła oraz $M$ ukrytych ścieżek (*tracks*) w modelu **Dirichlet Process Mixture / Rao-Blackwellized MHT** w przestrzeni cech $\mathbf{z}\sb{k} = (\text{strona},\thinspace N_k^{\text{USD}},\thinspace V_k^{\text{BTC}},\thinspace \Delta t_k,\thinspace \Delta \nu_k,\thinspace \text{wektor giełd})$. Każda aktywna ścieżka zasila warstwę #11 HUD: klasę algorytmu, tempo spalania (`USD/min`) oraz estymowany czas wygaśnięcia.

---

## 4. Konstelacje Multi-Venue SOR vs. Lokalne Uderzenie z Echem Arbitrażu

Najpierw na każdej giełdzie $e$ sklejamy pokawałkowane printy `trade` jednego agresora w **Atomowe Sweepy Taker** $\mathcal{S}\sb{e, j} = (t_{e,j},\thinspace N_{e,j},\thinspace \Delta P_{e,j})$. Następnie rozwiązujemy fundamentalny problem wielogiełdowy: **kiedy równoczesny ruch na 4 giełdach to jeden instytucjonalny Smart Order Router (SOR), a kiedy lokalny wieloryb na jednej giełdzie + wtórne echo botów arbitrażowych?**

Rozstrzygają to trzy prawa fizyczno-ekonomiczne:

1. **Separacja Przestrzeniopodobna wewnątrz Stożka Świetlnego (*Spacelike Light-Cone Violation*):**
   * Między serwerami giełd w różnych regionach istnieje twarde fizyczne minimum propagacji światłowodowej $\tau_{\text{phys}}(A \leftrightarrow B)$ (np. Tokio `Binance` $\leftrightarrow$ US-East `Coinbase` to minimum `75–130 ms`).
   * Jeśli wieloryb uderzył lokalnie tylko na Binance w $t_0$, żadne echo arbitrażowe na Coinbase nie może fizycznie wystąpić wcześniej niż w $t_0 + \tau_{\text{phys}}$ (**wnętrze stożka przyczynowego**).
   * Profesjonalny instytucjonalny SOR (często stosujący *Latency-Equalized Staggered Dispatch*, czyli wysyłający pakiet do dalszej giełdy odpowiednio wcześniej, by uniknąć front-runningu międzygiełdowego!) generuje trafienia na wielu giełdach w oknie $|t_A - t_B| < \tau_{\text{phys}}(A \leftrightarrow B)$. Zdarzenia o **separacji przestrzeniopodobnej** fizycznie nie mogą być skutkiem arbitrażu — muszą pochodzić ze wspólnego źródła nadrzędnego (SOR)!
2. **Zasada Wyrównania Ceny Krańcowej (*Water-Filling Marginal Price Optimality*):**
   * Instytucjonalny SOR dzieli zlecenie $Q = \sum_{e=1}^E q_e$ tak, by zrównać krańcową cenę po poślizgu i opłatach na wszystkich uderzanych arkuszach:

     $$p_1^{\text{term}}(q_1) + c_1 \approx p_2^{\text{term}}(q_2) + c_2 \approx \dots \approx p_E^{\text{term}}(q_E) + c_E$$

     Przez to udziały wolumenów $q_e / Q$ są proporcjonalne do przed-transakcyjnej głębokości L2 poszczególnych giełd! Z kolei pojedyncze lokalne uderzenie przepycha jedną giełdę głęboko poza równowagę ($p_{e_0}^{\text{term}} \gg p_e$), a arbitrażyści jedynie ścinają wierzchołek BBO na pozostałych rynkach.
3. **Kwantowanie Sumy Konstelacyjnej (*Constellation-Sum Quantization*):**
   * Na pojedynczych giełdach widzimy pozornie losowe kwoty: Binance `318 400 USD`, Coinbase `411 900 USD`, Bybit `164 700 USD`, OKX `105 000 USD`. Dopiero **suma po konstelacji przestrzeniopodobnej** $\sum_{e \in \mathcal{C}} N_e = \mathbf{1\thinspace000\thinspace000\text{ USD}}$ trafia w idealny węzeł kraty instytucjonalnej $\mathcal{A}\sb{\text{USD}}$!

---

## 5. Drapieżne Pętle Mikrostruktury i Cykl Inwentarza Market Makerów

### A. Sondowanie Płynności (*Ping-then-Pounce / Active Sonar*)
* **Mechanika drapieżnika:** Zanim algorytm HFT wystrzeli sweep za `50 BTC`, wysyła mikroskopijny **impuls sonarowy** (`0.001–0.01 BTC` `IOC` lub zaczepne uderzenie w BBO), aby zmierzyć odpowiedź impulsową arkusza w oknie `2–40 ms`:
  * Natychmiastowa dolewka $\implies$ ukryty iceberg, odwołaj atak!
  * Lawina anulowań MM (`Phantom Pull`) $\implies$ arkusz jest pusty i wystraszony, **ATAKUJ (`Pounce`)** pełnym rozmiarem w otwartą próżnię w ciągu `5–60 ms`!
* **Detektor:** Szukamy bimodalnych par zdarzeń $(e_{\text{ping}}, e_{\text{pounce}})$ tego samego kierunku o ilorazie wielkości $V_{\text{pounce}} / V_{\text{ping}} > 10^2\text{–}10^4$ oraz powtarzalnym „podpisie kurzu” $v_{\text{sonar}}$ (wiele botów używa stałego nietypowego lota testowego, np. `0.0013 BTC`). Co więcej, budujemy **Pasywny Odbiornik Sonaru**: wykorzystujemy każdy cudzy mikro-trade jako darmowy eksperyment mierzący na żywo **Podatność Kruchości Książki** $\chi_{\text{frag}}(t) = \Delta V_{\text{cancel, 25ms}} / v_{\text{ping}}$. Gwałtowny wzrost częstotliwości pingów przy jednoczesnym wysokim $\chi_{\text{frag}}$ ostrzega na HUD o nadchodzącym uderzeniu *zanim* padnie `Pounce`!

### B. Celowe Polowania na Płynność (*Engineered Stop-Runs pod Zajęcie Przeciwnej Pozycji*)
* **Mechanika pułapki:** Wieloryb chce kupić `500 BTC` bez poślizgu w górę. Widzi pod lokalnym wsparciem $p_{\text{sup}}$ próżnię L2 i gęsty klaster Stop-Lossów Longów.
  1. **Zapłon (*Ignition*):** Sprzedaje agresywnie niewielki pakiet `20–30 BTC` przez cienką książkę, przebijając $p_{\text{sup}}$.
  2. **Żniwa (*Cascade Harvest*):** Wyzwolone stopy i likwidacje zrzucają lawinę `600 BTC` Market Sell — prosto w podstawioną tuż niżej **ukrytą poduszkę / iceberg wieloryba (Klasa 1–3)**, która wchłania cały wodospad po okazyjnej cenie.
  3. **Powrót V-Shape:** Po wydrenowaniu podaży cena błyskawicznie wraca powyżej $p_{\text{sup}}$.
* **Detektor 3-Fazowy (*Harvest-to-Ignition Efficiency Ratio — HIER*):**

  $$\text{HIER} = \frac{V_{\text{absorbed, dark}}(p < p_{\text{sup}})}{V_{\text{ignition}}(p_{\text{sup}} \to p_{\text{break}})} \gg 1$$

  Kluczowy wyróżnik odróżniający pułapkę od prawdziwego wybicia w dół: w prawdziwym załamaniu po przebiciu wsparcia oporność $R_{\text{eff}}$ pozostaje niska i cena swobodnie spada dalej. W *Engineered Stop-Run* w samym szczycie panicznej delty sprzedaży ($\dot{V}\sb{\text{sell}} = \max$) **prędkość spadku ceny uderza w niewidzialny beton** ($\dot{P} \to 0$ przy ekstremalnym $\text{DCAR} \gg 0$ i wysokim $\eta_{21}$ po stronie Bid — czyli tam, gdzie normalni MM w trakcie krachu nigdy nie dokładają zleceń!).

### C. Rekonstrukcja Przymusowego Rozładowywania Inwentarza MM (*Aggregate MM Inventory Unwind Skew*)
* **Inżynieria wsteczna równania Avellanedy-Stoikova:** Market Makerzy kwotują wokół swojej ceny obojętności (*reservation price*) $r(t)$:

  $$r(t) = s(t) - Q_{\text{MM}}(t) \cdot \gamma_{\text{MM}} \sigma^2(t) \tau$$

  Gdy jednostronny impuls kupujących wydrenuje z Asków `800 BTC`, agregat MM staje się przymusowo krótki ($Q_{\text{MM}}(t) \ll 0$). Wówczas $r(t) > s(t)$: MM agresywnie podciągają swoje Bidy pod sam mid (chcąc odkupić towar pasywnie) i cofają/przerzedzają Aski — tworząc niewidzialny w zwykłym L2 kierunkowy dryf przekoszenia, a po przekroczeniu progu bólu VaR przechodzą w wymuszone zamknięcia `Taker` (paliwo drugiej fali squeeze’u!).
* **Oczyszczony Filtr Ukrytego Inwentarza MM $\widehat{Q}\sb{\text{MM}}(t)$:**
  Zwykłe `-CVD` jest ślepe, bo miesza inwentarz MM z absorpcją wielorybów i arbitrażem! Dzięki narzędziom z Wątku 1 i Wątku 2 wycinamy z przepływu wieloryby oraz arbitraż, izolując **czysty toksyczny nawis wepchnięty na książki Market Makerów**:

  $$d\widehat{Q}\sb{\text{MM}}(t) = -\Big(dV_{\text{taker}}^{\text{net}}(t) - dV_{\text{dark, whale}}^{\text{absorbed}}(t) - dV_{\text{arb}}^{\text{hedged}}(t)\Big) - \kappa_{\text{unwind}}(t)\thinspace\widehat{Q}\sb{\text{MM}}(t)\thinspace dt$$

* **Walidacja Obserwowalnym Przekoszeniem (*Observable Skew Tensor*):** Sprzęgamy filtr Kalmana $\widehat{Q}\sb{\text{MM}}(t)$ z obserwowalną asymetrią szybkości odnawiania BBO $\lambda_{\text{refill}}^{\text{Bid}} / \lambda_{\text{refill}}^{\text{Ask}}$ oraz odchyleniem Microprice od międzygiełdowego indeksu fair-value $s(t)$. Daje to na wykresie dwie potężne informacje:
  1. **Kierunek pasywnego „ciśnienia rozładowania”** (np. dlaczego każde mikro-odbicie po spadku jest natychmiast duszone przez błyskawicznie odnawiające się Aski zapakowanych w longi MM: $\widehat{Q}\sb{\text{MM}} \gg 0$),
  2. **Próg Kapitulacji VaR MM:** średnia cena wejścia uwięzionego inwentarza $\overline{\text{VWAP}}\sb{\text{MM}}$ plus dystans zmiennościowy, po przekroczeniu którego pasywne przekoszenie MM załamuje się w paniczny `Taker Unwind`.

---

## Kierunki do pogłębienia / selekcji w kolejnym kroku

Które z powyższych osi chcesz teraz docisnąć matematycznie lub poddać testowi warunków brzegowych, zanim zaczniemy krystalizować docelowy zestaw estymatorów Wątku 2? Na przykład:
1. **Rozstrzyganie niejednoznaczności Ciemnej Masy w czasie rzeczywistym** (np. jak odróżnić w pierwszych `50 ms` Elastyczną Poduszkę Wieloryba — Klasa 3 — od pasywnego rozładowywania inwentarza przez zapakowanych MM z punktu 5C)?
2. **Dokładna architektura zegara wolumenowego $\nu(t)$ i trackera MHT** do jednoczesnego rozplatania kilku nakładających się algorytmów (np. kupujący `TWAP` + sprzedający `POV` działające w tym samym czasie)?
3. **Mechanika przekazywania stanu z Wątku 2 do Wątku 3 i 6** (jak spakować rozkład pozostałej rezerwy iceberga $S(C)$ oraz $\text{HSVI}$ ściany-wydmuszki bezpośrednio w lokalną masę bezwładną $M(p)$ i trójstanowe prawdopodobieństwo kontaktu $P_{\text{bounce/break/pin}}$)?

## Tura 2 — Użytkownik

1.Detekcja zrandomizowanych Icebergów API: „Jeśli algorytm instytucjonalny celowo losuje opóźnienie dolewki (np. 15–150 ms) i rozmiar paczki, jakie statystyczne sygnatury (np. w procesach Hawkesa lub rozkładzie warunkowym po egzekucji) nadal zdradzają go na tle szumu rynkowego?”
Snajper IOC vs. naturalny popyt agresywny: „Jak na taśmie trade odróżnić niewidzialną barierę agresywną (algorytm IOC kontratakujący za każdym razem po zejściu ceny pod próg) od zwykłej serii impulsywnych zleceń rynkowych wielu uczestników?”

## Tura 2 — Asystent

Oba pytania uderzają w samo serce mikrostrukturalnej kryptografii HFT. Kiedy instytucja zatrudnia zespół quantów do ukrycia egzekucji, celowo niszczy najprostsze niezmienniki pierwszego rzędu (stały okres $\Delta t = \text{const}$, stały rozmiar $q = \text{const}$, obecność w arkuszu `depth`). Nie może jednak zniszczyć **niezmienników przyczynowych, kolejkowych i brzegowych**, ponieważ wynikają one z fizyki silnika matchującego giełdy oraz mandatu biznesowego algorytmu.

Rozłóżmy oba przypadki na czynniki pierwsze i zaprojektujmy dedykowane sygnatury detekcyjne.

---

## 1. Zrandomizowany Iceberg API (`15–150 ms`, losowa paczka): Co nadal go zdradza?

Załóżmy trudny scenariusz: serwer egzekucyjny wieloryba wystawia na poziomie $p_0$ zlecenie `Post-Only Limit` o losowym rozmiarze $q_k \sim \text{Uniform}(0.6\bar{q},\thinspace 1.4\bar{q})$, a po jego zjedzeniu odczekuje losowe $\Delta t_k \sim \mathcal{D}(15\text{ ms},\thinspace 150\text{ ms})$ przed wysłaniem kolejnej paczki $q_{k+1}$. W tym samym czasie na poziomie $p_0$ operuje 30 botów MM generujących 200 zdarzeń `add/cancel` na sekundę.

Dlaczego mimo szumu ten iceberg świeci w naszych estymatorach jak latarnia? Zdradza go **6 głębokich sygnatur strukturalnych**:

### A. Wyzwalanie przez „Śmierć Zlecenia w FIFO”, a nie przez każdą transakcję (*Queue-Tracked Death Conditioning*)
Klasyczny proces Hawkesa liczony od *każdej* transakcji `trade` na poziomie $p_0$ gubi sygnał, bo mały `trade` nie wyzwala dolewki!
* **Fizyka automatu stanowego:** Jeśli bot wystawił $q_k = 1.24\text{ BTC}$, a w poziom uderzyły cztery małe transakcje po `0.20 BTC`, bot **nie dolewa nic** (jego zlecenie wciąż wisi z resztką `0.44 BTC`). Zegar opóźnienia `[15, 150] ms` startuje **dopiero w milisekundzie całkowitego wyzerowania jego konkretnego zlecenia potomnego** (lub zejścia poniżej wewnętrznego progu *low-watermark*).
* **Sprzężenie z kolejką FIFO:** W chwili $t_k$, gdy na poziom $p_0$ wpada kandydujący `add` o rozmiarze $q_k$, znamy widoczny wolumen stojący przed nim w kolejce: $W_k = V_{\text{L2}}(p_0, t_k^-)$. Śledząc drenaż tej kolejki (transakcje + anulowania z przodu kolejki z Wątku 1), wiemy dokładnie, kiedy wskaźnik egzekucji FIFO dotrze do końca $q_k$ — co dodatkowo potwierdza pojedynczy rekord w `trade` kończący życie tego zlecenia w chwili $t_{\text{death}}^{(k)}$.
* **Estymator:** Warunkujemy jądro Hawkesa nie na surowym strumieniu `trade`, lecz na **strumieniu śmierci śledzonych węzłów FIFO** $dN_{\text{FIFO-death}}(s)$:

  $$\lambda_{\text{add}}(t \mid \mathcal{H}\sb{t}) = \mu_{\text{bg}}(t) + \sum_{k} g_{\text{jitter}}\left(t - t_{\text{death}}^{(k)}\right)$$

  Losowy szum MM nie ma żadnego związku z momentem śmierci konkretnego zlecenia wstawionego 8 sekund wcześniej na koniec kolejki — ten filtr podnosi stosunek sygnału do szumu (SNR) o rząd wielkości.

### B. Reset Refrakcyjny 1-do-1 i Hiperboliczny Hazard Rozkładu Ograniczonego (*Self-Limiting Refractory Point Process*)
Zwykły proces Hawkesa zakłada, że jedno zdarzenie może wzbudzić $0, 1, 2, 3\dots$ zdarzeń potomnych (rozkład Poissona), a jego intensywność maleje gładko. Automat API iceberga działa inaczej — to **proces odnowy 1-do-1 z natychmiastową refrakcją**:
1. Jedno wyzerowanie paczki generuje **dokładnie jedną** dolewkę w oknie $[a, b] = [15, 150]\text{ ms}$. Gdy dolewka nastąpi np. w $42\text{ ms}$, nadmiarowa intensywność w pozostałym oknie $[42, 150]\text{ ms}$ **natychmiast spada do zera** (czynnik Fano warunkowych zliczeń jest silnie pod-Poissonowski).
2. **Paradoks generatora `Uniform(a, b)`:** Jeśli programista użył rozkładu jednostajnego (lub obciętego Gaussa) na przedziale $[a, b]$, to **warunkowa funkcja hazardu** (szansa dolewki w chwili $\tau$, pod warunkiem że nie nastąpiła jeszcze do chwili $\tau$) **nie jest płaska — rośnie hiperbolicznie ku prawej krawędzi okna i urywa się pionowym klifem w $\tau = b$**:

   $$h_{\text{PRNG}}(\tau) = \frac{f_{\text{jitter}}(\tau)}{1 - F_{\text{jitter}}(\tau)} \xrightarrow{\text{dla } \text{Unif}(a,b)} \frac{1}{b - \tau} \mathbf{1}\sb{\lbrace\tau \in [a, b)\rbrace}$$

   Naturalne procesy rynkowe mają jądra potęgowe/wykładnicze o *malejącym* hazardzie ($h'(\tau) \le 0$). Wykrycie w dekonwolucji krzyżowej `Death -> Add` jądra o **rosnącym hazardzie zakończonym urwiskiem w $\tau_{\max}$** to bezbłędny odcisk palca sztucznego generatora liczb pseudolosowych (PRNG)!

### C. Odwrócona Polaryzacja Strachu przy Mikro-Dryfie Indeksu (*Toxicity-Conditioned Likelihood Ratio*)
Co robi „szum rynkowy” (95% aktywności L2 = Market Makerzy) w oknie `15–150 ms` po agresywnym uderzeniu w Bid na poziomie $p_0$, gdy jednocześnie cena fair-value na innych giełdach (`indexPrice` / lead Perp) obsunęła się o 1–2 ticki w dół?
* **Tło MM:** Widzi toksyczny przepływ (*adverse selection*). Warunkowa wartość oczekiwana nowych zleceń `add` u MM zapada się niemal do zera, a wybucha fala `cancel`.
* **Iceberg API:** Realizuje nadrzędny mandat akumulacji na limicie $p_0$. Nawet gdy lokalny mikro-indeks dryfuje przeciwko niemu ($\Delta s_{[t, t+\tau]} \cdot \text{side} < -\epsilon$), automat **wciąż karnie dosypuje zlecenie `add` na $p_0$**.
* **Estymator:** Liczymy statystykę dolewek wyłącznie na podzbiorze uderzeń „toksycznych” (gdy Microprice i indeks międzygiełdowy naciskają na poziom):

  $$\Lambda_{\text{tox}}(p_0) = \log \frac{\mathbb{P}\left(\text{Add w } [15, 150]\text{ ms} \mid \text{Fill}(p_0),\thinspace \text{Toxic Drift}, H_{\text{iceberg}}\right)}{\mathbb{P}\left(\text{Add w } [15, 150]\text{ ms} \mid \text{Fill}(p_0),\thinspace \text{Toxic Drift}, H_{\text{MM-noise}}\right)}$$

  W tych momentach tło MM samo wycina się niemal do zera, odsłaniając goły automat egzekucyjny.

### D. Platykurtyczność, Entropia Mantysy i Anty-Dryf Rozmiarów Paczek $q_k$
Nawet przy losowaniu rozmiaru $q_k$ w szerokim paśmie $`\pm 40\%`$ zostają trzy ślady w dziedzinie wolumenu:
1. **Ujemna kurtoza na wycinku pasma (*Platykurtic Bump*):** Rozmiary naturalnych zleceń L2 na BTC rozciągają się przez 5 rzędów wielkości (rozkład Pareto o ogromnej dodatniej kurtozie $\kappa > 15$). Generator $q_k \sim \text{Unif}(q_{\min}, q_{\max})$ tworzy na histogramie `add` lokalne wybrzuszenie o **zwartym nośniku i ujemnej kurtozie nadmiarowej** ($\kappa \in [-1.2, -0.5]$) — brak w nim zarówno drobnicy `0.001 BTC`, jak i pojedynczych strzałów `20 BTC`.
2. **Entropia ostatnich cyfr po przecinku (*Mantissa Entropy*):** Ludzie i proste grille MM używają okrągłych ułamków (`0.50`, `0.25`, `1.10 BTC` — niska entropia Shannona na 3., 4. i 5. miejscu po przecinku). Algorytm mnożący bazę przez zmienną losową `float` (`q * rng.uniform(0.65, 1.35)`) bez grubego zaokrąglania produkuje rozkład cyfr `{0..9}` na dalszych miejscach dziesiętnych o maksymalnej entropii $\approx \log_2(10)$ bitów!
3. **Pamięć Dopełnienia do Budżetu (*Brownian Bridge Negative Covariance*):** Jeśli algorytm dzieli pod-bloki zlecenia nadrzędnego tak, by nie rozjechać się z harmonogramem (np. suma każych $M$ losowych paczek musi zamknąć się w `5.00 BTC` lub `500 000 USD`), to po wylosowaniu dużej paczki $q_k > \bar{q}$ kolejne losowania są statystycznie ściągane w dół: $\sum_{m=1}^{M-1} \text{Cov}(q_k, q_{k+m}) < 0$ (pod-dyfuzyjne skalowanie wariancji sumy częściowej).

### E. Sygnatura Odrzucenia `Post-Only` (*GTX Bounce-Back Artifact*)
Gdy agresywny sprzedający przebije poziom $p_0$ o 1 tick (tak że `bestAsk` spadnie dokładnie na $p_0$) i utrzyma tam podaż przez `50 ms`, wysłana w tym czasie dolewka `Post-Only Bid` na $p_0$ zostaje **odrzucona przez silnik giełdy** (bo skrzyżowałaby książkę jako Taker!). Dobrze napisany serwer API iceberga po otrzymaniu kodu `GTX_REJECT` w `2–15 ms` przepina dolewkę na `bestAsk - 1 tick` ($p_0 - \delta p$), a gdy `bestAsk` cofnie się wyżej — natychmiast wraca na $p_0$. Ten mikro-taniec wokół przekroczonego BBO jest 100% sygnaturą automatu `Post-Only`.

---

## 2. Snajper IOC vs. Naturalny Popyt Agresywny: Jak odróżnić je na taśmie `trade`?

Wyobraźmy sobie, że za każdym razem, gdy cena BTC schodzi w okolice `94 500 USD`, na taśmie `trade` pojawia się gwałtowne agresywne kupno wypychające cenę w górę, mimo że w `depth` na `94 500` nie było żadnej ściany Bid.
* **Hipoteza $H_0$ (Naturalny tłum / impulsywny popyt wielu graczy):** Wielu niezależnych traderów i botów momentum kupuje dołek zleceniami rynkowymi (`Market`).
* **Hipoteza $H_1$ (Ukryta Bariera Snajpera `IOC`):** Jeden algorytm pilnuje progu wyzwalania $p_{\text{trig}}$ i za każdym naruszeniem wystrzeliwuje zlecenie `Buy Limit IOC` z twardym limitem ceny $p_{\text{cap}}$ (np. `94 500.00` lub `94 502.00 USD`) oraz ukrytym limitem wielkości $Q_{\max}$.

Na samej taśmie `trade` (oraz w jej styku z `bookTicker` / `depth`) te dwa zjawiska różnią się diametralnie w **6 mierzalnych wymiarach**:

| Wymiar na taśmie `trade` | Naturalny Popyt Wielu Uczestników ($H_0$) | Algorytmiczny Snajper `IOC` ($H_1$) |
| :--- | :--- | :--- |
| **1. Rozkład cen końcowych sweepów ($p_{\max}^{(m)}$)** | Duży rozrzut; częste przestrzelenia wysoko ponad poziom zależnie od chwilowej grubości Asków | **Twarde górne odcięcie (klif Diraca)** na dokładnym ticku $p_{\text{cap}}$: zero transakcji choćby o 1 tick powyżej $p_{\text{cap}}$! |
| **2. Koncentracja atomowa uderzenia ($\text{HHI}\sb{\text{taker}}$)** | Polifoniczny rój: dziesiątki osobnych `exchange_ts` rozrzuconych na `50–1500 ms`, przeplatanych sprzedażą | **Monofoniczny strzał:** 95–100% wolumenu odbicia w **jednym atomowym `exchange_ts`** ($\text{HHI}\sb{\text{taker}} \to 1$) |
| **3. Relacja wolumenu kupna do podaży pod progiem** | Losowe niedoczyszczenia lub ogromne nadwyżki względem podaży wiszącej pod $p^{\ast}$ | **Idealna elastyczność 1:1:** $V_{\text{strike}}^{(m)} \equiv S_{\text{ask}}(\le p_{\text{cap}})$ przy **zerowym ogonie** zostającym w L2! |
| **4. Latencja od naruszenia progu ($\Delta t_{\text{strike}}$)** | Szeroki rozkład `20 ms – 3 s` ($\text{CV}\sb{\Delta t} \ge 1$), reakcja dopiero na widoczną czerwoną świecę | Wąska kolokacja `0.4–8 ms` ($\sigma_{\Delta t} < 1.5\text{ ms}$); potrafi ustrzelić **pasywny Ask** zanim padnie jakikolwiek Sell `trade`! |
| **5. Profil przestrzenny aktywacji $\lambda_{\text{buy}}(p)$** | Gładki dzwon wokół strefy wsparcia (kupują też `15 USD` wyżej i `30 USD` niżej) | **Schodek Heaviside’a $\Theta(p_{\text{trig}} - P_t)$:** cisza o 1 tick wyżej, 100% ognia o 1 tick niżej |
| **6. Kontynuacja po odbiciu (*Follow-Through*)** | Samowzbudny ogon FOMO ($\eta_{\text{buy}\to\text{buy}} > 0.6$) goniący cenę dalej w górę | **Martwa cisza po powrocie nad $p_{\text{cap}}$:** zero pogoni za ceną po wypchnięciu jej nad barierę |

Rozpiszmy matematycznie trzy najpotężniejsze detektory z tej tablicy:

### A. Triada Unikalności Zlecenia `IOC` (*Exact Supply-Clearing + Hard Price Cap + Zero L2 Tail*)
To jest matematyczny „dowód wprost”, którego nie potrafi podrobić żaden tłum zleceń `Market` ani zwykłych zleceń `Limit`.
Załóżmy, że w kolejnych $m = 1, \dots, M$ zejściach pod barierę $p_{\text{cap}}$ chwilowa podaż Ask dostępna w arkuszu po cenach $p \le p_{\text{cap}}$ wynosiła odpowiednio: `2.14 BTC`, `11.83 BTC`, `0.47 BTC`, `7.92 BTC`.
* Snajper wysyłający za każdym razem `Buy IOC(limit = p_cap, qty = 50 BTC)` wygeneruje na taśmie `trade` atomowe sweepy o sumarycznych wolumenach **dokładnie równych**: `2.14 BTC`, `11.83 BTC`, `0.47 BTC`, `7.92 BTC`! Reszta z `50 BTC` jest natychmiast kasowana wewnątrz silnika giełdy i nigdy nie trafia do `depth`.
* Definiujemy **Trójwarunkowy Indeks Snajpera IOC** dla kandydującego pułapu $p_{\text{cap}}$ po serii $M$ naruszeń:
  1. **Statystyka Odcięcia Pułapu (*Truncated Extremum Test*):** Wariancja maksimów cenowych poszczególnych kontrataków $p_{\max}^{(m)} = \max_{i \in \mathcal{S}\sb{m}} p_i$ dąży do zera od dołu:

     $$\max_{1 \le m \le M} p_{\max}^{(m)} = p_{\text{cap}} \quad \text{oraz} \quad \frac{1}{M}\sum_{m=1}^M \mathbf{1}\sb{\lbrace p_{\max}^{(m)} \in [p_{\text{cap}} - \delta p,\thinspace p_{\text{cap}}]\rbrace} \to 1$$

     *(Gdyby kupował tłum zleceń `Market`, w chwilach cienkiego arkusza sweepy regularnie przebijałyby* $p_{\text{cap}}$ *o `5–30 USD`!)*
  2. **Tożsamość Wybierania Podaży (*Exact Clearing Regression*):** Dla wszystkich uderzeń niezamkniętych limitem paczki ($V_{\text{strike}}^{(m)} < Q_{\max}$) błąd względny między wolumenem atomowego sweepu na `trade` a podażą dostępną pod $p_{\text{cap}}$ tuż przed strzałem jest zerowy:

     $$\frac{\left| V_{\text{strike}}^{(m)} - S_{\text{ask}}(\le p_{\text{cap}},\thinspace t_{\text{strike}}^{(m)-}) \right|}{S_{\text{ask}}(\le p_{\text{cap}},\thinspace t_{\text{strike}}^{(m)-})} \approx 0$$

  3. **Warunek Braku Ogona Pasywnego:** W pierwszym diffie `depth` po transakcji ($t_{\text{strike}}^{(m)+}$) po stronie Bid na $p_{\text{cap}}$ pojawia się **zero reszty** ($\Delta V_{\text{Bid}}(p_{\text{cap}}, t^+) = 0$), co wyklucza zwykłe zlecenie `Limit GTC`.

### B. Koncentracja Herfindahla na Osi `exchange_ts` i „Strzał Bez Czerwonego Printu”
Na samej surowej taśmie `trade` (nawet bez zaglądania w L2!) rozbijamy każde okno kontrataku `[t_breach, t_breach + 200 ms]` na pojedyncze zlecenia Taker $\lbrace V_1^{\text{sweep}}, \dots, V_J^{\text{sweep}}\rbrace$ (grupując rekordy `trade` o identycznym `exchange_ts`, tej samej stronie `isBuyerMaker = false` i monotonicznej cenie $p_1 \le p_2 \le \dots \le p_K$):
* Liczymy indeks koncentracji $\text{HHI}\sb{\text{taker}} = \sum_{j=1}^J (V_j^{\text{sweep}} / V_{\text{tot}})^2$ oraz entropię odstępów między kolejnymi strzałami.
* **Tłum rynkowy ($H_0$):** daje niskie $\text{HHI}\sb{\text{taker}} < 0.25$ (wiele nieskoordynowanych zleceń o różnych znacznikach `exchange_ts`, przemieszanych z printami sprzedaży `isBuyerMaker = true`).
* **Snajper IOC ($H_1$):** daje $\text{HHI}\sb{\text{taker}} \in [0.85, 1.0]$ (jeden chirurgiczny sweep czyszczący tablicę w `0 ms` czasu silnikowego).
* **Detal „Zimnego Spustu” (*Ask-Quote Sniping*):** Najczystszy dowód snajpera pojawia się wtedy, gdy sprzedający **nie uderza zleceniem rynkowym**, lecz kładzie pasywny `Limit Ask` na poziomie $p \le p_{\text{trig}}$. Zanim na taśmie `trade` pojawi się jakikolwiek print sprzedaży, po `0.5–5 ms` od zmiany `bookTicker` widzimy na `trade` samotny, natychmiastowy `Buy Sweep` zjadający ten nowy Ask! Tłum detaliczny reagujący na wykres świecowy/taśmę transakcyjną nawet nie wiedział, że ten Ask tam przez milisekundę istniał.

### C. Kwantowanie Przeładowania przy Ciężkim Ataku (*Clip-Cap & Cooldown Telemetry*)
Co się dzieje, gdy agresywny sprzedający zrzuci pod próg $p^{\ast}$ jednorazowo aż `80 BTC`, podczas gdy pojedynczy magazynek snajpera IOC ma limit $Q_{\max} = 15\text{ BTC}$?
* Na taśmie `trade` widzimy spektakularną serię karabinową:
  * $t_0 + 2\text{ ms}$: atomowy Buy sweep na **dokładnie `15.00 BTC`** (lub z lekkim jitterem wokół `15 BTC`),
  * $t_0 + 22\text{ ms}$: drugi atomowy Buy sweep na **`15.00 BTC`**,
  * $t_0 + 43\text{ ms}$: trzeci atomowy Buy sweep na **`15.00 BTC`**,
  * ...aż ostatni strzał dobije resztkę podaży dokładnie na poziomie $p_{\text{cap}}$ (`p_max = p_cap`, mniejszy wolumen domykający `8.40 BTC`) i ogień **natychmiast milknie**!
* Z tej jednej serii odczytujemy na żywo aż cztery tajne parametry snajpera: próg wyzwalania $p_{\text{trig}}$, twardy limit ceny egzekucji $p_{\text{cap}}$, pojemność pojedynczego magazynka $Q_{\max}$ oraz czas przeładowania pętli $\tau_{\text{cooldown}} \approx 20\text{ ms}$!

---

## Co bierzemy na warsztat jako następne?

Mamy teraz chirurgiczne rozróżnienie zarówno dla zrandomizowanych icebergów API, jak i snajperów IOC. Możemy pójść w jednym z trzech kierunków:
1. **Starcie w Strefie Pasywnej:** Jak odróżnić celową **Elastyczną Poduszkę Strefową Wieloryba (Klasa 3)** od **Przymusowego Rozładowywania Inwentarza przez Market Makerów (5C)** (oba zjawiska tłumią ruch ceny bez pojedynczego muru, ale ich konsekwencje po zakończeniu absorpcji są przeciwstawne!)?
2. **Rozplatanie Nakładających się Algorytmów Wielorybów (Punkt 3 i 4):** Jak matematycznie rozdzielić sytuację, w której na taśmie działa jednocześnie kilka programów (np. instytucjonalny `POV` kupujący w USD na wielu giełdach przez SOR przeciwko lokalnemu `TWAP` sprzedającemu w BTC)?
3. **Przejście do Syntezy i Karty Specyfikacji Modułu Wątku 2** (jeśli uważasz, że pole koncepcyjne Wątku 2 mamy już wystarczająco uzbrojone i chcesz skrystalizować listę wejść, wyjść, hybryd i hipotez falsyfikacyjnych pod Wątek 0).

## Tura 3 — Użytkownik

Sygnały wyczerpania rezerwy (Depletion Hazard): „Jakie mierzalne zmiany behawioralne pojawiają się w ostatnich 10–20% życia ukrytego iceberga lub elastycznej poduszki strefowej, zanim bariera pęknie (wydłużanie czasu reakcji, dryf poziomu odświeżenia, spadek elastyczności odbicia)?”
Łamanie kamuflażu programów TWAP/VWAP/POV: „Jak wykryć w strumieniu BTC aktywny program wieloryba rozłożony na 30–120 minut, jeśli jego silnik losuje odstępy czasu (±30%) i tnie zlecenie na nieokrągłe paczki? Porównaj podejścia: kwantowanie po stałym nominale USD, analizę spektralną i korelację z bieżącym wolumenem (POV).”
Echo SOR vs. lokalny arbitraż i cykl inwentarza MM: „Jak z milisekundowych przesunięć uderzeń między giełdami odróżnić globalny router SOR wieloryba od łańcucha arbitrażu wywołanego przez lokalnego gracza na jednej giełdzie? Oraz jak oszacować próg przeładowania inwentarza MM, po którym zaczynają oni mechanicznie wypychać cenę z powrotem?”

## Tura 3 — Asystent

Wchodzimy na poziom czystej mechaniki wykonawczej desków instytucjonalnych i animatorów HFT. Poniżej rozkładam wszystkie trzy problemy na mierzalne zjawiska fizyczne, pokazując dokładnie, gdzie kamuflaż pęka pod naciskiem ograniczeń brzegowych silnika egzekucyjnego, teorii informacji i fizyki światłowodów.

---

## 1. Telemetria Przedpęknięciowa: Ostatnie 10–20% Życia Iceberga i Poduszki Strefowej

Dlaczego algorytm nie zachowuje się identycznie od pierwszego aż do ostatniego satoshi? Ponieważ w ostatnich 10–20% rezerwy ($Q_{\text{rem}} \le 0.20\thinspace Q_{\text{tot}}$) serwer egzekucyjny uderza w **ograniczenia synchronizacji ryzyka, zakazu przepełnienia (*overfill protection*) oraz krzywizny siatki inwentarzowej**. Zanim bariera pęknie na wykresie, wysyła **5 mierzalnych sygnałów agonii**:

### A. Przejście z Potoku Asynchronicznego na Blokadę Synchroniczną (Dryf Latencji $\Delta t_k$)
* **Fizyka serwera:** Przez pierwsze 80% życia zlecenia nadrzędnego silnik pracuje w trybie *pre-funded pipelining* — lokalny wątek kolokowany ma z góry przydzieloną pulę np. `30 BTC` i uzupełnia zjedzone paczki z pamięci podręcznej w czasie $\tau_{\text{RTT}} + \text{jitter}$. Gdy jednak $Q_{\text{rem}}$ spada do końcowych kilku paczek, głównym ryzykiem brokera staje się **przestrzelenie mandatu (*overfill*)** na wielu wątkach/giełdach naraz. Silnik wyłącza równoległe buforowanie i przechodzi w tryb **ścisłej serializacji `Lock -> Reconcile Balance -> Send`**.
* **Mierzalna sygnatura:**
  1. **Przesunięcie prawej i lewej krawędzi jądra Hawkesa:** Minimalny czas martwy $\tau_0(t)$ oraz mediana odpowiedzi $\mu_\tau(t)$ dryfują w prawo o `+5 do +45 ms`.
  2. **Mikro-przebicia (*Micro-Piercing Air Pockets*):** Przez utratę równoległego potoku podczas szybkiego sweepu powstają krótkie (`20–100 ms`) dziury płynnościowe — cena zaczyna na ułamki sekund „nakłuwać” poziom o 1–2 ticki głębiej, zanim spóźniona dolewka wypchnie BBO z powrotem.
  3. **Wczesne wygaszenie giełd wtórnych (*Multi-Venue Consolidation*):** Jeśli iceberg bronił poziomu równolegle na 3 giełdach, na `10–30 sekund` przed śmiercią głównego muru router **ściąga resztkę kwoty na jedną najpłynniejszą giełdę**. Nagłe wyzerowanie współczynnika dolewek $\eta_{21}$ na giełdach satelickich to wyprzedzający zwiastun śmierci na giełdzie głównej!

### B. Dryf Poziomu Odświeżenia (*Crust Recession* vs. *Deadline Tail-Crossing*)
W końcówce życia poziom odświeżenia $p_{\text{refill}}(t)$ zaczyna dryfować według jednego z dwóch reżimów:
1. **Zapadanie się Skorupy Poduszki (*Crust Recession* — typowe dla Elastycznej Poduszki Strefowej $\mathcal{Z} = [p_{\text{bot}}, p_{\text{top}}]$):**
   * Siatka absorpcyjna wycenia kolejne szczeble jako wypukłą funkcję zapełnienia magazynu $I(t)/Q_{\text{tot}}$:

     $$p_{\text{grid}}(I) = p_{\text{top}} - \Delta_{\text{zone}} \cdot \left(\frac{I(t)}{Q_{\text{tot}}}\right)^\gamma$$

   * Gdy magazyn zapełni się w 85%, górne szczeble strefy w pobliżu $p_{\text{top}}$ **przestają być odnawiane**. Środek ciężkości Ciemnej Masy $\bar{p}\sb{\text{dark}}(t)$ cofa się w głąb strefy ($\frac{d\bar{p}\sb{\text{dark}}}{dt} \cdot \text{sgn}(\text{side}) < 0$). Każda kolejna fala sprzedaży $m$ wbija się głębiej na jednostkę agresywnego wolumenu:

     $$\frac{\delta P_{\text{penetration}}^{(m)}}{V_{\text{attack}}^{(m)}} > \frac{\delta P_{\text{penetration}}^{(m-1)}}{V_{\text{attack}}^{(m-1)}}$$

2. **Nerwowe Domknięcie Ogonka (*Tail Crossing* — typowe dla zleceń agencyjnych z limitem czasu):**
   * Jeśli do końca okna egzekucyjnego zostały sekundy, a pod wodą wisi ostatnie 5% zlecenia, bot nagle **porzuca pasywny poziom $p_0$** i przekracza spread zleceniem agresywnym, zostawiając za sobą całkowicie pusty poziom $p_0$.

### C. „Krytyczne Spowolnienie” i Przejście ze Sprężyny w Glinę (*Elastic-to-Plastic Fracture*)
Z punktu widzenia fizyki ośrodków ciągłych zdrowa poduszka strefowa zachowuje się jak tłumiony oscylator sprężysty: po ustaniu nacisku agresora $F_{\text{aggr}}$ ugięcie ceny $x(t) = p_{\text{top}} - P_{\text{mid}}(t)$ wraca wykładniczo $x(t) \sim x_{\max} e^{-t/\tau_{\text{relax}}}$ z krótkim czasem relaksacji $\tau_{\text{relax}} \in [50, 400]\text{ ms}$.
W ostatnich 10–20% rezerwy zachodzą dwa klasyczne zjawiska teorii katastrof poprzedzające pęknięcie materiału:
1. **Dylatacja Czasu Relaksacji (*Critical Slowing Down*, $\tau_{\text{relax}} \to \infty$):** Po każdym kolejnym uderzeniu powrót BBO na krawędź strefy trwa coraz dłużej (`0.2 s -> 1.5 s -> 6.0 s`), bo wewnętrzne poziomy nie są już wypychane aktywnymi dolewkami `Post-Only`, lecz zależą od losowej dyfuzji rynku.
2. **Odkształcenie Plastyczne (*Loss of Restitution*):** Współczynnik restytucji amplitudowej w kolejnych testach:

   $$\mathcal{R}\sb{m} = \frac{|\Delta P_{\text{rebound}}^{(m)}|}{|\Delta P_{\text{penetration}}^{(m)}|}$$

   spada z $\approx 1.0$ poniżej $0.5$ — pętla histerezy przestaje się domykać (cena po ustaniu sprzedaży „grzęźnie” na dnie wgniecenia jak w mokrej glinie).

### D. Obcięcie Brzegowe Kwantu (*Boundary Clamping*) i Zdrada Pasożytów HFT
* Instrukcja `q_next = min(q_random, Q_remaining)` w ostatnich 2–4 dolewkach obcina prawy ogon rozkładu rozmiarów paczek: średnia krocząca $\bar{q}\sb{k}$ gwałtownie maleje, skośność rozkładu paczek staje się silnie ujemna, a ważony wolumenowo współczynnik rozgałęzienia Hawkesa $\eta_{21}^{(V)}(t) = \sum V_{\text{add}} / \sum V_{\text{fill}}$ spada z $1.0$ poniżej $0.4$.
* Równocześnie kolokowane boty HFT stojące o `+1 tick` przed ścianą (*Sub-tick Pennying*) wykrywają dylatację $\tau_{\text{relax}}$ i synchronicznie kasują swoje zlecenia osłonowe, odwracając się w stronę agresji przebijającej poziom.

---

## 2. Łamanie Kamuflażu Wieloryba (30–120 min, Jitter Czasu $`\pm 30\%`$, Nieokrągłe Paczki)

Załóżmy bardzo trudny przypadek: instytucja kupuje `600 BTC` przez `90 minut` ($\sim 400\text{–}500$ paczek potomnych). Odstępy czasu mają losowy szum $`\pm 30\%`$, a rozmiary pojedynczych paczek nie są okrągłe ani w BTC (`0.4317 BTC`, `0.6182 BTC`), ani po pierwszym rzucie oka w USD.

Porównajmy matematyczną siłę, ślepe plamki i synergię trzech podejść:

| Kryterium | 1. Inwarianty Nominału USD *(Notional & Price-Scaling)* | 2. Analiza Spektralna / Punktowa *(Lomb-Scargle vs. Fano/Renewal)* | 3. Korelacja Wolumenowa i Zegar $\nu(t)$ *(POV & Volume Subordination)* |
| :--- | :--- | :--- | :--- |
| **Główny cel (co łapie najlepiej)** | Mandaty dolarowe TradFi / ETF / Prime Brokerów (TWAP, VWAP, POV w USD) | Algorytmy zegarowe **TWAP** (zarówno na sztywnej kracie, jak i procesie odnowy) | Algorytmy **POV** (*Percentage of Volume*) i dynamiczne algorytmy płynnościowe |
| **Odporność na nieokrągłe paczki** | **Bardzo wysoka** dzięki sumowaniu pod-okien budżetowych i regresji hiperbolicznej $\beta = -1$ | **Całkowita** (operuje na samych znacznikach czasu zdarzeń punktowych $t_k$) | **Całkowita** (mierzy udział skumulowanego strumienia w obrocie rynku $\gamma^{\ast}$) |
| **Odporność na jitter czasu $`\pm 30\%`$** | **Całkowita** (niezależna od osi czasu) | **Wysoka, ale wymaga rozróżnienia** *Zaburzonej Kraty* od *Procesu Odnowy*! | **Bardzo wysoka** po przejściu na zegar wolumenowy $\nu(t)$ |
| **Główna ślepa plamka** | Mandaty rozliczane w czystym BTC przy płaskiej cenie ($\Delta P \approx 0$) i szerokim szumie paczki | Całkowicie ślepa na **POV** w czasie fizycznym $t$ (zmienny obrót niszczy okres $T_0$) | Mylona z trendem jednokierunkowym, jeśli nie sprawdzimy niezmienniczości udziału w świecach korekcyjnych |
| **Czas do detekcji (*Lock-on*)** | `10–25 min` (wymaga dryfu ceny o min. `0.4–1.0%` lub kilkunastu pod-bloków) | `3–8 min` (`20–40` paczek wystarcza do wybicia piku ponad szum Poissona) | `5–12 min` (wymaga co najmniej jednej zmiany tempa obrotu rynkowego: cisza $\to$ zryw) |

### Głęboka Mechanika Każdego z 3 Podejść (i dlaczego ich połączenie jest nie do ukrycia):

#### Podejście 1: Jak złamać nieokrągłe paczki w przestrzeni USD?
Nawet jeśli programista dodał szum $`\pm 25\%`$ również do kwoty dolarowej pojedynczej paczki ($N_k = \bar{N}(1 + \epsilon_k)$, np. `41 283 USD`, `58 717 USD`), zdradzają go dwa prawa:
1. **Inwariant Nachylenia Hiperbolicznego $\beta = -1.0$:** W horyzoncie `30–120 minut` cena BTC naturalnie przemieszcza się o `1–3%`. Dla każdego algorytmu z budżetem w USD wartość oczekiwana rozmiaru paczki w BTC spełnia $\mathbb{E}[\log V_k^{\text{BTC}} \mid P_k] = \log \bar{N} - 1.0 \cdot \log P_k$. Przy $N = 400$ paczkach błąd standardowy nachylenia regresji maleje jak $1/\sqrt{N}$, pozwalając z ogromną istotnością statystyczną odróżnić program dolarowy ($\beta = -1$) od programu w BTC ($\beta = 0$), nawet przy silnie zrandomizowanych paczkach!
2. **Konserwacja Pod-Bloków Harmonogramu (*Bucket-Sum Quantization*):** Silniki TWAP/VWAP rozliczają kontrolę błędu w dyskretnych oknach kontrolnych (np. co `1 min` lub `5 min` muszą wydać dokładnie `500 000 USD`). Choć pojedyncze $N_k$ są nieokrągłe, **suma krocząca w oknie harmonogramu** $\mathcal{N}\sb{m} = \sum_{t_k \in [m\Delta, (m+1)\Delta]} P_k V_k$ ma wariancję wielokrotnie niższą niż suma niezależnych zmiennych losowych i wpada prosto w okrągły grzebień dolarowy!

#### Podejście 2: Pułapka i Triumf Analizy Spektralnej przy Jitterze $`\pm 30\%`$
Tu kryje się kluczowy niuans matematyczny! Szum czasu $`\pm 30\%`$ wokół średniego okresu $T_0$ (np. $12\text{ s}$) bywa programowany na **dwa zupełnie różne sposoby**:
1. **Zaburzona Krata Zegarowa ($t_k = t_0 + k T_0 + \xi_k$, $\xi_k \in [-0.3 T_0, +0.3 T_0]$):**
   * Błąd fazy **nigdy się nie kumuluje**! Widmo punktowe Lomba-Scargle’a na częstotliwości $f_0 = 1/T_0$ jest tłumione jedynie o czynnik $|\mathbb{E}[e^{-i 2\pi f_0 \xi}]|^2 = \text{sinc}^2(0.6) \approx 0.255$. Przy $N = 450$ paczkach w 90 minut pik fundamentalny $f_0$ wystaje na **$0.255 \times 450 \approx 115$-krotność poziomu szumu Poissona ($>20\text{ dB}$)**! Dodatkowo autokorelacja sąsiednich odstępów wynosi dokładnie $\text{Corr}(\Delta t_k, \Delta t_{k+1}) = -0.50$.
2. **Skumulowany Proces Odnowy ($t_k = t_{k-1} + T_0(1 + \varepsilon_k)$, $\varepsilon_k \in [-0.3, +0.3]$):**
   * Tu wariancja fazy rośnie jak błądzenie losowe ($\text{Var}(t_k) = k \sigma_{\Delta t}^2$), więc po kilkunastu krokach globalny 90-minutowy periodogram FFT traci koherencję fazową i rozmywa się!
   * **Jak go wtedy łapiemy?** Zamiast koherentnego FFT na pełnych 90 minutach stosujemy **Krzywą Czynnika Fano $F(\tau) = \text{Var}(N_\tau)/\mathbb{E}[N_\tau]$ oraz Gęstość Odnowy (Cepstrum Punktowe)**! Dla szumu $`\pm 30\%`$ współczynnik zmienności odstępu to $\text{CV} = 0.3/\sqrt{3} \approx 0.173$, więc asymptotyczny czynnik Fano spada do **$\text{CV}^2 \approx 0.03$** (wobec $F \ge 1.0$ dla szumu rynkowego i procesów Hawkesa!). Taki ekstremalnie pod-Poissonowski strumień uderzeń jest niemożliwy do wygenerowania przez niezrzeszony tłum.

#### Podejście 3 i Wielka Unifikacja: Zegar Obrotu Dolarowego $\nu_{\text{USD}}(t)$
Co jeśli wieloryb używa **POV($\gamma^{\ast}$)** rozliczanego w USD z jitterem $`\pm 30\%`$? W czasie fizycznym $t$ obrót rynku skacze 20-krotnie między ciszą a wybiciem, niszcząc każde widmo czasowe.
* **Rozwiązanie unifikujące wszystkie 3 metody:** Dokonujemy zamiany zmiennej niezależnej z czasu fizycznego $t$ na **Zegar Skumulowanego Obrotu Dolarowego Rynku**:

  $$\nu_{\text{USD}}(t) = \int_0^t P_s \thinspace dV_{\text{mkt}}(s)$$

* Spójrz, co dzieje się w zegarze $\nu_{\text{USD}}$:
  1. Znikają wahania ceny $P_t$ (bo oś jest znormalizowana w USD),
  2. Znikają wybuchy i przestoje aktywności rynku (bo zegar przyspiesza i zwalnia razem z wolumenem rynku!),
  3. Zakamuflowany algorytm **USD-POV($\gamma^{\ast}$) z szumem $`\pm 30\%`$ zamienia się na osi $\nu_{\text{USD}}$ w regularny proces odnowy o stałym średnim kroku $\Delta \nu_{\text{USD}} = \bar{N} / \gamma^{\ast}$ i czynniku Fano $F(\Delta \nu_{\text{USD}}) \approx 0.03$!**
* Dodatkowo testujemy **Niezmienniczość Udziału w Świecach Przeciwnych:** prawdziwy kupujący POV($`8\%`$) utrzymuje stały udział $`\approx 8\%`$ w obrocie nawet podczas gwałtownych czerwonych świec spadkowych (gdy naturalny popyt momentum znika), co bezbłędnie odróżnia go od zwykłego trendu.

---

## 3. Echo Arbitrażu vs. Globalny SOR oraz Próg Przeładowania Inwentarza MM

### Część A: Milisekundowa Tomografia Międzygiełdowa (Globalny SOR vs. Łańcuch Arbitrażu)

Załóżmy, że w oknie `150 ms` widzimy agresywne uderzenia kupna na giełdach w różnych lokalizacjach fizycznych: $E_1$ (Tokio — Binance), $E_2$ (Singapur/HK — Bybit/OKX), $E_3$ (US-East Wirginia — Coinbase) oraz $E_4$ (Londyn — Kraken/Bitstamp). Niech $\tau_{ij}^{\min}$ oznacza minimalne fizyczne opóźnienie propagacji światłowodowej między silnikami $i$ oraz $j$ (np. Tokio $\leftrightarrow$ US-East to twarde minimum `75–110 ms`).

O tym, czy uderzył **jeden globalny SOR wieloryba ($\mathcal{H}\sb{\text{SOR}}$)**, czy **lokalny gracz na $E_1$ wywołujący falę arbitrażu ($\mathcal{H}\sb{\text{Arb}}$)**, rozstrzygają **4 testy milisekundowe**:

1. **Naruszenie Stożka Świetlnego i Nierówności Trójkąta (*Spacelike Separation Test*):**
   * **Łańcuch arbitrażu ($\mathcal{H}\sb{\text{Arb}}$)** musi mieć jedną giełdę źródłową $i^{\ast}$ (najwcześniejszy znacznik $t_{i^{\ast}}$), z której fala rozchodzi się radialnie wolniej niż światło w światłowodzie:

     $$t_j - t_{i^{\ast}} \ge \tau_{i^{\ast} j}^{\min} + \tau_{\text{arb}} \quad \text{dla każdego } j \neq i^{\ast}$$

   * **Globalny SOR ($\mathcal{H}\sb{\text{SOR}}$)** łamie tę geometrię na dwa sposoby:
     * *SOR z kompensacją opóźnień (*Latency-Equalized Staggered Dispatch*):* Profesjonalny router instytucjonalny celowo wysyła pakiet do dalszej giełdy ($E_3$ w USA) o `80 ms` wcześniej niż do bliskiej giełdy ($E_1$ w Tokio), aby oba uderzyły w silniki matchujące **w tej samej milisekundzie**! Widzimy $|t_{\text{Tokio}} - t_{\text{USA}}| \approx 2\text{ ms} \ll 75\text{ ms}$ — zdarzenia leżą poza stożkiem przyczynowym, więc arbitraż jest fizycznie niemożliwy.
     * *SOR bez kompensacji z zewnętrznego węzła* $S$ *(np. Londyn):* Pakiet z Londynu dociera do Krakena w `1 ms`, do Coinbase w `36 ms`, do Tokio w `125 ms`. Różnica $t_{\text{USA}} - t_{\text{Tokio}}$ lub $t_{\text{USA}} - t_{\text{Londyn}}$ łamie relację przechodniości z pojedynczego źródła giełdowego.

2. **Obecność vs. Brak Fali Ostrzegawczej `Cancel` przed Uderzeniem (*Pre-Strike MM Warning Asymmetry*):**
   * Spójrzmy na arkusz L2 giełdy docelowej $E_3$ (Coinbase) na `0.5–4 ms` **przed** uderzeniem sweepu na $E_3$:
   * **W echu arbitrażowym ($\mathcal{H}\sb{\text{Arb}}$):** Boty Market Makerów na Coinbase słuchają tego samego szybkiego łącza z Tokio co boty arbitrażystów Taker! W wyścigu do Coinbase część MM wygrywa o ułamek milisekundy — dlatego uderzenie arbitrażysty w $E_3$ jest **niemal zawsze poprzedzone lub otoczone nagłą falą obronnych anulowań Ask (`Phantom Pull`) w `0–3 ms` przed transakcją**!
   * **W globalnym SOR ($\mathcal{H}\sb{\text{SOR}}$):** Gdy zsynchronizowane pakiety SOR wpadają równocześnie do silników w Tokio i Wirginii, żaden MM w Wirginii nie ma jeszcze o niczym pojęcia! Sweep SOR uderza w **całkowicie spokojny, nieostzeżony arkusz L2** (intensywność `cancel` w ostatnich `5 ms` przed strzałem jest na poziomie tła $\mu_{\text{bg}}$).

3. **Warunek Konieczny Dyslokacji Progu Opłacalności (*Arbitrage Hurdle Test*):**
   * Bot arbitrażowy nigdy nie uderzy jako Taker na giełdzie $B$, dopóki cena po uderzeniu na giełdzie źródłowej $A$ nie przebije sumy prowizji i bazy: $P_A(t_A^+) - P_B^{\text{Ask}}(t_B^-) > c_{\text{taker}, B} + c_{\text{hedge}, A} + b_{AB}$, i **nigdy nie przepchnie ceny na $B$ powyżej ceny $P_A(t_A^+) - c$**!
   * Globalny SOR uderza równolegle nawet przy zerowej wcześniejszej dyslokacji i często przepycha wszystkie 4 giełdy symetrycznie o `10–25 bps` w górę (zgodnie z zasadą wyrównania ceny krańcowej *water-filling*).

---

### Część B: Szacowanie Progu Przeładowania Inwentarza MM (*MM Inventory Overload & Mechanical Pushback*)

Kiedy Market Makerzy po wchłonięciu jednokierunkowego impulsu zaczynają **mechanicznie wypychać cenę z powrotem** (i kiedy ten mechanizm pęka, zamieniając się w kapitulację VaR)?

Wyobraźmy sobie, że fala agresywnej sprzedaży wcisnęła w pasywne Bidy animatorów czysty nawis $\widehat{Q}\sb{\text{MM}}(t) > 0$ (po odjęciu absorpcji wielorybów i arbitrażu bazy). W praktyce silniki ryzyka dużych desków MM pracują w **nieliniowym reżimie z barierą pojemności $Q_{\text{cap}}(t)$**, gdzie przekoszenie ceny obojętności (*reservation price skew*) rośnie hiperbolicznie w pobliżu limitu:

$$
\mathcal{S}\sb{\text{quote}}(t) = r(t) - s_{\text{fair}}(t) = -\frac{\gamma_0 \thinspace \sigma^2(t) \thinspace \widehat{Q}\sb{\text{MM}}(t)}{1 - \left(\widehat{Q}\sb{\text{MM}}(t) / Q_{\text{cap}}(t)\right)^2}
$$

Z tego równania wynikają **3 precyzyjne narzędzia estymacji progu przeładowania $Q_{\text{soft}} \approx (0.60\text{–}0.75)\thinspace Q_{\text{cap}}(t)$**:

1. **Estymacja Nieznanego $Q_{\text{cap}}(t)$ z Punktu Przegięcia Krzywej Przekoszenia (Filtr EKF):**
   * Nie musimy znać prywatnych limitów Wintermute czy Jumpa! Na żywo mierzymy wektor **Obserwowalnego Przekoszenia Książki** $\mathcal{S}\sb{\text{obs}}(t)$ (odchylenie wielopoziomowego Microprice od międzygiełdowego indeksu fair-value + log-iloraz szybkości odnawiania BBO $\ln(\lambda_{\text{refill}}^{\text{Bid}} / \lambda_{\text{refill}}^{\text{Ask}}){}$) i zestawiamy go z naszym estymatorem inwentarza $\widehat{Q}\sb{\text{MM}}(t)$.
   * Dopóki $|\widehat{Q}\sb{\text{MM}}| < Q_{\text{soft}}$, krzywa $\mathcal{S}\sb{\text{obs}}(\widehat{Q}\sb{\text{MM}})$ jest niemal płaska. W momencie wejścia w strefę przeładowania pochodna $\left|\frac{\partial \mathcal{S}\sb{\text{obs}}}{\partial \widehat{Q}\sb{\text{MM}}}\right|$ **wystrzeliwuje nieliniowo (punkt kolanowy krzywej hiperbolicznej)**! Rozszerzony Filtr Kalmana (EKF) dopasowujący mianownik $1 - (\widehat{Q}\sb{\text{MM}}/Q_{\text{cap}})^2$ wylicza asymptotę pojemności $Q_{\text{cap}}(t)$ zanim inwentarz do niej dobije.

2. **Dynamiczna Kompresja Progu przez Zmienność (*Constant-VaR Scaling Law*):**
   * Próg przeładowania MM w BTC **nie jest stałą liczbą coinów** — limity ryzyka desków są definiowane w dolarowym Value-at-Risk:

     $$Q_{\text{soft}}(t) \approx \frac{B_{\text{VaR}}}{P_t \cdot \sigma_{\tau}(t)}$$

   * Gdy krótkoterminowa zmienność $\sigma_\tau(t)$ nagle skacze 3-krotnie, dopuszczalny limit inwentarza $Q_{\text{soft}}(t)$ **kurczy się 3-krotnie w tej samej sekundzie**! Nawet średni zapas `150 BTC`, który minutę wcześniej był bezpieczny, staje się nagle krytycznym przeładowaniem wymuszającym natychmiastową reakcję MM.

3. **Detekcja Momentu Mechanicznego Wypychania Ceny (*Zero-Delta Quote Ratchet*) vs. Granicy Kapitulacji:**
   Kiedy po impulsie agresor słabnie ($\dot{V}\sb{\text{taker}} \to 0$), przeciążeni MM uruchamiają mechaniczny ruch powrotny, którego dokładny reżim zależy od ich niezrealizowanej straty względem średniej ceny zakupu pakietu $\overline{\text{VWAP}}\sb{\text{MM}}$:
   * **Reżim Mechanicznego Wypychania (*Passive Quote Ratchet / Mean-Reversion Pushback*):** Zachodzi, gdy $|\widehat{Q}\sb{\text{MM}}| \in [Q_{\text{soft}}, Q_{\text{cap}})$ oraz niezrealizowane obsunięcie portfela MM nie przekroczyło jeszcze bezpiecznika stop-loss ($\Delta P_{\text{pain}} < \Delta P_{\text{VaR\textunderscore stop}}$), a impet agresorów wygasł. Widzimy wtedy na taśmie niezwykłą dywergencję: **zerowa delta agresywna ($\dot{V}\sb{\text{taker}} \approx 0$), przy jednoczesnym monotonicznym, schodkowym przesuwaniu się BBO ($\dot{P}\sb{\text{mid}} \neq 0$)**! To zapakowani MM mechanicznie przekaszają drabinkę zleceń `Post-Only` tick po ticku (jedna strona odnawia się w `< 3 ms` i wpycha do środka spreadu, druga cofa), spychając cenę z powrotem do swojego progu rentowności $\overline{\text{VWAP}}\sb{\text{MM}}$, aby wyzerować księgę bez straty.
   * **Punkt Złamania w Squeeze (*VaR Capitulation Flip*):** Jeśli jednak w trakcie przeładowania ($|\widehat{Q}\sb{\text{MM}}| \ge Q_{\text{soft}}$) uderzy kolejna fala agresorów (szczególnie ze Spotu / globalnego SOR!) i wypchnie cenę poza barierę bólu $|P_t - \overline{\text{VWAP}}\sb{\text{MM}}| > \Delta P_{\text{VaR\textunderscore stop}}$, automat ryzyka MM wyłącza pasywne wypychanie i rzuca inwentarz **zleceniami rynkowymi `Taker/IOC` zgodnie z kierunkiem impulsu**. Ten dokładny poziom cenowy $\overline{\text{VWAP}}\sb{\text{MM}} \pm \Delta P_{\text{VaR\textunderscore stop}}$ stanowi na naszym wykresie cTradera linię przejścia fazowego między strefą gumowego powrotu a zapalnikiem wtórnego squeeze’u!

---

## Gdzie jesteśmy w Wątku 2?

Rozpracowaliśmy kompletny szkielet matematyczny i inżynieryjny wszystkich 5 filarów Wątku 2 — od 7 klas Ciemnej Masy, przez telemetrię ostatnich 10–20% życia rezerw, łamanie kamuflażu programów 30–120 min w zegarze obrotu dolarowego $\nu_{\text{USD}}(t)$, relatywistyczną geometrię SOR vs. arbitraż, aż po hiperboliczny model przeładowania inwentarza MM.

Czy chcesz docisnąć jeszcze jakiś szczegół brzegowy (np. kolizje kilku wielorybów po przeciwnych stronach lub kalibrację parametrów z referencyjnego arkusza L3), czy przechodzimy do wygenerowania kompletnej **Karty Specyfikacji Modułu (Wątek 2)** według szablonu z Sekcji 7 [MASTER_HUB_Architektura_i_Ksiega_Zjawisk.md](file:///home/antigravity/upload/MASTER_HUB_Architektura_i_Ksiega_Zjawisk.md), gotowej do przeniesienia do Wątku 0?

## Tura 4 — Użytkownik

jeazcze rozpracuj szczegoly brzegowe@[Quote] docisnij matematycznie watki@[Quote] rozwin w analizie watki

> Rozstrzyganie niejednoznaczności Ciemnej Masy w czasie rzeczywistym (np. jak odróżnić w pierwszych 50 ms Elastyczną Poduszkę Wieloryba — Klasa 3 — od pasywnego rozładowywania inwentarza przez zapakowanych MM z punktu 5C)?
> Dokładna architektura zegara wolumenowego ν(t) i trackera MHT do jednoczesnego rozplatania kilku nakładających się algorytmów (np. kupujący TWAP + sprzedający POV działające w tym samym czasie)?
> Mechanika przekazywania stanu z Wątku 2 do Wątku 3 i 6 (jak spakować rozkład pozostałej rezerwy iceberga S(C) oraz HSVI ściany-wydmuszki bezpośrednio w lokalną masę bezwładną M(p) i trójstanowe prawdopodobieństwo kontaktu Pbounce/break/pin)?

> Starcie w Strefie Pasywnej: Jak odróżnić celową Elastyczną Poduszkę Strefową Wieloryba (Klasa 3) od Przymusowego Rozładowywania Inwentarza przez Market Makerów (5C) (oba zjawiska tłumią ruch ceny bez pojedynczego muru, ale ich konsekwencje po zakończeniu absorpcji są przeciwstawne!)?
> Rozplatanie Nakładających się Algorytmów Wielorybów (Punkt 3 i 4): Jak matematycznie rozdzielić sytuację, w której na taśmie działa jednocześnie kilka programów (np. instytucjonalny POV kupujący w USD na wielu giełdach przez SOR przeciwko lokalnemu TWAP sprzedającemu w BTC)?

## Tura 4 — Asystent

Dociskamy wszystkie wywołane wątki oraz warunki brzegowe na poziomie ścisłej matematyki mikrostrukturalnej i teorii filtracji procesów punktowych — tak, aby żaden przypadek kolizji na żywym rynku nie rozwalił estymatorów i aby wyjścia z Wątku 2 wpinały się bezszwowo w równania Wątku 3 i Wątku 6 z [MASTER_HUB_Architektura_i_Ksiega_Zjawisk.md](file:///home/antigravity/upload/MASTER_HUB_Architektura_i_Ksiega_Zjawisk.md).

---

## 1. Starcie w Strefie Pasywnej: Elastyczna Poduszka Wieloryba (Klasa 3) vs. Pasywne Rozładowanie Inwentarza MM (5C) — Separacja już w Pierwszych `50 ms`

### Istota paradoksu
Cena wjeżdża agresywnymi zakupami w pasmo podaży $\mathcal{Z} = [p_a, p_b]$. W L2 nie widać żadnego pojedynczego muru, a mimo to rynek pochłania `150 BTC` przy minimalnym ruchu ceny ($\text{DCAR}(\mathcal{Z}) \gg 0$).
* **Hipoteza $\mathcal{H}\sb{\text{Whale}}$ (Klasa 3 — Poduszka Dystrybucyjna Wieloryba):** Instytucja *otwiera* nową pozycję krótką (lub upłynnia skarbiec `1 000 BTC`). Po wygaśnięciu popytu sufit **zostaje na miejscu lub schodzi niżej**, inicjując odwrócenie trendu w dół.
* **Hipoteza $\mathcal{H}\sb{\text{MM}}$ (Punkt 5C — Pasywny Unwind MM):** Animatorzy zostali parę minut wcześniej przymusowo ubrani w długi nawis $\widehat{Q}\sb{\text{MM}}(t_0^-) = +150\text{ BTC}$ podczas spadku i teraz używają odbicia do swojej średniej ceny $\overline{\text{VWAP}}\sb{\text{MM}}$, by **wyzerować niechciany towar**. W sekundzie, gdy kupujący odbiorą od nich `150 BTC` ($\widehat{Q}\sb{\text{MM}} \to 0$), niewidzialny sufit **wyparowuje całkowicie** i kolejne `20 BTC` popytu wystrzeliwuje cenę pionowo w próżnię!

Aby nie pomylić sufitu akumulacyjnego z tymczasowym nawisem MM, rozstrzygamy to **5 ortogonalnymi dyskryminatorami** (z których trzy działają już w pierwszych **`0–50 ms`** kontaktu!):

### A. Dwustronne Sprzężenie BBO w `< 25 ms` vs. Jednostronna Ortogonalność (*Killer Signature pierwszych `50 ms`*)
* **Fizyka MM ($\mathcal{H}\sb{\text{MM}}$):** Market Maker kwotuje **obie strony arkusza jednocześnie** wokół jednej ceny obojętności $r(t) = s(t) - \Phi(Q_{\text{MM}}(t))$. Gdy zapakowany w longi MM sprzedaje pasywnie paczkę na Asku ($dQ_{\text{MM}} < 0$), w tej samej milisekundzie jego $r(t)$ **przesuwa się w górę** (mniejszy nawis + sygnał toksycznego kupna $ds > 0$). W rezultacie w oknie `0.5–25 ms` po egzekucji na Asku **ten sam automat MM synchronicznie podciąga lub dogęszcza swoje pasywne zlecenia po stronie Bid**!
* **Fizyka Wieloryba ($\mathcal{H}\sb{\text{Whale}}$):** Serwer egzekucyjny sprzedającego wieloryba **nie posiada żadnych zleceń po stronie Bid**. Jego pętla `Fill_Ask -> Add_Ask` jest całkowicie ortogonalna do mikro-ruchów strony Bid.
* **Estymator `50 ms` (Skośna Kowariancja Międzystronna):**

  $$\mathcal{K}\sb{\text{2-sided}}(\mathcal{Z}) = \text{Cov}\left(V_{\text{fill}}^{\text{Ask}}(t),\thickspace \Delta P_{\text{micro}}^{\text{Bid-only}}\big([t + 0.5\text{ ms},\thinspace t + 25\text{ ms}]\big)\right)$$

  Silnie dodatnie $\mathcal{K}\sb{\text{2-sided}}$ w pierwszych milisekundach uderzenia z jednoczesnym brakiem ucieczki Asków demaskuje dwustronny silnik MM; zerowe $\mathcal{K}\sb{\text{2-sided}}$ przy wysokim wzbudzeniu po samej stronie Ask wskazuje jednostronną poduszkę wieloryba.

### B. Polidyspersyjny Rój FPGA (`0.3–5 ms`) vs. Monoklonalny Serwer OMS (`8–60 ms`)
* **W pierwszych `50 ms` pod $\mathcal{H}\sb{\text{MM}}$** odpowiada równolegle `8–15` niezależnych firm HFT siedzących na bezpośrednich łączach surowych: widmo czasowe dolewek `Fill -> Add` wybucha natychmiast w paśmie sub-5ms (`0.3–4 ms`), a rozkład rozmiarów dolewek ma wysoką entropię (mieszanina różnych siatek kwotujących).
* **Pod $\mathcal{H}\sb{\text{Whale}}$** pracuje **jeden** silnik OMS/API z wyraźnym martwym oknem pętli decyzyjnej $\tau_0 \in [8, 45]\text{ ms}$, refrakcją 1-do-1 oraz wąskim, platykurtycznym pasmem rozmiaru paczki $q_k$.

### C. Globalna Relaksacja Międzygiełdowa w `< 50 ms`
* Duzi MM (Wintermute, Jump, B2C2) zarządzają **jednym globalnym limitem ryzyka BTC** na wszystkich giełdach naraz. Gdy kupujący zdejmie z nich `+40 BTC` nawisu na Binance Perp w chwili $t_0$, w ciągu `2–50 ms` (czas lotu światłowodu) ich silniki **synchronicznie zmniejszają przekoszenie podażowe na Bybicie, OKX i Coinbase**!
* Pasywna poduszka wieloryba wystawiona na konkretnej giełdzie Spot/Perp nie wywołuje natychmiastowej relaksacji przekoszenia kwotowań MM na pozostałych giełdach.

### D. Warunek Konieczny Zgodności Bilansu Przeszłego (*Causal Inventory Gate,* $t = 0\text{ ms}$)
* $\mathcal{H}\sb{\text{MM}}$ ma twardy warunek brzegowy: aby MM mogli pasywnie zrzucać longi na Asku, nasz filtr inwentarza musi wskazywać istotny wcześniejszy nawis $\widehat{Q}\sb{\text{MM}}(t_0^-) \ge +Q_{\text{soft}}$, a strefa $\mathcal{Z}$ musi leżeć w pobliżu $\overline{\text{VWAP}}\sb{\text{MM}}$. Jeśli przed uderzeniem $\widehat{Q}\sb{\text{MM}}(t_0^-) \le 0$ (MM byli już wcześniej neutralni lub krótcy!), hipoteza $\mathcal{H}\sb{\text{MM}}$ ma **prawdopodobieństwo a priori równe dokładnie zero w `0 ms` kontaktu**!

### E. Znak Pochodnej Oporności po Skumulowanym Obrocie ($\partial\thinspace\text{DCAR} / \partial C(t){}$)
* **Pod $\mathcal{H}\sb{\text{MM}}$:** Ponieważ kara za inwentarz $\Phi(Q_{\text{MM}})$ jest silnie wypukła przy barierze $Q_{\text{soft}}$, każde zrzucone `20 BTC` gwałtownie zmniejsza presję u MM. Oporność strefy **maleje monotonicznie wraz z pochłoniętym wolumenem $C(t)$**:

  $$\frac{\partial\thinspace\text{DCAR}(\mathcal{Z}, C)}{\partial C} < 0 \quad \text{(najtwardszy opór na samym początku strefy, szybkie mięknięcie)}$$

* **Pod $\mathcal{H}\sb{\text{Whale}}$:** Wieloryb rozkłada siatkę gęściej w głąb strefy (lepsza cena sprzedaży wyżej!), więc oporność jest stała lub **rośnie wraz z penetracją**: $\frac{\partial\thinspace\text{DCAR}(\mathcal{Z}, C)}{\partial C} \ge 0$ (aż do ostatnich 10–15% budżetu).

---

## 2. Wielozegarowa Architektura i Tracker MHT (*MC-RBMHT*) do Rozplatania Nakładających się Algorytmów

Wyobraźmy sobie realny środek sesji USA: w tym samym czasie na taśmie pracują równolegle:
1. **Ścieżka $\mathcal{T}\sb{1}$:** Instytucjonalny `Buy POV(7.5%)` w USD przez globalny SOR (`Coinbase + Binance + Bybit`),
2. **Ścieżka $\mathcal{T}\sb{2}$:** Lokalny `Sell TWAP` (co `20 s ± 30%`) w czystym BTC na `Binance Spot`,
3. **Ścieżka $\mathcal{T}\sb{3}$:** Agresywny `Buy Implementation Shortfall (IS)` z pilnym front-loadingiem na kontraktach Perp,
4. **Tło $\mathcal{T}\sb{0}$:** Endogeniczny szum Hawkesa i echa arbitrażowe.

Aby rozpleść te strumienie bez wzajemnego znoszenia się (*blind point-process demixing*), projektujemy **Wielozegarowy Rao-Blackwellized Multi-Hypothesis Tracker (MC-RBMHT)** w 4 warstwach:

### Krok 1: Kondensacja do „Atomowych Meta-Zdarzeń” $y_n$
Zanim tracker zobaczy dane, moduł konstelacji SOR (z Sekcji 4) skleja pokawałkowane printy `trade` i odrzuca wtórne echa arbitrażowe, zamieniając surową taśmę w ciąg dyskretnych wektorów uderzeń:

$$
y_n = \Big(t_n,\thickspace s_n \in \lbrace+1, -1\rbrace,\thickspace P_n,\thickspace V_n^{\text{BTC}},\thickspace N_n^{\text{USD}},\thickspace \mathbf{w}\sb{n} \in \Delta^{E-1},\thickspace \phi_n^{\text{SOR}}\Big)
$$

gdzie $\mathbf{w}\sb{n} = (w_{n,1}, \dots, w_{n,E})$ to **wektor udziałów giełd na sympleksie** (np. `[0.45 CB, 0.35 Bin, 0.20 Byb]` vs `[0, 1.00 Bin, 0]`). Już sama para $(s_n, \mathbf{w}\sb{n})$ geometrycznie separuje lokalnego sprzedawcę na Binance od globalnego kupującego SOR! Najtrudniejsze zadanie to rozdzielenie **dwóch lub trzech programów działających po tej samej stronie** (np. $\mathcal{T}\sb{1}$ `Buy POV` + $\mathcal{T}\sb{3}$ `Buy TWAP/IS`).

### Krok 2: Bank Trzech Ortogonalnych Zegarów i Warunek Niekoherencji Jakobianu
Każdy moment $t_n$ rzutujemy równolegle na trzy monotoniczne rozmaitości czasowe (po uprzednim wycięciu wolumenu czystego arbitrażu $w_{\text{arb}}(u)$, aby pętle HFT nie fałszowały zegara wolumenowego!):

$$
\tau^{(1)}(t) = t, \qquad \tau^{(2)}(t) = \nu_{\text{BTC}}(t) = \int_0^t \big(1 - w_{\text{arb}}(u)\big)\thinspace dV_{\text{mkt}}(u), \qquad \tau^{(3)}(t) = \nu_{\text{USD}}(t) = \int_0^t P_u \big(1 - w_{\text{arb}}(u)\big)\thinspace dV_{\text{mkt}}(u)
$$

**Twierdzenie o rozplątywalności (*Clock Incoherence Principle*):** Dlaczego `TWAP` i `POV` idące jednocześnie po stronie `Buy` nie zlewają się w jedną ścieżkę?
Ponieważ chwilowy Jakobian przejścia między zegarami $\dot{\nu}\sb{\text{USD}}(t) = \frac{d\tau^{(3)}}{d\tau^{(1)}} = P_t V_{\text{mkt}}(t)$ zmienia się na BTC o rząd wielkości z minuty na minutę ($\text{Var}(\ln \dot{\nu}\sb{\text{USD}}) \gg 0$):
* Ścieżka periodyczna w $\tau^{(1)}$ (`TWAP`) staje się silnie niejednorodna (rozmyta) po rzutowaniu na $\tau^{(3)}$.
* Ścieżka periodyczna w $\tau^{(3)}$ (`USD-POV`) staje się chaotyczna po rzutowaniu na $\tau^{(1)}$, ale ma minimalny czynnik Fano ($F \approx 0.03$) w $\tau^{(3)}$!
Operatory odnowy na różnych zegarach tworzą **wzajemnie niekoherentne bazy** — dokładnie jak w *Compressed Sensing*, co pozwala jednoznacznie rozdzielić superpozycję sygnałów.

### Krok 3: Faktoryzacja Wiarygodności Asocjacji z Pamięcią Refrakcyjną
Każda aktywna ścieżka $\mathcal{T}\sb{m}$ przechowuje hipotezę klasy $c_m$ (wybierającą jej naturalny zegar $k_m \in \lbrace1,2,3\rbrace$ oraz wymiar kwantowania $d_m \in \lbrace\text{USD}, \text{BTC}\rbrace$) oraz wektor stanu estymowany analitycznie filtrem Kalmana/Gamma (**Rao-Blackwellizacja**), w tym **pozycję ostatniego przypisanego uderzenia na jej własnym zegarze $\tau_m^{\text{last}}$**.

Gdy wpada nowe meta-zdarzenie $y_n$, gęstość wiarygodności przypisania $y_n \leftarrow \mathcal{T}\sb{m}$ wynosi:

$$
\mathcal{L}(y_n \leftarrow \mathcal{T}\sb{m}) = \mathbf{1}\sb{\lbrace s_n = s_m\rbrace} \cdot \underbrace{f_{\text{renewal}}\left(\tau^{(k_m)}(t_n) - \tau_m^{\text{last}} \thinspace\middle|\thinspace \Delta\bar{\tau}\sb{m}, \sigma_{\tau, m}\right)}\sb{\text{Bramka zegarowa z martwą strefą refrakcji}} \cdot \underbrace{f_{\text{size}}\left(V_n^{\text{BTC}} \thinspace\middle|\thinspace \mu_{q,m} P_n^{\beta_m}, \sigma_{q,m}\right)}\sb{\beta_m = -1\text{ (USD) lub } 0\text{ (BTC)}} \cdot \underbrace{\text{DirMult}\left(\mathbf{w}\sb{n} \thinspace\middle|\thinspace \boldsymbol{\alpha}\sb{\text{venue}, m}\right)}\sb{\text{Profil routingu giełd}}
$$

* **Jak działa bramka refrakcyjna w praktyce:** Jeśli `TWAP` ($\Delta t \approx 15\text{ s}$) uderzył `2.1 s` temu, jego gęstość odnowy $f_{\text{renewal}}(2.1\text{ s} \mid 15\text{ s})$ wynosi **zero** (jest w swojej strefie refrakcji `[0, 10.5 s]`). Jeśli dokładnie w tym momencie wpada paczka kupna, a na zegarze $\nu_{\text{USD}}$ od ostatniego strzału ścieżki `POV` obróciło się właśnie wymagane `1.2 mln USD`, paczka z prawdopodobieństwem $>0.99$ trafia do ścieżki `POV`, przesuwając wyłącznie $\tau_{\text{POV}}^{\text{last}}$, bez psucia fazy zegara `TWAP`!

### Krok 4: Zarządzanie Drzewem Hipotez i Odporność na Ciszę Rynkową
* **Algorytm $K$-najlepszych przypisań Murty’ego:** W gęstych minutach utrzymujemy $K$ równoległych hipotez podziału paczek między ścieżki, rozwiązując problem przypisania algorytmem węgierskim/Murty’ego w oknie przesuwnym — pojedyncza zgubiona lub sklejona paczka nie zrywa 90-minutowego śledzenia.
* **Asymetryczne kryterium śmierci ścieżki:** Ścieżkę wygaszamy dopiero wtedy, gdy upływ czasu **na jej własnym zegarze natywnym** przekroczy $\tau^{(k_m)}(t) - \tau_m^{\text{last}} > \Delta\bar{\tau}\sb{m} + 4\sigma_{\tau, m}$. Dzięki temu, gdy rynek zamiera w nocy na 10 minut ($\dot{\nu}\sb{\text{USD}} \approx 0$), uśpiony algorytm `POV` **nie jest fałszywie uznawany za zakończony** — jego zegar $\nu_{\text{USD}}$ po prostu stoi w miejscu i ruszy natychmiast wraz z powrotem obrotu!

---

## 3. Krytyczne Przypadki Brzegowe Mikrostruktury (*Edge-Case Engineering*)

### A. Kolizja Wieloryb-na-Wieloryba (*Active Algo vs. Passive Iceberg Collision*)
* **Scenariusz:** Kupujący program `USD-POV` ($\mathcal{T}\sb{1}$, `600 000 USD/min`) uderza frontalnie w pasywny `Sell Iceberg API` innego wieloryba na `96 000 USD`. Cena zamiera na `96 000` ($\Delta P = 0$) mimo gigantycznego obrotu!
* **Pułapka naiwnych modeli i nasze rozwiązanie:**
  1. Gdybyśmy karmili filtr inwentarza MM surową deltą Taker, system uznałby, że to Market Makerzy wchłonęli `-3 000 000 USD` krótkiej pozycji i zaraz wywołają short-squeeze! Nasze równanie:

     $$d\widehat{Q}\sb{\text{MM}}(t) = -\Big(dV_{\text{taker}}^{\text{net}}(t) - dV_{\text{dark, whale}}^{\text{absorbed}}(t) - dV_{\text{arb}}(t)\Big) - \kappa\thinspace\widehat{Q}\sb{\text{MM}}(t)\thinspace dt$$

     **odejmuje wykrytą masę iceberga $dV_{\text{dark, whale}}^{\text{absorbed}}$**, poprawnie diagnozując: *„Inwentarz MM jest czysty (*$\widehat{Q}\sb{\text{MM}} \approx 0$*) — trwa bezpośredni transfer blokowy między dwoma wielorybami!”*
  2. **Predyktor Zwycięzcy Starcia (*Tug-of-War Rupture Time*):** Zestawiamy oczekiwany pozostały popyt aktywnej ścieżki $\mathcal{T}\sb{1}$ z MHT przeciwko rozkładowi przeżycia rezerwy pasywnego iceberga $S_{\text{iceberg}}(C)$ oraz jego telemetrii agonii ($\Delta \tau_0$, $\tau_{\text{relax}}$). Gdy ścieżka `POV` bije ze stałą mocą, a u pasywnego iceberga pojawia się dryf latencji serializacji z ostatnich 15% życia — dostajemy wyprzedzający sygnał wybicia poziomu zanim padnie ostatnia dolewka!

### B. Dynamiczna Kalibracja z Referencyjnego Arkusza L3 (Coinbase/Bitstamp MBO $\to$ Giełdy L2)
* Jak przenieść dokładną wiedzę z pełnego L3 (gdzie znamy każde `order_id`, prawdziwy rozkład wielkości zleceń wielorybów i ich pozycję w FIFO) na Binance/Bybit dające tylko L2?
* **Bezwymiarowy Transfer Kwantyli (*Scale-Invariant Empirical Bayes*):** Nie przenosimy bezwzględnych rozmiarów w BTC (bo głębokość Binance Perp jest wielokrotnie większa niż Bitstamp Spot). Normalizujemy rozmiary zleceń na każdej giełdzie $e$ przez bieżącą medianową głębokość Twardego Rdzenia BBO tej giełdy: $\tilde{q} = q / \bar{D}\sb{\text{sticky}, e}(t)$. Z giełdy L3 estymujemy w czasie rzeczywistym bezwymiarowy wykładnik ogona Pareto $\alpha_{\text{L3}}(t)$ oraz warunkową kopułę przeżycia dużych zleceń w aktualnym reżimie zmienności $\sigma_t$, używając jej jako **żywego priora Bayesa** dla tomografii prawostronnie ocenzurowanych matchowań (Klasa 6) na wszystkich giełdach L2!

### C. Ochrona przed Desynchronizacją `trade` vs. `depth` w Kaskadach (*Engine Backpressure Guard*)
* Podczas gwałtownych likwidacji strumień `trade` potrafi wyprzedzać paczkowane aktualizacje `depth` o `15–90 ms` czasu zegarowego. Liczenie nadmiaru egzekucji Klasy 1 ($S_{\text{native}}$) w czasie odbioru pakietów wygenerowałoby fałszywe „icebergi-widma” na każdym przebijanym poziomie!
* **Twarda reguła:** Wszystkie równania bilansu masy Ciemnej Masy zamykamy **wyłącznie w domkniętych przedziałach numerów sekwencyjnych silnika $[u_{\text{pre}}, u_{\text{post}}]$** (`sequence_id`), nigdy po lokalnym zegarze odbioru.

### D. Odporność na Pętle Par Zero-Fee (*Zero-Fee Wash Loop Immunity*)
* Na parach promocyjnych bez prowizji boty generują symetryczne pętle `Fill -> 5ms Refill`, udające icebergi API i pompujące sztuczny obrót do zegara $\nu(t)$. Odcinamy je dwoma filtrami: (1) wagą `Information Share` z Wątku 4 w całce zegara $\nu_{\text{USD}}(t)$ oraz (2) testem asymetrii kierunkowej — prawdziwy iceberg broni jednej strony i pochłania zewnętrzny kapitał, podczas gdy pętla wash-tradingowa wykazuje symetryczne samoodnawianie obu stron BBO przy zerowym przepływie netto między giełdami.

---

## 4. Matematyczny Interfejs Wyjściowy: Wątek 2 $\longrightarrow$ Wątek 3 i Wątek 6

Poniżej definiuję dokładny sposób, w jaki wyniki Wątku 2 wchodzą jako zmienne stanu do fizyki ośrodka (Wątek 3) oraz stochastycznych pól kontaktu (Wątek 6).

### A. Sprzężenie z Wątkiem 3: Efektywna Masa Bezwładna $\mathcal{M}\sb{\text{eff}}(p, t)$ i Prąd Wielorybów $J_{\text{whale}}(t)$
W Wątku 3 surowa widoczna książka kłamałaby dwojako: ignorowałaby niewidzialną Ciemną Masę (traktując ją jak próżnię) oraz przeceniałaby Ściany-Wydmuszki ($\text{HSVI} \to 1$). Konstruujemy **Zunifikowaną Gęstość Masy Bezwładnej Poziomu $p$**:

$$
\mathcal{M}\sb{\text{eff}}(p, t) = \underbrace{V_{\text{sticky}}(p, t)\big(1 - \text{HSVI}(p, t)\big)}\sb{\text{Zdegradowany Rdzeń Widoczny}} \thickspace+\thickspace \underbrace{\sum_{c \in \lbrace1,2,4,6,7\rbrace} \text{MRL}\sb{c}\big(C_c(t)\big)\cdot\big(1 - h_{\text{rupture}}^{(c)}(p, t)\big)}\sb{\text{Oczekiwana Rezerwa Podwodna $\times$ Zdrowie Bariery}} \thickspace+\thickspace \underbrace{\rho_{\text{cushion}}(p, t)}\sb{\text{Gęstość Poduszki Kl. 3}} \thickspace+\thickspace \underbrace{\kappa_{\text{tether}}(t)\thinspace\mathcal{M}\sb{\text{anchor}}(p - b_t, t)}\sb{\text{Masa Arbitrażowa na Uwięzi Kl. 5}}
$$

gdzie:
* $\text{MRL}\sb{c}(C) = \mathbb{E}[Q_{\text{tot}} - C \mid Q_{\text{tot}} > C] = \frac{1}{S(C)}\int_C^\infty S(u)\thinspace du$ to **Oczekiwana Pozostała Rezerwa (*Mean Residual Life*)** wyliczona z wielomodalnego rozkładu przeżycia $S(C)$ na kratach instytucjonalnych,
* $1 - h_{\text{rupture}}^{(c)}(p, t) \in [0, 1]$ dyskontuje masę w ostatnich 10–20% życia, gdy rośnie dylatacja czasu relaksacji $\tau_{\text{relax}}$ i dryf latencji serializacji,
* $\kappa_{\text{tether}}(t)\thinspace\mathcal{M}\sb{\text{anchor}}(p - b_t, t)$ rzutuje realny mur ze Spotu na Perpa — w milisekundzie wycofania ściany na Spocie masa na Perpie spada do zera bez czekania na transakcje!

Z kolei aktywne ścieżki z trackera MHT przekazują do Wątku 3 **Wektor Prądu Wymuszającego Wielorybów**:

$$
J_{\text{whale}}(t) = \sum_{m=1}^{M(t)} s_m \thinspace \widehat{\dot{V}}\sb{m}(t) \thinspace \mathbb{P}(\mathcal{T}\sb{m} \text{ aktywna})
$$

który modyfikuje asymetryczny `Real Cost-to-Move` na horyzoncie $\Delta \tau$: pchanie ceny *pod prąd* aktywnego programu `POV` wieloryba wymaga pokonania sumy $\int \mathcal{M}\sb{\text{eff}}(p)\thinspace dp + |J_{\text{whale}}|\thinspace\Delta \tau$, natomiast ruch *z prądem* wieloryba ma ujemny koszt własny (darmowy wiatr w plecy).

---

### B. Sprzężenie z Wątkiem 6: Całka „Pocisk vs. Pancerz” i Sympleks Kontaktu $\big(P_{\text{bounce}}, P_{\text{break}}, P_{\text{pin}}\big)$

W Wątku 6 nie spłaszczamy pozostałej rezerwy iceberga do samej wartości średniej $\text{MRL}(C)$, ponieważ rozkład $S(C)$ jest **silnie wielomodalny** (skoki hazardu przy `5M, 10M, 25M USD`!). Przekazujemy **pełną warunkową funkcję przeżycia pancerza bariery**:

$$
S_{\mathcal{R}\sb{B}}(q \mid \mathcal{H}\sb{t}) = \mathbb{P}\left(V_{\text{sticky}}^{\text{eff}}(p_B) + Q_{\text{rem}}^{\text{dark}}(p_B) > q \thinspace\middle|\thinspace C(t),\thinspace \text{HSVI},\thinspace h_{\text{rupture}}\right)
$$

1. **Dynamiczne Prawdopodobieństwo Przebicia $P_{\text{break}}(p_B, t)$ w każdym ticku kontaktu:**
   Zestawiamy pancerz $S_{\mathcal{R}\sb{B}}(q)$ z gęstością energii nadchodzącej fali uderzeniowej $f_{\mathcal{A}}(a \mid J_{\text{whale}}, \text{kinematyka W3}, \text{kaskady W4})$ poprzez całkę interferencji obciążenia i wytrzymałości (*Stress–Strength Convolution*):

   $$P_{\text{break}}(p_B, t) = \int_0^\infty f_{\mathcal{A}}(a \mid \mathcal{H}\sb{t}) \cdot \Big(1 - S_{\mathcal{R}\sb{B}}(a \mid \mathcal{H}\sb{t})\Big)\thinspace da$$

   *Efekt na żywo:* Gdy pochłonięty wolumen $C(t)$ dobija do `9.85 mln USD` (tuż pod węzłem `10 mln USD`) albo rośnie $\text{HSVI}$ ściany-wydmuszki, $1 - S_{\mathcal{R}\sb{B}}(a)$ wystrzeliwuje ku $1$, podnosząc $P_{\text{break}}$ na wykresie cTradera z `15%` na `85%` **zanim** poziom pęknie. Jeśli jednak ściana twardo pochłania `10.3 mln USD` bez dryfu latencji, filtr Bayesa przeskakuje na węzeł `25 mln USD` i $P_{\text{break}}$ natychmiast spada z powrotem do `18%`!

2. **Rozdział Pozostałej Szansy $1 - P_{\text{break}}$ pomiędzy Odbicie ($P_{\text{bounce}}$) a Przyklejenie/Mielenie ($P_{\text{pin}}$):**
   To właśnie Wątek 2 dostarcza fizycznego klucza, dlaczego po zatrzymaniu ceny na barierze raz widzimy gwałtowny odskok V-shape ($P_{\text{bounce}}$), a kiedy indziej 15-minutowe przyklejenie ceny do poziomu ($P_{\text{pin}}$):

   $$\ln \frac{P_{\text{bounce}}(p_B, t)}{P_{\text{pin}}(p_B, t)} = \beta_0 + \underbrace{\beta_1 \thinspace u_{\text{dark}}(p_B, t)}\sb{\text{Adwekcja Stepping-Up/Down}} + \underbrace{\beta_2 \thinspace \mathcal{I}\sb{\text{IOC}}(p_B, t)}\sb{\text{Kontratak Snajpera Kl. 4}} + \underbrace{\beta_3 \thinspace \frac{\mathcal{R}\sb{\text{rebound}}}{\tau_{\text{relax}}}}\sb{\text{Sprężystość Poduszki Kl. 3}} - \underbrace{\beta_4 \thinspace \frac{|J_{\text{whale}}^{\text{attack}}(t)|}{\bar{D}\sb{\text{BBO}}}}\sb{\text{Napór wrogiego TWAP/POV}} - \underbrace{\beta_5 \thinspace \Pi_{\text{MM-ratchet}}(p_B)}\sb{\text{Spych inwentarzowy MM w barierę}}$$

   * Jeśli broniący ma aktywny kontratak `IOC`, wysoką sprężystość lub przesuwa ścianę za ceną ($u_{\text{dark}} > 0$), a atakujący nie ma w tle stałego programu `TWAP/POV` $\implies$ dominuje **$P_{\text{bounce}}$**.
   * Jeśli czysto pasywny iceberg ($u_{\text{dark}} = 0$) zderza się ze stałym programem `TWAP/POV` wieloryba po przeciwnej stronie ($|J_{\text{whale}}^{\text{attack}}| \gg 0$) lub z mechanicznym spychem zapakowanych MM $\implies$ dominuje **$P_{\text{pin}}$** (przewidywalne mielenie na poziomie aż do wyczerpania jednej ze stron!).

---

Mamy w tym momencie kompletną, domkniętą matematycznie architekturę Wątku 2 wraz ze wszystkimi warunkami brzegowymi i mostami do Wątków 1, 3, 4, 6 i 7. Czy robimy teraz finalną syntezę w postaci **Karty Specyfikacji Modułu (Wątek 2)** gotowej do wklejenia do Wątku 0 (Master Huba), czy chcesz jeszcze prześwietlić jakiś element?

## Tura 5 — Użytkownik

Teraz krytycznie ocejiamy wszytskie elemennty. Przydzielamy punktacje za wszystkie plaszczysny/szczegoly elementow/narzedzi i na tej podstawie przydzielamy ocebe od 0 do 10 ktora bedzie wejsciem do ostatecznej finalnej syntezy

## Tura 5 — Asystent

Przeprowadzamy **bezlitosny audyt inżynieryjno-quantowy** wszystkich 24 wypracowanych w Wątku 2 narzędzi, pod-mechanizmów i mostów matematycznych. Żadnej taryfy ulgowej dla „eleganckich na papierze” wzorów — oceniamy każdy detal pod kątem tego, gdzie może oślepnąć, przeuczyć się lub wygenerować fałszywy alarm na żywym rynku BTCUSD o częstotliwości `100–1000 Hz`.

---

## 1. Sześć Płaszczyzn Krytycznej Oceny (Skala `0.0 – 10.0`)

Każdy element oceniamy w 6 ortogonalnych wymiarach, z wagami odzwierciedlającymi cel systemu **Rentgen Vision** (wspomaganie decyzji człowieka na cTraderze z wyprzedzeniem ceny, zgodnie z [MASTER_HUB_Architektura_i_Ksiega_Zjawisk.md](file:///home/antigravity/upload/MASTER_HUB_Architektura_i_Ksiega_Zjawisk.md)):

1. **$P_1$ — Przewaga Wyprzedzająca (*Lead-Time & Alpha*, waga `25%`):** Czy daje realny czas na decyzję zanim ruch się dokona, czy opisuje przeszłość?
2. **$P_2$ — Stosunek Sygnału do Szumu (*SNR & Odporność na Fałszywe Alarmy*, waga `20%`):** Odporność na 95% szumu HFT, wash-trading i przypadkowe koincydencje w procesach Poissona/Hawkesa.
3. **$P_3$ — Odporność na Kamuflaż (*Adversarial Robustness*, waga `15%`):** Czy desk instytucjonalny łatwo oślepi detektor drobną zmianą kodu (jitter, zaokrąglenie, split na giełdy), czy opieramy się na twardym prawie fizyki/bilansu?
4. **$P_4$ — Stabilność Numeryczna i Wykonalność Live (*Feasibility >100 Hz*, waga `15%`):** Złożoność obliczeniowa, wielkość próby potrzebna do zbieżności i odporność na jitter strumieni `trade`/`depth`.
5. **$P_5$ — Potencjał Hybrydyzacji (*Cross-Thread Synergy*, waga `15%`):** Siła wzmocnienia wyższych wątków (masy $\mathcal{M}\sb{\text{eff}}$ w W3, atrybucji w W4, Blizn w W5 i pól kontaktu w W6).
6. **$P_6$ — Ergonomia Decyzyjna na cTraderze (*Actionable Clarity*, waga `10%`):** Czytelność sygnału dla tradera pod presją czasu.

$$
\text{Ocena Końcowa} = 0.25\thinspace P_1 + 0.20\thinspace P_2 + 0.15\thinspace P_3 + 0.15\thinspace P_4 + 0.15\thinspace P_5 + 0.10\thinspace P_6
$$

---

## 2. Szczegółowa Punktacja i Krytyka Wszystkich Elementów Wątku 2

### Grupa A: Detektory 7 Klas Ciemnej Masy ($\widehat{M}\sb{\text{dark}}$)

| ID | Narzędzie / Pod-mechanizm | $P_1$ *(25%)* | $P_2$ *(20%)* | $P_3$ *(15%)* | $P_4$ *(15%)* | $P_5$ *(15%)* | $P_6$ *(10%)* | **OCENA** | Krytyczna diagnoza słabych punktów (*Failure Modes*) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **A1** | **Atomowy Nadmiar Egzekucji $S_{\text{native}}$** w domknięciu `sequence_id` *(Kl. 1)* | 7.5 | 9.8 | 6.5 | 9.6 | 9.0 | 9.5 | **8.55** | Twarda księgowość silnika (niemal zero FPR, koszt $O(1){}$), ale topowe instytucje rzadko używają już natywnych icebergów; działa dopiero w chwili kontaktu. |
| **A2** | **Spektralny Grzebień Modułowy $\Phi(\omega)$** na kwancie wierzchołka *(Kl. 1)* | 5.5 | 6.0 | 2.5 | 8.0 | 5.5 | 7.0 | **5.68** | **Słaby punkt:** Jitter rozmiaru rzędu zaledwie $`\pm 3\%`$ niszczy piki harmoniczne; na małych próbach łapie fałszywe rezonanse od okrągłych lotów detalu (`0.1 BTC`). |
| **A3** | **Proces Hawkesa `FIFO-Death -> Add`** z refrakcją 1-do-1 i dryfem toksycznym $\Lambda_{\text{tox}}$ *(Kl. 2)* | 9.2 | 8.8 | 9.0 | 7.6 | 9.6 | 9.0 | **8.89** | Najmocniejszy detektor icebergów API. Ograniczenie: na giełdach bez L3 pozycja śmierci w FIFO jest estymatą (wymaga czystego modelu `Cancel` z W1); spada moc przy bardzo grubych kolejkach. |
| **A4** | **Mikro-Artefakty PRNG:** Entropia mantysy, klif hazardu `1/(b-\tau)`, ujemna autokorelacja paczek *(Kl. 2)* | 5.0 | 5.5 | 4.5 | 5.8 | 5.0 | 5.0 | **5.15** | **Najsłabsze ogniwo:** Profesjonalny OMS zaokrągla loty (zabija entropię mantysy), a rekonstrukcja kształtu `1/(b-\tau)` wymaga `>40` dolewek (zbyt wolna zbieżność na krótkim starciu). |
| **A5** | **Impedancja Przestrzenna $\text{DCAR}(\mathcal{Z})$ + Separacja `50 ms` Wieloryb vs. MM ($\mathcal{K}\sb{\text{2-sided}}$)** *(Kl. 3)* | 9.0 | 8.5 | 9.2 | 8.6 | 9.5 | 9.2 | **8.97** | Kluczowy na współczesne gridy instytucjonalne; test dwustronnego BBO w `<25 ms` genialnie odcina unwind MM. Wymaga regularyzacji $\epsilon(\sigma_t)$ w martwych sesjach. |
| **A6** | **Triada Unikalności Snajpera `IOC`** *(czyszczenie podaży 1:1 + klif* $p_{\text{cap}}$ *+ brak ogona L2 +* $\text{HHI}\sb{\text{taker}}$*)* *(Kl. 4)* | 8.4 | 9.5 | 8.8 | 9.3 | 9.0 | 9.4 | **9.01** | Matematycznie niepodrabialny przez tłum rynkowy; przy *Ask-Quote Sniping* demaskuje barierę po 1 strzale. Ograniczenie: niewidoczny przed pierwszym testem progu $p_{\text{trig}}$. |
| **A7** | **Kowariancja Konwersji Pasywno-Agresywnej $\mathcal{C}\sb{A \to B}(\tau_{AB})$** *(Ściana na uwięzi arbitrażu — Kl. 5)* | 9.3 | 8.3 | 9.0 | 7.8 | 9.6 | 8.8 | **8.83** | Ratuje przed ślepą wiarą w pozorne wsparcia na Perpie; wyprzedza pęknięcie, gdy mur znika na Spocie. Wrażliwy na dryf bazy i koszykowy hedging na wielu giełdach. |
| **A8** | **Dekonwolucja Prawostronnie Ocenzurowanych Matchowań FIFO** + transfer priora z L3 *(Kl. 6)* | 7.4 | 8.6 | 8.5 | 8.2 | 8.4 | 8.0 | **8.14** | Daje twardą granicę dolną $Q_{\text{whale}} > C_{\text{eaten}}$ z samego `trade`, ale aktywuje się dopiero po zjedzeniu drobnicy stojącej przed głazem; górny ogon Pareto ma dużą wariancję. |
| **A9** | **Odwrócona Podatność Zbliżeniowa $\chi_{\text{JIT}}(p)$** *(Warunkowe `Stop-Limit` i Shadow Pegs — Kl. 7)* | 6.8 | 6.2 | 7.0 | 7.8 | 7.2 | 6.8 | **6.92** | **Wysokie ryzyko FPR solo:** Sam skok `add` przed kontaktem bywa obronnym spoofingiem lub wejściem HFT MM przy rozszerzonym spreadzie. Niezbędne bramkowanie z W1! |

---

### Grupa B: Wyczerpanie Rezerwy (*Depletion Hazard*) i Dynamika Przetrwania

| ID | Narzędzie / Pod-mechanizm | $P_1$ *(25%)* | $P_2$ *(20%)* | $P_3$ *(15%)* | $P_4$ *(15%)* | $P_5$ *(15%)* | $P_6$ *(10%)* | **OCENA** | Krytyczna diagnoza słabych punktów (*Failure Modes*) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **B1** | **Wielomodalny Prior Kratowy Rezerwy** ($\mathcal{A}\sb{\text{USD}} \cup \mathcal{A}\sb{\text{BTC}}$) w filtrze przeżycia $S(C)$ | 7.8 | 6.8 | 6.5 | 8.8 | 8.8 | 8.5 | **7.78** | **Pułapka jedno-giełdowa:** Jeśli wieloryb dzieli `25M USD` przez SOR na 3 giełdy, na samym Binance pochłonie np. `11.4M USD` (poza kratą!). Musi liczyć sumę globalną i podlegać pod B2. |
| **B2** | **Telemetria Przedpęknięciowa Ostatnich 10–20%** *(*$\tau_{\text{relax}} \to \infty$*, plastyczność* $\mathcal{R}\sb{m}$*, dryf* $\Delta\tau_0$*, śmierć giełd wtórnych)* | 9.6 | 8.9 | 9.1 | 8.4 | 9.5 | 9.3 | **9.16** | Nie zgaduje budżetu wieloryba, lecz mierzy fizyczną agonię silnika i zmęczenie sprężystości na `5–30 s` przed pęknięciem. Zawodzi tylko przy pojedynczym gigantycznym strzale „one-shot”. |
| **B3** | **Indeks Ściany-Wydmuszki ($\text{HSVI}$) vs. Prędkość Adwekcji $u_{\text{dark}}$** *(Hollow Wall vs. Stepping-Up/Down)* | 9.5 | 9.1 | 8.8 | 9.0 | 9.8 | 9.8 | **9.32** | Eliminuje klasyczną pułapkę kupowania „obronionego, ale martwego w środku” poziomu i wyłapuje agresywną pogoń pasywną. Natychmiastowa wartość wizualna i fizyczna. |

---

### Grupa C: Behavioral Fingerprinting („DNA Algorytmów”) i Wielozegarowy MHT

| ID | Narzędzie / Pod-mechanizm | $P_1$ *(25%)* | $P_2$ *(20%)* | $P_3$ *(15%)* | $P_4$ *(15%)* | $P_5$ *(15%)* | $P_6$ *(10%)* | **OCENA** | Krytyczna diagnoza słabych punktów (*Failure Modes*) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **C1** | **Zegar Obrotu Dolarowego $\nu_{\text{USD}}(t)$ + Krzywa Czynnika Fano $F(\Delta\nu_{\text{USD}})$** | 9.0 | 9.1 | 9.4 | 8.9 | 9.2 | 8.8 | **9.08** | Rozbija jednocześnie kamuflaż `POV`, szum odnowy $`\pm 30\%`$ i zmienność ceny. Wymaga `5–12 min` (`15–30` paczek) na rozruch statystyczny — narzędzie tła kampanii, nie pojedynczej sekundy. |
| **C2** | **Hiperboliczne Skalowanie $\beta = -1$ ($\log V$ vs. $\log P$)** + konserwacja pod-bloków harmonogramu USD | 7.6 | 8.2 | 8.5 | 7.5 | 8.2 | 8.0 | **7.97** | **Słabość w konsolidacji:** Gdy cena stoi w wąskim paśmie `<0.2%`, $\text{Var}(\log P) \to 0$ i estymator nachylenia $\widehat{\beta}$ traci zbieżność (wtedy ratuje go tylko test sumy pod-okien). |
| **C3** | **Periodogram Lomba-Scargle’a w Czasie Fizycznym $t$** i faza zegara NTP | 7.5 | 8.0 | 5.2 | 9.0 | 7.0 | 8.2 | **7.48** | Błyskawicznie łapie sztywne `TWAP`-y na kracie, ale ślepnie przy błądzeniu losowym fazy (*renewal*) i `POV`. Zostaje wyłącznie jako pod-kanał zegara $\tau^{(1)}$. |
| **C4** | **Dyskryminator Szoku Wolumenowego (`VWAP` vs `POV`) oraz Profil Pilności `IS` ($\kappa, P_{\text{arrival}}$)** | 7.8 | 6.6 | 7.8 | 6.8 | 7.8 | 7.5 | **7.38** | **Ryzyko konfuzji `IS`:** Wykładniczo gasnące tempo $e^{-\kappa t}$ algorytmu `IS` łatwo pomylić z naturalnie wygasającym zrywem tłumu FOMO, jeśli nie wymusimy zgodności wektora SOR $\mathbf{w}\sb{n}$. |
| **C5** | **Wielozegarowy Tracker Wielu Hipotez (*MC-RBMHT*)** z procesem Dirichleta i algorytmem Murty’ego | 9.1 | 8.2 | 9.3 | 6.4 | 9.3 | 8.6 | **8.53** | Rozplata nakładające się algorytmy, ale **w pełnej wersji jest zbyt ciężki i grozi fragmentacją ścieżek** ($P_4 = 6.4$). Wymaga twardego odchudzenia (sito $q_{0.85}$ i limit $M_{\max} = 4$). |

---

### Grupa D, E i I: Konstelacje SOR, Drapieżne Pętle, Inwentarz MM oraz Mosty Systemowe

| ID | Narzędzie / Pod-mechanizm | $P_1$ *(25%)* | $P_2$ *(20%)* | $P_3$ *(15%)* | $P_4$ *(15%)* | $P_5$ *(15%)* | $P_6$ *(10%)* | **OCENA** | Krytyczna diagnoza słabych punktów (*Failure Modes*) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **D1** | **Wewnątrzgiełdowa Rekonstrukcja Atomowych Sweepów Taker** | 7.2 | 9.7 | 9.0 | 9.9 | 9.8 | 8.5 | **8.90** | Obowiązkowy fundament higieny danych $O(1)$ przed jakąkolwiek analizą delty i wielorybów; sam w sobie jest pre-procesorem, nie predyktorem. |
| **D2** | **Relatywistyczny Stożek Świetlnego SOR ($\lvert t_i - t_j \rvert < \tau_{ij}^{\min}$) + Brak Fali Ostrzegawczej `Cancel`** | 9.5 | 9.6 | 9.8 | 8.8 | 9.7 | 9.4 | **9.48** | **Najwyższa ocena w Wątku 2.** Oparty na nieprzekraczalnej prędkości światła w światłowodzie i wyścigu MM vs Arb. Bezbłędnie oddziela kapitał instytucjonalny od echa arbitrażu. |
| **E1** | **Detektor Par `Ping-then-Pounce` vs. Pasywny Odbiornik Sonaru Kruchości $\chi_{\text{frag}}(t)$** | 7.6 | 7.0 | 7.8 | 8.4 | 8.8 | 7.4 | **7.79** | **Rozszczepienie:** Samo `20 ms` między `Ping` a `Pounce` jest za szybkie dla człowieka i tonie w kurzu detalu. Przewagę daje wyłącznie akumulowana przez sekundy podatność $\chi_{\text{frag}}(t)$! |
| **E2** | **Trójfazowy Detektor *Engineered Stop-Run*** ($\text{HIER}$ + beton absorpcji $\dot{P} \to 0$ w szczycie kaskady) | 9.3 | 8.8 | 9.0 | 8.5 | 9.6 | 9.7 | **9.12** | Chirurgiczny sygnał odwrócenia V-shape w kulminacji paniki; idealny pod wizualny styl handlu na cTraderze. Wymaga sprzężenia z mapą likwidacji z W4. |
| **E3** | **Oczyszczony Filtr Inwentarza MM $\widehat{Q}\sb{\text{MM}}(t)$ + Bariera EKF $Q_{\text{cap}}(t)$ i *Zero-Delta Ratchet*** | 9.4 | 8.6 | 8.9 | 8.0 | 9.6 | 9.4 | **8.99** | Wyjaśnia „niewidzialne wypychanie ceny bez delty” i wskazuje próg kapitulacji VaR. **Korekta krytyczna:** MM mogą hedgować się przez OTC/CME — EKF musi gasić $\widehat{Q}\sb{\text{MM}}$, gdy znika $\mathcal{S}\sb{\text{obs}}$! |
| **I1** | **Most W2 $\to$ W3:** Zunifikowana Masa Bezwładna $\mathcal{M}\sb{\text{eff}}(p,t)$ i Prąd Wielorybów $J_{\text{whale}}(t)$ | 9.2 | 9.0 | 9.0 | 9.1 | 9.9 | 9.2 | **9.22** | Chroni Wątek 3 przed ślepotą na ukryte ściany i fałszywym zaufaniem do ścian-wydmuszek; spójna jednostka fizyczna (`BTC/tick` i `BTC/s`). |
| **I2** | **Most W2 $\to$ W6:** Splot „Pocisk vs. Pancerz” dla $P_{\text{break}}$ + Log-Szanse $P_{\text{bounce}}/P_{\text{pin}}$ | 9.4 | 8.7 | 8.9 | 8.3 | 9.9 | 9.6 | **9.12** | Zamienia wielomodalną niepewność rezerwy i aktywne ścieżki MHT bezpośrednio w znormalizowany sympleks prawdopodobieństwa $\Delta^2$ aktualizowany w każdym ticku. |

---

## 3. Ranking i Sito Selekcyjne — Decyzja Architektoniczna do Finalnej Syntezy

Na podstawie powyższej punktacji dzielimy arsenał Wątku 2 na **trzy ścisłe koszyki**, które zdeterminują ostateczną architekturę modułu:

### Koszyk I: Twardy Rdzeń Produkcyjny (*Tier-1 Core*, ocena `8.80 – 9.50`) — Wchodzi w całości
1. **`D2` (`9.5/10`)** — Relatywistyczny Filtr Konstelacji Globalnego SOR vs. Echo Arbitrażu (z pre-procesorem atomowych sweepów **`D1` `8.9/10`**).
2. **`B3` (`9.3/10`)** — Separacja *Hollow Wall Survival* ($\text{HSVI}$) vs. *Stepping-Up/Down Advection* ($u_{\text{dark}}$).
3. **`I1` (`9.2/10`) & `I2` (`9.1/10`)** — Matematyczne mosty wyjściowe $\mathcal{M}\sb{\text{eff}}(p,t)$, $J_{\text{whale}}(t)$ oraz splotowy sympleks $(P_{\text{bounce}}, P_{\text{break}}, P_{\text{pin}})$.
4. **`B2` (`9.2/10`)** — Fizyczna Telemetria Przedpęknięciowa ostatnich 10–20% życia bariery ($\tau_{\text{relax}}, \mathcal{R}\sb{m}, \Delta\tau_0$, wygaszanie giełd satelickich).
5. **`E2` (`9.1/10`)** — Trójfazowy Detektor *Engineered Stop-Run* ($\text{HIER}$).
6. **`C1` (`9.1/10`)** — Subordynacja do Zegara Obrotu Dolarowego $\nu_{\text{USD}}(t)$ i analiza dyspersji Fano.
7. **`A6` (`9.0/10`)** — Triada Unikalności Snajpera Agresywnego `IOC`.
8. **`E3` (`9.0/10`)** — Oczyszczony Filtr Inwentarza MM $\widehat{Q}\sb{\text{MM}}(t)$ ze sprzężeniem zwrotnym EKF do obserwowalnego przekoszenia $\mathcal{S}\sb{\text{obs}}(t)$ (ochrona przed niewidocznym hedgingiem OTC).
9. **`A5` (`9.0/10`)** — Elastyczna Poduszka Strefowa $\text{DCAR}(\mathcal{Z})$ ze skośnym dyskryminatorem pierwszych `50 ms` ($\mathcal{K}\sb{\text{2-sided}}$).
10. **`A3` (`8.9/10`) & `A7` (`8.8/10`)** — Proces Hawkesa `FIFO-Death -> Add` dla icebergów API oraz detektor ścian na uwięzi arbitrażowej $\mathcal{C}\sb{A \to B}(\tau_{AB})$.

### Koszyk II: Narzędzia Warunkowe (*Tier-2 Gated*, ocena `7.35 – 8.79`) — Wchodzą WYŁĄCZNIE z poprawkami z audytu
* **`A1` (`8.6/10`)** — Natywny nadmiar $S_{\text{native}}$: wchodzi jako szybka warstwa bazowa $O(1)$ pod `A3`, ściśle zamknięta w klamrach `sequence_id`.
* **`C5` (`8.5/10`)** — Wielozegarowy Tracker *MC-RBMHT*: **odchudzamy obliczeniowo** — zastępujemy pełny proces Dirichleta lekkim trackerem o limicie $M_{\max} = 4$ ścieżek karmionym wyłącznie meta-sweepami z górnego kwantyla $q_{0.85}$ lub potwierdzonymi przez SOR (`D2`).
* **`A8` (`8.1/10`)** — Prawostronnie ocenzurowane matchowania FIFO: używamy twardej granicy dolnej $Q_{\text{whale}} > C_{\text{eaten}}$, traktując ogon Pareto z L3 zachowawczo (mediana zamiast wartości oczekiwanej wrażliwej na gruby ogon).
* **`C2` (`8.0/10`), `B1` (`7.8/10`), `C3` (`7.5/10`), `C4` (`7.4/10`)**:
  * Nachylenie dolarowe $\beta = -1$ (`C2`) włączamy tylko wtedy, gdy rozpiętość ceny na ścieżce przekroczy `0.4%`.
  * Kratę instytucjonalną `B1` liczymy **na sumie wielogiełdowej SOR**, nigdy na wyrwanej z kontekstu jednej giełdzie, i podporządkowujemy jej wagę pod fizyczną agonię `B2`.
  * Detektor `IS` (`C4`) bramkujemy obowiązkową zgodnością wektora routera giełdowego $\mathbf{w}\sb{n}$.
* **`E1` (`7.8/10`)** — Odrzucamy łapanie pojedynczych par `20 ms` pod handel ręczny; zostawiamy wyłącznie **skumulowany Pasywny Odbiornik Sonaru Kruchości $\chi_{\text{frag}}(t)$** jako wejście wyprzedzające do Wątku 3.

### Koszyk III: Odcięcie (*Tier-3 Pruned*, ocena `< 7.0`) — Odrzucamy z głównej architektury czasu rzeczywistego
* **`A4` (`5.1/10`)** — Entropia mantysy i nieparametryczna rekonstrukcja klifu `1/(b-\tau)`: zbyt kruche i zbyt wolno zbieżne — **wycinamy**, by nie zaśmiecać modelu szumem.
* **`A2` (`5.7/10`)** — Grzebień Fouriera stałego wierzchołka $\Phi(\omega)$: zbędny duplikat przy obecnym `A1` i `A3`, bezbronny wobec minimalnego jittera — **wycinamy**.
* **`A9` (`6.9/10`)** — Samodzielny detektor `Just-in-Time` $\chi_{\text{JIT}}$: **nie występuje jako osobny moduł w W2** — przenosimy go do połączenia hybrydowego z *Proximity Survival* z Wątku 1 (dopiero przetrwanie pierwszego kontaktu odróżnia `Shadow Peg` od obronnego spoofingu!).

---

Czy akceptujesz powyższą punktację i cięcia inżynieryjne (Koszyki I + skorygowany II, eliminacja III)? Jeśli tak, w kolejnym kroku wygeneruję na tej czystej bazie ostateczną, skondensowaną **Finalną Syntezę Architektury Wątku 2 oraz Kartę Specyfikacji Modułu** według szablonu z [MASTER_HUB_Architektura_i_Ksiega_Zjawisk.md](file:///home/antigravity/upload/MASTER_HUB_Architektura_i_Ksiega_Zjawisk.md) do przeniesienia do Wątku 0.

## Tura 6 — Użytkownik

Tak akceptuje , dzualaj wg twoejego planu

## Tura 6 — Asystent

Poniżej znajduje się **Finalna Synteza Architektury Wątku 2** (uwzględniająca wyłącznie narzędzia z **Koszyka I** oraz skorygowane inżynieryjnie narzędzia z **Koszyka II**, po całkowitym wycięciu balastu z Koszyka III), a bezpośrednio pod nią — gotowa do skopiowania i wklejenia do **Wątku 0** kompletna **Karta Specyfikacji Modułu** zgodna z Sekcją 7 dokumentu [MASTER_HUB_Architektura_i_Ksiega_Zjawisk.md](file:///home/antigravity/upload/MASTER_HUB_Architektura_i_Ksiega_Zjawisk.md#L119-L128).

---

## Część I: Zintegrowana Architektura Potoku Wątku 2 (DAG Czasu Rzeczywistego `>100–1000 Hz`)

Po odcięciu kruchych sygnatur (`A2` grzebienia Fouriera stałego kwantu, `A4` entropii mantysy i kształtu `1/(b-\tau)` oraz samodzielnego `A9` bez bramki przeżywalności) cały Wątek 2 układa się w **5-stopniowy potok przyczynowy bez pętli algebraicznych**:

```mermaid
flowchart TD
    S["Strumienie Surowe Multi-Venue: trade, depth, bookTicker + L3 Ref + W1 Sticky Book"] --> L0["WARSTWA 0: Higiena Zdarzeń i Geometria SOR (D1 + D2)"]
    L0 -->|"Atomowe Sweepy + Waga SOR vs Echo Arbitrażu"| L1["WARSTWA 1: Tomograf Ciemnej Masy (A1, A3, A5, A6, A7, A8)"]
    L0 -->|"Meta-Zdarzenia (q > q_0.85 lub SOR)"| L3["WARSTWA 3: Odchudzony Tracker Wielozegarowy MC-RBMHT-Lite (C1-C5)"]
    L1 -->|"Mapa M_dark(p,t) + Klasa Obrony"| L2["WARSTWA 2: Agonia Rezerwy i Polaryzacja Przetrwania (B1-Global, B2, B3)"]
    L1 -->|"Odjęcie Absorpcji Wielorybów dV_dark"| L4["WARSTWA 4: Pułapki Stop-Run i Nieliniowy Inwentarz MM (E1-Lite, E2, E3)"]
    L0 -->|"Odjęcie Arbitrażu dV_arb"| L4
    L2 -->|"HSVI, h_rupture, S(C), u_dark"| OUT["MOSTY WYJŚCIOWE (I1 -> Wątek 3 | I2 -> Wątek 6 | Warstwy #2 i #11 HUD)"]
    L3 -->|"Prąd Wielorybów J_whale(t) + DNA Programów"| OUT
    L4 -->|"Q_MM(t), Q_cap(t), VWAP_MM, HIER, chi_frag"| OUT
```

### Kluczowe Zabezpieczenia Inżynieryjne Wbudowane w Finalny Projekt:
1. **Domknięcie Sekwencyjne zamiast Zegarowego:** Wszystkie bilanse nadmiaru egzekucji (`A1`, `A3`, `A6`, `D1`) operują wyłącznie w domkniętych klamrach `sequence_id` silnika $[u_{\text{pre}}, u_{\text{post}}]$, co całkowicie uodparnia moduł na opóźnienia `depth` względem `trade` w trakcie krachów.
2. **Separacja w Pierwszych `50 ms` Kontaktu:** Każda strefa podwyższonej oporności $\text{DCAR}(\mathcal{Z})$ jest od pierwszej milisekundy testowana skośną kowariancją dwustronnego BBO $\mathcal{K}\sb{\text{2-sided}}$ (`0.5–25 ms`) oraz bramką przeszłego nawisu $\eta_{\text{inv}}$, natychmiast rozdzielając poduszkę wieloryba od pasywnego rozładowywania Market Makerów.
3. **Odchudzony Tracker Wielorybów (`MC-RBMHT-Lite`):** Zamiast pełnego nieparametrycznego procesu Dirichleta na całej taśmie, tracker przyjmuje wyłącznie odfiltrowane meta-sweepy (górny kwantyl $q_{0.85}$ lub $\phi^{\text{SOR}} > 0.7$) z twardym limitem $M_{\max} = 4$ równoległych ścieżek na trzech zegarach $\big(t,\thinspace \nu_{\text{BTC}},\thinspace \nu_{\text{USD}}\big)$, włączając test nachylenia dolarowego $\beta = -1$ tylko przy rozpiętości cenowej ścieżki $`\ge 0.4\%`$.
4. **Samokorygujący Filtr Inwentarza MM z Ochroną przed OTC:** Estymator $\widehat{Q}\sb{\text{MM}}(t)$ jest nie tylko oczyszczony z wielorybów ($dV_{\text{dark}}$) i arbitrażu ($dV_{\text{arb}}$), ale też sprzężony w filtrze EKF z faktycznie obserwowanym przekoszeniem kwotowań $\mathcal{S}\sb{\text{obs}}(t)$ — jeśli MM zhedguje nawis poza rynkiem (OTC/CME) i zdejmie przekoszenie z książki, EKF automatycznie przyspiesza zanik $\widehat{Q}\sb{\text{MM}} \to 0$.

---

## Część II: Karta Specyfikacji Modułu (do przeniesienia do Wątku 0)

---

### KARTA SPECYFIKACJI MODUŁU — WĄTEK 2: UKRYTA MASA, ICEBERGI I ALGORYTMY WIELORYBÓW

#### 1. Nazwa Wątku / Modułu i wybrane narzędzia (estymatory)
**Moduł W2: Tomograf Ciemnej Masy, Cyklu Rezerw i Programów Egzekucyjnych (`DarkMass & WhaleDNA Engine`)**

Wyselekcjonowany zestaw 15 estymatorów po audycie krytycznym (w nawiasie ocena z audytu `0–10`):
* **Pre-procesing i Geometria Multi-Venue:**
  1. `D1` — **Atomowy Rekonstruktor Sweepów Taker** (`8.9`) — sklejanie rozdrobnionych matchowań Maker w pojedyncze decyzje agresora.
  2. `D2` — **Relatywistyczny Filtr Konstelacji SOR vs. Echo Arbitrażu** (`9.5`) — test naruszenia stożka świetlnego $|t_i - t_j| < \tau_{ij}^{\min}$ oraz asymetrii fali ostrzegawczej `Cancel` przed uderzeniem.
* **Detekcja Ciemnej Masy ($\widehat{M}\sb{\text{dark}}$):**
  3. `A1` — **Sekwencyjny Nadmiar Egzekucji $S_{\text{native}}$** (`8.6`) — detektor natywnych icebergów silnikowych i zleceń `True Hidden` ($q_0 = 0$).
  4. `A3` — **Refrakcyjny Proces Hawkesa `FIFO-Death -> Add` z Warunkowaniem Toksycznym $\Lambda_{\text{tox}}$** (`8.9`) — główny detektor zrandomizowanych icebergów API.
  5. `A5` — **Impedancja Przestrzenna $\text{DCAR}(\mathcal{Z})$ + Dyskryminator `50 ms` $\mathcal{K}\sb{\text{2-sided}}$** (`9.0`) — detektor elastycznych poduszek strefowych z natychmiastowym odcięciem unwindu MM.
  6. `A6` — **Triada Unikalności Snajpera `IOC`** (`9.0`) — aktywne niewidzialne bariery agresywne (czyszczenie podaży 1:1 pod $p_{\text{cap}}$, zero ogona L2, $\text{HHI}\sb{\text{taker}} \to 1$, *Ask-Quote Sniping*).
  7. `A7` — **Detektor Ścian na Uwięzi Arbitrażowej $\mathcal{C}\sb{A \to B}(\tau_{AB})$** (`8.8`) — identyfikacja pozornych obron na Perpie napędzanych realnym murem na Spocie.
  8. `A8` — **Tomograf Prawostronnie Ocenzurowanych Głazów FIFO** (`8.1`) — rekonstrukcja dużych zleceń ukrytych w głębi zagregowanego L2 z granulacji `trade` i bezwymiarowego priora z giełdy L3.
* **Cykl Życia i Wyczerpanie Rezerwy:**
  9. `B2` + `B1-Global` — **Silnik Agonii Przedpęknięciowej $h_{\text{rupture}}$ i Wielogiełdowego Przeżycia $S(C)$** (`9.2` / `7.8`) — dylatacja czasu relaksacji $\tau_{\text{relax}}$, plastyczność odbicia $\mathcal{R}\sb{m}$, dryf serializacji $\Delta\tau_0$ i wygaszanie giełd satelickich nałożone na globalną kratę instytucjonalną $\mathcal{A}\sb{\text{USD}} \cup \mathcal{A}\sb{\text{BTC}}$.
  10. `B3` — **Klasyfikator *Hollow Wall* ($\text{HSVI}$) vs. *Stepping-Up/Down Advection* ($u_{\text{dark}}$)** (`9.3`) — odróżnianie wydrenowanej ściany-wydmuszki od agresywnej akumulacji goniącej cenę.
* **DNA Algorytmów Wielorybów:**
  11. `C1` — **Zegar Obrotu Dolarowego $\nu_{\text{USD}}(t)$ i Krzywa Dyspersji Fano $F(\Delta\nu_{\text{USD}})$** (`9.1`) — łamanie kamuflażu programów `POV` i procesów odnowy z szumem $`\pm 30\%`$.
  12. `C5-Lite` (z pod-kanałami `C2`, `C3`, `C4`) — **Odchudzony Wielozegarowy Tracker Wielorybów (`MC-RBMHT-Lite`)** (`8.5`) — jednoczesne rozplatanie do $M_{\max}=4$ nakładających się programów (`TWAP`, `POV`, `VWAP`, `IS` bramkowane SOR i skalowaniem $\beta = -1$).
* **Drapieżne Pętle i Cykl Inwentarza MM:**
  13. `E1-Lite` — **Pasywny Odbiornik Sonaru Kruchości $\chi_{\text{frag}}(t)$** (`7.8`) — pomiar paniki anulowań MM po mikro-uderzeniach sondujących.
  14. `E2` — **Trójfazowy Detektor *Engineered Stop-Run* ($\text{HIER}$)** (`9.1`) — identyfikacja celowych przebić pod pasywne żniwa płynnościowe.
  15. `E3` — **Oczyszczony Filtr Inwentarza MM $\widehat{Q}\sb{\text{MM}}(t)$ z Hiperboliczną Barierą EKF $Q_{\text{cap}}(t)$** (`9.0`) — detekcja progu przeładowania $Q_{\text{soft}}(t)$, mechanicznego spychu *Zero-Delta Ratchet* oraz punktu kapitulacji VaR.

*(Elementy odrzucone w audycie: grzebień Fouriera stałego kwantu `A2`, entropia mantysy / kształt jądra `A4`, łapanie pojedynczych par `20 ms Ping-Pounce` pod klikanie ręczne; detektor `A9 Just-in-Time` przeniesiony do hybrydy z Wątkiem 1).*

---

#### 2. Wymagane wejścia (strumienie surowe oraz wyjścia z niższych wątków)
* **Strumienie surowe (Multi-Venue Spot + Perp, `exchange_ts`, `sequence_id`):**
  * `trade` (surowe pojedyncze matchowania — **zakaz używania wstępnie sklejonego `aggTrade`** dla Klasy 6 i `D1`!),
  * `depth` (pełne diffy L2 + snapshoty kontrolne),
  * `bookTicker` (nieograniczony BBO sub-10ms),
  * `indexPrice` / `markPrice` (referencja do testu toksycznego dryfu $\Lambda_{\text{tox}}$ i przekoszenia MM),
  * Referencyjny strumień pełnego **L3 Market-by-Order** (np. Coinbase / Bitstamp) jako źródło żywego bezwymiarowego priora ogona wielkości zleceń $\tilde{q} = q / \bar{D}\sb{\text{sticky}, e}(t)$.
* **Wejścia z Wątku 1 (Tomografia L2/L3):**
  * Profil Twardego Rdzenia widocznej płynności $V_{\text{sticky}}(p, t)$ oraz ułamek piany HFT $\theta_{\text{ephemeral}}(p, t)$,
  * Model tempa drenażu kolejki FIFO przez anulowania (`Front-Queue Cancel Hazard`) oraz metryka *Sub-tick Pennying* na $p \pm 1\text{ tick}$.
* **Kontekst pomocniczy z Wątku 4 i Wątku 7:**
  * Dynamiczna baza międzygiełdowa $b_{AB}(t)$, macierz fizycznych minimów propagacji światłowodowej $\mathbf{D}\sb{\text{min}} = [\tau_{ij}^{\min}]$ oraz wagi `Information Share` (do wycięcia par zero-fee z zegara $\nu_{\text{USD}}$).

---

#### 3. Kluczowe formuły koncepcyjne i mechanizmy detekcji (esencja matematyczna)

1. **Separacja Globalnego SOR od Echa Arbitrażu (`D2`):**

   $$\phi_n^{\text{SOR}} = \mathbb{P}\left(|t_i - t_j| < \tau_{ij}^{\min} \thickspace\land\thickspace \lambda_{\text{cancel}, j}\big([t_j - 4\text{ ms}, t_j^-]\big) \approx \mu_{\text{bg}}\right)$$

2. **Refrakcyjny Hawkes `FIFO-Death -> Add` w Strefie Toksycznej (`A3`):**

   $$\lambda_{\text{add}}(t \mid \mathcal{H}\sb{t}) = \mu_{\text{bg}}(t) + \sum_k g_{\text{shifted}}\left(t - t_{\text{FIFO-death}}^{(k)}\right) \cdot \mathbf{1}\sb{\lbrace N_{\text{refill}}(t_{\text{death}}^{(k)}, t^-) = 0\rbrace}, \quad \text{oceniane przy } \Delta s_{[t, t+\tau]}\cdot\text{side} < -\epsilon$$

3. **Poduszka Strefowa i Rozdział `50 ms` Wieloryb vs. Unwind MM (`A5`):**

   $$\text{DCAR}(\mathcal{Z}, t) = \log \frac{\int |dV_{\text{aggr}}(\mathcal{Z})| / \max(\epsilon(\sigma_t), |\Delta P_{\text{mid}}|)}{R_{\text{expected}}\big(V_{\text{sticky}}(\mathcal{Z}), \bar{R}\sb{\text{regime}}\big)}, \qquad \mathcal{K}\sb{\text{2-sided}} = \text{Cov}\left(V_{\text{fill}}^{\text{Ask}}(t),\thinspace \Delta P_{\text{micro}}^{\text{Bid}}([t+0.5\text{ms}, t+25\text{ms}])\right)$$

   *(Wieloryb:* $\text{DCAR} \gg 0 \land \mathcal{K}\sb{\text{2-sided}} \approx 0 \land \partial\text{DCAR}/\partial C \ge 0$*; Unwind MM:* $\mathcal{K}\sb{\text{2-sided}} > 0 \land \partial\text{DCAR}/\partial C < 0 \land |\widehat{Q}\sb{\text{MM}}(t_0^-)| \ge Q_{\text{soft}}$*).*
4. **Triada Snajpera Agresywnego `IOC` (`A6`):**

   $$\max_{m} p_{\max}^{(m)} = p_{\text{cap}}, \qquad \frac{|V_{\text{strike}}^{(m)} - S_{\text{opp}}(\le p_{\text{cap}}, t_m^-)|}{S_{\text{opp}}(\le p_{\text{cap}}, t_m^-)} \to 0, \qquad \Delta V_{\text{L2, post}}(p_{\text{cap}}, t_m^+) = 0, \qquad \text{HHI}\sb{\text{taker}} \to 1$$

5. **Zegar Obrotu Dolarowego i Faktoryzacja Wielozegarowego Trackera `MC-RBMHT-Lite` (`C1`, `C5-Lite`):**

   $$\nu_{\text{USD}}(t) = \int_0^t P_u\big(1 - w_{\text{arb}}(u)\big)\thinspace dV_{\text{mkt}}(u), \qquad F(\Delta\nu_{\text{USD}}) = \frac{\text{Var}(N_{\Delta\nu_{\text{USD}}})}{\mathbb{E}[N_{\Delta\nu_{\text{USD}}}]} \ll 1$$

   $$\mathcal{L}(y_n \leftarrow \mathcal{T}\sb{m}) = \mathbf{1}\sb{\lbrace s_n = s_m\rbrace} \cdot f_{\text{renewal}}\left(\tau^{(k_m)}(t_n) - \tau_m^{\text{last}}\right) \cdot f_{\text{size}}\left(V_n^{\text{BTC}} \mid \mu_{q,m} P_n^{\beta_m}\right) \cdot \text{DirMult}\left(\mathbf{w}\sb{n} \mid \boldsymbol{\alpha}\sb{m}\right)$$

6. **Oczyszczony Inwentarz MM i Hiperboliczna Bariera Przeładowania EKF (`E3`):**

   $$d\widehat{Q}\sb{\text{MM}}(t) = -\Big(dV_{\text{taker}}^{\text{net}}(t) - dV_{\text{dark, whale}}^{\text{absorbed}}(t) - dV_{\text{arb}}(t)\Big) - \kappa_{\text{EKF}}\big(\mathcal{S}\sb{\text{obs}}(t)\big)\thinspace\widehat{Q}\sb{\text{MM}}(t)\thinspace dt$$

   $$\mathcal{S}\sb{\text{obs}}(t) = -\frac{\gamma_0\thinspace\sigma^2(t)\thinspace\widehat{Q}\sb{\text{MM}}(t)}{1 - \big(\widehat{Q}\sb{\text{MM}}(t) / Q_{\text{cap}}(t)\big)^2}, \qquad Q_{\text{soft}}(t) \approx 0.65\thinspace Q_{\text{cap}}(t) \propto \frac{B_{\text{VaR}}}{P_t\thinspace\sigma_\tau(t)}$$

7. **Mosty Matematyczne do Wątku 3 (`I1`) oraz Wątku 6 (`I2`):**

   $$\mathcal{M}\sb{\text{eff}}(p, t) = V_{\text{sticky}}(p,t)\big(1 - \text{HSVI}(p,t)\big) + \sum_{c} \text{MRL}\sb{c}\big(C_c(t)\big)\big(1 - h_{\text{rupture}}^{(c)}(p,t)\big) + \rho_{\text{cushion}}(p,t) + \kappa_{\text{tether}}(t)\mathcal{M}\sb{\text{anchor}}(p - b_t, t)$$

   $$P_{\text{break}}(p_B, t) = \int_0^\infty f_{\mathcal{A}}(a \mid \mathcal{H}\sb{t})\Big(1 - S_{\mathcal{R}\sb{B}}(a \mid \mathcal{H}\sb{t})\Big)\thinspace da, \quad \ln\frac{P_{\text{bounce}}}{P_{\text{pin}}} = \beta_0 + \beta_1 u_{\text{dark}} + \beta_2 \mathcal{I}\sb{\text{IOC}} + \beta_3 \frac{\mathcal{R}\sb{\text{rebound}}}{\tau_{\text{relax}}} - \beta_4 \frac{|J_{\text{whale}}^{\text{attack}}|}{\bar{D}\sb{\text{BBO}}} - \beta_5 \Pi_{\text{MM}}$$

---

#### 4. Wyjścia modułu (wektory stanu / pola przekazywane wyżej)
1. **Na siatce cenowej $(p, t)$ (bezpośrednio zasila Warstwę #2 „Mapa Ciemnej Masy”, Wątek 3, Wątek 5 i Wątek 6):**
   * $\widehat{M}\sb{\text{dark}}(p, t)$ oraz zunifikowana masa bezwładna $\mathcal{M}\sb{\text{eff}}(p, t)$ (`BTC/tick`),
   * Wektor klasy obrony $\mathbf{c}\sb{\text{dark}}(p, t) \in \lbrace\text{Native}, \text{API-Jitter}, \text{Cushion}, \text{IOC-Sniper}, \text{Arb-Tethered}, \text{FIFO-Boulder}\rbrace$,
   * Pełna warunkowa funkcja przeżycia rezerwy $S_{\mathcal{R}\sb{B}}(q \mid \mathcal{H}\sb{t})$, hazard przedpęknięciowy $h_{\text{rupture}}(p, t) \in [0, 1]$, indeks ściany-wydmuszki $\text{HSVI}(p, t) \in [0, 1]$ oraz prędkość adwekcji ściany $u_{\text{dark}}(p, t)$ (`USD/s`).
2. **Globalne wektory stanu w czasie $t$ (zasila Warstwę #11 „Ślad Programów Wielorybów”, HUD w Wątku 8 oraz Wątek 3/6):**
   * Lista aktywnych ścieżek wielorybów $\lbrace\mathcal{T}\sb{m}\rbrace_{m=1}^{\le 4}$: `(Strona, Typ: TWAP/POV/VWAP/IS, Waluta: USD/BTC, Tempo USD/min, Stopa partycypacji \gamma, Profil giełd \mathbf{w}_m)` oraz wypadkowy prąd wielorybów $J_{\text{whale}}(t)$,
   * Stan cyklu MM: $\big(\widehat{Q}\sb{\text{MM}}(t),\thinspace Q_{\text{soft}}(t),\thinspace Q_{\text{cap}}(t),\thinspace \overline{\text{VWAP}}\sb{\text{MM}}(t),\thinspace P_{\text{VaR\textunderscore flip}}(t),\thinspace \text{Flaga Zero-Delta Ratchet}\big)$,
   * Flagi zdarzeń drapieżnych: `StopRun_Harvest_Active` (z wartością $\text{HIER}$) oraz indeks kruchości sonarowej $\chi_{\text{frag}}(t)$.

---

#### 5. Kandydaci na Hybrydy (z którymi narzędziami z innych wątków warto to skrzyżować)
1. **Hybryda `W1 × W2` („Shadow-Peg Authenticator”):** Skrzyżowanie *Odwróconej Podatności Zbliżeniowej* $\chi_{\text{JIT}}$ (`A9`) z modelem *Proximity Survival* i *Optimal Transport* z Wątku 1 — odróżnia prawdziwą płynność warunkową `Just-in-Time` wieloryba od obronnego spoofingu HFT.
2. **Hybryda `W2 × W3` („Pre-Breakout Boil & Sonar Fuse”):** Połączenie pasywnego sonaru kruchości $\chi_{\text{frag}}(t)$ (`E1-Lite`) oraz agonii rezerwy $h_{\text{rupture}}$ (`B2`) z *Temperaturą/Entropią MM* z Wątku 3 — wyznacza dokładny ułamek sekundy, w którym oblężona ściana traci pancerz i przechodzi w eksplozywne wybicie.
3. **Hybryda `W2 × W4` („Liquidation Harvest Magnet”):** Nałożenie trójfazowego detektora *Engineered Stop-Run* (`E2`) na *Mapę Klastrów Likwidacji i GEX* z Wątku 4 — z wyprzedzeniem wskazuje, pod którym klastrem likwidacji wieloryb podstawił niewidzialną sieć absorpcyjną, odróżniając kaskadę terminalną od pułapki V-shape.
4. **Hybryda `W2 × W5` („Dark-Mass Scar Polarizer”):** Przekazanie historii zjedzonych kontra niewyczerpanych rezerw ($\text{HSVI}$ vs. nieprzebita poduszka `A5`/`A6` oraz uwięziony $\overline{\text{VWAP}}\sb{\text{MM}}$) do Wątku 5 — determinuje polaryzację nowej Blizny Rynkowej: *niezrealizowany lub broniony wieloryb = Twarda Bariera*, natomiast *niewyzerowany nawis* $\overline{\text{VWAP}}\sb{\text{MM}}$ *= Magnes (Atraktor Powrotny)*.
5. **Hybryda `W2 × W4 × W8` („True Institutional Flow Compass”):** Fuzja konstelacji SOR (`D2`) i ścieżek `USD-POV` (`C1/C5-Lite`) z *Driver Attribution Spot USD vs. Perp* (Wątek 4) na głównym kompasie HUD cTradera.

---

#### 6. Hipotezy falsyfikacyjne dla Laboratorium Walidacji (Wątek 7)
Każdy estymator Wątku 2 przed wdrożeniem musi obronić się na danych historycznych *out-of-sample* wobec poniższych prób obalenia ($H_0$):
1. **Test Falsyfikacji Ściany-Wydmuszki (`B3` — $\text{HSVI}$):**
   * $H_0$*:* Poziomy po odbiciu z wysokim $\text{HSVI} > 0.75$ pękają przy kolejnym re-teście w oknie `15 min` z takim samym prawdopodobieństwem jak poziomy o tej samej widocznej wielkości L2, lecz niskim $\text{HSVI} < 0.25$.
   * *Kryterium akceptacji:* Istotny statystycznie wzrost częstości przebicia przy re-teście ($\Delta P_{\text{break}} \ge +30\text{ p.p.}$, $p < 10^{-4}$) oraz wyższy poślizg po przebiciu.
2. **Test Falsyfikacji Agonii Przedpęknięciowej (`B2` — $h_{\text{rupture}}$):**
   * $H_0$*:* Dylatacja czasu relaksacji $\tau_{\text{relax}}$ i dryf latencji dolewek $\Delta\tau_0$ nie wyprzedzają momentu przełamania aktywnego iceberga/poduszki lepiej niż naiwny czas trwania obrony poziomu.
   * *Kryterium akceptacji:* Pole pod krzywą $\text{AUC-ROC} > 0.72$ dla predykcji pęknięcia bariery w horyzoncie `5–30 s` przed jej fizycznym przebiciem.
3. **Test Falsyfikacji Separacji `50 ms` Wieloryb vs. MM (`A5` — $\mathcal{K}\sb{\text{2-sided}}$):**
   * $H_0$*:* Strefy o wysokim $\text{DCAR}$ z dodatnim dwustronnym sprzężeniem BBO ($\mathcal{K}\sb{\text{2-sided}} > 0$) i wcześniejszym nawisem $\widehat{Q}\sb{\text{MM}}$ wykazują taką samą trwałość oporu po przehandlowaniu $|\widehat{Q}\sb{\text{MM}}|$ jak strefy o $\mathcal{K}\sb{\text{2-sided}} \approx 0$.
   * *Kryterium akceptacji:* Gwałtowny spadek oporności ($\text{DCAR} \to 0$) natychmiast po zrównaniu obrotu z $|\widehat{Q}\sb{\text{MM}}(t_0^-)|$ w grupie $\mathcal{H}\sb{\text{MM}}$ przy utrzymaniu oporności w grupie $\mathcal{H}\sb{\text{Whale}}$.
4. **Test Falsyfikacji Zegara Obrotu Dolarowego i Trackera (`C1` / `C5-Lite`):**
   * $H_0$*:* Wykrycie aktywnej ścieżki `POV/TWAP` w pierwszych `15 minutach` jej trwania nie ma mocy predykcyjnej dla znaku zrealizowanego przepływu instytucjonalnego i dryfu ceny w kolejnych `15–45 minutach` (w tym na syntetycznie wstrzykniętych do prawdziwej taśmy zleceniach testowych z szumem $`\pm 30\%`$).
   * *Kryterium akceptacji:* Czułość rekonstrukcji wstrzykniętych programów syntetycznych (`Recall > 80%` dla programów `>5% POV` przy `FPR < 10%`) oraz dodatnia autokorelacja kierunkowego prądu $J_{\text{whale}}$ poza próbą.
5. **Test Falsyfikacji Stożka Świetlnego SOR (`D2`):**
   * $H_0$*:* Uderzenia wielogiełdowe sklasyfikowane jako przestrzeniopodobny `Global SOR` ($\phi^{\text{SOR}} > 0.8$) mają taki sam współczynnik trwałego wpływu na cenę (*Permanent Price Impact* po `60 s` i `300 s`) jak uderzenia tej samej sumarycznej wielkości sklasyfikowane jako `Lokalny Strzał + Echo Arbitrażu`.
   * *Kryterium akceptacji:* Istotnie wyższy trwały wpływ cenowy (*Permanent Impact*) i niższy powrót do średniej (*Mean Reversion*) dla konstelacji `Global SOR`.
6. **Test Falsyfikacji Progu Przeładowania Inwentarza MM (`E3`):**
   * $H_0$*:* Przekroczenie dynamicznego progu $|\widehat{Q}\sb{\text{MM}}(t)| > Q_{\text{soft}}(t)$ przy wygasłej agresji Taker ($\dot{V}\sb{\text{taker}} \approx 0$) nie generuje istotnego statystycznie dryfu powrotnego w kierunku $\overline{\text{VWAP}}\sb{\text{MM}}$ względem momentów o $|\widehat{Q}\sb{\text{MM}}| < 0.3\thinspace Q_{\text{soft}}$.
   * *Kryterium akceptacji:* Dodatnia wartość oczekiwana powrotu do $\overline{\text{VWAP}}\sb{\text{MM}}$ w strefie $[Q_{\text{soft}}, Q_{\text{cap}})$ oraz skokowa zmiana znaku dryfu (akceleracja squeeze’u) po przebiciu bariery bólu $P_{\text{VaR\textunderscore flip}}$.

---

**Wątek 2 z 8 jest w pełni domknięty koncepcyjnie, przefiltrowany krytycznie i gotowy do integracji w Wątku 0.** Gdy będziesz gotowy, możemy przejść do rozpracowania kolejnego wątku albo przetestować wybrane przecięcia hybrydowe!
