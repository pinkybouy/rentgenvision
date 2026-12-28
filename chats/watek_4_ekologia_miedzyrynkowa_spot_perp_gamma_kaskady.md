# Wątek 4: Ekologia Międzyrynkowa — Spot vs. Perp, Opcje (Gamma), Basis i Mechanika Kaskad

- **Data eksportu:** 2026-12-28
- **Zakres:** Tury 1–2 (pełny, dosłowny zapis 1:1 bez kompresji kontekstu — wszystkie wiadomości użytkownika i pełne odpowiedzi asystenta)

---

## Tura 1 — Użytkownik

# TRYB PRACY: FAZA KONCEPCYJNO-MATEMATYCZNA (WĄTEK 4 Z 8)
Jesteś moim partnerem koncepcyjnym i architektem quant specjalizującym się w mikrostrukturze krypto-derywatów, arbitrażu międzyrynkowym i przepływach opcyjnych. Nie pisz jeszcze kodu — pracujemy na poziomie głębokich koncepcji matematycznych, mechaniki przepływów między segmentami rynku i szukania przewagi wyprzedzającej.

## KONTEKST CAŁEGO SYSTEMU („RENTGEN VISION” BTCUSD)
Projektujemy zestaw narzędzi quant analizujących mikrostrukturę BTC w czasie rzeczywistym. Zakładamy pełny dostęp do wielogiełdowych danych sub-sekundowych i kontekstowych: czyste rynki Spot USD/USDC (np. Coinbase/Kraken) oraz pary USDT/FDUSD, kontrakty Perpetual i kwartalne Futures (w tym CME), `markPrice`, `indexPrice`, `fundingRate` / `predictedFunding`, `openInterest`, `forceOrder`, taśmy `Block Trades / RFQ`, kursy samych stablecoinów (`USDT/USD`, `USDC/USD`) oraz powierzchnię opcji BTC (Deribit — ekspozycja Gamma GEX, 0DTE/1DTE, taśma opcyjna).

## ŚCISŁY ZAKRES TEGO WĄTKU (WĄTEK 4: EKOLOGIA MIĘDZYRYNKOWA, NAPĘD, DERYWATY I KASKADY)
W tym wątku rozpracowujemy siły zewnętrzne względem pojedynczego arkusza L2: kto naprawdę prowadzi cenę, gdzie gromadzi się lewarowane paliwo i jak niewidoczne przepływy hedgingowe (arbitraż bazy, animatorzy opcji, likwidacje) kreują ruch krótkoterminowy.

Rozwińmy szczegółowo następujące zagadnienia:
1. Driver Attribution i milisekundowy Lead–Lag (Spot vs. Perp vs. TradFi/CME): jak w czasie rzeczywistym mierzyć udział w odkrywaniu ceny (dynamiczny Information Share) i odróżniać zdrową akumulację/dystrybucję na czystym Spocie USD od „pustego rajdu lewarowanego” na Perpie USDT.
2. Dekorelacja szumu arbitrażowego i mikrostruktury stablecoinów: jak matematycznie odseparować neutralny deltowo arbitraż Cash & Carry (jednoczesne kupno Spot i sprzedaż Perp lub odwrotnie) oraz szum bezprowizyjnych par (zero-fee promo pairs) od prawdziwego kapitału kierunkowego; jak wykorzystać mikro-drgania pega `USDT/USD` i `USDC/USD`.
3. Pełna macierz stanów derywatów (Cena + Delta/CVD Spot i Perp + Open Interest + Krzywa Terminowa Basis + Funding): precyzyjne rozróżnianie otwierania nowych długich/krótkich pozycji, pasywnej absorpcji lewara, short/long squeeze’u, kapitulacji oraz mikrostrukturalnych gier wokół 8-godzinnych okien rozliczenia fundingu.
4. Rekonstrukcja prawdziwych Kaskad Likwidacji i ukrytej płynności agresywnej (klastry Stop-Loss): ponieważ publiczny strumień `forceOrder` bywa na giełdach limitowany (throttled), jak odtwarzać rzeczywistą skalę wymuszonych zamknięć i szacować lokalizację zagęszczeń progów likwidacji/stopów z dyslokacji `lastPrice` vs `markPrice`, historii przyrostu lewarowanego OI oraz sygnatur sweepów.
5. Sprzężenie z rynkiem opcji BTC (Gamma Walls, GEX i Block Trades): jak przeliczać ekspozycję Gamma animatorów opcyjnych (szczególnie wokół wygasań 0DTE/1DTE) oraz duże transakcje blokowe RFQ na „niewidzialne ściany tłumiące” (Positive Gamma Pinning) lub „strefy mechanicznej akceleracji kaskady” (Negative Gamma Squeeze) na rynku Spot/Perp.

Zaproponuj nieszablonowe modele i estymatory dla każdego z tych 5 obszarów, pokazując jak łączą się w spójny kompas przewodnictwa i paliwa rynkowego.

## Tura 1 — Asystent

