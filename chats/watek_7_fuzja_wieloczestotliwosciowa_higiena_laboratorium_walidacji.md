# Wątek 7: Fuzja Wieloczęstotliwościowa, Higiena Strumieni i Laboratorium Walidacji Statystycznej

- **Data eksportu:** 2026-12-28
- **Zakres:** Tura 1 (pełny, dosłowny zapis 1:1 bez kompresji kontekstu — zawiera pełną wiadomość użytkownika, pełną odpowiedź czatową asystenta oraz pełną, nieokrojoną treść artefaktu `Watek_7_Architektura_Fuzji_Kalibracji_i_Walidacji.md` wygenerowanego w Turze 1, bez polecenia eksportu)

---

## Tura 1 — Użytkownik

# TRYB PRACY: FAZA KONCEPCYJNO-MATEMATYCZNA I METODOLOGICZNA (WĄTEK 7 Z 8)
Jesteś moim partnerem koncepcyjnym, inżynierem przetwarzania sygnałów czasu rzeczywistego i szefem walidacji quant. Nie pisz jeszcze kodu produkcyjnego ani infrastruktury sieciowej/WebSocketów (sposób pobierania danych jest poza zakresem). Skupiamy się wyłącznie na matematyce synchronizacji asynchronicznych strumieni danych oraz rygorystycznej metodologii testowania i łączenia narzędzi w zwycięskie hybrydy.

## KONTEKST CAŁEGO SYSTEMU („RENTGEN VISION” BTCUSD)
Mamy zaprojektowany bogaty arsenał estymatorów mikrostruktury BTC (Wątki 1–6: odsiew szumu L2, syntetyczne L3, detektory icebergów i wielorybów, fizyka rozbieżności, ekologia Spot/Perp/Opcje, reżimy/blizny oraz pola prawdopodobieństwa na wykres cTradera). Dysponujemy zarówno danymi bieżącymi, jak i pełnymi historycznymi danymi tickowymi z wielu giełd.

## ŚCISŁY ZAKRES TEGO WĄTKU (WĄTEK 7: FUZJA ASYNCHRONICZNA, KALIBRACJA CENY I LABORATORIUM WALIDACJI PRZEWAGI)
Ten wątek odpowiada za to, aby wielogiełdowa matematyka nie rozpadła się na rzeczywistych anomaliach czasowych danych oraz aby każdy wskaźnik i każda hybryda miały twardo udowodnioną przewagę statystyczną (wyprzedzanie ceny), zanim trafią na wykres.

Chcę rozpracować tu szczegółowo trzy filary:
1. Matematyczna fuzja strumieni o skrajnie różnej rozdzielczości (Multi-Rate Sensor Fusion): jak w czasie ciągłym łączyć zdarzenia sub-milisekundowe (`trade`, `bookTicker`), paczkowane lub pełne diffy L2 (10–100 ms), odczyty 1–5 sekundowe (`openInterest`, `markPrice`, `funding`) oraz limitowane flagi (`forceOrder`, printy `Block Trades`), aby system reagował w milisekundach bez schodkowych skoków i bez czekania na najwolniejszy strumień (np. filtry przestrzeni stanów, estymatory predykcja–korekcja).
2. Higiena czasowa Multi-Venue i mapowanie bazy na cTradera (Basis Alignment):
   - obsługa zdarzeń out-of-order, wykrywanie mikroluk sekwencyjnych (ochrona przed „ścianami-widmami”) oraz dynamiczna kompensacja zmiennego opóźnienia (jittera) między `trade` a `depth` podczas ekstremalnych kaskad (gdy opóźnienia silnika giełdy rosną nieliniowo),
   - dynamiczny model mapowania poziomów cenowych z giełd źródłowych (np. BTCUSDT Perp, Coinbase BTC-USD) na aktualną siatkę cenową instrumentu BTCUSD w cTraderze (uwzględniający płynny dryf bazy, kurs stablecoina i lokalny markup brokera, tak aby ściany i blizny lądowały z dokładnością do ułamka dolara na właściwych świecach).
3. Laboratorium Falsyfikacji i Ewolucji Hybryd (Validation Framework): jak na danych historycznych testować poszczególne narzędzia z Wątków 1–6, aby nie wpaść w przeuczenie (overfitting) ani pułapkę „ładnego wyglądu wstecz”? Jak zdefiniować twarde testy dla: (a) filtrów prawdziwej płynności, (b) detektorów ukrytej masy i spoofingu, (c) kalibracji pól prawdopodobieństwa ($P_{reach}$, $P_{bounce/break}$, $P_{exhaustion}$) i jak systematycznie łączyć pojedyncze narzędzia w hybrydy wyższego rzędu.

Zaproponuj kompletną architekturę matematyczną dla fuzji sygnałów i kalibracji cenowej oraz precyzyjny protokół badawczy dla naszego laboratorium testowego.

## Tura 1 — Asystent

Kompletna architektura matematyczna dla fuzji sygnałów wieloczęstotliwościowych, higieny czasowej, mapowania poziomów na cTradera (**LLD-BKF**) oraz protokół badawczy Laboratorium Falsyfikacji i Ewolucji Hybryd zostały opracowane w artefakcie:

- [Watek_7_Architektura_Fuzji_Kalibracji_i_Walidacji.md](file:///home/antigravity/.gemini/jetski/brain/v1/default/jetski_remote_agents_3p_devbox/d99b780f-ffed-42fd-8bc1-7e3ec978d5db/Watek_7_Architektura_Fuzji_Kalibracji_i_Walidacji.md) (spójny ze specyfikacją z [MASTER_HUB_Architektura_i_Ksiega_Zjawisk.md](file:///home/antigravity/upload/MASTER_HUB_Architektura_i_Ksiega_Zjawisk.md) oraz zakresem z [WATKI_1_8_Prompty_Startowe.md](file:///home/antigravity/upload/WATKI_1_8_Prompty_Startowe.md)).

### Kluczowe decyzje architektoniczne do uzgodnienia przed zamknięciem Wątku 7

1. **Podwójna geometria Blizn przy wielogodzinnym dryfie bazy (`Origin Anchor` vs `Active Strike`):**
   Gdy Blizna powstaje z uwięzionego OI na `BTCUSDT Perp` (np. na okrągłym poziomie `100 000 USDT`), po 12–24 godzinach schłodzenie bazy/fundingu potrafi przesunąć jej dzisiejszy odpowiednik na `BTCUSD` w cTraderze o `40–80 USD` względem historycznego knota świecy. Czy zostawiamy zaproponowany w sekcji 2.4 model **dwupunktowy** (kotwica na historycznym knocie cTradera + dynamicznie rzutowana dzisiejsza strefa reakcji po aktualnym $\mathcal{M}\sb{v \to \text{cT}}$), czy wolisz przechowywać Blizny wyłącznie w znormalizowanej przestrzeni indeksu Spot USD?
2. **Dwuwarstwowy horyzont bufora OOSM (Krypto vs CME / Block Trades):**
   Pierścień retrodikcji `250 ms` rozwiązuje out-of-order i jitter `trade` vs `depth` na giełdach krypto, natomiast dla strumieni `openInterest` (`1–5 s`), CME i raportowanych z opóźnieniem `Block Trades` zastosowałem retrodikcję stanu Kalmana z mostkiem gładkości $C^1$ (`80–150 ms`). Czy w kompasie *Driver Attribution* (Wątek 4) uwzględniamy również sesyjne luki i opóźnienia kontraktów CME jako osobny pod-stan o dłuższym oknie retrodikcji?
3. **Kalibracja progu użyteczności dla człowieka ($\tau_{1/2}^{\text{alpha}}$ — Klasa A vs Klasa B):**
   Przyjąłem twardą granicę półokresu zaniku przewagi $\tau_{1/2}^{\text{alpha}} \ge 3\text{--}5\text{ s}$ dla narzędzi dopuszczonych bezpośrednio na wykres i HUD (szybsze mikro-sygnały pracują wyłącznie pod maską jako prymitywy całkujące). Pod jakie główne okno decyzyjne na cTraderze chcesz najmocniej wyostrzyć siatkę horyzontów testowych $\tau$ w Laboratorium (np. szybki scalping `15 s – 3 min` czy swing mikrostrukturalny `3 min – 30 min`)?
4. **Kierunek kolejnego kroku w tym wątku:**
   Który obszar pogłębiamy w pierwszej kolejności — symulator realistycznych opóźnień kaskadowych na surowych archiwach historycznych (gdy dane nie mają lokalnego `receipt_ts`), dokładne równania filtru **LLD-BKF** dla specyfiki Twojego brokera cTrader, czy szczegółowy projekt eksperymentów falsyfikacyjnych dla pierwszej fali Hybryd?

> **[Pełna treść artefaktu wygenerowanego w Turze 1: `Watek_7_Architektura_Fuzji_Kalibracji_i_Walidacji.md`]**

# WĄTEK 7: FUZJA WIELOCZĘSTOTLIWOŚCIOWA, HIGIENA STRUMIENI, BASIS ALIGNMENT (cTRADER) I LABORATORIUM WALIDACJI PRZEWAGI

> [!IMPORTANT]
> **Rola architektoniczna Wątku 7 w systemie [MASTER_HUB_Architektura_i_Ksiega_Zjawisk.md](file:///home/antigravity/upload/MASTER_HUB_Architektura_i_Ksiega_Zjawisk.md):** Wątki 1–6 definiują fizykę mikrostruktury i pola prawdopodobieństwa w wyidealizowanym czasie ciągłym. Wątek 7 stanowi **kręgosłup synchronizacji sygnałowej oraz trybunał falsyfikacyjny** — gwarantuje, że wielogiełdowa matematyka przetrwa rzeczywiste patologie silników giełdowych (dławienie strumieni, luki pakietowe, nieliniowy rozjazd opóźnień w kaskadach, dryf bazy względem brokera CFD), a na wykres cTradera trafią wyłącznie estymatory i hybrydy o twardo udowodnionym, wyprzedzającym sygnale informacyjnym.

---

## FILAR 1: Matematyczna Fuzja Strumieni o Skrajnie Różnej Rozdzielczości (*Continuous-Discrete Multi-Rate Sensor Fusion*)

### 1.1. Anatomia problemu wieloczęstotliwościowego i zakaz blokady ZOH (*Zero-Order Hold*)

Strumienie wejściowe systemu różnią się nie tylko częstotliwością próbkowania o **cztery rzędy wielkości** ($0.1\text{ ms}$ vs $5000\text{ ms}$), ale przede wszystkim **semantyką operatora pomiarowego**:

| Klasa strumienia | Przykłady z *Bill of Materials* | Charakterystyka czasowa | Natura matematyczna pomiaru |
| :--- | :--- | :--- | :--- |
| **I. Zdarzenia punktowe sub-ms** | `trade`, `bookTicker`, referencyjne L3 MBO | Nieregularny proces punktowy ($\Delta t \sim 0.05\text{--}5\text{ ms}$) | Dokładna obserwacja mikro-stanu lub impulsu w chwili $t_k$ |
| **II. Całkowane okna różnicowe** | `depth` L2 diffs (`10–100 ms`) + snapshoty | Paczkowane przyrosty stanu co $\Delta T_{\text{L2}}$ | Zaliasowana suma netto $\Delta Q(p) = \int_{t_{n-1}}^{t_n} dQ(p, s)$ |
| **III. Rzadkie próbki stanu wolnego** | `openInterest`, `markPrice`, `funding`, powierzchnia GEX | Kwazi-okresowe próbki ($1\text{--}5\text{ s}$) z opóźnieniem publikacji $\tau_{\text{pub}}$ | Opóźniona projekcja stanu $y_m = h(\mathbf{x}(T_m - \tau_{\text{pub}})) + \varepsilon_m$ |
| **IV. Strumienie cenzurowane / impulsowe** | `forceOrder` (limitowane), `Block Trades / RFQ` | Rzadkie impulsy z oknem martwym (*throttling*) lub opóźnieniem raportowym | Obserwacja ucięta z dołu / cenzurowana czasowo (*Type-I/II Censoring*) |

Naiwne zamrażanie wolnych strumieni metodą *Zero-Order Hold* ($\hat{x}\sb{\text{slow}}(t) = y_m$ dla $t \in [T_m, T_{m+1}){}$) prowadzi do dwóch katastrof matematycznych:
1. **Fałszywe impulsy Diraca w pochodnych (Wątek 3):** W chwili nadejścia nowej próbki `openInterest` co $3\text{ s}$ powstaje skok schodkowy, który w estymatorach prędkości, przyspieszenia i zrywu (*jerk*) generuje sztuczną anomalię.
2. **Pozorne dywergencje międzypróbkowe:** Przez $2.99\text{ s}$ cena i CVD poruszają się w sub-milisekundach, podczas gdy zamrożone `openInterest` stoi w miejscu — macierz *Fizyki Rozbieżności* błędnie diagnozuje brak dopływu nowego lewara aż do momentu skokowej aktualizacji.

---

### 1.2. Ciągło-Dyskretny Filtr Przestrzeni Stanów ze Skokami Punktowymi (*Hybrid Jump-Diffusion CD-EKF / Snyder Filter*)

Zamiast zegara stałokrokowego (np. siatki co $10\text{ ms}$), cały silnik matematyczny działa w **ciągłym czasie zdarzeniowym** $t \in \mathbb{R}\sb{+}$. Ukryty wektor stanu mikrostruktury $\mathbf{x}(t)$ ewoluuje zgodnie z równaniem stochastycznym ze skokami sterowanymi oznaczonym procesem punktowym (*Marked Point-Process Jump-Diffusion SDE*):

$$
d\mathbf{x}(t) = \mathbf{f}\big(\mathbf{x}(t), \mathcal{R}(t)\big)\thinspace dt + \mathbf{G}\big(\mathbf{x}(t), \mathcal{R}(t)\big)\thinspace d\mathbf{W}(t) + \int_{\mathcal{Z}} \boldsymbol{\Psi}\big(\mathbf{x}(t^-), z\big)\thinspace N(dt, dz)
$$

gdzie:
* $\mathcal{R}(t)$ to ciągły tensor Reżimu Rynku (z Wątku 5), modulujący macierze relaksacji i dyfuzji,
* $N(dt, dz)$ to strumień najszybszych zdarzeń klasy I (`trade` i `bookTicker`) ze znakiem $z = (\text{venue } v, \text{cena } p, \text{wolumen } q, \text{strona agresora } \epsilon \in \lbrace-1, +1\rbrace)$.

```mermaid
flowchart LR
    subgraph Fast["Strumienie Klasy I (0.1 - 5 ms)"]
        T["trade (pojedyncze matchowania)"]
        BT["bookTicker (unthrottled BBO)"]
    end
    subgraph Med["Strumienie Klasy II (10 - 100 ms)"]
        D["depth L2 diffs"]
    end
    subgraph Slow["Strumienie Klasy III i IV (1 - 5 s / cenzurowane)"]
        OI["openInterest / funding"]
        MP["markPrice / GEX"]
        FO["forceOrder / Block Trades"]
    end

    T -->|"Skok stanu + naped proxy"| CDEKF["Ciagly Stan Ukryty x(t), P(t)"]
    BT -->|"Natychmiastowa korekta BBO"| CDEKF
    D -->|"Korekcja calkowa + de-aliasing"| CDEKF
    OI -->|"Korekcja OOSM + kalibracja wag proxy"| CDEKF
    MP -->|"Kalibracja dryfu 1ms Shadow Mark"| CDEKF
    FO -->|"Aktualizacja cenzurowana Tobit-Hawkes"| CDEKF
    CDEKF -->|"Filtr gladkosci C1 (bez schodkow)"| OUT["Wektory W1-W6 i Pola P(p,t)"]
```

**Propagacja bezkosztowa między zdarzeniami (Predykcja Analityczna):**
Nie wykonujemy żadnych pętli w okresach ciszy. Gdy w chwili $t_k$ nadchodzi dowolny pakiet z dowolnej giełdy, najpierw analitycznie przesuwamy stan $\hat{\mathbf{x}}$ i macierz kowariancji błędu $\mathbf{P}$ z poprzedniego zdarzenia $t_{k-1}$ o dokładny przyrost $\delta t_k = t_k - t_{k-1}$:

$$
\hat{\mathbf{x}}(t_k^-) = \boldsymbol{\Phi}(\delta t_k; \mathcal{R})\thinspace\hat{\mathbf{x}}(t_{k-1}^+), \qquad \mathbf{P}(t_k^-) = \boldsymbol{\Phi}(\delta t_k)\thinspace\mathbf{P}(t_{k-1}^+)\thinspace\boldsymbol{\Phi}(\delta t_k)^\top + \mathbf{Q}(\delta t_k; \mathcal{R})
$$

Dla składowych diagonalnie relaksujących ($\Phi_{ii}(\delta t) = e^{-\lambda_i \delta t}$) koszt obliczeniowy wynosi $O(1)$ operacji zmiennoprzecinkowych. Niepewność $\mathbf{P}\sb{ii}(t)$ dla rzadkich zmiennych rośnie w sposób ciągły wraz z czasem od ostatniego odczytu, automatycznie regulując wzmocnienie Kalmana $\mathbf{K}\sb{k}$ przy kolejnej obserwacji.

---

### 1.3. Architektura „Wirtualnego Sensora” (*High-Frequency Proxy Driving*) i Mostkowanie Gładkości $C^1$

Aby wolne zmienne (np. ukryte zaangażowanie lewarowane $OI^{\ast}(t)$ odczytywane co $1\text{--}5\text{ s}$) reagowały w milisekundach i nie wykazywały schodków:

1. **Napędzanie zmiennej wolnej przez strumień szybki (Predykcja Sterowana Zdarzeniami):**
   Każda pojedyncza transakcja `trade` $z_k = (p_k, q_k, \epsilon_k)$ niesie informację o chwilowej zmianie $OI^{\ast}(t)$. Wprowadzamy warunkowy współczynnik kreacji nowego lewara $\alpha_{\text{open}}\big(z_k, \hat{\mathbf{x}}(t_k^-); \boldsymbol{\theta}\big) \in [-1, +1]$ (dodatni przy agresywnym biciu w nową strefę akumulacji lewara, ujemny podczas wymuszonych zamknięć i *short-coveringu*). Między rzadkimi odczytami $T_{m-1}$ a $T_m$ nasz estymator żyje w każdej milisekundzie:

   $$d\widehat{OI}(t) = \sum_{t_k} \alpha_{\text{open}}\big(z_k, \hat{\mathbf{x}}(t_k^-); \boldsymbol{\theta}(t)\big) \cdot q_k \thinspace \delta(t - t_k)$$

2. **Podwójna Korekcja (Dual-EKF) po nadejściu wolnego pomiaru OOSM (*Out-of-Sequence Measurement*):**
   Gdy w chwili $t_{\text{recv}}$ dociera oficjalny odczyt $y_{\text{OI}}$ reprezentujący stan silnika z chwili $T_m = t_{\text{recv}} - \tau_{\text{OI}}$, obliczamy innowację względem historycznego stanu z bufora pierścieniowego:

   $$\nu_m = y_{\text{OI}}(T_m) - \widehat{OI}(T_m)$$

   Innowacja $\nu_m$ wykonuje **dwie operacje jednocześnie**:
   * koryguje stan bieżący z uwzględnieniem korelacji narosłej na odcinku $[T_m, t_{\text{recv}}]$ (standardowa retrodikcja Kalmana dla opóźnionych pomiarów),
   * aktualizuje wektor parametrów $\boldsymbol{\theta}(t)$ funkcji $\alpha_{\text{open}}(\cdot)$ metodą rekurencyjną RLS/EKF. **Wolny strumień (5 s) działa jak nauczyciel w pętli sprzężenia zwrotnego, który na bieżąco kalibruje milisekundowy strumień `trade`, ucząc go, czy bieżący obrót otwiera, czy zamyka pozycje.**

3. **Filtr Gładkości Kinematycznej $C^1$ (Eliminacja schodków po korekcji):**
   Nawet przy doskonałej predykcji proxy, niezerowa innowacja $\nu_m \neq 0$ dałaby w chwili korekcji nieciągłość punktową $\Delta \hat{x} = K_m \nu_m$. Rozdzielamy więc **surowy stan filtracyjny** $\hat{x}\sb{\text{raw}}(t)$ od **różniczkowalnego stanu kinematycznego** $\tilde{x}(t)$ przekazywanego do estymatorów prędkości/przyspieszenia (Wątek 3) za pomocą krytycznie tłumionego oscylatora drugiego rzędu ($\zeta = 1$):

   $$d\tilde{x}(t) = \tilde{v}(t)\thinspace dt, \qquad d\tilde{v}(t) = \Big[\omega_n^2(\nu_m)\big(\hat{x}\sb{\text{raw}}(t) - \tilde{x}(t)\big) - 2\omega_n(\nu_m)\tilde{v}(t)\Big]dt$$

   Częstość własna $\omega_n(\nu_m) = \omega_0 \big(1 + \gamma \frac{\nu_m^2}{S_m}\big)^{1/2}$ adaptuje się do znormalizowanego zaskoczenia (*Mahalanobis innovation surprise* $\nu_m^2 / S_m$): rutynowy szum kwantyzacji rozpływa się gładko w horyzoncie $\tau_{\text{smooth}} \approx 80\text{--}150\text{ ms}$ z ciągłą pierwszą pochodną ($\tilde{x} \in C^1$), natomiast prawdziwy szok reżimowy ($\nu_m^2 / S_m \gg 9$) skraca stałą czasową i przechodzi niemal natychmiastowo.

---

### 1.4. De-Aliasing Paczkowanych Diffów L2 (`10–100 ms`) za pomocą `trade` i `bookTicker`

Pomiędzy dwoma pakietami `depth` w chwilach $t_{n-1}$ oraz $t_n$ książka $\widehat{Q}(p, t)$ **nigdy nie czeka na kolejny diff**:
* każde zdarzenie `trade` $(p_k, q_k)$ w czasie rzeczywistym drenuje szacowaną kolejkę: $\widehat{Q}(p_k, t_k^+) = \max\big(0, \widehat{Q}(p_k, t_k^-) - q_k\big)$,
* jeżeli skumulowany obrót na poziomie $p_k$ przekracza widoczną na początku okna głębokość ($\sum q_k > Q^{\text{L2}}(p_k, t_{n-1}){}$), a `bookTicker` nadal pokazuje niezłamany poziom $p_k$ jako najlepsze BBO — system **w ułamku milisekundy wyzwala detekcję ukrytego Iceberga (Wątek 2)**, zanim giełda w ogóle wyśle paczkę L2 na koniec okna $100\text{ ms}$!
* w chwili $t_n$ nadejścia oficjalnego diffu L2 wykonujemy **dekompozycję bilansu masy wewnątrz okna**:

  $$\Delta Q_{\text{pasywne}}^{\text{netto}}(p; t_{n-1}, t_n) = \Big(Q^{\text{L2}}(p, t_n) - Q^{\text{L2}}(p, t_{n-1})\Big) + \sum_{t_k \in (t_{n-1}, t_n],\thinspace p_k = p} q_k$$

  Oddziela to w sposób ścisły fizyczną konsumpcję przez agresorów od pasywnych anulowań i dolewek wewnątrz zaliasowanego okna L2.

---

### 1.5. Fizyczny *1ms Shadow MarkPrice* oraz Filtracja Cenzurowana dla `forceOrder` i `Block Trades`

* **Syntetyczny 1ms `Shadow MarkPrice`:** Ponieważ wzór na `markPrice` na głównych giełdach Perp jest deterministyczną funkcją indeksu Spot oraz wykładniczej średniej bazy BBO ($\text{Mark}(t) = \text{Median}(P_{\text{Index}} + \text{EMA}\sb{\text{basis}}, B_1, A_1){}$), rekonstruujemy $\widehat{P}\sb{\text{mark}}(t)$ w rozdzielczości $< 1\text{ ms}$ bezpośrednio z naszych strumieni `bookTicker` Spot i Perp. Oficjalny pakiet `markPrice` ($1\text{--}3\text{ s}$) służy wyłącznie jako pomiar kalibrujący dryf wagi indeksowej. Daje to **wyprzedzenie rzędu $800\text{--}2500\text{ ms}$** w detekcji pętli *Mark–Last Dislocation* (Zjawisko #20).
* **Filtr Tobit-Hawkesa dla dławionego `forceOrder`:** Publiczne strumienie likwidacji często stosują dławienie (np. maksymalnie 1 komunikat na sekundę na instrument). Modelujemy rzeczywistą intensywność kaskady likwidacji $\lambda_{\text{liq}}(t)$ jako ukryty samowzbudny proces Coxa-Hawkesa napędzany dyslokacją $\lvert P_{\text{last}}(t) - \widehat{P}\sb{\text{mark}}(t) \rvert$ oraz sygnaturą sweepów. Zaobserwowany pakiet `forceOrder` wchodzi do funkcji wiarygodności jako **cenzurowany dowód dolnego ograniczenia** ($\Delta V_{\text{liq}} \ge q_{\text{forceOrder}}$), podczas gdy brak pakietu wewnątrz okna martwego $\Delta_{\text{throttle}}$ **nie obniża** prawdopodobieństwa trwającej kaskady (eliminacja błędu „fałszywej ciszy”).
* **Potencjał Nawisu Hedgingowego `Block Trades`:** Opóźniony print transakcji blokowej $(q_{\text{block}}, \Delta_{\text{delta}})$ nie jest wrzucany naiwnie do bieżącej delty — filtr sprawdza na buforze historycznym $[t - \tau_{\text{report}}, t]$, jaka część delty $\Delta_{\text{delta}}$ została już zhedgowana na publicznym arkuszu L2 przed publikacją printu, wstrzykując do stanu wyłącznie **niezhedgowany residuum nawisu** $\Delta_{\text{overhang}}(t)$.

---

## FILAR 2: Higiena Czasowa Multi-Venue i Dynamiczne Mapowanie Bazy na cTradera (*Basis Alignment*)

### 2.1. Podwójny Zegar i Wypukła Obwiednia Dolna Dryfu Zegarowego (*Convex Lower-Hull Clock Sync*)

Każde zdarzenie $e$ z giełdy $v$ niesie znacznik silnika $t_v^{\text{ex}}(e)$, lokalny czas odbioru $t^{\text{loc}}(e)$ oraz identyfikator sekwencyjny $u_v(e)$. Ponieważ różnica $d_v(e) = t^{\text{loc}}(e) - t_v^{\text{ex}}(e) = \Delta c_v(t) + \ell_v(e)$ jest sumą powolnego dryfu zegara $\Delta c_v(t)$ oraz ściśle dodatniego, silnie prawoskośnego opóźnienia transmisji/kolejkowania $\ell_v(e) \ge \ell_v^{\min}$:

> [!TIP]
> **Zakaz uśredniania czasu opóźnień do synchronizacji zegarów:** Zwykła średnia krocząca z $(t^{\text{loc}} - t_v^{\text{ex}})$ ulega zatruciu podczas kaskady na jednej z giełd, myląc zator kolejki z przesunięciem zegara. Zamiast tego estymujemy przesunięcie zegara $\widehat{\Delta c}\sb{v}(t)$ za pomocą **Dolnej Obwiedni Wypukłej (*Piecewise-Linear Lower Convex Hull* / filtru kwantyla $q_{0.005}$)** na oknie $60\text{ s}$. Daje to fizycznie czysty rozdział na wspólny czas kanoniczny $t_{\text{canon}}(e) = t_v^{\text{ex}}(e) + \widehat{\Delta c}\sb{v}(t) - \ell_v^{\min}$ oraz chwilowe przeciążenie silnika $\hat{\ell}\sb{v}(e)$.

---

### 2.2. Obsługa Out-of-Order i Trójwarstwowa Ochrona przed „Ścianami-Widmami” (*Ghost Walls*)

**Geneza „Ściany-Widma”:** Duże zlecenie limit (np. $200\text{ BTC}$ na $100\thinspace000\text{ USD}$) trafia do książki w pakiecie $u=500$. W szczycie zmienności ginie lub spóźnia się mikro-paczka $u \in [501, 503]$, w której ściana została **anulowana**. Kolejne diffy ($u \ge 504$) przesyłają zmiany tylko na innych poziomach — na poziomie $100\thinspace000\text{ USD}$ nic się już nie dzieje, więc lokalna replika L2 zamraża tam nieistniejący mur $200\text{ BTC}$ na wiele minut.

Aby wyeliminować ściany-widma bez zatrzymywania szybkiej ścieżki sub-milisekundowej, wprowadzamy architekturę **Optymistycznej Ścieżki Szybkiej z Pierścieniem Retrodikcji i Kwarantanną Epistemiczną**:

1. **Bufor Pierścieniowy OOSM ($W_{\text{ring}} = 250\text{ ms}$) z Szybkim Przewijaniem (*Micro-Rollback & Replay*):**
   Zdarzenia w kolejności są przetwarzane natychmiast ($< 0.1\text{ ms}$). Jeśli nadejdzie spóźniony pakiet out-of-order z $t_{\text{canon}}(e^{\ast}) < t_{\text{head}}$ (np. `trade` z wolniejszej giełdy do kompasu *Lead-Lag* z Wątku 4), silnik cofa wskaźnik w lekkim buforze przyrostów stanu do $t_{\text{canon}}(e^{\ast})$ i w kilkanaście mikrosekund przelicza trajektorię naprzód.
2. **Stan `QUARANTINED` i zanik epistemiczny (*Quarantine-and-Fade*) przy mikroluce sekwencyjnej ($U_{\text{next}} > u_{\text{prev}} + 1$):**
   W ułamku milisekundy po wykryciu luki na giełdzie $v$:
   * **nie zamrażamy** starego wolumenu z pełną wagą (co tworzy ścianę-widmo) ani **nie zerujemy go skokowo** (co wyzwoliłoby fałszywy alarm *Phantom Pull* / *Flipping* w Wątku 1!),
   * wszystkie niedotknięte nowym diffem poziomy na giełdzie $v$ przechodzą w stan `QUARANTINED`: ich waga wiarygodności epistemicznej maleje wykładniczo $w_{\text{epist}}(p, t) = e^{-\gamma_{\text{gap}}(t - t_{\text{gap}})}$, a **wyzwalacze pochodnych zdarzeń anulowania (Spoof / Pull) dla tej giełdy zostają zamaskowane** aż do nałożenia kontrolnego snapshotu i domknięcia ciągłości numerów $u$.
3. **Twardy Niezmiennik Przekroczenia Ceny (*Price-Cross Sweep Invariant*) + Audyt Martwej Kolejki:**
   Niezależnie od statusu `depth` (nawet przy cichym zgubieniu wiadomości wewnątrz samej giełdy bez luki w numeracji `u`!), obowiązuje aksjomat:
   * jeśli `bookTicker` zgłasza najlepszy Bid $B_1(t) < p$ lub `trade` dochodzi do skutku po cenie $p_{\text{trade}} < p$, wszelki widniejący w lokalnej pamięci nawis Bid na poziomach powyżej $\min(B_1, p_{\text{trade}})$ jest fizycznie niemożliwy i podlega **natychmiastowej anihilacji** ($\widehat{Q}\sb{\text{Bid}}(p' > B_1) \leftarrow 0$),
   * jeśli ściana w odległości $\le 2$ ticków od BBO wykazuje zerową wariancję mikro-kolejki przez czas przekraczający kwantyl $0.999$ rozkładu życia w bieżącym reżimie temperatury MM, podczas gdy inne giełdy handlują już po drugiej stronie jej zmapowanej ceny, indeks podejrzenia widma $G_{\text{ghost}}(p, t) \to 1$ wygasza jej udział w $P_{\text{real}}(p)$.

---

### 2.3. Dynamiczna Kompensacja Nieliniowego Jittera `trade` vs `depth` Podczas Kaskad

> [!WARNING]
> **Krytyczna patologia silników giełdowych w kaskadzie:** Na większości giełd krypto strumienie `trade`, `bookTicker` oraz zagregowany `depth` wychodzą z **osobnych kolejek serializacji**. W spokojnym rynku rozjazd $\Delta \tau_{\text{depth}-\text{trade}}$ wynosi $5\text{--}20\text{ ms}$. Podczas kaskady likwidacji ($> 20\thinspace000$ zdarzeń/s) lekkie pakiety `trade` docierają w $10\text{ ms}$, natomiast ciężki potok `depth` dławi się nieliniowo, opóźniając się o **$150\text{--}800\text{ ms}$**! Naiwne zestawienie obu strumieni powoduje, że system widzi tysiące BTC przehandlowanych na poziomach, gdzie spóźniony `depth` wciąż pokazuje starą książkę — co generuje lawinę fałszywych detekcji „nieskończonych icebergów” i psuje bilans *Cancel vs. Fill*.

Rozwiązujemy ten problem trójstopniowym mechanizmem **Kolejkowej Synchronizacji Kanonicznej**:

```mermaid
sequenceDiagram
    participant ME as "Silnik Matchujacy Gieldy"
    participant Fast as "Potok Szybki (trade / bookTicker)"
    participant Slow as "Potok Ciezki (depth L2)"
    participant Ledger as "Pending Execution Ledger & Filtr Jittera"

    ME->>Fast: "t=0ms: Sweep zjada poziom B1 (15 BTC)"
    ME->>Slow: "t=0ms: Zmiana Q(B1)=0 trafia do zatloczonej kolejki L2"
    Fast->>Ledger: "t=9ms: Odbior trade + bookTicker (B1 -> B2)"
    Note over Ledger: "1. Odjecie 15 BTC z Shadow Book + zapis w Pending Ledger + poszerzenie okna tolerancji"
    Slow->>Ledger: "t=240ms: Odbior spoznionego depth Q(B1)=0"
    Note over Ledger: "2. Parowanie Landmark Triplet (lag=231ms) + rozliczenie wpisu bez podwojnego odjecia"
```

1. **Kotwice Trójkowe (*BBO-Sweep Landmark Triplets*):** Ilekroć agresywny sweep całkowicie czyści poziom najlepszego Bidu lub Aska $B_1 \to B_2$, to samo zdarzenie atomowe w silniku giełdy generuje trzy obserwowalne punkty kontrolne: ostatni `trade` na $B_1$ ($t_{\text{trade}}^{\ast}$), przeskok `bookTicker` ($t_{\text{BBO}}^{\ast}$) oraz wyzerowanie poziomu $Q(B_1)=0$ w `depth` ($t_{\text{depth}}^{\ast}$). Różnica $\ell_{\text{obs}}^{\ast} = t_{\text{depth}}^{\ast} - t_{\text{trade}}^{\ast}$ daje **bezpośredni, wolny od założeń pomiar chwilowego rozjazdu potoków**.
2. **Nieliniowy Estymator Przeciążenia Kolejki ($M/G/1$ Congestion Tracker):** Pomiędzy punktami kontrolnymi śledzimy rozjazd $\hat{\ell}\sb{\text{depth}-\text{trade}}(t)$ równaniem stanu napędzanym chwilową intensywnością wiadomości $\lambda_{\text{msg}}(t)$ powyżej przepustowości serializatora $\mu_{\text{cap}}$:

   $$d\hat{\ell}(t) = -\beta\big(\hat{\ell}(t) - \ell_0\big)dt + \eta \cdot \max\big(0,\thinspace \lambda_{\text{msg}}(t) - \mu_{\text{cap}}\big)^\gamma dt + K_L\big(\ell_{\text{obs}}^{\ast} - \hat{\ell}(t^-)\big)dN_{\text{landmark}}(t)$$

3. **Rejestr Egzekucji Oczekujących (*Pending Execution Ledger*) i Adaptacyjne Bramkowanie Tolerancji:**
   Każdy `trade` $(p_k, q_k)$ natychmiast odejmuje płynność z naszego *Shadow Booka*, ale trafia do rejestru $\mathcal{L}\sb{\text{pend}}(p_k)$ ze znacznikiem czasu silnika. Gdy po $\hat{\ell}(t)$ milisekundach nadchodzi opóźniony `depth`, zaksięgowane już w $\mathcal{L}\sb{\text{pend}}$ egzekucje nie są odejmowane podwójnie, a okna koincydencji czasowej w detektorach *Cancel vs. Fill* (W1) i *Iceberg Refill* (W2) rozszerzają się proporcjonalnie do $\hat{\ell}(t) + 2\sqrt{P_\ell(t)}$.

---

### 2.4. Dynamiczne Mapowanie Poziomów Multi-Venue na Siatkę cTradera (**Filtr LLD-BKF**)

#### Dlaczego naiwny offset $B_v(t) = P_{\text{cT}}(t) - P_v(t)$ zawodzi?
1. **Błąd skali na dalekich poziomach (Multiplikatywność vs Addytywność):** Jeśli kurs `USDT/USD` wynosi $0.9990$ ($-10\text{ bps}$), a baza `Perp` wynosi $+15\text{ bps}$, to przy BTC po $100\thinspace000\text{ USD}$ różnica netto $+5\text{ bps}$ daje $50\text{ USD}$, ale na bliźnie lub ścianie oddalonej o $5\thinspace000\text{ USD}$ błąd czysto addytywnego przesunięcia sięga już kilku–kilkunastu dolarów (a podczas stresu na pegu lub bazie $> 50\text{ bps}$ błąd przekracza $25\text{--}40\text{ USD}$!).
2. **„Pływanie ścian” wywołane opóźnieniem mostka brokera (*Lead–Lag Jitter Contamination*):** Załóżmy, że na Binance Perp stoi nieruchoma ściana na $100\thinspace100.00\text{ USDT}$, a strukturalna baza względem cTradera wynosi $-35.50\text{ USD}$ (ściana powinna spoczywać na wykresie cTradera dokładnie na **`$100 064.50`**). W chwili $t$ Binance wykonuje impuls $+80\text{ USD}$ w $15\text{ ms}$, natomiast dostawca płynności (LP) brokera cTradera reaguje z opóźnieniem mostka CFD $\tau_{\text{cT}} \approx 120\text{ ms}$. Przez te $120\text{ ms}$ chwilowa różnica $P_{\text{cT}}(t) - P_{\text{Binance}}(t)$ skacze o $-80\text{ USD}$! Każdy zwykły filtr EMA/Kalmana liczony na równoczesnych cenach wchłonie część tego skoku do estymaty bazy, powodując **fałszywe drganie wszystkich zakotwiczonych ścian i blizn na wykresie cTradera** podczas każdego szybkiego ruchu!
3. **Asymetryczny narzut spreadu brokera (*LP Skewed Markup*):** Podczas wybicia broker CFD potrafi rozszerzyć jednostronnie tylko Ask o $+12\text{ USD}$, nie ruszając Bidu — naiwny środek $(B_{\text{cT}} + A_{\text{cT}})/2$ przesuwa się sztucznie o $+6\text{ USD}$.

#### Architektura Filtru Kalmana Bazy Odseparowanego od Lead–Lagu (*Lead-Lag-Decoupled Structural Basis Kalman Filter — LLD-BKF*)

Operator projekcji dowolnego poziomu cenowego $p_v$ z giełdy źródłowej $v$ na ciągłą oś ceny cTradera ma postać multiplikatywno-addytywną:

$$
\mathcal{M}\sb{v \to \text{cT}}(p_v, t) = p_v \cdot \underbrace{S_{\text{FX}, v}(t)}\sb{\text{peg waluty kwotowanej }\to\text{ USD}} \cdot \underbrace{\exp\big(-b_v^{\text{carry}}(t)\big)}\sb{\text{baza terminowa Perp/Fut }\to\text{ Spot}} + \underbrace{\Delta_{\text{LP}}(t)}\sb{\text{strukturalny offset mid brokera cTrader}}
$$

Aby wyestymować wektor stanu bazy $\boldsymbol{\beta}\sb{v}(t) = \big[\ln S_{\text{FX}, v}(t),\thickspace b_v^{\text{carry}}(t),\thickspace \Delta_{\text{LP}}(t)\big]^\top$ z dokładnością sub-dolarową ($< 0.15\text{--}0.30\text{ USD}$) i całkowitą odpornością na skoki Lead-Lag:

1. **Kompensacja Opóźnienia Mostka LP przed Pomiarem Bazy:**
   Estymujemy online opóźnienie mostka cTradera $\hat{\tau}\sb{\text{cT}}(t) \in [0, 500\text{ ms}]$ metodą maksymalizacji kowariancji asynchronicznej Hayashi-Yoshidy pomiędzy koszykiem głównych giełd a tickami cTradera. Pomiar bazy porównuje bieżący środek cTradera z **opóźnionym o czas mostka stanem giełdy źródłowej**:

   $$y_{\text{basis}, v}(t) = \ln P_{\text{cT}}^{\text{unskew-mid}}(t) - \ln P_v^{\text{mid}}\big(t - \hat{\tau}\sb{\text{cT}}(t)\big)$$

   Dzięki temu impulsy wyprzedzające giełdy $v$ znoszą się w równaniu pomiarowym — **ściany na wykresie cTradera stoją niewzruszenie na właściwym poziomie dolara, podczas gdy świeca cTradera dogania impuls!**
2. **Bramkowanie Szumu Pomiarowego Prędkością Kinematyczną i Dylatacją Spreadu Brokera:**
   Wariancja szumu obserwacji $R_v(t)$ w filtrze Kalmana bazy rośnie kwadratowo wraz z prędkością ceny $\lvert v_P(t) \rvert$ (z Wątku 3) oraz rozszerzeniem spreadu cTradera $s_{\text{cT}}(t)$ ponad normę $s_{\text{cT}}^{\min}$:

   $$R_v(t) = R_0 \cdot \left[1 + \kappa_v \left(\frac{\lvert v_P(t) \rvert}{\sigma_v}\right)^2 + \kappa_s \left(\frac{\max(0,\thinspace s_{\text{cT}}(t) - s_{\text{cT}}^{\min})}{s_{\text{cT}}^{\min}}\right)^2\right]$$

   W trakcie gwałtownego wybicia lub rozszerzenia spreadu przez brokera wzmocnienie Kalmana dla bazy $\mathbf{K}\sb{\text{basis}}(t) \to 0$ (filtr płynie gładko na modelu *carry* i kursie live `USDT/USD`), a w mikro-oknach równowagi krystalicznej otwiera się i dociąga kalibrację do ułamka dolara.
3. **Konserwatywny Transport Jądrowy na Siatkę Bucketów cTradera (Brak migotania krawędziowego):**
   Zmapowana masa $M_v(p_v)$ z wariancją niepewności mapowania $\sigma_{\mathcal{M}, v}^2(t)$ nie jest zaokrąglana schodkowo `round()` do pojedynczego ticka (co przy dryfie bazy o $0.01\text{ USD}$ powodowałoby przeskakiwanie ściany między sąsiednimi wierszami siatki), lecz rzutowana przez zachowujące masę całkowitą jądro Gaussa-B-splajnu:

   $$M_{\text{cT}}(B_j, t) = \sum_{v} \sum_{p_v} M_v(p_v, t) \int_{B_j^{\text{low}}}^{B_j^{\text{high}}} \mathcal{K}\sb{\sigma_{\mathcal{M}, v}}\big(u - \mathcal{M}\sb{v \to \text{cT}}(p_v, t)\big)\thinspace du$$

4. **Podwójna Geometria Blizn Historycznych (*Origin Candle Anchor* vs *Active Strike Projection*):**
   * Jeżeli Blizna powstała $12\text{ h}$ temu na świecy cTradera po cenie $P_{\text{cT}}(t_0)$, jej **kotwica historyczna** na lewej części wykresu zawsze pozostaje przypięta do knota oryginalnej świecy $P_{\text{cT}}(t_0)$.
   * Jednak jej **aktywna strefa reakcji dzisiaj** ($t_{\text{now}}$) zależy od tego, *gdzie* uwięziony jest kapitał: jeśli bliznę utworzył klaster uwięzionego OI na `BTCUSDT Perp` na okrągłym poziomie $100\thinspace000\text{ USDT}$, a przez $12\text{ h}$ baza Perp–Spot schłodziła się o $-65\text{ USD}$, to dzisiaj ci uwięzieni gracze bronią/zamykają pozycje przy aktualnej projekcji $\mathcal{M}\sb{\text{Perp} \to \text{cT}}(100\thinspace000,\thinspace t_{\text{now}})$! Każda blizna przechowuje wektor udziałów giełd źródłowych $\lbrace w_v, p_{v,0}\rbrace$ i rzutuje swoją dzisiejszą strefę aktywną poprzez aktualny operator $\sum_v w_v \mathcal{M}\sb{v \to \text{cT}}(p_{v,0}, t_{\text{now}})$, wizualizując delikatną wstęgę dryfu bazy między przeszłym knotem a dzisiejszym punktem zapalnym.

---

## FILAR 3: Laboratorium Falsyfikacji i Ewolucji Hybryd (*Quant Validation & Hybrid Synthesis Framework*)

### 3.1. Fundamenty Ochrony przed Przeuczeniem i „Pułapką Ładnego Wyglądu Wstecz”

Wizualna ocena na historycznym wykresie jest bezwartościowa poznawczo — przy setkach poziomów L2 ludzki mózg ulega błędom konfirmacji, zapamiętując $3$ spektakularne odbicia od kolorowej strefy i ignorując $17$ przypadków, w których identyczna strefa została przebita bez oporu. Wprowadzamy **cztery nienaruszalne prawa protokołu badawczego**:

1. **Silnik Odtwarzania w Czasie Dostępności Przyczynowej ($t_{\text{avail}}$ Replay):**
   Żaden test historyczny nie może używać `exchange_ts` jako chwili dostępności decyzji! Dla każdego archiwalnego strumienia rekonstruujemy czas dostępności $t_{\text{avail}}(e) = t_{\text{canon}}(e) + \ell_{\text{sim}}(e)$, gdzie dla danych archiwalnych nieposiadających nagranych lokalnych czasów odbioru wstrzykujemy syntetyczne opóźnienie losowane z naszego empirycznego modelu kolejkowego $M/G/1$ (Filar 2.3).
2. **Próbkowanie Zdarzeniowe (*Endogenous Event Sampling*) zamiast stałej siatki czasowej:**
   Nie próbkujemy danych co $100\text{ ms}$ (co tworzy tysiące niemal identycznych, nakładających się obserwacji i sztucznie pompuje statystyki $t$-Studenta). Jednostką testową jest **dyskretny Epizod Mikrostrukturalny**: (i) *Epizod Kontaktu* (wejście ceny w pas odległości zmiennościowej $\lvert P(t) - p^{\ast} \rvert \le \delta_\sigma$), (ii) *Epizod Impulsu CUSUM*, lub (iii) *Epizod Alarmu Detektora*.
3. **Walidacja Krzyżowa CPCV z Purgingiem i Embargiem Pamięci Blizn (*Scar-Aware Purged & Embargoed CV*):**
   Stosujemy *Combinatorial Purged Cross-Validation* ze stratyfikacją po tensorze Reżimu $\mathcal{R}$ (każde narzędzie ma osobny raport wyników w reżimie konsolidacji, trendu Spot, kaskady lewarowanej i cienkiej płynności). Po każdym bloku testowym nakładamy **Embargo Pamięciowe** $\Delta_{\text{embargo}} \ge 3 \cdot \tau_{1/2}^{\text{scar}}$ (np. $12\text{--}24\text{ h}$), aby stan długotrwałych Blizn z Wątku 5 nie przenosił informacji między zbiorami.
4. **Strukturalne Modele Zerowe Placebo ($H_0$) i Kontrola Wielokrotnego Testowania:**
   * *Lustrzane / Przesunięte Placebo Przestrzenne (*$H_0^{\text{spatial}}$*)*: Każdą wykrytą ścianę, bliznę lub strefę ciemnej masy w odległości $\Delta p = p^{\ast} - P(t_0)$ porównujemy w tej samej sekundzie $t_0$ z **poziomem-placebo** umieszczonym w identycznej odległości znormalizowanej zmiennością (lub z losową permutacją poziomów z innych dni o tej samej odległości $\lvert \Delta p \rvert / \sigma$). Eliminuje to złudzenie wynikające z samego faktu, że bliskie poziomy są często dotykane, a losowy ruch Browna odbija się na każdym progu z określonym prawdopodobieństwem bazowym!
   * *Kryterium Płaskowyżu Parametrycznego + Deflated Skill*: Kandydat odpada, jeśli jego przewaga istnieje tylko w wąskim piku parametrów $\boldsymbol{\theta}^{\ast}$. Wymagamy stabilnego płaskowyżu (spadek metryki $`< 15\%`$ przy perturbacji każdego hiperparametru o $`\pm 20\%`$) oraz istotności po korekcie *Hansen’s Superior Predictive Ability (SPA)* z bootstrapem blokowym.

---

### 3.2. Dedykowane Baterie Testów dla 3 Klas Narzędzi (a, b, c)

#### (a) Twarde Testy Filtrów Prawdziwej Płynności ($P_{\text{real}}(p)$, Sticky Book, Proximity Survival — Wątek 1)
* **Test 1 — Monotoniczność Współczynnika Realnej Absorpcji na Zbliżeniu (*Pre-Contact Fill-to-Displayed Ratio — FDR*):**
  Zamrażamy predykcję $P_{\text{real}}(p, t_{d_0})$ w momencie, gdy cena znajduje się jeszcze w bezpiecznej odległości $d_0 = 8\text{--}12$ ticków od ściany. Następnie dla epizodów, w których cena faktycznie dociera do poziomu $p$, mierzymy zrealizowany ułamek wypełnienia:

  $$\text{FDR}(p) = \frac{V_{\text{traded}}(p; \text{epizod kontaktu})}{Q_{\text{displayed}}(p, t_{d_0})}$$

  *Warunek zaliczenia:* Ścisła monotoniczność mediany i średniej $\text{FDR}$ względem decyli $P_{\text{real}}$ (Decyl 10 musi wykazywać $\ge 3\times$ wyższą realną absorpcję kapitału niż Decyl 1) oraz ujemna korelacja z prawdopodobieństwem przedkontaktowej ucieczki (*pre-touch cancel hazard*).
* **Test 2 — Przyrostowa Predykcja Lokalnej Oporności Cenowej ($\Delta R^2$ / Rank IC Kosztu Przejścia):**
  Mierzymy rzeczywisty agresywny wolumen potrzebny do przepchnięcia ceny przez pas $[p - \delta, p + \delta]$: $\kappa_{\text{real}}(p) = V_{\text{agg}} / (2\delta)$. Oczyszczona masa $\widehat{M}\sb{\text{sticky}}(p)$ wyznaczona *przed* wejściem w pas musi istotnie statystycznie ($p_{\text{SPA}} < 0.001$) pobijać surową głębokość L2 $Q_{\text{raw}}(p)$ w predykcji $\kappa_{\text{real}}(p)$, ze szczególnym naciskiem na górny kwartyl temperatury/migotania książki.
* **Test 3 — Soczewka Prawdy L3 (*Blind L2-to-L3 Reconstruction Benchmark*):**
  Na giełdach z pełnym historycznym strumieniem L3 MBO (Coinbase / Bitstamp / Kraken) ukrywamy przed algorytmem identyfikatory `order_id` (podając mu wyłącznie zagregowane L2 + `trade`), po czym mierzymy dystans Wassersteina $W_1$ pomiędzy zrekonstruowanym „Syntetycznym L3” a prawdziwym rozkładem wieku i pozycji FIFO zleceń.

#### (b) Twarde Testy Detektorów Ukrytej Masy, Wielorybów i Spoofingu (Wątki 1 i 2)

> [!NOTE]
> **Jak falsyfikować zjawiska nieobserwowalne bezpośrednio na L2?** Na giełdach dających wyłącznie L2 nie istnieje kolumna `is_iceberg = 1` ani `is_spoof = 1`. Zamiast subiektywnego oznaczania ręcznego („na oko”), stosujemy **4 Wyrocznie Pośrednie (*Forensic Microstructure Oracles*)**, które wymuszają na detektorze predykcję mierzalnych konsekwencji fizycznych **po chwili detekcji $t_0$**.

1. **Wyrocznia Przyszłej Nadwyżki Absorpcji (*Forward Excess Absorption Oracle* dla Icebergów i Ciemnej Masy):**
   Detektor nie może jedynie opisywać przeszłości (że przed chwilą przehandlowano więcej niż było widać). W chwili $t_0$ wyzwolenia sygnału o szacowanej pozostałej rezerwie ukrytej $\widehat{R}\sb{\text{rem}}(p, t_0)$, mierzymy **wyłącznie przyszłą** nadwyżkę obrotu ponad widoczny w $t_0$ arkusz:

   $$V_{\text{excess}}^+(p; t_0) = \max\Big(0,\thickspace V_{\text{traded}}(p;\thinspace t_0 \to t_{\text{leave}}) - Q_{\text{visible}}(p, t_0)\Big)$$

   Detektor zdaje test tylko wtedy, gdy wyzwala alarm **na wczesnym etapie życia iceberga** (wysoka korelacja rangowa między $\widehat{R}\sb{\text{rem}}(p, t_0)$ a przyszłym $V_{\text{excess}}^+(p; t_0){}$). Detektor reagujący dopiero po wydrenowaniu $`95\%`$ rezerwy zostaje odrzucony jako spóźniony opis historyczny.
2. **Wyrocznia Kontrfaktycznej Egzogeniczności (*Index-Conditioned Pull & Reversal Oracle* dla Spoofingu i Flippingu):**
   Aby udowodnić, że wykryty *Deceptive Spoofing* różni się od normalnego wycofania kwotowań przez Market Makera:
   * warunkujemy próbę na momentach, w których zewnętrzny indeks Spot / inne giełdy **nie wykazują ruchu niekorzystnego** dla ściany,
   * weryfikujemy dwa twarde skutki po sygnale: (i) asymetryczny drenaż płynności po przeciwnej stronie spreadu w trakcie życia nawisu oraz jednostronne wyparowanie ściany przed kontaktem, a także (ii) ujemny dryf kierunkowy po wycofaniu (cena łamie opuszczoną strefę znacznie częściej niż po zwykłym anulowaniu o tej samej wielkości BTC). Dla *Vacuum-Assisted Ignition (Flipping)* mierzymy precyzję (Precision@k) wystąpienia agresywnego sweepu w otwartą próżnię w oknie $\le 50\text{ ms}$ od wycofania.
3. **Wyrocznia Kontynuacji Programu Instytucjonalnego (*Out-of-Sample Flow Persistence* dla TWAP/VWAP/POV):**
   Gdy detektor DNA Wielorybów zgłasza w chwili $t_0$ aktywny program kupna o tempie $X\text{ USD/min}$, testujemy na oknie przyszłym $[t_0, t_0 + 5\text{ min}]$ trwałość znaku agresywnego CVD, regularność widmową/kwantową paczek oraz redukcję wariancji błędu predykcji przyszłego przepływu netto względem zwykłego autoregresyjnego modelu obrotu (odróżnienie algorytmu egzekucyjnego od jednorazowego impulsu FOMO).
4. **Syntetyczne Wstrzykiwanie Zleceń na Prawdziwą Taśmę L3 (*Controlled L3 Replay Injection*):**
   Wstrzykujemy sparametryzowane algorytmy API Iceberg (z losowym jitterem czasu $\Delta t \sim \text{Gamma}$ i rozmiaru) oraz programy POV/TWAP w historyczny strumień L3, wyznaczając dokładne krzywe ROC: **Opóźnienie Detekcji (% zrealizowanego zlecenia matki)** vs **False Discovery Rate (FDR)**.

#### (c) Twarde Testy Kalibracji Pól Prawdopodobieństwa ($P_{\text{reach}}$, $P_{\text{bounce/break/pin}}$, $P_{\text{exhaustion}}$ — Wątek 6)

Dla tradera patrzącego na liczby prawdopodobieństwa w cTraderze sama korelacja nie wystarczy — $`P = 75\%`$ musi oznaczać zrealizowaną częstość $`75\% \pm 3\%`$, ale jednocześnie rozkład nie może być „rozmytym bezpiecznym środkiem”. Stosujemy **Ściśle Właściwe Reguły Punktacji (*Strictly Proper Scoring Rules*)** z dekompozycją Murphy’ego dla Brier Score (oraz analogicznie dla Log-Loss):

$$
\text{BS} = \underbrace{\frac{1}{N}\sum_{k=1}^K n_k (\bar{p}\sb{k} - \bar{o}\sb{k})^2}\sb{\text{REL: Błąd Kalibracji } (\text{cel } \to 0)} - \underbrace{\frac{1}{N}\sum_{k=1}^K n_k (\bar{o}\sb{k} - \bar{o})^2}\sb{\text{RES: Rozdzielczość / Ostrość } (\text{cel } \to \max)} + \underbrace{\bar{o}(1 - \bar{o})}\sb{\text{UNC: Niepewność bazowa}}
$$

| Pole prawdopodobieństwa (Wątek 6) | Obiektywna definicja etykiety $Y$ (*Ground Truth*) | Wymagany Benchmark Bazowy ($H_0$) | Metryka i próg akceptacji |
| :--- | :--- | :--- | :--- |
| **$P_{\text{reach}}(p, \tau)$** | Wskaźnik pierwszego przejścia $\mathbb{I}(\exists s \in [t, t+\tau]: P(s) \text{ dotyka } p)$ na siatce horyzontów $\tau \in \lbrace15\text{s}, 1\text{m}, 5\text{m}\rbrace$ | Symetryczna dyfuzja Browna ze zmiennością lokalną GARCH/bipower: $2\Phi\big(-\lvert p - P(t) \rvert / (\sigma_{\text{loc}}\sqrt{\tau})\big)$ | $\text{ECE} < 0.03$ w każdym reżimie oraz dodatni **Asymmetric Brier Skill Score** ($\text{BSS} > 0.05$) w parach równoodległych $\pm \Delta P$ |
| **$P_{\text{bounce}}$ / $P_{\text{break}}$ / $P_{\text{pin}}$** | Trójstanowa bariera zmiennościowa po wejściu w strefę kontaktu $\lvert P - p^{\ast} \rvert \le \epsilon \sigma_\tau$: wybicie o $+\theta_{\text{brk}}\sigma_\tau$ (`BREAK`), odbicie o $-\theta_{\text{bnc}}\sigma_\tau$ (`BOUNCE`) lub pozostanie w kanale na koniec $\tau_c$ (`PIN`) | Rozkład a priori częstości klas uwarunkowany wyłącznie samym Reżimem $\mathcal{R}$ i surowym rozmiarem L2 | **Multiclass Log-Loss Skill $> 0$** + test **Prędkości Informacyjnej na Kontakcie** (istotny spadek entropii Shannona w pierwszych $100\text{--}500\text{ ms}$ uderzenia przed opuszczeniem strefy) |
| **$P_{\text{exhaustion}}(p, t)$** | Ciągła cena rzeczywistego ekstremum trwającej fali $P_{\text{ext}}^{\ast}$ przed strukturalnym odwróceniem o $\Delta_{\text{rev}}\sigma_\tau$ (wyzwalacz fali: przyczynowy filtr CUSUM) | Rozkład wykładniczy / Weibulla zasięgu fali skalowany wyłącznie historycznym ATR / zmiennością zrealizowaną | **CRPS (*Continuous Ranked Probability Score*) Skill $> 0$** + test jednorodności histogramu **PIT** ($u_i = F_{\text{exh}}(P_{\text{ext},i}^{\ast}) \sim U(0,1)$, wykrywający przedwczesne vs spóźnione łapanie szczytów/dołków) |

---

### 3.3. Krzywa Użyteczności Czasowej dla Człowieka ($\mathcal{S}(\Delta t_{\text{delay}})$: Podział na Klasę A i Klasę B)

System „Rentgen Vision” wspiera **człowieka na platformie cTrader** (łączny czas percepcji wzrokowej, oceny kontekstu i kliknięcia wynosi $\tau_{\text{human}} \approx 0.5\text{--}3.0\text{ s}$). Dlatego w Laboratorium Walidacji dla każdego narzędzia wykreślamy **Profil Zaniku Przewagi w Funkcji Opóźnienia Reakcji** $\mathcal{S}(\Delta t_{\text{delay}})$ dla $\Delta t_{\text{delay}} \in \lbrace0\text{ ms}, 100\text{ ms}, 500\text{ ms}, 2\text{ s}, 5\text{ s}, 15\text{ s}, 60\text{ s}\rbrace$:

* **Narzędzia Klasy A (*Human-Actionable Overlays & Alerts* — półokres zaniku przewagi $\tau_{1/2}^{\text{alpha}} \ge 3\text{--}5\text{ s}$):** np. drenaż rezerwy dużego Iceberga, aktywny program TWAP wieloryba, wrzenie książki przed wybiciem (*Pre-Breakout Boil*), bariera Gammy, polaryzacja Blizny, strefa wyczerpania fali $P_{\text{exhaustion}}$. Tylko one uzyskują prawo bezpośredniej ekspozycji na wykresie i w HUD (Wątek 8).
* **Narzędzia Klasy B (*Sub-Second Internal Primitives* — $\tau_{1/2}^{\text{alpha}} < 300\text{ ms}$):** np. pojedynczy mikro-impuls `bookTicker` lub pojedynczy pakiet *Ping-then-Pounce*. **Zakaz bezpośredniego wyświetlania ich człowiekowi** (tworzą wyłącznie nieakcyjny szum poznawczy); pracują one pod maską w silniku $1000\text{ Hz}$ jako składniki całkujące, które karmią hybrydy Klasy A oraz bayesowską aktualizację kontaktu!

---

### 3.4. Systematyczna Ewolucja Hybryd Wyższego Rzędu (*Glass-Box Compositional Hybrids*)

Odrzucamy wrzucanie $80$ surowych cech z Wątków 1–5 do nieprzejrzystego modelu black-box (np. głębokiego lasu gradientowego), który przeucza się do lokalnego reżimu i odbiera traderowi zrozumienie *dlaczego* pole świeci. Zamiast tego stosujemy rygorystyczną **Syntezę Kompozycyjną opartą o Dekompozycję Informacji Częściowej (PID — *Partial Information Decomposition*)**.

Dla pary estymatorów $(X_A, X_B)$ z różnych wątków i zmiennej docelowej $Y$ rozkładamy informację wzajemną Williamsa-Beera:

$$
I(X_A, X_B; Y) = \underbrace{\text{Red}(X_A, X_B; Y)}\sb{\text{Redundancja (powielenie)}} + \underbrace{\text{Unq}(X_A; Y) + \text{Unq}(X_B; Y)}\sb{\text{Wkład unikalny}} + \underbrace{\text{Syn}(X_A, X_B; Y)}\sb{\text{Czysta synergia nieliniowa!}}
$$

**Zasada Dopuszczania Hybrydy:** Dwa lub trzy narzędzia łączymy w hybrydę wyższego rzędu wyłącznie wtedy, gdy pochodzą z **ortogonalnych domen fizycznych** (np. Pasywna Książka $\times$ Ciemna Masa $\times$ Paliwo Derywatów $\times$ Blizna/Reżim) oraz wykazują na zbiorze out-of-sample istotną statystycznie **Synergię ($\text{Syn} > 0$)** lub **Efekt Weta Fałszywych Alarmów** (redukcja False Positive Rate o $`\ge 35\%`$ przy zachowaniu $`\ge 80\%`$ czułości).

#### Trzy Kanoniczne Operatory Hybrydowe („Glass-Box” — maksymalnie 3–4 parametry):

1. **Operator I: Bramka Przyczynowego Weta (*Causal Veto / Fuzzy Gate*):**

   $$H_{\text{veto}}(t) = S_{\text{trigger}}(t) \cdot g_{\text{regime}}\big(\mathcal{R}(t)\big) \cdot \prod_{m} \big(1 - V_{\text{mask}, m}(t)\big)$$

   *Przykład:* **Czysty Detektor Ukrytej Akumulacji** = `[Intensywność Iceberga / Poduszki Strefowej (W2)]` $\times$ `[Hamowanie Prędkości Ceny przy Ekstremalnej Delcie (W3)]` $\times$ `[1 − Maska Arbitrażu Bazy Cash & Carry (W4)]` (eliminacja fałszywych sygnałów absorpcji generowanych przez neutralne deltowo boty arbitrażowe!).

2. **Operator II: Fuzja Dowodów w Przestrzeni Log-Szans (*Regularized Bayesian Log-Odds / Product of Experts*):**

   $$\ln \frac{P(Y=1 \mid \mathbf{X}, \mathcal{R})}{P(Y=0 \mid \mathbf{X}, \mathcal{R})} = L_0(\mathcal{R}) + \sum_{k=1}^K w_k(\mathcal{R}) \cdot \text{LLR}\sb{k}(X_k) + \sum_{(i,j) \in \mathcal{E}\sb{\text{PID}}} \gamma_{ij} \cdot \psi(X_i, X_j)$$

   gdzie każdy moduł przekazuje swój skalibrowany jednostkowo logarytm ilorazu wiarygodności $\text{LLR}\sb{k}(X_k)$, a nieliniowe człony krzyżowe $\gamma_{ij}$ są dopuszczane wyłącznie dla par z udowodnionym $\text{Syn}(X_i, X_j; Y) > 0$ i karane regularyzacją $L_1$.

3. **Operator III: Łańcuch Sekwencyjny Cross-Hawkesa (*Temporal Micro-Sequence Automaton*):**
   Wiele najsilniejszych układów na BTC to nie jednoczesny snapshot, lecz **uporządkowana w czasie sekwencja przyczynowa** (Faza 1 wzbudza podatność na Fazę 2 w oknie $\Delta t$, a Faza 2 otwiera wyzwalacz Fazy 3):

   $$\Lambda_{\text{stage } s}(t) = \int_{t - W_s}^t \kappa_{s-1 \to s}(t - u) \thinspace \omega_{s-1}(u)\thinspace dN_{s-1}(u)$$

#### Przykładowe Matryce Kandydatów na Hybrydy Flagowe do Przetestowania w Laboratorium:

| Nazwa Hybrydy | Składniki międzywątkowe (Wątki 1–6) | Typ Operatora | Hipoteza przewagi wyprzedzającej |
| :--- | :--- | :--- | :--- |
| **1. *Apex Trap & Reversal* (Pułapka Likwidacyjna i Odwrócenie)** | `Faza 1:` Przepchnięcie przez próżnię L2 (*Engineered Stop-Run*, W1/W2/W3) w aktywną Bliznę/Klaster Stopów (W4/W5) $\to$ `Faza 2:` Skok dyslokacji *Mark–Last* i wyładowanie cenzurowanych likwidacji (W4) $\to$ `Faza 3:` Wejście *Stepping-Up Iceberga* + przejęcie *Information Share* przez czysty Spot USD (W2/W4) | Operator III (Sekwencja Cross-Hawkesa) $\to$ wzmacnia $P_{\text{exhaustion}}$ i $P_{\text{bounce}}$ | Odróżnia ostateczną kapitulację kończącą falę (wejście kapitału bazowego na płynności z likwidacji) od wtórnej kaskady spadkowej |
| **2. *Hollow Breakout Ignition* (Zapalnik Przełamania Wydmuszki)** | `[Ściana sklasyfikowana jako Hollow Wall Survival po wcześniejszym drenażu (W2)]` + `[Przed-wybiciowe wrzenie książki / skok entropii MM (W3)]` + `[Ucieczka drobnicy Queue Jumping przed ścianą (W1)]` + `[Strefa Negative Gamma 0DTE za ścianą (W4)]` | Operator II (Fuzja Log-Szans) $\to$ pompuje $P_{\text{break}}$ i asymetrię $P_{\text{reach}}$ | Wykrywa nieuchronne pęknięcie pozornie dużego oporu/wsparcia na sekundy przed uderzeniem właściwego sweepu |
| **3. *Fake Rally Exhaustion* (Pusty Rajd Lewarowany pod Mur Spot)** | `[Ruch prowadzony wyłącznie przez Perp USDT przy ujemnym/płaskim CVD Spot USD (W4)]` + `[Dywergencja wysokiej prędkości ceny w próżni przy malejącej częstotliwości paczek (W3)]` + `[Zbliżenie do niewidzialnej poduszki pasywnej na Spocie / Blizny Barierowej (W2/W5)]` | Operator I + II (Bramka z Wetem Arbitrażu) $\to$ zawęża horyzont $P_{\text{exhaustion}}$ | Wczesne ostrzeżenie przed załamaniem „pustego wybicia” na kontraktach bez paliwa na rynku kasowym |

---

### 3.5. Pięciobramkowy Lejek Promocji (*5-Gate Promotion Funnel*) i Monitoring Dryfu Live

Każdy pojedynczy estymator i każda hybryda przechodzą przez pięć sekwencyjnych sit eliminacyjnych przed wdrożeniem do Wątku 8:

```mermaid
flowchart TD
    C["Kandydat: Estymator lub Hybryda (W1 - W6)"] --> G1["Brama 1: Stres-Test Jittera Czasowego (+50ms / +150ms szumu depth)"]
    G1 -->|"Spadek Skill > 35% = Iluzja latencji"| REJ["ODRZUCENIE / PRZEPROJEKTOWANIE"]
    G1 -->|"Odporny"| G2["Brama 2: Test Placebo Przestrzennego H0 i przewaga nad surowym L2 (CPCV)"]
    G2 -->|"Brak istotnosci SPA (p >= 0.005)"| REJ
    G2 -->|"Istotny"| G3["Brama 3: Audyt Rezimowy i Klasyfikacja Czasu Reakcji (Klasa A vs Klasa B)"]
    G3 -->|"Kieruje Klase B pod maske; wyznacza obwiednie rezimu g(R)"| G4["Brama 4: Test Ablacji Hybrydowej (Leave-One-Out PID Lift)"]
    G4 -->|"Skladnik redundantny -> przyciecie brzytwa Ockhama"| G5["Brama 5: Certyfikacja do HUD cTradera + Online Brier/ECE CUSUM Monitor"]
```

* **Brama 1 (Test Odporności na Jitter Kaskadowy):** Wstrzykujemy sztuczny, realistyczny rozjazd opóźnienia `depth` względem `trade` ($+50\text{ ms}$ oraz $+150\text{ ms}$). Jeżeli przewaga narzędzia znika po dodaniu jittera, oznacza to, że algorytm nie odkrywał mikrostruktury, lecz żerował na artefaktach idealnego wyrównania archiwalnych timestampów!
* **Brama 4 (Test Ablacji *Leave-One-Out*):** W każdej hybrydzie $K$-składnikowej usuwamy po kolei każdy składnik $k \in \lbrace1, \dots, K\rbrace$. Jeśli usunięcie składnika $k$ nie pogarsza wyniku CRPS / Log-Loss na zbiorze walidacyjnym w sposób istotny statystycznie, składnik zostaje bezwzględnie odcięty (ochrona przed przerostem złożoności).
* **Brama 5 (Strażnik Degradacji Live — *Page-Hinkley Calibration Drift Monitor*):** Rynek krypto ewoluuje (zmiany struktur prowizyjnych `zero-fee`, nowe algorytmy MM). W działającym systemie lekki proces w tle monitoruje kroczący błąd kalibracji $\text{ECE}\sb{200}$ oraz $\text{BSS}\sb{200}$ na ostatnich $200$ epizodach kontaktu — w razie wykrycia trwałego dryfu statystyką CUSUM automatycznie obniża wagę zdegradowanego modułu i flaguje konieczność rekalibracji w Laboratorium.