Wchodzimy w **Wątek 4** z pełnym zachowaniem spójności z architekturą zdefiniowaną w [`MASTER_HUB_Architektura_i_Ksiega_Zjawisk.md`](file:///home/antigravity/upload/MASTER_HUB_Architektura_i_Ksiega_Zjawisk.md) (szczególnie Domeną IV Księgi Zjawisk [`#18–#22`](file:///home/antigravity/upload/MASTER_HUB_Architektura_i_Ksiega_Zjawisk.md#L71-L77), zjawiskiem [`#10 Arbitrage-Backed Synthetic Wall`](file:///home/antigravity/upload/MASTER_HUB_Architektura_i_Ksiega_Zjawisk.md#L60) oraz warstwami tomograficznymi [`#2, #7 i #10`](file:///home/antigravity/upload/MASTER_HUB_Architektura_i_Ksiega_Zjawisk.md#L86-L100)).

Poniżej otwieram zestaw nieszablonowych modeli matematycznych i mechanizmów inżynierii wstecznej dla wszystkich 5 filarów ekologii międzyrynkowej. Zakładamy, że na wejściu dysponujemy już oczyszczonym z migotania HFT **Twardym Rdzeniem** ($M_{\text{sticky}}$ z Wątku 1) oraz detektorami **Ciemnej Masy** ($\widehat{M}\sb{\text{dark}}$ z Wątku 2).

---

## 1. Driver Attribution i milisekundowy Lead–Lag (Spot USD vs. Perp vs. TradFi/CME)

### Dlaczego klasyczny Information Share (Hasbrouck / VECM) zawodzi na krypto?
Klasyczne modele kointegracji wymagają próbkowania w równych interwałach (np. 100 ms lub 1 s). Na BTC impuls z Coinbase `BTC-USD` lub CME w Aurorze przenosi się na Binance/Bybit Perp w Tokio w **3–140 ms** (zależnie od geometrii światłowodów/mikrofal). Zamknięcie danych w koszyki 1-sekundowe niszczy przyczynowość (efekt Eppsa) i miesza *uderzenie inicjujące* z *wtórnym arbitrażem*.

### Model 1A: Asynchroniczny Tensor Wzbudzeń Hawkesa i Kros-Kowariancja Hayashiego–Yoshidy
Dzielimy ekosystem na 4 zagregowane segmenty funkcjonalne $i \in \lbrace\text{Spot}\sb{\text{USD}}, \text{Spot}\sb{\text{USDT/ZeroFee}}, \text{Perp}, \text{CME/Dated}\rbrace$ i pracujemy nie na cenie ostatniej transakcji (obarczonej odbiciem Bid-Ask), lecz na innowacjach **Microprice ważonego przeżywalnością** $\Delta \tilde{P}\sb{i}(t_k)$ (z Wątków 1 i 3):

1. **Opóźniony estymator Hayashiego–Yoshidy w czasie ciągłym** (bez sztucznej synchronizacji zegarowej):

   $$C_{ij}(\delta, t) = \sum_{t_k^i, t_m^j \le t} e^{-\lambda (t - \max(t_k^i, t_m^j))} \thinspace \Delta \tilde{P}\sb{i}(t_k^i) \thinspace \Delta \tilde{P}\sb{j}(t_m^j) \cdot \mathbb{I}\left(\mathcal{I}\sb{k}^i \cap (\mathcal{I}\sb{m}^j - \delta) \neq \emptyset\right)$$

   gdzie $\mathcal{I}\sb{k}^i = (t_{k-1}^i, t_k^i]$ to naturalne przedziały między-tickowe, a $\delta \in [-\delta_{\max}, +\delta_{\max}]$ skanuje przesunięcie fazowe. Asymetria całki po dodatnich vs ujemnych opóźnieniach $\mathcal{L}\sb{i \to j}(t) = \int_{0^+}^{\tau_{ij}^{\max}} C_{ij}(\delta, t)\thinspace d\delta - \int_{-\tau_{ij}^{\max}}^{0^-} C_{ij}(\delta, t)\thinspace d\delta$ wyznacza chwilowy przepływ prowadzenia ceny między parą segmentów, przy czym okno $\tau_{ij}^{\max}$ jest zawężone do fizycznej latencji między serwerowniami (np. Aurora $\leftrightarrow$ NY4 $\leftrightarrow$ TY3 Tokio).

2. **Macierz Kierunkowego Wzbudzenia Skoków (Cross-Venue Jump Hawkes $\mathbf{\Phi}(t){}$):**
   Traktujemy istotne przesunięcia BBO ($|\Delta \tilde{P}\sb{i}| > \eta_i \sigma_i$) jako wielowymiarowy proces punktowy o wektorze intensywności:

   $$\mu_j(t) = \mu_j^0 + \sum_{i=1}^4 \int_0^t \alpha_{i \to j}(t) \thinspace g_{ij}(t - s) \thinspace dN_i(s)$$

   gdzie jądro $g_{ij}(\Delta t)$ jest dopasowane do rozkładu czasu przelotu pakietów między giełdą $i$ a $j$. Znormalizowany lewy wektor własny Perrona–Frobeniusa macierzy rozgałęzień $\mathbf{A}(t) = [\alpha_{i \to j}(t)]$ (lub udział w wyjściowym strumieniu wzbudzeń netto) daje aktualizowany w milisekundach **Dynamiczny Udział w Odkrywaniu Ceny**:

   $$\mathbf{IS}(t) = \big(IS_{\text{SpotUSD}}(t),\thinspace IS_{\text{SpotStable}}(t),\thinspace IS_{\text{Perp}}(t),\thinspace IS_{\text{CME}}(t)\big), \quad \sum_i IS_i(t) = 1$$

### Model 1B: Pułapka „Pozornego CVD na Spocie” i Indeks Pustego Rajdu ($\mathcal{H}\sb{\text{hollow}}$ — Zjawisko #18)
> **Kluczowa pułapka mikrostruktury:** Podczas euforycznego rajdu lewarowanego na Perpie zwykli analitycy często widzą *dodatnie CVD na Spocie* i błędnie uznają ruch za potwierdzony kapitałem bazowym. Dlaczego? Gdy spekulanci agresywnie kupują Perpa, baza $B = P_{\text{Perp}} - P_{\text{Spot}}$ rozszerza się. Boty Cash & Carry **sprzedają drogiego Perpa i w ciągu 5–30 ms agresywnie kupują tańszego Spota (zlecenia IOC)**! Agresywne kupno na Spocie jest wówczas wyłącznie * mechanicznym cieniem arbitrażystów*, podczas gdy po stronie pasywnej Ask na Coinbase/Krakenie instytucjonalny wieloryb dystrybuuje realnego BTC przez ukrytego Iceberga!

Aby bezbłędnie odróżnić **Spot-Led Accumulation** od **Perp-Led Hollow Move**, budujemy trójczłonowy wskaźnik $\mathcal{H}\sb{\text{hollow}}(t)$:
1. **Znak opóźnienia przyczynowego:** w pustym rajdzie $\mathcal{L}\sb{\text{Perp} \to \text{Spot}}(t) > 0$ przy jednoczesnym rozszerzaniu bazy $\dot{B}(t) > 0$ (Spot jest *ciągnięty* przez arbitraż, a nie *pcha* Perpa przy ujemnej/płaskiej bazie).
2. **Asymetria Lepkości Absorpcyjnej ($\nu_{\text{Spot}} / \nu_{\text{Perp}}$):** na czystym Spocie USD obserwujemy wysoką lepkość po stronie przeciwnej do ruchu (duży obrót agresywny na dolara przesunięcia ceny + aktywne dolewki Iceberga Ask z Wątku 2), a na Perpie niską lepkość i przyrost lewarowanego $\dot{OI} > 0$.
3. **Dywergencja CME / Spot USD względem Perp USDT:** jeśli $\mathbf{IS}\sb{\text{Perp}} \gg \mathbf{IS}\sb{\text{SpotUSD}} + \mathbf{IS}\sb{\text{CME}}$ oraz $\dot{OI}\sb{\text{Perp}} > 0$ przy pasywnej dystrybucji na Spocie USD, $\mathcal{H}\sb{\text{hollow}}(t) \to 1$ (kruchy rajd lewarowany grożący gwałtownym powrotem).

---

## 2. Dekorelacja szumu arbitrażowego, par zero-fee i mikrostruktura stablecoinów

### Model 2A: Ortogonalna projekcja przepływów — odsiew Cash & Carry (Zjawiska #10 i #19)
Obserwowany wektor agresywnego przepływu $\mathbf{f}(t) = [f_{\text{Spot}}(t), f_{\text{Perp}}(t)]^\top$ jest mieszaniną czterech fizycznie odrębnych procesów:

```math
\begin{bmatrix} f_{\text{Spot}}(t) \\ f_{\text{Perp}}(t) \end{bmatrix} = \begin{bmatrix} 1 \\ 0 \end{bmatrix} f_{\text{Spot}}^{\text{dir}}(t) + \begin{bmatrix} 0 \\ 1 \end{bmatrix} f_{\text{Perp}}^{\text{dir}}(t) + \underbrace{\begin{bmatrix} +1 \\ -1 \end{bmatrix} f_{\text{arb}}^{C\&C}(t)}_{\text{Arbitraż Bazy (Delta-Neutral)}} + \underbrace{\begin{bmatrix} +1 \\ +1 \end{bmatrix} f_{\text{SOR}}^{\text{dir}}(t)}_{\text{Kierunkowy Sweep SOR}}
```

Jak wydzielić $`f_{\text{arb}}^{C\&C}(t)`$ w czasie rzeczywistym?
* **Optymalne parowanie dwudzielne w czasoprzestrzeni $(t, V)$ (Bipartite Flow Matching):** Każde agresywne uderzenie $(+V_1, t_1)$ na jednym instrumencie jest parowane z przeciwstawnym uderzeniem lub pasywnym fillem makerowym $(-V_2, t_2)$ na drugim instrumencie za pomocą wagi koincydencji:

  $$w_{12} = \exp\left(-\frac{(t_1 - t_2)^2}{2\sigma_\tau^2}\right) \cdot \exp\left(-\frac{(V_1 - V_2)^2}{2\sigma_V^2}\right) \cdot \Theta\Big(|B_{\text{exec}}(t)| - B_{\text{progowe}}(\text{fee}, F_{\text{pred}})\Big)$$

  gdzie $\Theta(\cdot)$ to wygładzona bramka ekonomiczna sprawdzająca, czy chwilowy spread egzekucyjny `Perp Bid vs Spot Ask` (lub `Perp Ask vs Spot Bid`) przekracza próg opłacalności stołów arbitrażowych VIP.
* Odjęcie sparowanego strumienia $`f_{\text{arb}}^{C\&C}(t)`$ oczyszcza jednocześnie CVD Spot i CVD Perp, a całka $`\mathcal{A}_{\text{inv}}(t) = \int f_{\text{arb}}^{C\&C}(s)\,ds`$ mierzy **chwilowe nasycenie bilansu arbitrażystów** (gdy ich kapitał pod margin się zapełnia, baza nagle przestaje być tłumiona i dochodzi do wybuchowego rozjazdu!).
* **Detekcja `Arbitrage-Backed Synthetic Wall` (#10):** jeśli na Perpie książka Ask wydaje się pusta, ale cena zatrzymuje się na $p_{\text{Perp}}$ przy wysokim $`f_{\text{arb}}^{C\&C}`$, algorytm sprawdza poziom $p_{\text{Spot}} = p_{\text{Perp}} - B_{\text{progowe}}$ na Spocie — znajdując tam prawdziwy Twardy Rdzeń $M_{\text{sticky}}^{\text{Spot}}$, o który boty arbitrażowe opierają niewidzialną ścianę na Perpie.

### Model 2B: Dekontaminacja par bezprowizyjnych (`Zero-Fee Promo Pairs`, np. `BTC/FDUSD`)
Pary objęte promocją `0% maker / 0% taker` potrafią generować 50% nominalnego wolumenu Spot przy niemal zerowym wkładzie w odkrywanie ceny (pętle nabijania wolumenu VIP oraz trójkątny arbitraż stablecoinowy). Filtrujemy je dwustopniowo:
1. **Projekcja zamkniętych cykli Kirchhoffa:** trójka transakcji występująca w oknie $\Delta t < 25\text{ ms}$ tworząca zamknięty obieg walutowy $\text{USDT} \to \text{BTC (na parze USDT)} \to \text{FDUSD (na parze zero-fee)} \to \text{USDT (na FDUSD/USDT)}$ ma zerową deltę kierunkową BTC i jest wycinana jako czysty szum przeliczeniowy.
2. **Waga Wydajności Informacyjnej (Cross-Impact Kyle'a $\eta_v$):** każdy rynek $v$ otrzymuje dynamiczną wagę równą trwałemu wpływowi jednostkowego obrotu (po 500 ms) na globalny indeks czystego USD względem obrotu na referencyjnym rynku fiat:

   $$\eta_v(t) = \frac{\text{Cov}\big(\Delta \tilde{P}\sb{\text{USD}}(t \to t+500\text{ms}),\thinspace f_v^{\text{net}}(t)\big) / \text{Var}(f_v^{\text{net}})}{\lambda_{\text{SpotUSD}}(t)}$$

   Dla zaszumionych par zero-fee z ping-pongiem wewnątrz 1-tickowego spreadu $\eta_v(t)$ naturalnie spada w okolice $0.02\text{–}0.08$, automatycznie tłumiąc sztuczny obrót bez sztywnych reguł.

### Model 2C: Mikro-drgania pega `USDT/USD` i `USDC/USD` jako wyprzedzający barometr rampy Fiat
Z tożsamości $P_{\text{BTC/USD}} \equiv P_{\text{BTC/USDT}} \cdot S_{\text{USDT/USD}}$ wynikają dwa niezależne narzędzia:
1. **Korekcja Iluzji Mianownika:** spadek kursu `USDT/USD` o 8 bps (np. fala wykupów u Tethera) mechanicznie podnosi `BTC/USDT` przy 95 000 USD o ~76 USD bez żadnego popytu na BTC. Wszystkie delty cenowe i poziomy bazy przeliczamy przez chwilowy mikro-kurs $S_{\text{stable/USD}}(t)$.
2. **Indeks Ciśnienia Mostu Fiat ($\Pi_{\text{fiat-bridge}}(t){}$):** analizujemy agresywne OFI/CVD oraz mikro-premię na bezpośrednich parach `USDT/USD`, `USDC/USD` i `USDC/USDT` (Kraken/Coinbase):
   * **Ukryte ładowanie amunicji (Dry-Powder Inflow):** BTC spada lub stoi, ale na `USDT/USD` rośnie agresywne kupno i peg wychodzi na premię ($S_{\text{USDT/USD}} > 1 + \epsilon$) — instytucje zamieniają żywe USD na USDT, by zasilić depozyty margin pod zakupy na giełdach offshore.
   * **Cicha ewakuacja do Fiatu (Stealth Off-Ramp Divergence):** BTC rośnie na Perpie USDT, ale na `USDT/USD` narasta agresywna sprzedaż spychająca pega w dyskonto (lub ucieczka do `USDC`) — wieloryby po cichu zamieniają zyski z rajdu na wyjściowego dolara poza rynkiem krypto.

---

## 3. Pełna macierz stanów derywatów i nieliniowa mikrostruktura Fundingu

### Model 3A: Nieliniowy „Zawias Tłumika” Fundingu (Damper Clamp Hinge) i Krzywa Terminowa
Zamiast traktować `fundingRate` jako statyczną liczbę co 8 godzin, modelujemy **ciągłą trajektorię `predictedFunding`** oraz jej punkt załamania:
* Na głównych giełdach (Binance/Bybit) stopa finansowania podlega nieliniowemu klamrowaniu wokół bazowej stopy procentowej ($`I = 0.01\% / 8\text{h}`$):

  ```math
  F = \overline{\mathcal{P}} + \text{clamp}\big(I - \overline{\mathcal{P}},\, -0.05\%,\, +0.05\%\big)
  ```

  Dopóki indeks premii $\mathcal{P}(t) = (P_{\text{Perp}}^{\text{impact}} - P_{\text{Index}})/P_{\text{Index}}$ porusza się wewnątrz **martwej strefy $[-4\text{ bps}, +6\text{ bps}]$**, pochodna $\frac{\partial F}{\partial \mathcal{P}} = 0$ (funding stoi sztywno na $`0.01\%`$). W milisekundzie przekroczenia progu $+6\text{ bps}$ lub $-4\text{ bps}$ wrażliwość $\frac{\partial F}{\partial \mathcal{P}}$ skacze z `0` na `1`, uruchamiając lawinę algorytmów fundingowo-arbitrażowych!
* Równolegle śledzimy **Nachylenie i Skręcenie Krzywej Terminowej** $\kappa_{\text{term}}(t) = b_0^{\text{ann}}(t) - b_{Q}^{\text{ann}}(t)$ (zanualizowana baza Perpa vs kwartalne Futures / CME).
  * $b_0^{\text{ann}} \gg b_Q^{\text{ann}} > 0$: krótkoterminowe przegrzanie lewara detalicznego (FOMO na Perpie bez udziału kapitału makro).
  * $b_Q^{\text{ann}}$ (szczególnie CME) prowadzi w górę przed $b_0^{\text{ann}}$: strukturalna akumulacja instytucjonalna / napływy pod kreacje ETF.

### Model 3B: Wielowymiarowa Macierz Stanów Derywatów (po dekontaminacji arbitrażu)
Niech $\Delta_{\text{Spot}}^{\ast}$ i $\Delta_{\text{Perp}}^{\ast}$ oznaczają oczyszczone z arbitrażu bazy agresywne delty, a $\mathcal{C}\sb{\text{OI}} = \frac{|\Delta OI|}{|\Delta P| + \epsilon_p}$ **Anomalię Kompresji Lewara** (ile nowych kontraktów otwiera się na 1 USD ruchu ceny):

| Stan Mikrostruktury | $\Delta P$ | $\Delta_{\text{Spot}}^{\ast}$ (Fiat) | $\Delta_{\text{Perp}}^{\ast}$ | $\Delta OI$ | Baza $b_0$ i Krzywa | Mechaniczna diagnoza („Rentgen”) |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **1. Zdrowy Trend Bazowy** | $\uparrow$ | $\uparrow\uparrow$ | $0 / \uparrow$ | $0$ lub $\downarrow$ | $b_0 \le 0$ (*Spot Premium*), CME $\uparrow$ | Prawdziwa akumulacja gotówkowa; lewar wyciskany lub bierny. Najtrwalszy ruch. |
| **2. Kruchy Rajd Lewarowany** | $\uparrow$ | $\le 0$ (lub pasywny Ask) | $\uparrow\uparrow$ | $\uparrow\uparrow$ | $b_0 > +6\text{ bps}$ (łamie zawias), $b_0^{\text{ann}} \gg b_Q^{\text{ann}}$ | Puste pompowanie lewarem; buduje gęste paliwo likwidacyjne Long pod ceną. |
| **3. Pasywna Absorpcja Lewara (Pułapka na Byki)** | $\approx 0$ | $\downarrow$ (dystrybucja) | $\uparrow\uparrow$ | $\uparrow\uparrow$ ($\mathcal{C}\sb{\text{OI}} \gg 1$) | $b_0 \uparrow$, `predictedFunding` $\uparrow$ | Detal bije marketem w sufit, wieloryb pasywnie otwiera gigantycznego Shorta (obaj otwierają nową pozycję $\implies \Delta OI \uparrow\uparrow$ bez ruchu ceny!). |
| **4. Pasywna Pułapka na Niedźwiedzie** | $\approx 0$ | $\uparrow$ (cichy skup) | $\downarrow\downarrow$ | $\uparrow\uparrow$ ($\mathcal{C}\sb{\text{OI}} \gg 1$) | $b_0 < -4\text{ bps}$ (ujemny funding) | Agresywne shortowanie w twardą podłogę absorbowane przez pasywne Longi wieloryba — sprężyna pod Short Squeeze. |
| **5. Mechaniczny Short Squeeze** | $\uparrow\uparrow$ | $0 / \uparrow$ | $\uparrow\uparrow$ | $\downarrow\downarrow$ | $P_{\text{last}} > P_{\text{mark}}$, baza gwałtownie skacze z $-$ na $+$ | Wymuszone odkupowanie Shortów w pusty arkusz Ask; ruch gaśnie, gdy $\dot{OI} \to 0$. |
| **6. Kapitulacja Longów (De-leveraging)** | $\downarrow\downarrow$ | Pasywne Bidy absorbują | $\downarrow\downarrow$ | $\downarrow\downarrow$ | $P_{\text{last}} < P_{\text{mark}}$, głęboka backwardation | Kaskada wymuszonych zamknięć czyszcząca lewar; wygaszenie $\dot{OI}$ przy absorpcji Spot USD wyznacza dno fali. |
| **7. Dobrowolne Gaszenie Ryzyka** | $\downarrow$ (powoli) | $\downarrow$ | $\downarrow$ | $\downarrow$ | Baza stabilna, brak dyslokacji `mark-last` | Uporządkowana realizacja zysków z Longów bez paniki i bez kaskady. |

### Model 3C: Gry wokół okien rozliczenia Fundingu (Zjawisko #22)
Wokół chwil rozliczenia $T_{\text{settle}}$ (standardowo co 8h lub dynamicznie co 4h/2h/1h przy skrajnym fundingu) wyodrębniamy dwie deterministyczne sygnatury:
1. **Manipulacja wagą końcową (`Pre-Settlement Corridor Pinning`, $T_{\text{settle}} - 20\text{ min}$):** na giełdach stosujących rosnące wagi czasowe dla średniej indeksu premii (gdzie ostatnie minuty ważą kilkukrotnie więcej niż pierwsza godzina okna), duży posiadacz OI stawia korytarz ścian na Perpie wypychający BBO powyżej zawiasu $+6\text{ bps}$ (lub poniżej $-4\text{ bps}$), aby wymusić korzystny kupon na całym swoim portfelu.
2. **Uskok Po-Rozliczeniowy (`Post-Settlement Whip-Lash`, $T_{\text{settle}} \pm 3\text{ s}$):** gdy $|F| > c_{\text{taker}} + \frac{1}{2}\text{Spread}$, snajperzy kuponowi otwierają pozycję ułamki sekund przed $T_{\text{settle}}$, inkasują dyskretny przepływ $F \cdot N$, a w milisekundzie $T_{\text{settle}} + 1\text{ ms}$ zrzucają ją zleceniem IOC w książkę opuszczoną chwilę wcześniej przez ostrożnych Market Makerów (*Phantom Pull*). Amplituda tego szarpnięcia jest wprost proporcjonalna do nadwyżki $|F| - c_{\text{eff}}$.

---

## 4. Rekonstrukcja Kaskad Likwidacji i ukrytej płynności agresywnej (Stop-Loss)

### Model 4A: Pętla Samonapędzającego Dryfu `markPrice` (`Mark-Drag Cascade Loop` — Zjawisko #20)
Silniki ryzyka giełd derywatów wyzwalają likwidacje **wyłącznie po `markPrice`**, nigdy po `lastPrice`. Spójrzmy na równanie `markPrice`:

$$
P_{\text{mark}}(t) = P_{\text{index}}(t) + \text{EMA}\sb{\tau_m}\big(P_{\text{Perp, mid}}(t) - P_{\text{index}}(t)\big)
$$

Gdy pierwsze uderzenie likwidacji spycha arkusz Perpa głęboko pod rynek Spot ($P_{\text{Perp, mid}} \ll P_{\text{index}}$, silna ujemna dyslokacja `last – mark`), człon $\text{EMA}\sb{\tau_m}$ zaczyna **autonomicznie ciągnąć `markPrice` w dół nawet wtedy, gdy Spot ($P_{\text{index}}$) całkowicie przestał spadać**!
Chwilowa prędkość autonomicznego dryfu `markPrice` przy zamrożonym Spocie wynosi:

$$
v_{\text{mark}}^{\text{auto}}(t) = \left.\frac{d P_{\text{mark}}}{dt}\right|\sb{\dot{P}\sb{\text{index}}=0} = \frac{1}{\tau_m}\Big(\big(P_{\text{Perp, mid}}(t) - P_{\text{index}}(t)\big) - \text{Basis}\sb{\text{EMA}}(t)\Big)
$$

Daje nam to **kilkusekundowe deterministyczne wyprzedzenie**: dopóki $P_{\text{Perp, mid}} < P_{\text{mark}}$, wiemy dokładnie, jakie poziomy cenowe `markPrice` przetnie w kolejnych sekundach, odpalając następne piętra likwidacji w pętli sprzężenia zwrotnego!

### Model 4B: Dekonwolucja rzeczywistego wolumenu wymuszonego ($\widehat{V}\sb{\text{forced}}$) mimo throttlingu `forceOrder`
Ponieważ publiczny `forceOrder` bywa dławiony (np. max 1 komunikat / 1 s), rzeczywistą skalę likwidacji rekonstruujemy z trzech niepodrabialnych śladów:
1. **Tożsamość księgowa spadku OI:** transakcja o wolumenie $V$ zmniejsza `openInterest` ($\Delta OI = -V$) *wyłącznie wtedy*, gdy **obie strony zamykają istniejące pozycje** (np. likwidowany Long uderza w pasywny limit Take-Profit Shorta). Jeśli likwidację przejmuje Market Maker otwierający nową pozycję, $\Delta OI = 0$. Zatem $|\min(0, \Delta OI)|$ jest twardym dolnym ograniczeniem zamknięć, a pełny wolumen wymuszony estymujemy bayesowskim modelem procesu uciętego (Censored Hawkes Process), w którym agresywne sweepy są **zsynchronizowane fazowo z tickami aktualizacji `markPrice`**.
2. **Sygnatura Ściany Bankructwa (`Stranded Bankruptcy Limit`):** silnik likwidacyjny nie wysyła zwykłego zlecenia Market, lecz agresywne zlecenie Limit z ceną równą **cenie bankructwa** $p_{\text{bankrupt}}$. Jeśli wielka likwidacja wyczyści arkusz aż do $p_{\text{bankrupt}}$ i nie zrealizuje się w całości, na ułamek sekundy na poziomie $p_{\text{bankrupt}}$ pojawia się nienaturalna pasywna ściana resztkowa (zanim przejmie ją Insurance Fund lub ADL). Wykrycie takiej ściany natychmiast ujawnia dokładny lewar zlikwidowanego wieloryba!

### Model 4C: Tomografia Roczników OI (`Vintage Cohort Advection`) i Współczynnik Nadkrytyczności Kaskady $\mathcal{R}\sb{\text{cascade}}(p)$
Zamiast zgadywać klastry likwidacji „na oko”, prowadzimy ciągłą gęstość przeżywającego lewara $g(p_{\text{entry}}, L, s, t)$ po cenie wejścia $p_{\text{entry}}$, warstwie efektywnego lewara $L \in \lbrace3\times, 5\times, 10\times, 25\times, 50\times, 100\times\rbrace$ i stronie $s \in \lbrace\text{Long}, \text{Short}\rbrace$:
* Każdy przyrost $\Delta OI^+(t)$ z Macierzy Stanów (Sekcja 3) wstrzykuje nową masę w aktualnej cenie, a każdy spadek $\Delta OI^-(t)$ podczas ruchu przez strefę drenuje najpierw roczniki, których próg likwidacji został właśnie przekroczony — dzięki czemu rozkład wag lewara $w_L(t)$ **samokalibruje się bayesowsko** na każdym mniejszym czyszczeniu!
* Próg likwidacji każdego rocznika uwzględnia **erozję depozytu przez skumulowany funding**:

  $$p_{\text{liq}}^{\text{long}}(p_{\text{entry}}, L, t) = p_{\text{entry}} \left(1 - \frac{1}{L} + \text{MMR}(L) + \int_{t_{\text{entry}}}^t F(u)\thinspace du\right)$$

  *(Wielodniowe płacenie wysokiego dodatniego fundingu niepostrzeżenie podciąga ceny likwidacji Longów w górę ku bieżącej cenie!)*
* Dodając gęstość klastrów Stop-Loss $\rho_{\text{stop}}(p)$ (skoncentrowaną w pasmach 1–10 ticków za lokalnymi ekstremami strukturalnymi, okrągłymi poziomami i Bliznami z Wątku 5), otrzymujemy łączną gęstość paliwa wymuszonego $\rho_{\text{forced}}(p) = \rho_{\text{liq}}(p) + \rho_{\text{stop}}(p)$ [BTC / USD].

---

## 5. Sprzężenie z rynkiem opcji BTC (GEX, 0DTE/1DTE, Charm/Vanna i Block Trades)

### Model 5A: Rzeczywisty GEX ze znakiem taśmy (Signed Tape GEX) i korekta Inverse-BTC
Odrzucamy naiwne założenie z rynków akcji („dealer zawsze long Call, short Put”). Na Deribicie rekonstruujemy **prawdziwy znak inwentarza animatorów** $Q_{\text{MM}}(K, T)$ bezpośrednio ze strumienia transakcji opcyjnych i RFQ: jeśli inicjator (`taker`) kupuje opcję i implikowana zmienność $\sigma_{\text{imp}}(K, T)$ podbija w tym samym ticku, klient kupił, więc Market Maker jest **Short Gamma** ($q_{\text{MM}} = -1$); jeśli klient sprzedaje w Bid kompresując IV, Market Maker jest **Long Gamma** ($q_{\text{MM}} = +1$).

Ponadto uwzględniamy **asymetrię kontraktów Inverse (rozliczanych w BTC na Deribicie)**: ponieważ depozyt i wypłata są w BTC, przy gwałtownym spadku kursu BTCUSD dolarowa wartość zabezpieczenia kurczy się nieliniowo, wzmacniając ujemną wypukłość (*Inverse Downside Convexity Multiplier*) po stronie spadkowej mocniej niż na opcjach liniowych USDC/CME.

### Model 5B: Przeliczenie Gammy na Ekwiwalentną Głębokość Książki L2 ($M_{\Gamma}(p)$ — Zjawisko #21)
To jest najczystszy matematyczny most między rynkiem opcji a Tomografią Książki z Wątków 1–3:
* Jeśli sumaryczna ekspozycja Gamma animatorów wokół ceny $p$ wynosi $\Gamma_{\text{MM}}(p) = \sum_{K, T} Q_{\text{MM}}(K, T)\thinspace\Gamma_{K,T}(p, \sigma, T-t)$ [wyrażona w **BTC zmiany delty na 1 USD ruchu ceny**], to przesunięcie ceny o $\Delta p$ zmusza animatorów do zawarcia na rynku Spot/Perp transakcji zabezpieczającej $\Delta H = -\Gamma_{\text{MM}}(p) \cdot \Delta p$.
* Zauważmy **dokładny izomorfizm fizyczny z gęstością arkusza zleceń L2** $M(p)$ [również w BTC na 1 USD]:
  1. **Dodatnia Gamma Animatorów ($\Gamma_{\text{MM}}(p) > 0$):** działa dokładnie jak **niewidzialna pasywna masa absorpcyjna** $M_{\Gamma}^+(p) = \Gamma_{\text{MM}}(p)$ dołożona symetrycznie do Bid i Ask (tłumi zmienność — *Positive Gamma Pinning*).
  2. **Ujemna Gamma Animatorów ($\Gamma_{\text{MM}}(p) < 0$):** działa jak **UJEMNA masa książki (wymuszony przepływ pro-cykliczny)** $M_{\Gamma}^-(p) = |\Gamma_{\text{MM}}(p)|$, który *dołącza do likwidacji i Stop-Lossów*, zjadając widoczną płynność L2 (*Negative Gamma Squeeze*)!

Ponieważ animatorzy nie hedgują każdego ticka (ogranicza ich pasmo kosztów transakcyjnych Whalleya–Wilmotta $\pm H_{\text{band}}$), prowadzimy **Akumulator Niezhedgowanej Delty Dealerów**:

$$
\mathcal{U}\sb{\Gamma}(t) = \int_{t_{\text{last\textunderscore hedge}}}^t \Gamma_{\text{MM}}\big(P(u)\big)\thinspace dP(u) + \int_{t_{\text{last\textunderscore hedge}}}^t \Big(\text{Charm}\sb{\text{MM}}(u)\thinspace du + \text{Vanna}\sb{\text{MM}}(u)\thinspace d\sigma(u)\Big)
$$

Gdy $|\mathcal{U}\sb{\Gamma}(t)| \to H_{\text{band}}$, system sygnalizuje nieuchronną falę egzekucyjną algorytmu hedgingowego MM na Perpie/Spocie!

### Model 5C: Fizyka wygasań 0DTE/1DTE (`08:00 UTC`) i okno rozliczeniowe TWAP `07:30–08:00 UTC`
* Na kilka godzin przed `08:00 UTC` dla opcji ATM człon $\Gamma_{\text{ATM}} \propto (S \sigma \sqrt{T-t})^{-1}$ eksploduje w wąską igłę Diraca wokół strike'u $K$ — tworząc ekstremalny **magnes przykucia (Pin)** lub **punkt katapulty** tuż obok strike'u.
* **Specyfika Deribit `07:30–08:00 UTC`:** cena rozliczeniowa wygasających opcji i futuresów powstaje jako **30-minutowy liniowy TWAP indeksu od `07:30` do `08:00 UTC`**. Oznacza to, że między `07:30` a `08:00 UTC` efektywna niezablokowana Gamma wygasającej serii maleje liniowo do zera:

  $$\Gamma_{\text{eff}}^{\text{0DTE}}(t) = \Gamma^{\text{0DTE}}(t) \cdot \max\left(0,\thinspace \frac{T_{08:00} - t}{30\text{ min}}\right)$$

  O `07:45 UTC` połowa „łańcucha trzymającego cenę przy strike'u” jest już rozpięta! Stłumiona wcześniej energia kierunkowa ze Spota/Perpa bardzo często wybucha między `07:48` a `08:05 UTC`, dokładnie gdy $M_{\Gamma}^+(p)$ wyparowuje z mianownika lepkości rynku.

### Model 5D: Impuls uderzeniowy `Block Trades / RFQ` (Paradigm / Deribit OTC)
Duże transakcje blokowe RFQ dzielą się na **Delta-Crossed** (z jednoczesną nogą Futures w pakiecie) oraz **Naked Option Blocks** (czysta opcja, którą przejmujący MM musi zhedgować na rynku publicznym):
* Po pojawieniu się printu blokowego bez nogi deltowej wyliczamy natychmiastowy **Deficyt Delty Dealera** $\Delta_{\text{RFQ}}^0 = -\sum_m N_m \Delta_m(S, \sigma)$, który zasila licznik oczekiwanego przepływu kierunkowego $\Delta_{\text{RFQ}}(t) = \Delta_{\text{RFQ}}^0 - \int_{t_{\text{print}}}^t f_{\text{SOR}}^{\text{hedge}}(u)\thinspace du$, rozładowywany na Perpie/Spocie przez kolejne 5–180 sekund.
* Co więcej, samo zapytanie RFQ na Paradigm (przed publikacją printu!) często zdradza się w L2 Perpa 200–2000 ms wcześniej przez **pre-hedging i asymetryczny `Phantom Pull`** po stronie przyszłego uderzenia delty.

---

## Synteza: Spójny Kompas Przewodnictwa i Zunifikowane Równanie Paliwa Rynkowego

Wszystkie 5 powyższych modułów spina się w dwie nadrzędne struktury zasilające bezpośrednio Wątki 5, 6 i 8:

### 1. Kompas Przewodnictwa i Czystości Napędu (*Driver & Purity HUD* — Warstwa #10)
W każdej chwili stan sterowania rynkiem opisuje trójka wektorowa:
* **Kto prowadzi czasowo:** $\mathbf{IS}(t) = (IS_{\text{SpotUSD}}, IS_{\text{SpotStable}}, IS_{\text{Perp}}, IS_{\text{CME}})$ z modelu Hayashiego–Yoshidy / Hawkesa.
* **Jaki kapitał płynie po odcięciu szumu:** ortogonalny rozkład na czysty przepływ fiat $\Delta_{\text{Spot}}^{\ast}$, czysty lewar kierunkowy $\Delta_{\text{Perp}}^{\ast}$, neutralny arbitraż bazy $`f_{\text{arb}}^{C\&C}`$ oraz ciśnienie rampy stablecoinowej $\Pi_{\text{fiat-bridge}}$.
* **W jakim stanie jest bilans lewara:** bieżąca komórka Macierzy Stanów Derywatów + odległość bazy od nieliniowego zawiasu fundingu + indeks pustego rajdu $\mathcal{H}\sb{\text{hollow}}(t)$.

### 2. Zunifikowana Liczba Nadkrytyczności Kaskady $\mathcal{R}\sb{\text{total}}(p)$ (Warstwy #2, #3 i #7)
Łącząc gęstość wymuszonego paliwa z Sekcji 4 oraz ekwiwalentną masę opcyjną Gammy z Sekcji 5 z masą książki z Wątków 1–2, otrzymujemy jedno **fundamentalne równanie stabilności każdego poziomu cenowego $p$**:

$$
\mathcal{R}\sb{\text{total}}(p, t) = \frac{\overbrace{\rho_{\text{liq}}(p, t) + \rho_{\text{stop}}(p, t)}^{\text{Wymuszona agresja (Lewar + Stopy)}} + \overbrace{|\Gamma_{\text{MM}}^-(p, t)|}^{\text{Akceleracja Short Gamma}}}{\underbrace{M_{\text{sticky}}(p, t) + \widehat{M}\sb{\text{dark}}(p, t)}\sb{\text{Prawdziwa obrona L2 + Icebergi (W1+W2)}} + \underbrace{\Gamma_{\text{MM}}^+(p, t)}\sb{\text{Tłumienie Long Gamma}}}
$$

Interpretacja fizyczna dla „Rentgen Vision” jest natychmiastowa:
* **$\mathcal{R}\sb{\text{total}}(p) \ll 1$ (Strefa Subkrytyczna / Lepka Bariera):** pasywny Twardy Rdzeń, ukryte Icebergi i/lub dodatnia ściana Gammy wielokrotnie przewyższają lokalne paliwo stopów i likwidacji — wysoka szansa na absorpcję lub przykucie ($P_{\text{bounce}} / P_{\text{pin}}$ w Wątku 6).
* **$\mathcal{R}\sb{\text{total}}(p) > 1$ (Strefa Nadkrytyczna / Reakcja Łańcuchowa):** każdy 1 USD ruchu ceny przez poziom $p$ wyzwala z likwidacji, stopów i ujemnego delta-hedgingu opcyjnego **więcej wymuszonych zleceń rynkowych, niż wynosi realna pojemność obronna arkusza L2**! Po przekroczeniu takiego progu (szczególnie przy aktywnym dryfie $v_{\text{mark}}^{\text{auto}}$) kaskada staje się samopodtrzymująca i nie zatrzyma się, dopóki nie dotrze do pierwszego pasma cenowego, w którym skumulowana praca tarcia sprowadzi $\mathcal{R}\sb{\text{total}}(p)$ z powrotem poniżej jedności (co w Wątku 6 wyznaczy precyzyjny horyzont wyczerpania impulsu $P_{\text{exhaustion}}$).

---

### Który kierunek pogłębiamy lub poddajemy krytycznej selekcji w następnym kroku?
Możemy teraz:
1. **Prześwietlić i doprecyzować wybrane równania** (np. dokładną mechanikę bayesowskiej samokalibracji roczników lewara $g(p_{\text{entry}}, L)$ przy częściowych czyszczeniach, albo detekcję pre-hedgingu RFQ w połączeniu z Wątkiem 2),
2. **Rozbudować przypadki brzegowe** (np. zachowanie modelu podczas przełączeń płynności w weekendy, gdy CME stoi i otwiera się z luką bazy, albo podczas ekstremalnego Auto-Deleveragingu ADL i rozjazdów między giełdami Perp),
3. Lub — gdy uznasz architekturę Wątku 4 za kompletną — przejść do krytycznej selekcji i wygenerowania gotowej **Karty Specyfikacji Modułu (Wątek 4)** zgodnie z szablonem z [`MASTER_HUB_Architektura_i_Ksiega_Zjawisk.md`](file:///home/antigravity/upload/MASTER_HUB_Architektura_i_Ksiega_Zjawisk.md#L119-L129).

## Tura 2 — Użytkownik

@[Quote] przeswietlic i doprecyzowac @[Quote] tak ; Zmienne liderstwo (Dynamic Information Share): „Jak w czasie rzeczywistym mierzyć, który segment rynku (Spot USD, Spot USDT, Perp, CME) w tej konkretnej minucie prowadzi cenę — skoro liderstwo rotuje w trakcie doby między sesją azjatycką, europejską i amerykańską?”
Separacja arbitrażu bazy (Cash & Carry): „Jak matematycznie odfiltrować neutralne deltowo pary transakcji (kupno Spot + jednoczesna sprzedaż Perp), żeby nie przekłamywały CVD i delty kierunkowej — oraz kiedy nagły skok albo zanik aktywności arbitrażystów sam staje się silnym sygnałem?”
Rekonstrukcja prawdziwej kaskady i ukrytych Stop-Lossów: „Jak połączyć rzadszy odczyt Open Interest (1–5s), dyslokację lastPrice vs markPrice i historię przyrostu lewarowanego OI, żeby jednocześnie: (a) wyznaczać mapę prawdopodobnych klastrów likwidacji/stopów nad i pod ceną, oraz (b) rozpoznawać w locie moment przełamania i wygasania trwającej kaskady?”
Granica mocy ścian Gammy (GEX) i printów RFQ: „Kiedy mechaniczny delta-hedging animatorów opcji (0DTE/1DTE na Deribit) realnie dominuje nad arkuszem Spot/Perp (Gamma Pinning), a jaki próg naporu kapitału bazowego potrafi go przełamać i zamienić w dopalacz ruchu (Negative Gamma Squeeze)? Jak wykorzystywać czas między printem Block Trade/RFQ a jego hedgingiem na L2?”
Zegar fundingu i mikrostruktura stablecoinów: „Jakie powtarzalne zniekształcenia mikrostruktury pojawiają się wokół 8-godzinnych okien rozliczenia fundingu oraz przy mikro-odchyleniach pega USDT/USD i USDC/USD — i jak odróżnić je od organicznego impulsu kierunkowego?”

> **Przywołany cytat 1 (`@[Quote]`):** Prześwietlić i doprecyzować wybrane równania (np. dokładną mechanikę bayesowskiej samokalibracji roczników lewara g(pentry,L) przy częściowych czyszczeniach, albo detekcję pre-hedgingu RFQ w połączeniu z Wątkiem 2),
>
> **Przywołany cytat 2 (`@[Quote]`):** Rozbudować przypadki brzegowe (np. zachowanie modelu podczas przełączeń płynności w weekendy, gdy CME stoi i otwiera się z luką bazy, albo podczas ekstremalnego Auto-Deleveragingu ADL i rozjazdów między giełdami Perp),

## Tura 2 — Asystent

Przechodzimy na poziom pełnej precyzji matematycznej. Poniżej prześwietlam i doprecyzowuję wszystkie 5 kluczowych mechanizmów Wątku 4 wraz z wbudowaną analizą przypadków brzegowych (weekendy/luka CME, załamanie arbitrażu, ekstremalne ADL, rozjazd zegarów fundingu i stresowy de-peg stablecoinów), zachowując spójność z [`MASTER_HUB_Architektura_i_Ksiega_Zjawisk.md`](file:///home/antigravity/upload/MASTER_HUB_Architektura_i_Ksiega_Zjawisk.md).

---

## 1. Zmienne liderstwo w cyklu dobowym i weekendowym (Dynamic Information Share)

> **Pytanie:** Jak w czasie rzeczywistym mierzyć, który segment (`Spot USD`, `Spot USDT`, `Perp`, `CME`) w tej konkretnej minucie prowadzi cenę — przy rotacji sesji Azja/EU/USA i wyłączeniu CME w weekend?

### 1.1. Zegar Zdarzeniowy (Event-Clock) zamiast stałego okna czasowego
Na rynku 24/7 stałe okno 60-sekundowe jest matematycznie wadliwe: o `14:30 UTC` zawiera 5 000 informacyjnych zmian BBO (reaguje za wolno), a w niedzielę o `03:00 UTC` tylko 40 (wpada w szum). Dlatego wygaszanie pamięci w estymatorach przyczynowości (Hayashi–Yoshida oraz Hawkes z poprzedniego kroku) indeksujemy **zegarem aktywności**:

$$
\Delta \tau_k = \alpha_V \frac{V_k}{\bar{V}\sb{\text{lokalne}}} + (1 - \alpha_V)\thinspace\mathbb{I}\left(|\Delta \tilde{P}\sb{k}| > \eta \sigma_{\text{lok}}\right)
$$

Stała rozpadu $e^{-\lambda_{\text{evt}}(\tau - \tau_k)}$ utrzymuje w oknie zawsze stałą liczbę informacyjnych impulsów ($N_{\text{eff}} \approx 150\text{–}350$ istotnych zmian Microprice). Dzięki temu estymator **sam skraca się do ~15–25 sekund** podczas otwarcia USA/danych makro i **sam wydłuża się do ~3–5 minut** podczas ciszy nocnej.

### 1.2. Adaptacyjny Model Przestrzeni Stanów z Dobowym Priorem i Rozdziałem Trwałości
Wszystkie aktywne segmenty $i \in \mathcal{A}(t) \subseteq \lbrace\text{Spot}\sb{\text{USD}}, \text{Spot}\sb{\text{USDT}}, \text{Perp}, \text{CME}\rbrace$ sprowadzamy najpierw do wspólnego mianownika czystego dolara (po korekcie o mikro-kurs stablecoina $S_{i,t}$). Zakładamy istnienie jednej ukrytej, efektywnej ceny fundamentalnej $m_t$:

$$
\tilde{p}\sb{i,t} = m_t + b_{i,t} + u_{i,t}, \qquad \Delta m_t = \sum_{i \in \mathcal{A}(t)} \psi_{i,t}\thinspace\epsilon_{i,t}
$$

gdzie $\epsilon_{i,t}$ to innowacja Microprice ważonego przeżywalnością (Wątek 1/3), $b_{i,t}$ to powolny dryf bazy, a $u_{i,t}$ to przejściowy szum mikrostruktury (mean-reverting). Wektor wag sterowania $\boldsymbol{\psi}\sb{t}$ ewoluuje wg filtru Kalmana z przyciąganiem do **dobowego priora sesyjnego** $\boldsymbol{\psi}^{\text{prior}}(\text{UTC}, \text{dzień})$ (Azja: wyższa waga Perp/Spot USDT; Europa `08:00 UTC`: Deribit/Spot; USA `13:30–21:00 UTC`: CME + Spot USD + okno benchmarku ETF `15:00–16:00` London/NY):

$$
\boldsymbol{\psi}\sb{t} = (1 - \gamma)\boldsymbol{\psi}\sb{t-1} + \gamma \boldsymbol{\psi}^{\text{prior}}(t) + \mathbf{K}\sb{t}\thinspace\boldsymbol{\nu}\sb{t}
$$

W chwilach ciszy wagi gładko podążają za zegarem sesyjnym, ale przy nagłym napływie innowacji wiarygodność z danych ($\mathbf{K}\sb{t}\thinspace\boldsymbol{\nu}\sb{t}$) przejmuje kontrolę w kilkanaście sekund.

**Krytyczny filtr — „Liderstwo Szybkości” vs. „Liderstwo Trwałego Wpływu”:**
Częsty błąd w krypto polega na myleniu tego, kto *drgnął pierwszy* (Perp często reaguje 5–20 ms szybciej na mikro-szum), z tym, kto *ustalił nową równowagę*. Mierzymy dlatego **Współczynnik Trwałości Impulsu (Permanence Ratio)** dla każdego segmentu $i$:

$$
\mathcal{P}\sb{i}(t) = \frac{\text{Cov}\left(\Delta \tilde{p}\sb{i}(t),\thickspace \Delta m(t \to t + 30\text{ s})\right)}{\text{Cov}\left(\Delta \tilde{p}\sb{i}(t),\thickspace \Delta m(t \to t + 100\text{ ms})\right)}
$$

Właściwy **Dynamiczny Udział w Odkrywaniu Ceny** to wariancja trwała:

$$
IS_i^{\text{perm}}(t) = \frac{\psi_{i,t}^2\thinspace\Omega_{ii}(t)\thinspace\max(0, \mathcal{P}\sb{i}(t))}{\sum_{j \in \mathcal{A}(t)} \psi_{j,t}^2\thinspace\Omega_{jj}(t)\thinspace\max(0, \mathcal{P}\sb{j}(t))}
$$

Jeśli $IS_{\text{Perp}}^{\text{100ms}} = 0.70$, ale $\mathcal{P}\sb{\text{Perp}} = 0.25$ (bo 75% szarpnięć Perpa wraca w 30 s), podczas gdy $\mathcal{P}\sb{\text{SpotUSD}} = 0.92$, nasz kompas bezbłędnie wskaże, że **ster trzyma Spot USD, a Perp jedynie generuje nerwowe echo**.

### 1.3. Przypadek brzegowy: Weekendy, Zamknięcie CME i Luka Bazy na Otwarciu Niedzielnym
* **Maska aktywności $\mathcal{A}(t)$:** W piątek o `21:00 UTC` (16:00 CT) CME znika z $\mathcal{A}(t)$ — model wyzerowuje odpowiedni wiersz i kolumnę macierzy obserwacji bez szoku kowariancyjnego, ale zamraża **kotwicę instytucjonalną** $(P_{\text{CME}}^{\text{close}}, B_{\text{CME}}^{\text{close}})$.
* **Rozstrzyganie Luki CME w niedzielę wieczorem (`22:00/23:00 UTC`) w pierwszych 60–300 sekundach otwarcia:**
  Nie traktujemy „CME Gap” jako przesądu, lecz jako mierzalny bilans bazy i przewodnictwa:
  1. **Luka do Domknięcia (Hollow Weekend Drift):** weekendowy ruch powstał przy $\mathcal{H}\sb{\text{hollow}} \to 1$ (wysokie $IS_{\text{Perp}}$, płaski/dystrybucyjny Spot USD), a po otwarciu CME jego baza $b_{\text{CME}}^{\text{open}} < b_{\text{CME}}^{\text{close}}$ (instytucje sprzedają otwarcie w premię, bo ich portfele nie potwierdzają weekendowej wyceny) $\implies$ mechaniczne przyciąganie powrotne ku $P_{\text{CME}}^{\text{close}}$.
  2. **Luka Ucieczki (Institutional Repricing Gap):** już w pierwszych minutach otwarcia $b_{\text{CME}}^{\text{open}} > b_{\text{CME}}^{\text{close}} + \delta$, rośnie $OI_{\text{CME}}$, a $IS_{\text{CME}}^{\text{perm}}$ błyskawicznie przeskakuje ponad 0.40 $\implies$ napływ zaległego popytu instytucjonalnego; granie pod domknięcie luki jest wprost przeciwko dominującemu napędowi.

---

## 2. Separacja arbitrażu bazy (Cash & Carry) i „Meta-Sygnał z Arbitrażu”

> **Pytanie:** Jak odfiltrować neutralne deltowo pary transakcji z CVD — i kiedy nagły skok albo zanik aktywności arbitrażystów sam staje się silnym sygnałem?

### 2.1. Dwa przeciwne ślady znakowe Cash & Carry (kluczowa pułapka!)
W praktyce mikrostruktury BTC arbitraż bazy zostawia w taśmie `trade` **dwa zupełnie różne ślady**, z których drugi niemal zawsze oszukuje klasyczne wskaźniki:

1. **Tryb Taker–Taker (Latency Basis Arb — przeciwne znaki agresji):**
   Bot uderza jednocześnie zleceniem IOC w oba arkusze: wektor agresji w taśmie to $[+V_{\text{Spot}}, -V_{\text{Perp}}]^\top$ w oknie $|\Delta t| \le \tau_{\text{wire}} + \epsilon$. Tutaj parowanie dwudzielne usuwa sparowany wolumen $f_{\text{arb}}^{TT}$ **z obu CVD naraz** (zmniejszając sztuczny popyt na Spocie i sztuczną podaż na Perpie).
2. **Tryb Maker(Perp)–Taker(Spot) (Inventory-Hedged Basis Capture — TEN SAM ZNAK agresji!):**
   To dominujący wariant u dużych stołów arbitrażowych (oszczędność opłat taker na Perpie). Mechanika:
   * W chwili $t_0$ lewarowany spekulant kupuje agresywnie Perpa ($f_{\text{Perp}} = +V$), trafiając w pasywny limit Ask arbitrażysty.
   * W chwili $t_0 + \delta t$ (gdzie $\delta t = \tau_{\text{wire}} + \tau_{\text{bot}} \in [3\text{ ms}, 35\text{ ms}]$) arbitrażysta zamyka swoje ryzyko delty, wysyłając agresywny IOC Buy na Spocie ($f_{\text{Spot}} = +V$)!
   * W surowym strumieniu transakcji pojawia się para **$[+V_{\text{Perp}}, +V_{\text{Spot}}]^\top$**, która wygląda identycznie jak byczy instytucjonalny sweep SOR (Zjawisko #15 z Wątku 2)!

**Jak matematycznie odróżnić `Maker-Taker Arb Echo` od prawdziwego `Multi-Venue SOR Sweep`?**
Dla każdej pary zgodnoznakowych uderzeń obliczamy prawdopodobieństwo, że noga Spot jest wyłącznie *echem hedgingowym*:

$$
P_{\text{echo}}(\delta t, \Delta V, B) = \sigma\Big(\beta_0 + \beta_1 \cdot \mathbb{I}(\delta t \in [\tau_{\min}, \tau_{\max}]) - \beta_2 \frac{|V_{\text{Spot}} - \sum_k V_{\text{Perp}, k}|}{V_{\text{Spot}}} + \beta_3 \cdot \max(0, B_{\text{exec}} - B_{\text{break-even}})\Big)
$$

* **Różnica czasu przyczynowego:** SOR strzela równolegle z pre-kompensacją latencji ($\delta t \approx 0 \pm 2\text{ ms}$, obustronnie); *Arb Echo* ma **twardą jednostronną barierę przyczynową** — Spot uderza *zawsze po* fillu na Perpie o czas przelotu $\tau_{\text{wire}}$ między serwerami.
* **Różnica korekcji CVD:** w trybie Maker–Taker **NIE odejmujemy** wolumenu z Perpa (bo tam faktycznie napłynął agresywny popyt lewarowany), lecz **odejmujemy wtórne echo wyłącznie z CVD Spota**:

  $$\Delta_{\text{Spot}}^{\ast}(t) = f_{\text{Spot}}(t) - f_{\text{arb}}^{TT}(t) - \hat{f}\sb{\text{arb}}^{\text{echo}}(t), \qquad \Delta_{\text{Perp}}^{\ast}(t) = f_{\text{Perp}}(t) + f_{\text{arb}}^{TT}(t)$$

  Dopiero tak oczyszczona para $(\Delta_{\text{Spot}}^{\ast}, \Delta_{\text{Perp}}^{\ast})$ bezbłędnie odsłania pusty rajd lewarowany!

### 2.2. Meta-Sygnał Elastyczności Arbitrażu $\mathcal{E}\sb{\text{arb}}(t)$ (Skok vs. Załamanie)
Definiujemy **chwilową elastyczność (przepustowość) arbitrażową** jako stosunek zrekonstruowanego natężenia obu trybów arbitrażu do ekonomicznego napędu bazy ponad próg kosztów VIP:

$$
\mathcal{E}\sb{\text{arb}}(t) = \frac{f_{\text{arb}}^{TT}(t) + \hat{f}\sb{\text{arb}}^{\text{echo}}(t)}{\max\big(0,\thickspace |B_{\text{exec}}(t)| - B_{\text{VIP}}(\text{fee}, F_{\text{pred}})\big) + \epsilon}
$$

Skrajne zmiany $\mathcal{E}\sb{\text{arb}}(t)$ same w sobie są potężnym sygnałem wyprzedzającym:
1. **Nagły SKOK $\mathcal{E}\sb{\text{arb}} \uparrow\uparrow$ przy stabilnej bazie (Ściana Bazy i Ładowanie OI):**
   Duże fundusze delta-neutralne włączają świeży limit kapitałowy (np. po wybiciu `predictedFunding` ponad rentowność bonów skarbowych). Skutek: na Perpie powstaje potężna niewidzialna podaż pasywna (**`Arbitrage-Backed Synthetic Wall`, Zjawisko #10**), która przez godziny tłumi ruch w górę i jednocześnie pompuję ogromne OI (budując przyszłe paliwo do gwałtownego rozładowania, gdy funding spadnie).
2. **Nagły ZANIK $\mathcal{E}\sb{\text{arb}} \downarrow\downarrow$ mimo ROSNĄCEJ BAZY $|B_{\text{exec}}| \uparrow\uparrow$ (`Arbitrage Coupling Snap`):**
   Jeden z najczystszych alarmów kryzysowych w mikrostrukturze. Oznacza jedną z trzech rzeczy:
   * **Nasycenie bilansu i marginu arbitrażystów:** skończył im się wolny kolateral na Perpie lub BTC do pożyczki na Spocie $\implies$ znika naturalny amortyzator i baza wchodzi w pionową fazę *blow-off* lub gwałtownego krachu.
   * **Obawa przed ryzykiem rozjazdu nóg (*Legging / ADL Risk*):** podczas skrajnej zmienności lub przeciążenia silnika jednej giełdy arbitrażyści boją się, że ich zyskowna noga na Perpie zostanie obcięta przez ADL, więc **wyłączają algorytmy** — w jednej sekundzie z książki Perpa znikają wszystkie syntetyczne ściany arbitrażowe, otwierając tunel próżni płynności!

---

## 3. Rekonstrukcja Kaskad, Bayesowska Samokalibracja Roczników OI i Przypadek Brzegowy ADL

> **Pytanie:** Jak połączyć rzadszy odczyt `openInterest` (1–5 s), dyslokację `lastPrice` vs `markPrice` i historię przyrostu OI, aby wyznaczać mapę klastrów oraz rozpoznawać w locie moment przełamania i wygasania kaskady?

### 3.1. Fuzja wieloczęstotliwościowa `OI` (1–5 s) z sub-sekundowym `trade` / `markPrice`
Między dwoma oficjalnymi odczytami $OI(t_{n-1})$ i $OI(t_n)$ prowadzimy ciągły **estymator predykcyjno-korekcyjny** (przekazywany także do Wątku 7):
* **Predykcja (co tick transakcji $k$ o wolumenie $V_k$):**
  Każdemu uderzeniu przypisujemy prawdopodobieństwo wymuszonego zamknięcia $\pi_k^{\text{forced}} \in [0,1]$ na podstawie trzech natychmiastowych cech: (i) czy `markPrice` właśnie przekroczyło lokalne ekstremum lub aktywny jest autonomiczny dryf $v_{\text{mark}}^{\text{auto}}$ (Zjawisko #20), (ii) fazowej koincydencji sweepa z cyklem aktualizacji `markPrice` i dyslokacji $|P_{\text{last}} - P_{\text{mark}}| > \theta_{\text{disloc}}$, (iii) sygnatury `Stranded Bankruptcy Limit` lub uciętego flagowania `forceOrder`.
  Chwilową predykcję przyrostu OI liczymy jako:

  $$d\widehat{OI}\sb{\text{pred}}(t_k) = \Big(\kappa_{\text{open}}(t)\thinspace(1 - \pi_k^{\text{forced}}) - \kappa_{\text{close}}(t)\thinspace\pi_k^{\text{forced}}\Big)\thinspace V_k$$

  gdzie $\kappa_{\text{close}} \in [0, 1]$ oznacza, jaki ułamek likwidacji trafia w *zamykających* pozycję graczy (co obniża OI: $\Delta OI = -V$) względem *otwierających* nowe pozycje Market Makerów ($\Delta OI = 0$).
* **Korekcja (w chwili nadejścia twardego pomiaru $OI(t_n){}$):**
  Błąd księgowy $e_n = \Delta OI_{\text{true}}(t_n) - \Delta \widehat{OI}\sb{\text{pred}}(t_n)$ natychmiast koryguje stan i aktualizuje filtr $\kappa_{\text{close}}(t)$ — informując nas w locie, czy kaskadę wchłania świeży kapitał kontrariański (wysoki obrót likwidacyjny przy niskim spadku OI), czy trwa masowe dwustronne wygaszanie księgi!

### 3.2. Dokładna mechanika bayesowskiej samokalibracji roczników lewara $g_s(p_e, L; t)$
Zamiast przyjmować stałe, zgadywane proporcje lewara (np. „30% na 50x, 40% na 25x”), modelujemy gęstość przeżywającego OI $g_s(p_e, L; t)$ [BTC] po stronie $s \in \lbrace\text{L}, \text{S}\rbrace$, cenie wejścia $p_e$ i siatce efektywnych dźwigni $L \in \mathcal{L} = \lbrace3, 5, 10, 15, 20, 25, 35, 50, 75, 100\rbrace$ w 3-etapowej pętli:

1. **Iniekcja Kohort (gdy $\Delta OI^+(t) > 0$):**
   Nowy przyrost OI z Macierzy Stanów zasila aktualną cenę $p_t$ zgodnie z kierunkowym udziałem strony $q_s(t)$ (z oczyszczonej delty $\Delta_{\text{Perp}}^{\ast}$ i znaku bazy) oraz bieżącym rozkładem a posteriori wag lewara $\mathbf{w}\sb{s}(t) = \lbrace w_{s, L}(t)\rbrace$:

   $$g_s(p_t, L; t^+) = g_s(p_t, L; t^-) + \Delta OI^+(t)\thinspace q_s(t)\thinspace w_{s,L}(t)$$

2. **Adwekcja Progu Likwidacji i Dobrowolne Wygaszanie:**
   Dla każdego rocznika próg likwidacji dryfuje nieustannie przez skumulowany koszt fundingu (wielo-dobowe płacenie dodatniego fundingu niepostrzeżenie przyciąga likwidacje Longów ku cenie!):

   $$p_{\text{liq}}^{(\text{L})}(p_e, L, t) = p_e\left(1 - \frac{1}{L} + \text{MMR}(L) + \int_{t_e}^t F(u)\thinspace du\right)$$

   Jednocześnie masa rocznika topnieje przez dobrowolne zamykanie pozycji wg asymetrycznego tempa $\gamma_{\text{vol}}(\text{PnL}, L)$ — silniejszego w zysku niż w stracie (*disposition effect*: uwięzione pozycje na stracie żyją w arkuszu znacznie dłużej niż zyskowne!).
3. **Czyszczenie i Bayesowska Samokalibracja Wag $\mathbf{w}\sb{s}(t)$ przy częściowych ruchach:**
   Gdy `markPrice` przesuwa się z $P_1$ do $P_2$ (np. spadek o $`-1.8\%`$), dla każdej warstwy dźwigni $L$ wyznaczamy jednoznaczny **obszar skoszenia** $\Omega_L = \lbrace p_e : p_{\text{liq}}^{(\text{L})}(p_e, L, t) \in [P_2, P_1]\rbrace$ oraz przewidywaną masę spaloną z tej warstwy:

   $$D_L = \int_{\Omega_L} g_{\text{L}}(p_e, L; t^-)\thinspace dp_e, \qquad D_{\text{pred}} = \sum_{L \in \mathcal{L}} D_L$$

   Porównujemy $D_{\text{pred}}$ z faktycznie zaobserwowanym, wymuszonym ubytkiem $D_{\text{obs}}$ (z fuzji $\Delta OI^-$ i zrekonstruowanego wolumenu wymuszonego). Kluczowa własność geometryczna: **płytkie cofnięcie ($`-1\%`$) testuje wyłącznie warstwy $L \ge 75\times$, ruch $`-3\%`$ testuje $L \ge 25\times$, a $`-8\%`$ testuje $L \ge 10\times$**!
   Dzięki temu wektor wag lewara aktualizuje się przez regułę bayesowską (z miękkim przyciąganiem Dirichleta do priora $\mathbf{w}^0$, aby uniknąć przeuczenia na jednym zdarzeniu):

   $$w_{s, L}^{\text{new}} \propto w_{s, L}^{\text{old}} \cdot \exp\left(\eta_{\text{cal}} \cdot \frac{D_L}{D_{\text{pred}} + \epsilon} \cdot \tanh\left(\frac{D_{\text{obs}} - D_{\text{pred}}}{\sigma_D}\right)\right)$$

   * **Intuicja działania:** jeśli niewielki spadek $`-1.5\%`$ wywołał zaskakująco potężny spływ OI ($D_{\text{obs}} \gg D_{\text{pred}}$), model natychmiast podbija wagi $50\times\text{–}100\times$, zagęszczając mapę zapalników tuż pod ceną. Jeśli rynek przeszedł przez strefę $50\times$ na sucho ($D_{\text{obs}} \approx 0$), wagi cofają się ku $5\times\text{–}15\times$, przesuwając prawdziwe „pola minowe” głębiej!
   * Na końcu obszar $\Omega_L$ zostaje **wyzerowany w $g_s$** — system „pamięta”, że to paliwo zostało już zużyte.

Do zrekonstruowanej gęstości likwidacji $\rho_{\text{liq}}(p)$ dodajemy gęstość ukrytych Stop-Lossów $\rho_{\text{stop}}(p)$ (asymetryczne jądra Gamma rozłożone $1\text{–}15$ bps za nieprzełamanymi lokalnymi ekstremami, równymi dołkami/szczytami i Bliznami z Wątku 5, skalowane czasem trwania i liczbą testów poziomu).

### 3.3. Rozpoznawanie w locie: Moment Przełamania vs. Moment Wygasania Kaskady
* **Zapłon / Przełamanie Kaskady (`Cascade Ignition`):**
  1. Przekroczenie progu nadkrytyczności $\mathcal{R}\sb{\text{total}}(p) > 1$ (wymuszone zlecenia + Short Gamma > Twardy Rdzeń + Icebergi + Long Gamma),
  2. Uruchomienie autonomicznego dryfu `markPrice` zgodnego z kierunkiem ruchu: $\text{sgn}(v_{\text{mark}}^{\text{auto}}) = \text{sgn}(\Delta P)$ oraz $|P_{\text{last}} - P_{\text{mark}}| > \theta_{\text{crit}}$,
  3. Jednoczesne załamanie elastyczności arbitrażu ($\mathcal{E}\sb{\text{arb}} \downarrow\downarrow$) i skok rozgałęzienia Hawkesa uderzeń ($n_{\text{br}} \to 1$).
* **Zegar Wygasania Kaskady (`Cascade Exhaustion` — 4-stopniowy wyłącznik):**
  Kaskada nie kończy się na pierwszej zielonej świeczce, lecz w punkcie przecięcia 4 mierzalnych warunków:
  1. **Odcięcie pętli `Mark-Drag`:** `lastPrice` wraca powyżej `markPrice` (w spadku), co odwraca znak $v_{\text{mark}}^{\text{auto}}$ — silnik giełdy przestaje samoczynnie wciągać kolejne piętra w likwidacje.
  2. **Spadek intensywności spalania OI na jednostkę obrotu** ($\frac{|\Delta OI^-|}{V_{\text{agg}}} \downarrow\downarrow$): kohorty lewara zostały wypalone, a końcówkę sprzedaje już tylko spóźniony detal bez mechanicznego mnożnika.
  3. **Powrót Elastyczności Arbitrażu ($\mathcal{E}\sb{\text{arb}}$ wstaje z podłogi) + Pasywna Absorpcja Spot USD:** arbitrażyści wracają do kupowania skrajnego dyskonta Perpa, a na czystym Spocie USD rośnie lepkość absorpcyjna (Icebergi Bid z Wątku 2).
  4. **Powrót $\mathcal{R}\sb{\text{total}}(p) < 1$:** cena dociera do pierwszej strefy o dużej masie pasywnej / dodatniej Gammy, gdzie tarcie pochłania resztę energii kinetycznej.

### 3.4. Przypadek brzegowy: Ekstremalne Auto-Deleveraging (ADL) i Rozjazdy Między Giełdami Perp
Gdy podczas krachu na giełdzie $A$ likwidacje przechodzą poza ceny bankructwa i drenują *Insurance Fund*, silnik giełdy $A$ uruchamia **ADL** — przymusowo zamykając pozarkuszowo najbardziej zyskowne Shorty (bardzo często należące do profesjonalnych arbitrażystów Cash & Carry i animatorów opcji!).
* **Niewidoczna dla ogółu sygnatura detekcji ADL:**

  $$\Delta OI_{A}^- \gg V_{\text{trade}, A} \quad \land \quad \text{zanik ściany } \text{Stranded Bankruptcy Limit} \quad \land \quad |P_{\text{Perp}, A} - P_{\text{Perp}, B}| > 3\sigma_{\text{cross}}$$

  (OI na giełdzie $A$ wyparowuje gwałtownie *bez proporcjonalnego wolumenu w publicznej taśmie `trade`*, bo ADL nie przechodzi przez arkusz L2!).
* **Zjawisko Wtórnej Fali Zarażającej (`ADL Re-Hedging Contagion`):**
  Arbitrażysta, któremu ADL obciął zyskownego Shorta na giełdzie $A$, budzi się z gołym, niezabezpieczonym Longiem na Spocie (lub giełdzie $B$). W ciągu **50–500 ms** jego silnik ryzyka automatycznie zrzuca tego Longa na Spocie USD i na zdrowych giełdach Perp $B, C$. Wykrycie sygnatury ADL na giełdzie $A$ daje więc **bezpośrednie kilkusetmilisekundowe ostrzeżenie przed wtórną falą wymuszonej sprzedaży na Spocie i pozostałych giełdach** — dokładnie w momencie, gdy rynek myśli, że spadek na giełdzie $A$ już się zatrzymał!

---

## 4. Granica mocy ścian Gammy (GEX) i pełna linia czasu printów RFQ

> **Pytanie:** Kiedy delta-hedging animatorów opcji (0DTE/1DTE) dominuje nad arkuszem Spot/Perp (`Gamma Pinning`), jaki próg kapitału bazowego potrafi go przełamać w `Negative Gamma Squeeze`, oraz jak rozgrywać okno między printem Block Trade/RFQ a jego hedgingiem?

### 4.1. Liczba Dominacji Gammy i 3 Fizyczne Progi Przełamania Ściany
Ponieważ ekspozycja Gamma animatorów $\Gamma_{\text{MM}}(p)$ ma fizyczną jednostkę `[BTC / 1 USD ruchu]`, porównujemy ją bezpośrednio z oczyszczonym naporem zewnętrznym bezwymiarową **Liczbą Dominacji Gammy**:

$$
\mathcal{G}\sb{\text{dom}}(p, t) = \frac{\Gamma_{\text{MM}}^+(p, t) \cdot \Delta p_{\text{hedge}}}{\big|\Delta_{\text{Spot}}^{\ast}(t, \tau_h) + \Delta_{\text{Perp}}^{\ast}(t, \tau_h)\big| + \epsilon}
$$

gdzie $\Delta p_{\text{hedge}}$ to szerokość pasma re-hedgingu Whalleya–Wilmotta, a mianownik to skumulowana czysta delta kierunkowa w cyklu hedgingowym MM ($\tau_h \approx 1\text{–}5\text{ min}$).

* **Kiedy rządzi `Gamma Pinning`?** Gdy jednocześnie: (1) $\mathcal{G}\sb{\text{dom}} > 1.5$, (2) cena leży wewnątrz „studni potencjału” powyżej punktu **Zero-Gamma Flip** ($p_{\Gamma=0}$), oraz (3) implikowana zmienność $\sigma_{\text{imp}}$ stoi lub spada ($\Delta \sigma_{\text{imp}} \le 0$). Wówczas każda próba wybicia napotyka niewidzialny kontratak hedgingowy MM większy niż popyt zewnętrzny.
* **Trzy twarde progi przełamania ściany Gammy w `Negative Gamma Squeeze`:**
  1. **Próg Kapitału Ucieczki ze Studni Gammy ($E_{\text{escape}}$):**
     Aby wyrwać cenę z przyciągania strike'u $K^{\ast}$ i wypchnąć ją za poziom zmiany znaku Gammy $p_{\Gamma=0}$, czysty napór kierunkowy (Spot USD + programy TWAP/SOR wielorybów) musi pokonać całkę oporu całkowitego:

     $$E_{\text{escape}}(p \to p_{\Gamma=0}) = \int_p^{p_{\Gamma=0}} \Big(M_{\text{sticky}}(u) + \widehat{M}\sb{\text{dark}}(u) + \Gamma_{\text{MM}}^+(u)\Big)\thinspace du$$

     Dopóki skumulowana czysta delta agresorów $< E_{\text{escape}}$, cena wraca jak wahadło do $K^{\ast}$. W sekundzie przekroczenia $p_{\Gamma=0}$ (lub po wyjściu poza szerokość igły ATM $\pm \sigma_{\text{imp}}\sqrt{T-t}\thinspace K^{\ast}$ w strefę dominacji Short Gammy) znak $\Gamma_{\text{MM}}$ odwraca się, a licznik $\mathcal{R}\sb{\text{total}}(p)$ dostaje gwałtowny zastrzyk pro-cyklicznego hedgingu!
  2. **Próg Szoku Zmienności (`Vanna / Vol-Explosion Collapse`):**
     Nagły wzrost implikowanej zmienności $\Delta \sigma_{\text{imp}} \gg 0$ (np. dane makro lub agresywny zakup opcji OTM) uderza w ścianę Gammy z dwóch stron jednocześnie:
     * Ponieważ $\Gamma_{\text{ATM}} \propto (\sigma \sqrt{T-t})^{-1}$, skok IV **spłaszcza szczyt ściany tłumiącej** (zmniejsza $E_{\text{escape}}$ bez jednego dolara na Spocie!).
     * Jednocześnie aktywuje się **przepływ Vanny** ($\Delta H_{\text{Vanna}} = -\text{Vanna}\sb{\text{MM}} \cdot \Delta \sigma_{\text{imp}}$) — przy ujemnym skosie BTC spadek ceny podbija IV, co natychmiast zmusza dealerów do *dodatkowej, mechanicznej sprzedaży* na Perpie, przyspieszając wybicie jeszcze zanim cena dotknie klasycznego $p_{\Gamma=0}$.
  3. **Próg Zegarowy (`07:30–08:00 UTC` TWAP Dissolution):**
     W oknie rozliczeniowym Deribit efektywna Gamma serii 0DTE topnieje liniowo do zera ($\propto \frac{T_{08:00}-t}{30\text{ min}}$). Jeśli tuż przed `07:30 UTC` na Spocie USD utrzymywał się stłumiony napór ($\Delta_{\text{Spot}}^{\ast} > 0$, ale $\mathcal{G}\sb{\text{dom}} > 2$), to między `07:45` a `08:02 UTC` wartość $E_{\text{escape}}(t)$ spada pod próg naporu i następuje klasyczne „odpięcie łańcucha”.

### 4.2. Pełna oś czasu `RFQ Pre-Hedge → Block Print → Post-Print L2 Hedge` (synergia z Wątkiem 2)
Rozbijamy duży Block Trade / RFQ na **3 fazy operacyjne**:

1. **Faza I — Detekcja Pre-Hedgingu przed publikacją printu (`t_print − 2000 ms` do `t_print`):**
   Gdy klient wysyła zapytanie RFQ na Paradigm do grupy 5–15 animatorów, informacja o kierunku zapytania wycieka do arkusza Perpa, zanim transakcja pojawi się w publicznym strumieniu!
   *Sygnatura łączona (Wątek 4 × Wątek 1/2):*
   * Nagły, **jednostronny `Phantom Pull` (W1)** na Perpie po stronie przyszłego kierunku delty + cichy wielogiełdowy **micro-SOR / `Ping-then-Pounce` (W2)** przy **braku ruchu na Spocie USD i CME**,
   * Zsynchronizowane mikro-poszerzenie spreadu lub przesunięcie IV na jednym konkretnym strike'u/serii w arkuszu opcji Deribit (wskazujące miejsce trwającej aukcji).
   Estymujemy wstępną deltę wykonaną w tym oknie jako $\widehat{\Delta}\sb{\text{pre-hedge}}$.
2. **Faza II — Chwila Publikacji Printu (`t_print`):**
   * Wyliczamy pełną ekspozycję delty dealera z kierunku taśmy/IV: $\Delta_{\text{RFQ}}^0 = -\sum_m q_{\text{MM},m}\thinspace N_m\thinspace\Delta_m$.
   * **Bramka `Delta-Crossed`:** sprawdzamy w oknie $\pm 2\text{ s}$ obecność dopasowanego printu w taśmie `Block Futures` o rozmiarze $\approx \Delta_{\text{RFQ}}^0$. Jeśli noga futures poszła w pakiecie, natychmiastowy deficyt delty $\Delta_{\text{RFQ}}^{\text{rem}} = 0$, ale **natychmiast aktualizujemy mapę Gammy i Vanny** (trwała zmiana fizyki najbliższych godzin!).
   * Jeśli to **Naked Option Block**, inicjalizujemy **Akumulator Pozostałego Deficytu Delty**:

     $$\Delta_{\text{RFQ}}^{\text{rem}}(t_0) = \Delta_{\text{RFQ}}^0 - \widehat{\Delta}\sb{\text{pre-hedge}}$$

3. **Faza III — Okno Rozładowania Post-Print (`t_print` do `t_print + 5..180 s`):**
   Dealer rozładowuje $\Delta_{\text{RFQ}}^{\text{rem}}$ za pomocą algorytmu egzekucyjnego **POV / TWAP / Implementation Shortfall** (wykrywanego w czasie rzeczywistym przez DNA-detektor z Wątku 2!). Na bieżąco odejmujemy pasujący kierunkowo strumień algorytmiczny:

   $$\Delta_{\text{RFQ}}^{\text{rem}}(t) = \Delta_{\text{RFQ}}^{\text{rem}}(t_0) - \int_{t_0}^t \hat{f}\sb{\text{alg}}^{\text{W2}}(u)\thinspace du$$

   * **Przewaga nr 1 (Podążanie za mechanicznym wiatrem):** dopóki $|\Delta_{\text{RFQ}}^{\text{rem}}(t)| > 0.25|\Delta_{\text{RFQ}}^0|$, rynek ma zapewniony mechaniczny przepływ kierunkowy ze strony dealera.
   * **Przewaga nr 2 (`Post-Hedge Snapback`):** w sekundzie, gdy $\Delta_{\text{RFQ}}^{\text{rem}}(t) \to 0$ (program kończy hedging), mechaniczny napęd znika — jeśli w tym czasie nie włączył się organiczny Spot USD, następuje bardzo powtarzalny, ostry powrót ceny!

---

## 5. Zegar Fundingu i Mikrostruktura Stablecoinów vs. Organiczny Impuls

> **Pytanie:** Jakie powtarzalne zniekształcenia pojawiają się wokół 8-godzinnych okien fundingu i przy mikro-odchyleniach pega `USDT/USD` / `USDC/USD` — i jak odróżnić je od organicznego impulsu?

### 5.1. Anomalie zegara Fundingu i pułapka rozsynchronizowanych interwałów
Współczesny rynek nie ma już jednego zegara `00:00 / 08:00 / 16:00 UTC` — przy ekstremalnej bazie główne giełdy (Binance/Bybit/OKX) dynamicznie skracają interwał do **4h, 2h lub 1h**, a giełdy on-chain/HYP rozliczają co **1h**. Dlatego zegar fundingu modelujemy jako **superpozycję ważoną udziałem OI każdej giełdy $v$**: $\Phi_{\text{clock}}(t) = \sum_v w_v^{\text{OI}}\thinspace\phi(t - T_{\text{settle}, v})$.

Wokół aktywnych terminów rozliczenia występują 3 powtarzalne zniekształcenia:
1. **`Pre-Settlement Yield Positioning` ($T_{\text{settle}} - 25\text{ min}$ do $-2\text{ min}$):**
   Gdy $|F_{\text{pred}}| > c_{\text{round-trip}}$, farmy kuponowe wchodzą w stronę inkasującą funding (np. przed wysokim $+F$ otwierają Cash & Carry: Long Spot + Short Perp, a płacący lewarowcy zamykają część Longów). Powoduje to charakterystyczny **jednostronny dryf bazy ku zero i wzrost sparowanego $`f_{\text{arb}}^{C\&C}`$** bez udziału czystego Spota USD.
2. **`Settlement Vacuum & Coupon Whip-Lash` ($T_{\text{settle}} - 3\text{ s}$ do $+15\text{ s}$):**
   * Na 1–3 s przed migawką Market Makerzy wycofują bliskie kwotowania na Perpie (`Phantom Pull`), bojąc się toksycznych uderzeń snajperów kuponowych.
   * W oknie $T_{\text{settle}} + [1..200]\text{ ms}$ następuje błyskawiczny strzał IOC zamykający pozycje otwarte pod sam kupon: $OI$ spada skokowo, Perp robi ostry knot o 5–30 bps **dokładnie w kierunku przeciwnym** do dryfu z ostatnich 20 minut, po czym w 5–20 s wraca.
3. **`Interval Step-Down Shock` (przeskok 8h $\to$ 4h / 1h):**
   Gwałtowne skrócenie interwału na dużej giełdzie zwielokrotnia dzienny koszt utrzymania pozycji, wywołując uporządkowane, ale silne zamykanie OI ($\Delta OI \downarrow\downarrow$ bez dyslokacji `mark-last`), które nie jest kapitulacją, lecz ewakuacją kosztową.

**Jednoznaczny Filtr Artefaktu Zegarowego ($\mathcal{Z}\sb{\text{fund}} \in [0, 1]$):**
Ruch w oknie zegarowym klasyfikujemy jako **zniekształcenie techniczne** (tłumiąc fałszywy alarm kierunkowy), gdy:

$$
\frac{|\Delta B(t)|}{|\Delta P_{\text{SpotUSD}}(t)| + \epsilon} \gg 1 \quad \land \quad IS_{\text{SpotUSD}}^{\text{perm}} + IS_{\text{CME}}^{\text{perm}} < 0.25 \quad \land \quad \text{sgn}\big(\Delta_{\text{Perp}}^{\text{post}}\big) = -\text{sgn}\big(\Delta_{\text{Perp}}^{\text{pre}}\big)
$$

Jeśli natomiast o pełnej godzinie rusza najpierw Spot USD i CME przy wysokim $IS^{\text{perm}}$ i spójnym kierunku na parach fiat, bramka $\mathcal{Z}\sb{\text{fund}}$ pozostaje zerowa — mamy do czynienia z prawdziwym organicznym impulsem (np. startem sesji makro).

### 5.2. Trzy Reżimy Mikro-odchyleń Pega `USDT/USD` i `USDC/USD`
Z dokładnej dekompozycji log-zwrotu:

$$
r_{\text{BTC/USDT}}(t) \equiv r_{\text{BTC/USD}}(t) - r_{\text{USDT/USD}}(t)
$$

wyodrębniamy trzy jakościowo odmienne stany, rozróżniane **Kros-Korelacją Mianownika** $\rho_{\text{peg}}(t) = \text{Corr}\big(r_{\text{BTC/USDT}},\thinspace -r_{\text{USDT/USD}}\big)$ oraz **Spreadem Trójkątnym** (`BTC/USD` vs `BTC/USDC` vs `BTC/USDT`):

| Reżim Pega | Sygnatura na parach stablecoinów | Zachowanie `BTC/USDT` vs `BTC/USD` | Interpretacja dla „Rentgen Vision” |
| :--- | :--- | :--- | :--- |
| **A. Normalna Rampa Fiat (`Dry-Powder Inflow`)** | `USDT/USD` rośnie w premię ($+2$ do $+12$ bps), dodatnie OFI na `USDT/USD` (Kraken) i `USDC/USDT` | `BTC/USD` i `BTC/USDT` poruszają się zgodnie, $\rho_{\text{peg}} \le 0$ | **Byczy sygnał wyprzedzający:** napływ żywych USD konwertowanych w stablecoiny na margin i zakupy offshore. |
| **B. Cicha Ewakuacja (`Stealth Off-Ramp`)** | `USDT/USD` spada w mikro-dyskonto ($-3$ do $-12$ bps) przy ujemnym OFI, mimo że BTC na Perpie rośnie | `BTC/USDT` rośnie szybciej niż czysty `BTC/USD` (częściowo przez słabnący mianownik) | **Ostrzeżenie dystrybucyjne:** wieloryby po cichu wymieniają zyski z rajdu z powrotem na prawdziwego dolara. |
| **C. Stresowy De-peg (`Credit/Bank Scare`, przypadek brzegowy)** | Gwałtowny spadek `USDT/USD` ($<-20$ bps) lub `USDC/USD` (szok bankowy) przy skoku wolumenu stable/fiat | **Pułapka Iluzji Mianownika:** $\rho_{\text{peg}} \to +1$, `BTC/USDT` (lub `BTC/USDC`) wystrzeliwuje w górę, podczas gdy czysty `BTC/USD` i CME stoją lub spadają! | **Czerwony alarm filtracji:** wyłączenie surowego `BTC/USDT` z wyznaczania przełamań i zakotwiczenie wszystkich poziomów wyłącznie w czystym `BTC/USD` + korekta bazy w Wątku 7. |

---

## Podsumowanie architektoniczne Wątku 4 — Jak te 5 silników zamyka się w jeden organizm

1. **Silnik Prawdy Mianownika i Zegara** (Sekcja 5) najpierw zdejmuje z sygnałów iluzję pega stablecoinów i artefakty okien fundingu.
2. **Silnik Dekontaminacji Cash & Carry** (Sekcja 2) zdejmuje z CVD neutralny arbitraż (oba tryby: `Taker-Taker` oraz `Maker-Taker Echo`) i wystawia wskaźnik zdrowia arbitrażu $\mathcal{E}\sb{\text{arb}}$ — wykrywający nagłe pęknięcie sprzężenia przed kaskadą.
3. **Adaptacyjny Kompas Przewodnictwa** (Sekcja 1) na tak oczyszczonym sygnale w zegarze zdarzeniowym wyznacza trwały $IS^{\text{perm}}(t)$ (z obsługą rotacji dobowej i luki CME).
4. **Silnik Kaskad OI + Opcji GEX/RFQ** (Sekcje 3 i 4) łączy samokalibrujące roczniki lewara, detektor ukrytego ADL, mapę Stop-Lossów, ścianę Gammy ($E_{\text{escape}}$) oraz licznik rozładowania printów RFQ w jedną przestrzenną mapę nadkrytyczności $\mathcal{R}\sb{\text{total}}(p, t)$ oraz wektor wyprzedzającego dryfu ($v_{\text{mark}}^{\text{auto}}$, $\Delta_{\text{RFQ}}^{\text{rem}}$).

---

Czy którykolwiek z powyższych mechanizmów chcesz jeszcze rozebrać głębiej (np. dokładny model fuzji wielu giełd Perp przy rozjeździe indeksów cenowych podczas krachu), czy zamykamy fazę eksploracji Wątku 4 i przechodzimy teraz do **krytycznej selekcji oraz wygenerowania pełnej „Karty Specyfikacji Modułu (Wątek 4)”** do wklejenia do Wątku 0 (wg szablonu z [`MASTER_HUB_Architektura_i_Ksiega_Zjawisk.md`](file:///home/antigravity/upload/MASTER_HUB_Architektura_i_Ksiega_Zjawisk.md#L119-L129))?
