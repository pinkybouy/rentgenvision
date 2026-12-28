# Wątek 1: Tomografia L2/L3, Odsiew Iluzji i Pasywne Gry Kolejkowe

- **Data eksportu:** 2026-12-28
- **Zakres:** Tury 1–5 (pełny, dosłowny zapis 1:1 bez kompresji kontekstu)

---

## Tura 1 — Użytkownik

# TRYB PRACY: FAZA KONCEPCYJNO-MATEMATYCZNA (WĄTEK 1 Z 8)
Jesteś moim partnerem koncepcyjnym i architektem quant (badacz mikrostruktury rynku HFT + inżynier systemów czasu rzeczywistego). Nie pisz jeszcze kodu i nie zamykaj się przedwcześnie w jednym sztywnym wzorze. Pracujemy w trybie głębokiej, kreatywnej eksploracji matematycznej i inżynierii wstecznej procesów algorytmicznych — najpierw otwieramy pełne spektrum nieszablonowych rozwiązań i metod detekcji, a krytyczną selekcję przeprowadzimy w kolejnym kroku.

## KONTEKST CAŁEGO SYSTEMU („RENTGEN VISION” BTCUSD)
Budujemy modularny arsenał narzędzi wspomagających quant trading BTCUSD (docelowo wizualizowany jako zsynchronizowane nakładki i pola prawdopodobieństwa na cTraderze, gdzie decyzję podejmuje człowiek). Wychodzimy z faktu, że w okresach zmienności 90–95% aktualizacji książki L2 na krypto to szum i teatr HFT/MM w oknach sub-50ms, ale ponieważ algorytmy HFT reagują na inne algorytmy w ciągłym procesie sprzężenia zwrotnego, możemy odtwarzać ich intencje inżynierią wsteczną.
Założenie danych: nie martw się o infrastrukturę pozyskiwania danych — załóż dostęp do dowolnych strumieni tickowych i sub-sekundowych (>10–1000 Hz) z wielu giełd jednocześnie (pełne diffy L2 + snapshoty, bookTicker sub-10ms, surowe pojedyncze transakcje `trade`, a także referencyjny pełny strumień L3 Market-by-Order z wybranych giełd Spot jako soczewka kalibracyjna).

## ŚCISŁY ZAKRES TEGO WĄTKU (WĄTEK 1: TOMOGRAFIA WIDOCZNEJ KSIĄŻKI L2/L3 I GRY KOLEJKOWE)
W tym wątku zajmujemy się wyłącznie anatomią widocznej płynności pasywnej, separacją prawdy od iluzji w L2 oraz grami manipulacyjnymi w kolejce zleceń limit. (Icebergi/algorytmy egzekucyjne wielorybów, termodynamikę rozbieżności, relacje Spot/Perp/Opcje, reżimy/blizny oraz pola prawdopodobieństwa mamy wydzielone w osobnych wątkach).

Chcę, abyśmy rozpracowali tu głęboko i nieszablonowo następujące zagadnienia:
1. Dekompozycja L2 na dwie warstwy zamiast zwykłego „kasowania szumu”: jak matematycznie rozszczepić książkę na Twardy Rdzeń (Sticky Book — realny kapitał gotowy przyjąć uderzenie) oraz Warstwę Behawioralną MM (Ephemeral/Churn — migotanie sub-50ms jako wczesny barometr strachu i adverse selection).
2. Rekonstrukcja „Syntetycznego L3” na giełdach dających tylko L2: jak z połączenia diffów L2, surowej granulacji pojedynczych matchowań w `trade` oraz kalibracji z giełdy L3 szacować rozkład wielkości pojedynczych zleceń, ich wiek i pozycję w kolejce FIFO.
3. Wielościeżkowa atrybucja Cancel vs. Fill oraz model Przeżywalności Płynności (Proximity Survival): wyjście poza sam wiek ściany (Wall Age) — jak modelować prawdopodobieństwo, że płynność przetrwa zbliżenie ceny na krytyczny dystans i pierwsze częściowe uderzenie.
4. Śledzenie wędrówki zleceń między poziomami (np. Optimal Transport / Optical Flow na drabince L2): jak wykrywać, że ten sam blok kapitału migruje w górę lub w dół książki (ściana goniąca cenę z pilnością egzekucji vs korytarzowanie MM vs schodkowa ucieczka).
5. Precyzyjna detekcja gier pasywnych z odfiltrowaniem zwykłego repricingu MM (warunkowanie ruchem indeksu / innych giełd): Deceptive Spoofing, Dynamic Layering, Phantom Pulls, Vacuum-Assisted Ignition (Flipping — wycofanie własnej ściany i natychmiastowy sweep w otwartą próżnię), Queue Jumping / Sub-tick Pennying (zachowanie drobnicy przed ścianą jako wskaźnik jej autentyczności), Quote Stuffing oraz Corridor Pinning.

Rozpocznij od zaproponowania bogatego zestawu koncepcji matematycznych i estymatorów dla powyższych 5 punktów, wskazując nieoczywiste sygnatury procesów HFT, które możemy tu wydobyć.

## Tura 1 — Asystent

Wchodzimy w **Wątek 1** zgodnie z architekturą zdefiniowaną w [MASTER_HUB_Architektura_i_Ksiega_Zjawisk.md](file:///home/antigravity/upload/MASTER_HUB_Architektura_i_Ksiega_Zjawisk.md) oraz zakresem z [WATKI_1_8_Prompty_Startowe.md](file:///home/antigravity/upload/WATKI_1_8_Prompty_Startowe.md). Trzymamy ścisłą granicę odpowiedzialności: analizujemy **wyłącznie widoczną płynność pasywną, rekonstrukcję struktury kolejki i gry manipulacyjne w arkuszu** (zostawiając ukrytą masę/icebergi dla Wątku 2, pełną termodynamikę rozbieżności dla Wątku 3, ekologię Spot/Perp/GEX dla Wątku 4 oraz syntezę pól prawdopodobieństwa dla Wątku 6).

Poniżej otwieram pełne spektrum koncepcji matematycznych, estymatorów i nieoczywistych sygnatur HFT (*behavioral fingerprints*) dla wszystkich 5 filarów Wątku 1.

---

## 1. Dekompozycja L2: Twardy Rdzeń (*Sticky Book*) vs. Warstwa Behawioralna MM (*Ephemeral / Churn*)

**Dlaczego klasyczne wygładzanie (EMA/SMA po czasie) lub sztywny próg „odfiltruj zlecenia `< 50 ms`” zawodzą?**
Średnia ruchoma rozmazuje krótkotrwały spoofing w fałszywą „masę resztkową”, natomiast prosty próg wieku `50 ms` wprowadza opóźnienie fazowe i gubi dwa kluczowe zjawiska: (1) market makera, który co `15 ms` modyfikuje rozmiar kwotowania o ułamek BTC, ale stale utrzymuje realną podłogę kapitałową (*standing floor*), oraz (2) sygnał ostrzegawczy zawarty w samej strukturze migotania.

Zamiast kasować szum, rozszczepiamy widoczny wolumen $V(p, t) = V_{\text{sticky}}(p, t) + V_{\text{churn}}(p, t)$ za pomocą czterech komplementarnych aparatów:

### A. Morfologiczna Dolna Obwiednia Skompensowana Egzekucją (*Fill-Compensated Morphological Erosion*)
Zwykłe minimum kroczące $\inf_{s \in [t-\tau, t]} V(p, s)$ popełnia błąd podczas prawdziwej absorpcji: gdy ściana `50 BTC` przyjmie uderzenie `15 BTC` (`trade`), jej rozmiar spada do `35 BTC`, co naiwny filtr potraktowałby tak samo jak ucieczkę. Wprowadzamy **skumulowany strumień zmian niehandlowych** (*pure passive commitment*), rekonstruując w oknie adaptacyjnym $\tau(p, t)$ dolną obwiednię kapitału, który *nie został dobrowolnie wycofany*:

$$
V_{\text{sticky}}^{\text{morph}}(p, t) = \max\left(0,\thinspace V(p, t) - \sup_{s \in [t - \tau(p,t),\thinspace t]} \Delta C_{\text{transient}}(p, s \to t)\right)
$$

gdzie $\Delta C_{\text{transient}}$ mierzy nadwyżkowe dodatnie wstrzyknięcia płynności, które nie przeszły jeszcze próby przetrwania w oknie hazardu $\tau(p, t)$ (skalowanym lokalną częstotliwością zdarzeń przy BBO). Daje to natychmiastową reakcję w dół przy prawdziwym `fill` lub `pull`, ale „skeptyczną bezwładność” w górę przy nagłym pojawieniu się nowej ściany.

### B. Algebraiczna Tożsamość Energii Jałowego Migotania (*Zero-Sum Churn Energy*)
Oddzielmy na poziomie $p$ zmiany wynikające z transakcji od czystych aktualizacji pasywnych $\Delta V^{\text{nt}}(p, t_k) = \Delta V_{\text{L2}}(p, t_k) + V_{\text{trade}}(p, t_k)$. Różnica między **wariacją całkowitą** a **zmianą netto** w oknie $W$ (np. `50–250 ms`):

$$
E_{\text{churn}}(p, t; W) = \sum_{t_k \in [t-W,\thinspace t]} \left|\Delta V^{\text{nt}}(p, t_k)\right| - \left|\sum_{t_k \in [t-W,\thinspace t]} \Delta V^{\text{nt}}(p, t_k)\right|
$$

ma idealną własność fizyczną:
* jeśli wieloryb dołoży `20 BTC` i zostawi je w spokoju: $\sum |\Delta V^{\text{nt}}| = 20$ oraz $|\sum \Delta V^{\text{nt}}| = 20 \implies E_{\text{churn}} = 0$,
* jeśli bot HFT 25 razy doda i anuluje `2 BTC` w `100 ms`: $\sum |\Delta V^{\text{nt}}| = 100$, $|\sum \Delta V^{\text{nt}}| = 0 \implies E_{\text{churn}} = 100\text{ BTC}$.

Stosunek lokalnej gęstości obrotu jałowego $\mathcal{I}\sb{\text{flicker}}(p, t) = \frac{E_{\text{churn}}(p, t; W)}{E_{\text{churn}}(p, t; W) + 2\thinspace V_{\text{sticky}}(p, t)}$ daje znormalizowany w $[0, 1]$ indeks „mgły HFT” na każdym poziomie cenowym.

### C. Asymetryczny Filtr Przestrzeni Stanów / Mieszanina Gatunków Hazardu (*Multi-Species Latent Mixture*)
Traktujemy wolumen na poziomie $p$ jako superpozycję $K=3$ ukrytych populacji o skrajnie różnych intensywnościach anulowań $\mu_k$:
1. **Gatunek $S_1$ (Latency-Arb / Sub-50ms Quotes):** $\mu_1 \in [20, 500]\text{ s}^{-1}$,
2. **Gatunek $S_2$ (Tactical Inventory MM):** $\mu_2 \in [0.5, 15]\text{ s}^{-1}$,
3. **Gatunek $S_3$ (Resting Core Capital):** $\mu_3 < 0.05\text{ s}^{-1}$.

Filtr bayesowski online aktualizuje wektor udziałów $\boldsymbol{\pi}(p, t) = (\pi_1, \pi_2, \pi_3)$ na podstawie obserwowanego rozkładu odstępów między dodaniami i anulowaniami, bez konieczności czekania na pełne zniknięcie poziomu. Alternatywnie: **ciągła transformata falkowa w czasie zdarzeń (*Event-Time ModWT*)**, gdzie wysokie skale diadyczne izolują twardy rdzeń, a najniższe skale mierzą widmo drgań MM.

### Nieoczywiste sygnatury HFT wydobywane z samej Warstwy Behawioralnej (*Churn jako wczesny radar*):
* **Asymetria Współczynnika Wypełnienia (*Quote Duty-Cycle Drop*):** zanim market maker całkowicie ucieknie z BBO, przechodzi w tryb defensywnego „stroboskopu” — jego paczka (np. `0.50 BTC`) zamiast leżeć w arkuszu przez `95%` czasu zegarowego, pojawia się tylko na `20–30%` czasu między tyknięciami innych giełd. Spadek *Duty Cycle* przy pozornie niezmienionym średnim wolumenie na świecy wyprzedza wybicie o setki milisekund.
* **Synchronizacja Fazowa Anulowań Wielu MM (*Cross-MM Cancel Coherence / Fano Spike*):** w stanie spokoju różni animatorzy aktualizują kwotowania nieskorelowanie (proces zbliżony do Poissona, współczynnik Fano $F = \frac{\text{Var}(N_{\text{cancel}})}{\mathbb{E}[N_{\text{cancel}}]} \approx 1$). Gdy pojawia się sygnał *adverse selection*, 5–10 niezależnych silników HFT wycofuje zlecenia w tym samym oknie `2–8 ms` — gwałtowny skok współczynnika Fano i spadek entropii czasów między anulowaniami to czysty barometr strachu instytucjonalnego.

---

## 2. Rekonstrukcja „Syntetycznego L3” na giełdach udostępniających wyłącznie L2

Brak jawnych `order_id` na głównych rynkach Perp/Spot L2 można w ogromnym stopniu obejść, łącząc **mechanikę silnika matchującego FIFO**, **granulację surowego strumienia `trade`**, **sub-10ms `bookTicker`** oraz **priory strukturalne kalibrowane na żywo z referencyjnej giełdy L3**.

### A. Deterministyczny „Rentgen Czoła Kolejki” z Rozszczepienia Strumienia `trade` (*Execution-Driven FIFO Slicing*)
Fundamentalna cecha silników giełdowych: **jedno agresywne zlecenie Taker uderzające w $m$ pasywnych zleceń Maker stojących na czele kolejki FIFO generuje $m$ osobnych rekordów w strumieniu `trade`** (o tym samym `exchange_ts`, kolejnych `trade_id` i tej samej fladze `isBuyerMaker`).
* Jeśli agresywny zakup `4.000 BTC` na poziomie `100 000` emituje w tej samej mikrosekundzie serię printów: `0.015`, `0.040`, `0.250`, `0.250`, `3.445 BTC`, uzyskujemy **stuprocentowy, deterministyczny odczyt L3** początku kolejki: na przodzie stała drobnica/skoczkowie (`0.015`, `0.040`), za nimi dwa równe klipy MM (`0.250`), a na 5. pozycji leży pojedynczy blok wieloryba o rozmiarze *co najmniej* `3.445 BTC`!
* Nawet częściowe „podgryzanie” poziomu przez mniejsze transakcje na bieżąco kalibruje empiryczną gęstość zleceń na czubku kolejki ($x \to 0$).

### B. Filtr Cząsteczkowy Wirtualnej Kolejki FIFO (*Sequential Monte Carlo Virtual Queue*)
Reprezentujemy każdy istotny poziom $p$ jako uporządkowaną listę wirtualnych paczek (cząsteczek) $\mathcal{Q}(p, t) = \lbrace(q_i, t^{\text{birth}}\sb{i}, x_i, w_i)\rbrace_{i=1}^{N(p)}$, gdzie $x_i = \sum_{j < i} q_j \in [0, V(p, t)]$ to współrzędna głębokości w kolejce FIFO:
1. **Dodanie ($\Delta V^{\text{nt}} > 0$):** zgodnie z regułą Price-Time Priority nowa masa ląduje zawsze na końcu kolejki ($x = V(p, t^-){}$).
2. **Egzekucja (`trade`):** masa jest odcinana deterministycznie od czoła ($x = 0$), a rozmiary pojedynczych matchowań korygują podział pierwszych cząsteczek.
3. **Anulowanie ($\Delta V^{\text{nt}} < 0$):** jedyna nieznana to *które* miejsce w kolejce $[0, V]$ opuściło rynek. Rozwiązujemy to bayesowskim przypisaniem wagi prawdopodobieństwa usunięcia cząsteczki $i$:

$$
P(\text{pull} = i \mid \Delta q_{\text{pull}}) \propto \mathcal{L}\sb{\text{match}}\left(|\Delta q_{\text{pull}}| \thinspace\middle|\thinspace q_i\right) \cdot K_{\text{L3}}\left(\frac{x_i}{V(p,t)},\thinspace t - t^{\text{birth}}\sb{i} \thinspace\middle|\thinspace d_\sigma(p), \mathcal{R}\right)
$$

gdzie $\mathcal{L}\sb{\text{match}}$ silnie premiuje dokładne lub prawie dokładne dopasowanie rozmiaru klipu (np. wcześniej dodane `1.3720 BTC` i późniejszy diff `-1.3720 BTC`), a $K_{\text{L3}}$ to empiryczne jądro pozycji anulowań.

### C. Transfer Praw Strukturalnych z Soczewki L3 (*Cross-Venue Empirical Bayes*)
Z referencyjnego pełnego strumienia L3 (np. Coinbase / Kraken / Bitstamp) kalibrujemy w czasie rzeczywistym (w bieżącym reżimie zmienności $\mathcal{R}$) trzy uniwersalne rozkłady mikrostrukturalne:
* **Prawo Opcji Pozycji Kolejkowej (*Queue-Position Option Value Hazard*):** rozkład anulowań względem znormalizowanej pozycji $u = x / V(p) \in [0, 1]$ jest silnie asymetryczny! Zlecenia na czole kolejki ($u < 0.15$) mają wysoką wartość opcyjną (zgarniają spread przy szumie dwustronnym), więc są bardzo niechętnie anulowane. Zlecenia na ogonie ($u > 0.75$) cierpią na czysty *adverse selection* (zostaną wypełnione wyłącznie wtedy, gdy cały poziom zostanie zmieciony = toksyczny impuls!), dlatego ich intensywność anulowań jest kilkukrotnie wyższa.
* **Kopolę `(Wiek, Rozmiar, Dystans od BBO)`:** rozkład mieszaniny potęgowej (Power-Law dla zleceń dyskrecjonalnych) oraz pików Diraca (okrągłe nominały BTC, okrągłe nominały USD typu `50 000 USD / p` oraz powtarzalne kwanty lokalnych MM).

### D. Dekonwolucja Zlepionych Diffów przez Słownik Kwantów i Mostkowanie `bookTicker`
Gdy giełda paczkuje diffy L2 co `10–100 ms`, pojedynczy odczyt $\Delta V$ może być sumą kilku dodań i anulowań. Wykorzystujemy dwa lewary:
1. Niefiltrowany `bookTicker` (`< 10 ms`) daje dokładną trajektorię wolumenu na samym BBO *wewnątrz* klatki L2, odsłaniając mikro-zdarzenia niewidoczne w zagregowanym diffie.
2. Rzadka dekompozycja słownikowa ($\ell_1$ *Sparse Integer/Clip Decomposition*) rozkłada zagregowane $\Delta V^{\text{nt}}$ na kombinację aktywnych w danej minucie charakterystycznych rozmiarów paczek MM $\lbrace c_1, c_2, \dots, c_M\rbrace$.

---

## 3. Wielościeżkowa Atrybucja *Cancel vs. Fill* oraz Model Przeżywalności (*Proximity Survival*)

**Pułapka samego wieku ściany (*Wall Age*):**
Spoofer celowo stawia dużą ścianę `25–40 bps` od ceny na 10 minut, bo na tym dystansie ryzyko egzekucji wynosi zero, a wszystkie klasyczne heatmapy zaczynają świecić na żółto, sugerując „starą, twardą płynność”. Prawdziwą miarą wiarygodności ściany nie jest czas zegarowy, lecz **przetrwana dawka realnego zagrożenia egzekucją**.

### A. Odporny na Jitter Rejestr Bilansu Masy (*Asynchronous Causal Mass Ledger*)
Na wielu giełdach podczas skoków zmienności strumień `trade` i strumień `depth` biegną różnymi potokami serializacji (przesunięcie $\delta_{\text{skew}} \in [-15\text{ ms}, +40\text{ ms}]$). Naiwne odejmowanie w sztywnych oknach czasowych generuje fałszywy duet: najpierw rzekome „anulowanie”, a `8 ms` później „dolewkę”.
* Rozwiązanie: **dwudzielne parowanie zdarzeń z buforem kredytu egzekucyjnego** (*Pending-Fill Credit Buffer*). Każda transakcja `trade` na cenie $p$ otwiera krótkotrwały wektor oczekiwanego ubytku $-q_{\text{trade}}$, który absorbuje odpowiadający mu ujemny diff L2 w oknie kauzalnym $[t - \epsilon_1, t + \epsilon_2(\text{jitter})]$. Dopiero nieskompensowany ubytek L2 jest klasyfikowany jako **Czysty Dobrowolny Pull ($V_{\text{pull}}^-$)**, a dodatni diff po pełnym rozliczeniu kredytu — jako **Refill / Kandydat na Iceberga** (przekazywany jako trigger do Wątku 2).

### B. Czas Wewnętrzny Zagrożenia (*Integrated Threat Dose* $\mathcal{E}$) zamiast Zegara
Zastępujemy wiek zegarowy $t - t_0$ całką ekspozycji na ryzyko wypełnienia:

$$
\mathcal{E}(p, t) = \int_{t_0}^{t} \exp\left(-\frac{d_\sigma(p, s)}{\xi}\right) \cdot \Big(1 + \alpha \big[v_{\text{close}}(p, s)\big]\sb{+} + \beta\thinspace\text{Tox}(s)\Big)\thinspace ds
$$

gdzie:
* $d_\sigma(p, s) = \frac{|p - p_{\text{micro}}(s)|}{\sigma_{\text{loc}}(s)}$ to dystans znormalizowany lokalną zmiennością tickową,
* $[v_{\text{close}}(p, s)]\sb{+}$ to dodatnia prędkość zbliżania się ceny do poziomu $p$,
* $\text{Tox}(s)$ to chwilowe natężenie agresywnego przepływu w stronę poziomu $p$.

Ściana stojąca daleko od rynku przez 15 minut ma $\mathcal{E} \approx 0$ (pozostaje niezweryfikowana!). Ściana, do której cena dwukrotnie podbiegła z dużym pędem na odległość $1.5\thinspace\sigma_{\text{loc}}$ i nie wywołała ucieczki, akumuluje ogromne $\mathcal{E}$ — jej bayesowskie $P_{\text{real}}(p, t)$ rośnie wykładniczo jeszcze *przed* pierwszym dotknięciem!

### C. Elastyczność Zbliżeniowa Płynności (*Proximity Elasticity* $\eta_{\text{prox}}$)
Podczas fali zbliżania ($\dot{d}\sb \\sigma < 0$) mierzymy lokalną pochodną logarytmiczną wolumenu niehandlowego względem kurczącego się dystansu:

$$
\eta_{\text{prox}}(p, t) = \frac{\partial \ln V_{\text{nt}}(p, t)}{\partial \ln d_\sigma(p, t)}
$$

* $\eta_{\text{prox}} \gg 0$: **Topniejący Miraż** — płynność paruje proporcjonalnie do zbliżania się ceny.
* $\eta_{\text{prox}} \approx 0$: **Sztywny Twardy Rdzeń** — niewrażliwy na *adverse selection*.
* $\eta_{\text{prox}} < 0$: **Magnetyczna Mobilizacja Obrony** — masa na poziomie *rośnie* w miarę zbliżania się ceny (dołączanie obrońców lub aktywacja zleceń warunkowych).

### D. Dwufazowy Model Kontaktu i Mnożnik Paniki po Pierwszym Ukąszeniu (*First-Bite Shock Response* $\kappa_{\text{bite}}$)
Zaawansowane algorytmy spoofujące trzymają ścianę do samego kontaktu ($d = 1\text{ tick}$), licząc na to, że sam jej widok zawróci rynek, ale mają zaszyty wyzwalacz `on_partial_fill -> cancel_remaining()`. Dlatego prawdopodobieństwo przeżycia rozbijamy na iloczyn:

$$
S_{\text{total}}(p) = P(\text{Przetrwanie podejścia do } d=0) \times P(\text{Utrzymanie reszty} \mid \text{Pierwsze częściowe uderzenie } \delta q)
$$

Drugi człon estymujemy w czasie rzeczywistym w pierwszych `1–20 ms` kontaktu za pomocą **Mnożnika Sympatycznej Ucieczki**:

$$
\kappa_{\text{bite}}(p) = \frac{V_{\text{pull}}^-\left(p,\thinspace [t_{\text{hit}},\thinspace t_{\text{hit}} + \Delta\tau_{\text{react}}]\right)}{V_{\text{fill}}(p, t_{\text{hit}})}
$$

* Jeśli agresor kupi `0.8 BTC` ze ściany `40 BTC`, a w kolejne `8 ms` z poziomu znika `39.2 BTC` bez transakcji ($\kappa_{\text{bite}} \approx 49$), mamy natychmiastową diagnozę **kruchej ściany teatralnej**.
* Jeśli $\kappa_{\text{bite}} \approx 0$ (lub ujemne przy dolewce), ściana jest **autentycznym murem absorpcyjnym**.

---

## 4. Śledzenie Wędrówki Zleceń Między Poziomami (*Optimal Transport / Orderbook Optical Flow*)

W czystym L2 przesunięcie zlecenia z `99 940` na `99 970` wygląda jak śmierć starego poziomu i narodziny zupełnie nowego (z wyzerowanym wiekiem). Aby zachować **ciągłość tożsamości i historii hazardu $\mathcal{E}$** wędrującego kapitału, proponuję trzy ujęcia matematyczne:

### A. Niezbalansowany Transport Optymalny z Niezmiennikiem Nominału (*Notional-Aware Unbalanced Optimal Transport*)
Między kolejnymi stanami książki $t$ i $t + \delta t$ wyodrębniamy rozkład masy wycofanej bez egzekucji $\mu^-(p) = \max(0, -\Delta V^{\text{nt}}(p))$ oraz masy nowo dodanej $\mu^+(q) = \max(0, \Delta V^{\text{nt}}(q))$. Szukamy planu transportu $\Pi(p, q)$ minimalizującego funkcjonał Kantorowicza z karą brzegową za kreację/zniszczenie masy (*Unbalanced / Partial Wasserstein-Fisher-Rao*):

$$
\min_{\Pi \ge 0} \sum_{p, q} c(p, q, \delta t)\thinspace\Pi(p, q) + \lambda_- \Vert\mu^- - \Pi\mathbf{1}\Vert_1 + \lambda_+ \Vert\mu^+ - \Pi^\top\mathbf{1}\Vert_1
$$

Klucz tkwi w konstrukcji funkcji kosztu przeniesienia $c(p, q, \delta t)$:

$$
c(p, q, \delta t) = w_p |p - q|^r + w_\tau \delta t + w_Q\thinspace\mathcal{D}\sb{\text{mantissa}}(\mu^-(p), \mu^+(q)) + w_N \frac{|p\thinspace\mu^-(p) - q\thinspace\mu^+(q)|}{p\thinspace\mu^-(p)}
$$

* **Dlaczego człon nominału USD ($w_N$) i mantysy ($w_Q$) są przełomowe?**
  1. Algorytmy operujące stałym budżetem dolarowym (np. `2 000 000 USD`) przy przesunięciu ściany z `99 500` na `99 900` zmieniają wolumen w BTC z `20.1005 BTC` na `20.0200 BTC`! Zwykły matcher ilości BTC ich nie połączy — człon $|p\thinspace\mu^-(p) - q\thinspace\mu^+(q)|$ rozpoznaje ten sam blok kapitału bezbłędnie.
  2. Z kolei boty operujące w BTC często zdradzają się powtarzalną „końcówką ułamkową” (*odd-lot mantissa hashing*, np. `-14.372 BTC` $\to$ `+14.372 BTC`).
* **Dlaczego transport *niezbalansowany*?** Bo nie zmusza algorytmu do sztucznego łączenia anulowań z przypadkowymi dodaniami — naturalnie rozdziela każdą klatkę L2 na: **(1) Przepływ Przemieszczony $\Pi^{\ast}(p \to q)$** (który dziedziczy wiek i dawkę zagrożenia $\mathcal{E}$!), **(2) Czyste Wyparowanie**, **(3) Świeżą Iniekcję**.

### B. Równanie Ciągłości Eulera z Regularyzacją $\text{TV-}L^1$ (*Orderbook Optical Flow*)
Traktując gęstość płynności $\rho(p, t)$ jako ściśliwy płyn na osi ceny, zapisujemy równanie adwekcji ze znanym upustem transakcyjnym $f_{\text{fill}}$ i źródłem zewnętrznym $s_{\text{net}}$:

$$
\frac{\partial \rho(p, t)}{\partial t} + \frac{\partial}{\partial p}\big(\rho(p, t)\thinspace u(p, t)\big) = -f_{\text{fill}}(p, t) + s_{\text{net}}(p, t)
$$

Estymacja pola prędkości migracji $u(p, t)$ z regularyzacją **Total Variation ($L^1$)** (zamiast gładkiego Horn-Schuncka $L^2$) zachowuje ostre krawędzie pojedynczego wędrującego bloku wieloryba na tle rozmytego dryfu drobnych kwotowań MM. Pole $u(p, t)$ bezpośrednio zasila Warstwę 8 (*Wektory Migracji Płynności*) w [MASTER_HUB_Architektura_i_Ksiega_Zjawisk.md](file:///home/antigravity/upload/MASTER_HUB_Architektura_i_Ksiega_Zjawisk.md).

### C. Bimodalny Odcisk Latencji `Amend` vs `Cancel-Replace` oraz Kinematyka Intencji
Rozkład czasu $\delta t$ między zniknięciem masy na $p$ a pojawieniem się na $q$ ujawnia architekturę techniczną gracza: `0 ms` (ten sam `sequence_id` / paczka silnikowa = natywny atomowy `amend`) vs `1–15 ms` (dwuetapowa pętla API `cancel -> new`).

Zestawiając prędkość bloku $u_{\text{block}}(t)$ z prędkością ceny referencyjnej $u_{\text{index}}(t)$ oraz zmianą dystansu $\dot{D}(t)$, klasyfikujemy trzy diametralnie różne intencje:
1. **Agresywna Pogoń Pasywna (*Urgent Chasing*):** $\dot{D}(t) < 0$ (ściana Bid skacze w górę szybciej niż cena lub zacieśnia spread, gdy cena ucieka — wysoka pilność akumulacji instytucjonalnej).
2. **Neutralny Pegging MM (*Fair-Value Tracking*):** $u_{\text{block}}(t) \approx u_{\text{index}}(t)$ oraz $\dot{D}(t) \approx 0$ (utrzymywanie stałego spreadu/offsetu wokół indeksu).
3. **Schodkowa Ucieczka / Wabienie (*Staircase Retreat*):** gdy cena spada w stronę ściany Bid, ściana cofa się kaskadowo o kolejne poziomy tuż przed kontaktem ($\dot{D}(t) \ge 0$ mimo ruchu ceny w jej stronę).

---

## 5. Precyzyjna Detekcja Gier Pasywnych z Odfiltrowaniem Repricingu MM

**Fundament — Filtr Kontrfaktycznego Repricingu MM (Warunkowanie Zewnętrznym Fair Value):**
90% fałszywych alarmów w prostych detektorach spoofingu/pulli bierze się stąd, że indeks globalny (lub wiodąca giełda) tyknął o `-12 USD`, więc lokalni MM w `3 ms` wycofali Bidy. To nie manipulacja, lecz zdrowy arbitraż latencji!
Dlatego każdą lokalną zmianę pasywną $\Delta L_v(p, t)$ na giełdzie $v$ rozkładamy najpierw względem innowacji zewnętrznego indeksu $\Delta F_{-v}(t - \delta_{\text{lat}})$ (liczonego z sub-10ms `bookTicker` pozostałych giełd):

$$
\varepsilon^{\text{endo}}\sb{v}(p, t) = \Delta L_v(p, t) - \widehat{\mathcal{R}}\sb{v}\left(\Delta F_{-v}(t - \delta_{\text{lat}}),\thinspace \Delta\sigma_{-v}(t)\right)
$$

Wszystkie poniższe detektory pracują **wyłącznie na składowej endogenicznej $\varepsilon^{\text{endo}}\sb{v}$** (gdy zewnętrzny rynek stoi w miejscu, porusza się w stronę przeciwną do ucieczki, albo gdy lokalna manipulacja *wyprzedza* ruch jakiejkolwiek innej giełdy).

### 1. Deceptive Spoofing — *Sygnatura Sprzężenia Egzekucji Przeciwstawnej (< 30 ms)*
* **Mechanizm:** Spoofer stawia ciężki nawis np. na Ask, żeby zepchnąć lokalny Microprice $p_{\text{micro}, v}$ poniżej globalnego $F_{-v}$ i zmusić cudze boty OBI do sprzedaży w jego **ciche zlecenie limit na Bidzie**.
* **Nieoczywisty estymator (*Cross-Side Fill-to-Pull Hawkes Kernel*):** Spoofer nie wycofuje fałszywego Aska w losowym momencie — jego kod anuluje ścianę Ask **w ciągu `1–30 ms` po otrzymaniu potwierdzenia wypełnienia (`trade`) swojego pasywnego Bidu po przeciwnej stronie spreadu!** Mierzymy trójfazowy motyw przyczynowy:

$$
\text{Iniekcja Endogeniczna}(+s, t_0) \thickspace\longrightarrow\thickspace \text{Dyslokacja }(p_{\text{micro},v} - F_{-v}) + \text{Fill Pasywny}(-s, t_1) \thickspace\longrightarrow\thickspace \text{Pull Endogeniczny}(+s, t_2)
$$

przy $0 < t_2 - t_1 < 30\text{ ms}$ i braku impulsu wzrostowego w $\Delta F_{-v}$. Ta przyczynowość `Fill(-s) -> Pull(+s)` oddziela prawdziwy spoofing od zwykłego rozmyślenia się inwestora z chirurgiczną precyzją.

### 2. Dynamic Layering — *Niska Entropia Drabinki i Synchroniczny Kolaps*
* **Sygnatura i estymator:** Wstrzyknięcie masy na $M \ge 3$ sąsiednich lub równo oddalonych poziomach tej samej strony w oknie $\Delta t_{\text{inject}} < 5\text{ ms}$, charakteryzujące się **anomalnie niską entropią przekrojową rozmiarów** (identyczny klip BTC, postęp geometryczny/arytmetyczny lub stały nominał USD na szczebel), niską dawką przetrwanego zagrożenia $\mathcal{E}$ oraz skoordynowanym zwinięciem całej drabinki ($\Delta t_{\text{collapse}} < 10\text{ ms}$), gdy cena zbliży się na próg bezpieczeństwa lub zakończy egzekucję po drugiej stronie.

### 3. Phantom Pull (Obronna ewakuacja MM) — *Nieliniowe Urwisko Wielu Podmiotów*
* **Odróżnienie od Spoofingu:** Wycofywana płynność miała wcześniej **wysoki *Duty Cycle* i cechy *Sticky/Tactical MM***, nie towarzyszyła jej manipulacja Micropricem po drugiej stronie, a ewakuacja następuje przy zbliżeniu ceny na `1–4 ticki` jako **wieloklipowa lawina anulowań różnych rozmiarów paczek** (wysoka koherencja między wieloma MM), której skala gwałtownie przebija liniowy model repricingu: $|\varepsilon^{\text{endo}}\sb{v}| \gg 3\sigma_{\text{reprice}}$ w reakcji na nagły skok toksyczności taśmy `trade`.

### 4. Vacuum-Assisted Ignition (*Flipping / Podpalenie przez wycofanie*) — *Koincydencja Pull-to-Sweep + Pułapka Próżniowa*
* **Mechanizm:** Drapieżnik trzyma wielką ścianę (np. Ask `80 BTC` na `100 000`), hamując wzrost. Przed ścianą (`99 990–99 999`) gromadzą się shortujący i boty *queue-jumping* przekonane o twardym suficie, natomiast *za* ścianą (`100 001–100 050`) powstaje cienka próżnia płynności. W ułamku sekundy ten sam podmiot **anuluje ścianę `80 BTC` i w tym samym oknie milisekundowym wystrzeliwuje agresywny sweep kupna (`Market/IOC`)** prosto w otwartą przez siebie pustkę!
* **Dwa estymatory (Pre-Flip Warning + Live Trigger):**
  1. **Wskaźnik Napiętej Sprężyny (*Pre-Flip Setup Score* — wyprzedzający!):** wysoki stosunek masy ściany do głębi bezpośrednio za nią (*Wall-to-Backing Vacuum Ratio* $\frac{V(p^{\ast})}{\sum_{k=1}^{10} V(p^{\ast} \pm k)} \gg 1$) połączony z narastającym tłumem drobnych zleceń przed ścianą (paliwo przyszłych Stop-Lossów!).
  2. **Detektor Zapłonu ($\mathcal{I}\sb{\text{flip}}$ — w chwili uderzenia):** iloczyn skalarny endogenicznego anulowania na cenie $p^{\ast}$ po stronie $s$ oraz agresywnego wolumenu `trade` atakującego *tę samą stronę* $s$ przez poziom $p^{\ast}$ w oknie koincydencji $\Delta t \in [-2\text{ ms},\thinspace +15\text{ ms}]$ (uwzględniającym równoległe wysłanie `cancel` i `IOC` na dwóch gniazdach kolokacyjnych):

$$
\mathcal{I}\sb{\text{flip}}(p^{\ast}, t) = \frac{V_{\text{pull, endo}}^-(p^{\ast}, s, t) \cdot V_{\text{agg\textunderscore sweep}}(\text{strona } s \text{ przez } p^{\ast},\thinspace [t-2\text{ms}, t+15\text{ms}])}{\overline{V}\sb{\text{depth}}^2}
$$

### 5. Queue Jumping / Sub-tick Pennying — *„Ucieczka Kanarków” jako Rozproszony Sensor Wiarygodności Ściany*
* **Odwrócenie perspektywy:** Nie musimy zgadywać sami, czy ściana wieloryba na $p^{\ast}$ jest prawdziwa — dziesiątki konkurencyjnych firm HFT na rynku też to liczą! Jeśli ich modele uznają ścianę $p^{\ast}$ za autentyczną (darmowa opcja obronna o koszcie 1 ticka), zaczynają się przepychać zleceniami w strefie buforowej `[1..3 ticki]` **przed** ścianą (*Parasitic Shield*). Gdy ich modele wykryją nadchodzące pęknięcie lub blef, **skoczkowie uciekają pierwsi**, zanim sama ściana drgnie!
* **Estymator (*Canary Flight Divergence*):** monitorujemy pochodną masy i szacowanej liczby zleceń (z Syntetycznego L3) w strefie przed ścianą $V_{\text{front}}(p^{\ast} \mp \delta)$ względem samej ściany $V(p^{\ast})$:
  * $\Delta V_{\text{front}} \uparrow$ przy wysokiej fragmentacji zleceń i stabilnym $V(p^{\ast})$ $\implies$ **konsensus HFT potwierdza autentyczność muru** (premia do $P_{\text{real}}(p^{\ast}){}$),
  * gwałtowne $\Delta V_{\text{front}} \downarrow\downarrow$ (endogeniczna ewakuacja bufora bez transakcji), podczas gdy $V(p^{\ast})$ wciąż stoi nienaruszone $\implies$ **alarm „Ucieczki Kanarków”** (wczesny sygnał przełamania ściany lub jej rychłego wycofania!).

### 6. Quote Stuffing / Flicker Jamming — *Izolowana Anomalia Spektralna i Dławienie Kanału*
* **Sygnatura i estymator:** Ekstremalny iloraz liczby komunikatów L2 do realnej pracy wolumenowej:

$$
\mathcal{J}\sb{\text{stuff}}(v, t) = \frac{M_{\text{msg}, v}(\Delta t)}{1 + |\Delta V_{\text{net}, v}(\Delta t)| + V_{\text{trade}, v}(\Delta t)}
$$

występujący łącznie z dwoma warunkami odróżniającymi go od normalnej paniki rynkowej:
1. **Izolacja Giełdowa (*Single-Venue Dislocation*):** eksplozja $\mathcal{J}\sb{\text{stuff}}$ oraz skok opóźnienia `local_ts - exchange_ts` dotyczą jednej giełdy $v$, podczas gdy na giełdach referencyjnych $v' \neq v$ panuje normalna częstotliwość.
2. **Piki Zegarowe w Widmie Czasów Między Zdarzeniami:** autokorelacja / szybkie widmo Fouriera odstępów $\delta t_k$ ujawnia ostre prążki deterministycznej pętli maszynowej (np. dokładne wielokrotności `0.5 ms`, `1.0 ms` lub `2.0 ms`).
* *Skutek systemowy:* wykrycie $\mathcal{J}\sb{\text{stuff}}$ natychmiast obniża wagę informacyjną warstwy *Churn* z danej giełdy (chroniąc nasz Radar Wrzenia w Wątku 3 przed zatruciem sztucznym szumem!).

### 7. Corridor Pinning (Korytarzowanie ceny) — *Koherencja Dwustronna vs. Pojedynek Dwóch Wielorybów*
* **Kluczowe rozróżnienie mikrostrukturalne:** Dwie duże ściany trzymające cenę w wąskim kanale $[p_B, p_A]$ mogą oznaczać zupełnie inne zjawiska:
  * **(A) Corridor Pinning jednego kontrolera** (np. animator opcyjny broniący strike'u przed wygaśnięciem lub gracz pod settlement fundingu),
  * **(B) Starcie dwóch niezależnych wielorybów** (akumulator na Bidzie kontra dystrybutor na Asku — zapowiedź potężnego wybicia po wyczerpaniu jednej ze stron!).
* **Estymator rozróżniający ($\mathcal{K}\sb{\text{pin}}$):**
  1. **Synchronizacja fazowa aktualizacji (`< 15 ms`):** w *Corridor Pinningu* przesunięcia i dolewki na $p_B(t)$ oraz $p_A(t)$ są ze sobą sprzężone czasowo ($\Delta p_B \approx \Delta p_A$, utrzymanie stałej szerokości korytarza $W = p_A - p_B$) i dzielą ten sam odcisk wielkości klipu / nominału USD.
  2. **Asymetryczna Studnia Potencjału bez Agresji Krzyżowej:** przy zbliżeniu ceny do $p_A$ ściana $p_A$ twardnieje, a $p_B$ podsuwa się lekko wyżej bez agresywnych sweepów bijących w drugą ścianę; w pojedynku dwóch wielorybów ruchy ścian są nieskorelowane milisekundowo i towarzyszą im agresywne ostrzały przeciwstawnej bariery.

---

## Mapa Wyjść Wątku 1 dla Wyższych Warstw „Rentgen Vision”

Aby zachować czystą modularność z [MASTER_HUB_Architektura_i_Ksiega_Zjawisk.md](file:///home/antigravity/upload/MASTER_HUB_Architektura_i_Ksiega_Zjawisk.md), Wątek 1 eksportuje w górę systemu następujące oczyszczone strumienie stanu:
* **Do Wątku 2 (Ukryta Masa):** nieskompensowane dodatnie reszty z rejestru *Cancel vs. Fill* po kontakcie (kandydaci na natywne i jitterowane icebergi) oraz profil wielkości zleceń z Syntetycznego L3.
* **Do Wątku 3 (Fizyka i Termodynamika):** zdekomponowane pola $V_{\text{sticky}}(p, t)$ (do liczenia *Real Cost-to-Move* i oczyszczonego OFI) oraz oczyszczone z *Quote Stuffingu* metryki *Churn Energy*, *Duty Cycle* i *Fano Cancel Coherence* (do *Pre-Breakout Boil Gauge*).
* **Do Wątku 6 i 8 (Pola Prawdopodobieństwa i Wizualizacja):** pole autentyczności płynności $P_{\text{real}}(p, t)$, parametry przeżywalności $(\mathcal{E}, \eta_{\text{prox}}, \kappa_{\text{bite}})$, pole wektorowe migracji $u(p, t)$ oraz wektor flag i intensywności 7 gier pasywnych.

---

## Kierunki na Krok 2 (Pogłębienie i Krytyczna Selekcja)

Mamy na stole szerokie spektrum narzędzi. Które osie chcesz teraz wziąć pod lupę, zaostrzyć matematycznie lub zderzyć z trudnymi przypadkami brzegowymi na krypto?
1. **Synteza $P_{\text{real}}(p, t)$ i *Proximity Survival*:** jak połączyć *Sticky Book*, dawkę zagrożenia $\mathcal{E}$, elastyczność $\eta_{\text{prox}}$, zachowanie „kanarków” przed ścianą ($\text{PSI}$) i reakcję na pierwsze ukąszenie ($\kappa_{\text{bite}}$) w jeden dynamiczny, bayesowski estymator przeżywalności poziomu?
2. **Rozdzielczość i granice „Syntetycznego L3”:** jak radzić sobie ze zniekształceniami na giełdach z bezprowizyjnymi parami lub agresywnym paczkowaniem diffów `100 ms`, oraz jak dokładnie sprzęgnąć soczewkę L3 (np. Coinbase Spot) z rynkiem Perp L2?
3. **Inżynieria detektorów Gier Pasywnych (np. *Flipping* i *Spoofing*):** dopracowanie modelu kontrfaktycznego repricingu $\widehat{\mathcal{R}}\sb{v}(\Delta F_{-v})$ oraz odporności na spoofing wielogiełdowy (*Cross-Venue Spoofing*, gdzie spoofer kładzie fałszywy mur na Spocie, żeby wyegzekwować zlecenie na Perpie!).
4. Czy może widzisz jeszcze inne nieszablonowe zjawisko w samej widocznej kolejce L2/L3, które powinniśmy tu włączyć przed selekcją?


---

## Tura 2 — Użytkownik

1. Szum „zdrowy” vs. strach MM: „Jak matematycznie odróżnić w czasie rzeczywistym normalne migotanie HFT (repricing pod indeks/zmienność) od panicznego migotania przed toksycznym przepływem (adverse selection), skoro oba zachodzą w oknach sub-50ms?”
2. Granice Syntetycznego L3: „W jakich dokładnie sytuacjach rekonstrukcja kolejki FIFO z samego L2 + surowego trade najczęściej popełnia błąd (np. jednoczesne anulowanie i dołożenie w jednym oknie)

## Tura 2 — Asystent

Oba pytania trafiają w sam środek najtrudniejszych problemów inżynierii mikrostruktury — miejsc, w których proste modele podręcznikowe wykładają się w zderzeniu z prawdziwym silnikiem krypto HFT. Rozłóżmy oba zagadnienia na czynniki pierwsze, szukając niezmienników fizycznych i precyzyjnych granic identyfikowalności.

---

## 1. Szum „zdrowy” (repricing HFT) vs. strach MM (*adverse selection*) w oknach sub-50ms

Skoro oba zjawiska generują identycznie wysoką częstotliwość komunikatów (`< 50 ms`) i skok energii migotania $E_{\text{churn}}$, **nie da się ich rozróżnić patrząc na pojedynczy poziom $p$ w statycznym układzie ceny**. Klucz leży w fundamentalnej różnicy między dwoma prawami sterowania w silniku Market Makera (np. klasy Avellaneda–Stoikov / GLFT):
* **Zdrowy repricing** to reakcja na innowację ceny godziwej $\Delta F(t)$ przy stałym postrzeganym ryzyku toksyczności $\alpha_{\text{adv}}$ — silnik **przesuwa** swoją drabinkę jak ciało sztywne.
* **Strach przed *adverse selection*** to skok parametru ryzyka $\alpha_{\text{adv}}$ (prawdopodobieństwa, że po drugiej stronie stoi poinformowany agresor lub nadciąga kaskada) — silnik **deformuje, rozrzedza i zwija** swoją drabinkę, nawet jeśli cena referencyjna jeszcze się nie ruszyła.

Oto **pięć ortogonalnych niezmienników matematycznych**, które pozwalają rozseparować te dwa stany w czasie rzeczywistym (w oknach `5–50 ms`):

### A. Przejście do Układu Współporuszającego się z Indeksem (*Index-Co-Moving Frame*)
Zamiast obserwować książkę na stałej osi ceny $p$, transformujemy gęstość pasywnej płynności giełdy $v$ do układu związanego z globalną ceną referencyjną pozostałych giełd $F_{-v}(t - \delta_v)$ (z kompensacją deterministycznego opóźnienia propagacji $\delta_v$, typowo `1–8 ms`):

$$
\tilde{p}(t) = p - F_{-v}(t - \delta_v), \qquad \tilde{\rho}\sb{v}(\tilde{p}, t) = \rho_v\left(\tilde{p} + F_{-v}(t - \delta_v),\thinspace t\right)
$$

Efekt tej jednej transformacji jest uderzający:
* **Zdrowy repricing HFT niemal całkowicie znika!** Jeśli globalny indeks tyknął o `+5 USD`, a lokalni MM w `3 ms` przenieśli zlecenia o `+5 USD`, w układzie współporuszającym się $\tilde{p}$ książka jest **stacjonarna**: $\frac{\partial \tilde{\rho}\sb{v}}{\partial t} \approx 0$.
* **Panika *adverse selection* łamie stacjonarność w układzie $\tilde{p}$:** płynność ucieka *względem* indeksu, kurczy się w pasie przyzerowym $|\tilde{p}| < 5\text{ bps}$ i nie pojawia się w odpowiadających miejscach po przesunięciu.

### B. Zasada Zachowania Masy: Translacja vs. Parowanie (*Evaporation Ratio* $\Phi_{\text{evap}}$)
Korzystając z Niezbalansowanego Transportu Optymalnego (z naszego punktu 4), w każdym mikro-oknie $W \in [10, 50]\text{ ms}$ mierzymy bilans między masą wycofaną $V_{\text{pull}}^-$ a masą dodaną $V_{\text{add}}^+$ w pasie aktywnym wokół BBO (np. $\pm 10\text{ bps}$):

$$
\Phi_{\text{evap}}(W) = \frac{\sum_{p \in \mathcal{B}} V_{\text{pull}}^-(p) - \sum_{p \in \mathcal{B}} V_{\text{add}}^+(p)}{\sum_{p \in \mathcal{B}} V_{\text{pull}}^-(p) + \sum_{p \in \mathcal{B}} V_{\text{add}}^+(p)} \in [-1, +1]
$$

* **Zdrowy repricing:** masa jest zachowana ($\Phi_{\text{evap}} \approx 0$) — każde anulowanie na poziomie $p$ ma bliźniacze dodanie o tej samej wielkości na poziomie $p + \Delta F$ w ciągu `0–3 ms` (para `cancel -> add` o wysokim współczynniku dopasowania wolumenu).
* **Strach MM:** występuje **deficyt masy i „strzyżenie” paczek (*Clip Haircutting*)** — $\Phi_{\text{evap}} \to +1$ (czyste wyparowanie bez odtworzenia) albo odtworzenie z mniejszym rozmiarem paczki ($q_{\text{repost}} / q_{\text{cancel}} < 1$, bo silnik ryzyka MM dynamicznie tnie maksymalną ekspozycję kwotowania).

### C. Dekompozycja Geometryczna: Mod Translacji vs. Mod Rozwierania (*Dilatation*) i Asymetrycznego Skośnego Przekoszenia (*Directional Skew*)
Oznaczmy przesunięcia środka ciężkości bliskiej drabinki Bid i Ask w oknie sub-50ms jako $\Delta \bar{p}\sb{B}, \Delta \bar{p}\sb{A}$, a względne zmiany masy pasywnej jako $\delta M_B = \Delta M_B / M_B$ oraz $\delta M_A = \Delta M_A / M_A$. Mamy trzy czyste mody dynamiczne:
1. **Mod Translacji (Zdrowy Repricing):** $\Delta \bar{p}\sb{B} \approx \Delta \bar{p}\sb{A} \approx \Delta F_{-v}$ oraz $\delta M_B \approx \delta M_A \approx 0$. Obie strony przesuwają się zgodnie i zachowują głębokość.
2. **Mod Dylatacji (Ogólny Strach / Szok Zmienności):** $\Delta \bar{p}\sb{B} < 0$ oraz $\Delta \bar{p}\sb{A} > 0$ (rozszerzenie efektywnego spreadu głębi) przy jednoczesnym obustronnym ubytku $\delta M_B < 0,\thinspace \delta M_A < 0$.
3. **Mod Kierunkowego Strachu (*Toxic One-Sided Skew* — najbardziej informacyjny!):** gdy MM wyczuwają toksyczny przepływ np. w dół, **strona zagrożona (Bid) gwałtownie paruje ($\delta M_B \ll 0$)**, natomiast strona przeciwna (Ask) **nie cofa się w górę**, lecz sztywnieje lub wręcz zacieśnia się w dół do nowego BBO (MM chcą upłynnić dodatni inwentarz, zanim rynek spadnie). Taka niesymetryczna kompresja po jednej stronie i wyparowanie po drugiej jest matematycznie niemożliwa w zwykłym repricingu zmiennościowym.

### D. Dekompozycja Przyczynowa Hawkesa: Zewnętrzny Napęd vs. Wewnętrzne Zarażanie się MM (*Endogenous Contagion*)
Zapisujemy chwilową intensywność anulowań $\lambda_{\text{cancel}, v}(t)$ jako trójkanałowy proces punktowy Hawkesa:

$$
\lambda_{\text{cancel}, v}(t) = \mu_0 + \underbrace{\int_0^t \phi_{\text{exo}}(t - s)\thinspace dN_{F_{-v}}(s)}\sb{\text{Repricing pod indeks zewnętrzny}} + \underbrace{\int_0^t \phi_{\text{tox}}(t - s)\thinspace dN_{\text{agg}}(s)}\sb{\text{Reakcja na toksyczną taśmę}} + \underbrace{\int_0^t \phi_{\text{endo}}(t - s)\thinspace dN_{\text{cancel}, v}(s)}\sb{\text{Samowzbudne zarażanie (panika MM)}}
$$

To rozszczepienie odsłania fundamentalną różnicę dynamiczną:
* **Zdrowy repricing:** udział zewnętrzny $\Lambda_{\text{exo}} / \Lambda_{\text{tot}}$ jest bliski $1$, a **współczynnik rozgałęziania samowzbudnego** $n_{\text{endo}} = \int_0^\infty \phi_{\text{endo}}(u)\thinspace du$ jest niski (system jest silnie podkrytyczny — MM reagują równolegle na indeks, a nie na swoją nawzajem ucieczkę).
* **Strach *adverse selection*:** po pierwsze rośnie nieliniowe wzmocnienie reakcji (nawet minimalne drgnięcie indeksu wywołuje nieproporcjonalnie wielką lawinę anulowań — skok elastyczności $G_v(t) = \frac{\partial V_{\text{pull}}}{\partial |\Delta F_{-v}|}$), a po drugie **$n_{\text{endo}} \to 1$** (reżim krytyczny: ucieczka MM #1 z BBO wywołuje w `1–4 ms` ucieczkę MM #2 i #3 na sam widok przerzedzenia arkusza — *self-exciting liquidity evaporation*).

### E. Naruszenie Hierarchii Kolejki i Histereza Powrotu (*Duty-Cycle & Radial Shockwave*)
Dwie bardzo subtelne, „twarde” sygnatury behawioralne w oknie sub-50ms:
1. **Asymetria czasu wyjścia i powrotu (*Hysteretic Re-entry Gap*):** przy zdrowym repricingu czas między `cancel` a ponownym `add` tego samego MM jest ograniczony jedynie przez RTT/silnik (`0–2 ms` — *Duty Cycle* bliski `95–99%`). W strachu MM uruchamia **okno chłodzenia (*cool-off / toxicity holdout*)**: najpierw natychmiast anuluje, a dopiero po `15–100 ms` ciszy decyduje się wrócić do kwotowania ($\tau_{\text{cancel}\to\text{add}} \gg \tau_{\text{add}\to\text{cancel}}$).
2. **Głębokość penetracji przestrzennej ($\xi_{\text{cancel}}$) i kapitulacja czoła kolejki:** rutynowy repricing dotyka głównie poziomów L1–L3 i ogona kolejki (niska wartość pozycji). Strach przed toksycznym uderzeniem wywołuje **falę uderzeniową w głąb drabinki** (anulowania rozlewają się promieniście w `10–30 ms` na poziomy `5–25 bps` od BBO $\implies$ gwałtowny wzrost długości korelacji przestrzennej $\xi_{\text{cancel}}$) oraz kapitulację zleceń o wysokim priorytecie FIFO (których racjonalny MM nigdy nie oddaje przy zwykłym szumie, bo utrata miejsca w kolejce ma wymierny koszt opcyjny).

| Sygnatura (okno 5–50 ms) | Zdrowy Repricing HFT | Panika *Adverse Selection* MM |
| :--- | :--- | :--- |
| **Układ współporuszający $\tilde{p} = p - F_{-v}$** | Książka niemal stacjonarna ($\partial_t \tilde{\rho} \approx 0$) | Gwałtowne rozrzedzenie i cofanie w $\tilde{p}$ |
| **Bilans masy $\Phi_{\text{evap}}$ i rozmiar paczki** | $\Phi_{\text{evap}} \approx 0$, zachowany rozmiar klipu | $\Phi_{\text{evap}} \to +1$ lub cięcie klipu ($q_{\text{new}} < q_{\text{old}}$) |
| **Geometria Bid / Ask** | Sztywna translacja w stronę $\Delta F_{-v}$ | Rozwieranie (dylatacja) lub jednostronna ucieczka + kompresja przeciwnej strony |
| **Kanały Hawkesa** | Dominuje $\Lambda_{\text{exo}}$; $n_{\text{endo}} \ll 1$ | Skok $\Lambda_{\text{tox}}$ oraz zarażanie $n_{\text{endo}} \to 1$ |
| **Czas powrotu i penetracja $\xi_{\text{cancel}}$** | Powrót w `0–2 ms` (wysoki *Duty Cycle*); płytko (L1–L3) | Histereza powrotu `15–100 ms`; fala ucieczek aż po `10–25 bps` |

*(Uwaga architektoniczna: ten 5-wymiarowy wektor stanu separuje szum repricingu już tutaj w Wątku 1, a jego składowa „strachu krytycznego”* $n_{\text{endo}} \to 1$ *i rozbieżność* $\xi_{\text{cancel}}$ *to dokładnie czyste wejście zasilające **Radar Przejść Fazowych / Pre-Breakout Boil Gauge** w Wątku 3).*

---

## 2. Granice „Syntetycznego L3” — taksonomia błędów rekonstrukcji FIFO z L2 + surowego `trade`

Kluczowa zasada inżynierii quant: **model rekonstrukcji musi znać własną ślepotę**. Z punktu widzenia teorii informacji strumień L2 to rzutowanie wielowymiarowego wektora zleceń na jednowymiarową sumę $V(p, t) = \sum_i q_i(p, t)$, dodatkowo próbkowane w dyskretnych paczkach $\Delta t_{\text{snap}}$. Poniżej rozpisuję **wszystkie krytyczne tryby awarii**, w których rekonstrukcja kolejki FIFO z L2 + `trade` systematycznie popełnia błąd — podzielone na 4 klasy przyczyn — oraz jak je mierzyć i ograniczać.

### Klasa A: Kolizje Agregacji w Oknie Paczkowania L2 (*Window Netting Blindness*)

1. **Jednoczesne anulowanie i dołożenie — „Cicha Rotacja Kolejki” (*Simultaneous Add–Cancel Masking*):**
   * **Mechanika błędu:** W jednym oknie paczkowania L2 (np. `10–100 ms` — co w czasie gorącego ruchu mieści dziesiątki mikro-zdarzeń) zlecenie $A$ (`3.0 BTC`) z **czoła/środka** kolejki zostaje anulowane, a nowe zlecenie $B$ (`3.0 BTC`) wpada na **ogon**. Diff L2 wynosi $\Delta V_{\text{L2}} = -3.0 + 3.0 = 0$.
   * **Konsekwencja:** Filtr cząsteczkowy zakłada brak zmian — utrzymuje zawyżony wiek czoła kolejki i nie przesuwa pozostałych zleceń o `3.0 BTC` bliżej egzekucji. Przy wysokim `Churn` w `100 ms` oknach narasta **dryf fazy kolejki (*silent queue turnover*)**: realnie 80% masy na poziomie mogło się już wymienić, podczas gdy syntetyczny model wciąż widzi „starą, stabilną ścianę”.
   * **Gdzie boli najbardziej:** Na poziomach L2–L5 (ponieważ na samym L1 / BBO ratuje nas niepaczkowany `bookTicker` sub-10ms, który rozbija pośrednie skoki `V -> V-3 -> V`).

2. **Kolizja transakcji z jednoczesnym dodaniem i anulowaniem (*Fill + Add + Cancel Aliasing*):**
   * **Mechanika błędu:** W tym samym oknie `depth` zachodzi transakcja `trade = 2.0 BTC`, ktoś inny anuluje `1.5 BTC` z ogona, a trzeci gracz dokłada `3.5 BTC` na ogon. Obserwujemy $\Delta V_{\text{L2}} = 0$ i $V_{\text{trade}} = 2.0\text{ BTC}$.
   * **Niejednoznaczność algebraiczna:** Nasz bilans masy daje $\Delta V^{\text{nt}} = \Delta V_{\text{L2}} + V_{\text{trade}} = +2.0\text{ BTC}$, co jest algebraicznie **nieodróżnialne** dla dowolnej pary $(V_{\text{add}} = 2.0 + c,\thickspace V_{\text{cancel}} = c)$ dla $c \ge 0$!
   * **Pułapka systemowa:** Nie tylko gubimy $c = 1.5\text{ BTC}$ wycofanej płynności (zaniżając wskaźniki ucieczki), ale dodatkowo możemy wygenerować **fałszywy sygnał natywnego Iceberga** (dla Wątku 2), jeśli przypadkowy *add* innego gracza w tym samym paczkowanym oknie skompensuje egzekucję.

### Klasa B: Fundamentalna Niejednoznaczność Pozycji i Modyfikacji (*Structural Non-Identifiability*)
Te błędy występują **nawet przy nieskończenie szybkich, niepaczkowanych diffach L2 (1000+ Hz)**!

3. **Symetria identycznych klipów MM (*Identical-Clip Indistinguishability*):**
   * **Mechanika błędu:** Na poziomie $p$ stoi sześciu MM z tym samym kwantem `0.500 BTC` na pozycjach $x_1, \dots, x_6$. Przychodzi czysty diff `-0.500 BTC`. L2 zawiera **dokładnie zero bitów informacji**, która z sześciu pozycji zniknęła.
   * **Gdzie nasz prior z L3 ($K_{\text{L3}}$) może zawieść?** W normalnym reżimie $K_{\text{L3}}$ poprawnie obciąża prawdopodobieństwem ogon kolejki ($x_5, x_6$). Jednak w chwili **szoku *adverse selection*** reguła opcji kolejkowej się załamuje i gracze z czoła ($x_1, x_2$) również uciekają — filtr ważony stacjonarnym priorem błędnie przypisuje ucieczkę ogonowi i przeszacowuje trwałość czoła! *(Dlatego* $K_{\text{L3}}$ *musi być warunkowane naszym detektorem strachu MM z Pytania 1!).*

4. **Eksplozja kombinatoryczna *Subset Sum* na poziomach gęstych (psychologicznych):**
   * **Mechanika błędu:** Na okrągłym poziomie (np. `100 000 USD`) stoi 800 zleceń. W jednym paczkowanym diffie znika `-4.20 BTC`. Liczba podzbiorów w kolejce sumujących się do `4.20 BTC` jest astronomiczna — przypisanie pojedynczym cząsteczkom staje się źle uwarunkowane (*ill-posed*), a filtr cząsteczkowy traci zdolność śledzenia pojedynczych drobnych zleceń.

5. **Pułapka częściowego zmniejszenia zlecenia (`Amend Down` z zachowaniem priorytetu FIFO):**
   * **Krytyczny, często pomijany detal silników krypto:** Większość giełd krypto (Binance, Bybit, OKX, Deribit, Coinbase) implementuje regułę: **zmniejszenie rozmiaru zlecenia (`amend down`) ZACHOWUJE oryginalny priorytet czasowy FIFO**, natomiast zwiększenie (`amend up`) traci kolejkę.
   * **Błąd Syntetycznego L3:** Wieloryb stojący na samym czole kolejki ($x = 0$) z `25 BTC` redukuje zlecenie o `-8 BTC` (zostawia `17 BTC` na czele). Dla modelu L2 bez rozpoznania `amend down` wygląda to jak anulowanie `8 BTC` z ogona (lub dopasowanie do innej paczki `8 BTC`). Po kilku takich redukcjach model sądzi, że na czole leży nienaruszony mur `25 BTC`, choć realnie zostało tam `5 BTC`!

### Klasa C: Anomalie Silnika Matchującego i Desynchronizacja Strumieni (*Engine & Execution Artifacts*)

6. **Self-Trade Prevention (STP — tryb `Cancel-Maker`):**
   * **Mechanika błędu:** Duży MM albo fundusz z wieloma strategiami wysyła zlecenie agresywne, które trafia we **własne** zlecenie pasywne leżące w kolejce. Mechanizm STP automatycznie anuluje zlecenie pasywne (często z samego czoła kolejki!), **nie emitując żadnego rekordu `trade`**.
   * **Błąd:** W L2 widać nagły ubytek dokładnie w milisekundzie kontaktu ceny, bez transakcji — detektor myli techniczny STP z *Phantom Pull* lub ucieczką czoła kolejki.

7. **Zlecenia Ukryte / Natywne Icebergi łamiące równanie zachowania masy:**
   * Gdy agresor wchodzi w poziom z ukrytą rezerwą, strumień `trade` generuje wielokrotne matchowania, których suma przekracza widoczny ubytek w L2 ($V_{\text{trade}} > -\Delta V_{\text{L2}}$), albo nawet przekracza cały widoczny poziom $V(p)$. Jeśli filtr Syntetycznego L3 nie wykryje natychmiast „przepełnienia bilansu masy” i nie odetnie tej gałęzi (przekazując ją do detektorów Ciemnej Masy w Wątku 2), współrzędna FIFO $x_i$ staje się ujemna i korumpuje cały profil poziomu.

8. **Asynchroniczność (Jitter) między kanałem `trade` i `depth` w czasie kaskady:**
   * Podczas skoku obciążenia (np. likwidacji) silnik publikacji `depth` potrafi opóźniać się lub wyprzedzać strumień `trade` o `5–50 ms`. Jeśli `depth` pokazuje ubytek z egzekucji, zanim wpadnie odpowiadający mu `trade` (albo poza oknem bufora kredytu), algorytm zalicza go najpierw jako **anulowanie z ogona**, a kilka milisekund później przychodzi `trade`, które drugi raz „ucina” masę **z czoła** (*double-depletion error*).

9. **Strumień `aggTrade` zamiast surowych par matchowania (`raw trade`):**
   * Tam, gdzie giełda nie daje osobnego rekordu na każdą parę `(taker_order_id, maker_order_id)` i łączy je w jeden rekord `aggTrade` na poziomie ceny, cała metoda *Execution-Driven FIFO Slicing* (odczyt wielkości pojedynczych zleceń na czele kolejki z rozbicia jednego sweepa) staje się ślepa.

### Klasa D: Błąd Transferu Domeny z Soczewki L3 (*Cross-Venue Domain Shift*)

10. **Nieprzystawalność struktury opłat i względnego ticka (*Tick-Size & Fee-Tier Mismatch*):**
    * Jeśli kalibrujemy jądro anulowań $K_{\text{L3}}(u, \text{wiek}, q)$ na rynku Spot L3 (np. Coinbase BTC-USD, gdzie tick to `0.01 USD`, prowizja Maker bywa dodatnia i dominują przepływy instytucjonalne USD) i przeniesiemy je bez przeskalowania na Perp USDT (tick `0.10` lub `1.00 USD`, maker rebate lub zero-fee, wysoki lewar), popełnimy systematyczny błąd:
      * Na rynkach „grubego ticka” (*large-tick*, gdzie spread to stale 1 tick, a na BBO leży masa zleceń) **wartość opcyjna czoła kolejki jest wielokrotnie wyższa** niż na rynku „cienkiego ticka” (*small-tick*) — tam czoło anuluje rzadziej, a ogon rotuje znacznie szybciej.
      * Na parach zero-fee (lub z wysokim rebate) stosunek *Churn* do *Sticky* i częstotliwość *Queue Jumping* są o rząd wielkości wyższe.

---

### Jak architektonicznie zamienić te granice w przewagę? (3 mechanizmy obronne Wątku 1)

Zamiast budować kruchy symulator, który udaje 100% pewności co do każdej pozycji w kolejce, proponuję zaprojektować Syntetyczne L3 wokół trzech twardych reguł:

1. **Model Dwuskładnikowy zamiast śledzenia całej kolejki (*Whale-Discrete + Fluid-Continuum*):**
   * Nie próbujmy rozwiązywać problemu *Subset Sum* dla 500 zleceń po `0.02 BTC` — to z góry przegrana walka z entropią.
   * Rozbijamy kolejkę na poziomie $p$ na **(a) Ciągłe Tło Drobnych Zleceń** (opisywane jedynie uśrednioną gęstością wieku i prawdopodobieństwem przeżycia) oraz **(b) Dyskretne Duże Bloki ($q_i > \theta_{\text{anom}}$)**.
   * **Dlaczego to działa świetnie?** Duży blok (np. `18.42 BTC`) jest odporny na kolizje *Subset Sum* i niezwykle rzadko ulega jednoczesnemu znoszeniu się `add+cancel` w jednym oknie paczkowanym! Tam, gdzie dla tradera „Rentgen Vision” jest najwięcej wartości, Syntetyczne L3 ma najwyższą dokładność.

2. **Jawny Wskaźnik Zaufania / Entropii Rekonstrukcji $C_{\text{L3}}(p, t) \in [0, 1]$ z „Kotwiczeniem” (*Re-Anchoring*):**
   * Każdemu poziomowi $p$ towarzyszy dynamiczny licznik wiarygodności $C_{\text{L3}}(p, t)$ (a nie tylko sam punktowy estymator kolejki!):
     * **Entropia rośnie ($C_{\text{L3}} \downarrow$)** wykładniczo wraz ze skumulowanym iloczynem `Churn × okno paczkowania` (miara ryzyka cichej rotacji *add+cancel*) oraz gęstością poziomu (poziomy okrągłe z setkami zleceń).
     * **Następuje natychmiastowy Reset Błędu ($C_{\text{L3}} \uparrow$ — *Re-Anchoring*)**, gdy: (i) poziom wyczyścił się do zera i buduje się od nowa, (ii) przez poziom przeszło częściowe uderzenie surowego `trade` (deterministyczne prześwietlenie czoła!), lub (iii) poziom znalazł się na BBO i wszedł pod obserwację sub-10ms `bookTicker`.
   * Dzięki temu wyższe warstwy systemu (Wątek 6 — pola prawdopodobieństwa, i Wątek 8 — wizualizacja) automatycznie poszerzają przedział niepewności tam, gdzie Syntetyczne L3 jest zamglone, zamiast rysować fałszywie ostre kontury.

3. **Bezwymiarowe Skalowanie Soczewki L3 $\to$ L2 (*Dimensionless Queue Scaling*):**
   * Transfer rozkładu $K_{\text{L3}}$ z giełdy L3 na giełdę L2 nie powinien operować w bezwzględnych BTC ani w dolarach od BBO, lecz w **jednostkach bezwymiarowych mikrostruktury**:
     * głębokość kolejki wyrażona w **liczbie średnich agresywnych transakcji potrzebnych do dotarcia do pozycji $x$**: $\tilde{x} = \frac{x}{\mathbb{E}[q_{\text{trade}}]}$,
     * typ rynku wyrażony parametrem grubości ticka $\Theta_{\text{tick}} = \frac{\Delta_{\text{tick}}}{\sigma_{\text{1s}}}$ (który automatycznie koryguje różnicę między cienkim tickiem `0.01` na Coinbase a grubszym tickiem na Perpie),
     * warunkowanie $K_{\text{L3}}$ chwilowym stanem **Strachu MM** z Pytania 1 (gdy wykryjemy mod paniki $n_{\text{endo}} \to 1$, rozkład prawdopodobieństwa anulowań przesuwa się z ogona ku całemu profilowi kolejki).

---

Dwa świetne kierunki na kolejny krok w Wątku 1 (wybierz, w którą stronę idziemy dalej):
1. **Dalsze zaostrzanie trudnych przypadków brzegowych**, np.:
   * *Cross-Venue Spoofing & Flipping* (spoofer stawia fałszywą ścianę na giełdzie A, żeby nakarmić zlecenie na giełdzie B — jak rozszerzyć nasz filtr kontrfaktyczny $\widehat{\mathcal{R}}\sb{v}$, żeby sam nie został oszukany przez manipulację na giełdzie wiodącej?),
   * albo **Algebra syntezy finalnego pola $P_{\text{real}}(p, t)$** — jak spójnie połączyć *Sticky Core*, *Integrated Threat Dose* $\mathcal{E}$, *Proximity Elasticity* $\eta_{\text{prox}}$, „Ucieczkę Kanarków” i entropię $C_{\text{L3}}$ w jeden odporny estymator probabilistyczny.
2. **Przejście do Krytycznej Selekcji i Krystalizacji Modułu Wątku 1** — odsiewamy słabsze / redundantne estymatory, wybieramy twardy rdzeń narzędzi i budujemy oficjalną **Kartę Specyfikacji Modułu Wątku 1** (zgodną z punktem 7 [MASTER_HUB_Architektura_i_Ksiega_Zjawisk.md](file:///home/antigravity/upload/MASTER_HUB_Architektura_i_Ksiega_Zjawisk.md)).


---

## Tura 3 — Użytkownik

Optimal Transport (Migracja vs. przypadek): „Jak odróżnić sytuację, gdy ten sam podmiot przesuwa blok 40 BTC po drabince (migracja intencjonalna), od sytuacji, gdy jeden MM anulował 40 BTC, a inny wystawił podobny rozmiar obok? Jakie niezmienniki czasowe, wolumenowe lub międzygiełdowe to zdradzają?”
Spoofing vs. Flipping (Vacuum-Assisted Ignition): „Jakie mikro-zdarzenia na 10–100 ms przed zniknięciem ściany odróżniają klasyczny blef/ucieczkę obronną od celowego wycofania własnej ściany tuż przed własnym agresywnym sweepem w otwartą próżnię?”
Queue Jumping jako meta-wskaźnik: „Czy zachowanie drobnych botów ustawiających się 1–2 ticki przed dużą ścianą (pennying) oraz moment ich nagłej ucieczki ma wyższą moc wyprzedzającą niż sama ściana? Jak policzyć ‘indeks zaufania innych algorytmów do ściany’?”

## Tura 3 — Asystent

To trzy kluczowe testy „odporności na rzeczywistość” dla architektury Wątku 1 — w każdym z nich proste heurystyki generują masę fałszywych sygnałów, jeśli nie oprzemy ich o twarde niezmienniki silników HFT i rachunek wiarygodności. Rozłóżmy je po kolei.

---

## 1. Optimal Transport: Migracja tego samego bloku (40 BTC) vs. przypadek dwóch różnych MM

Klasyczny Optimal Transport ma fundamentalną wadę: **zawsze** stara się połączyć zniknięcie masy na $p$ z pojawieniem się masy na $q$, jeśli oba poziomy leżą blisko siebie. Przy okrągłych rozmiarach (np. `40.000 BTC`) to prosta droga do halucynowania „migracji”, gdy w rzeczywistości MM #1 wyszedł z rynku, a MM #2 niezależnie wszedł obok.

Rozwiązanie: w Niezbalansowanym Transporcie Optymalnym (*Unbalanced OT*) zastępujemy arbitralny koszt przeniesienia **Log-Współczynnikiem Wiarygodności Tożsamości (*Identity Bayes Factor*)** $\ln \Lambda_{\text{id}}(p \to q, \delta t)$, testującym hipotezę $H_1$ (ten sam podmiot) przeciwko hipotezie zerowej $H_0$ (dwaj niezależni gracze z tła Poissona o intensywności $\lambda_{\text{bg}}(q){}$):

$$
\ln \Lambda_{\text{id}}(p \to q, \delta t) = \underbrace{\ln \frac{f_{\text{RTT}}(\delta t)}{\lambda_{\text{bg}}(q_q)}}\sb{\text{1. Czas i atomowość}} + \underbrace{I_{\text{vol}}(q_p, q_q, p, q)}\sb{\text{2. Samoinformacja rozmiaru}} + \underbrace{\ln \frac{P(\text{seq}, \text{trig} \mid H_1)}{P(\text{seq}, \text{trig} \mid H_0)}}\sb{\text{3. Trajektoria i wyzwalacz}}
$$

Jeśli $\ln \Lambda_{\text{id}} < \theta_{\text{id}}$, Unbalanced OT **celowo odrzuca połączenie** (rozbija zdarzenie na `kill(p)` + `birth(q)` i **nie przenosi** dawki zagrożenia $\mathcal{E}$ na nowy poziom). Na $\Lambda_{\text{id}}$ składają się cztery klasy niezmienników:

### A. Niezmienniki czasowe i silnikowe (`sequence_id` oraz asymetria znaku $\delta t = t_{\text{add}} - t_{\text{cancel}}$)
* **Atomowy `amend` ($\delta t = 0$, $\Delta\text{seq} \in \lbrace0, 1\rbrace$):** Na giełdach wspierających natywną modyfikację ceny zlecenia oba zdarzenia lądują w tym samym komunikacie/sekwencji silnika. Prawdopodobieństwo przypadkowej kolizji dwóch rzadkich bloków `40 BTC` w jednym pakiecie `< 1 ms` wynosi $\sim 10^{-6}$.
* **Asymetria przyczynowa `cancel -> new` ($\delta t > 0$):** Dwaj niezależni MM są statystycznie **symetryczni względem zera** ($P(\delta t > 0) \approx P(\delta t < 0){}$). Pojedynczy podmiot ograniczony depozytem zabezpieczającym (*margin*) lub limitem ryzyka wysyła `cancel`, czeka na ACK (albo wysyła `cancel` i `new` kolejno w jednym buforze TCP/FIX), co tworzy **ostry, jednostronny pik w oknie RTT $\delta t \in [0.2, 8]\text{ ms}$**. *(Podmioty z nadmiarem marginu potrafią wysłać `new -> cancel` z* $\delta t \in [-2, 0)\text{ ms}$*, ale nadal tworzą skrajnie wąski, powtarzalny pik, podczas gdy niezależni gracze dają płaski rozkład w całym oknie obserwacji).*

### B. Niezmienniki wolumenowe (Samoinformacja mantysy, Nominał USD, Reszta po fillu)
* **Entropia rozmiaru (*Shannon Self-Information* $I(q) = -\log_2 P_{\text{emp}}(q){}$):** Rozmiar `40.000000 BTC` ma bardzo niską samoinformację (ulubiony kwant wielu graczy), więc **sam z siebie nie wystarcza** do uznania migracji. Natomiast rozmiar z charakterystyczną mantysą ułamkową (`39.7418 BTC -> 39.7418 BTC`) ma ogromne $I(q)$ — trafienie tej samej 4-cyfrowej końcówki przez innego gracza w sąsiednim milisekundowym oknie jest niemal niemożliwe.
* **Prawo zachowania nominału USD ($p \cdot q_p \approx q \cdot q_q$):** Algorytmy kwotujące w stałym budżecie dolarowym (np. `4 000 000 USD`) przy skoku ceny w górę z `99 800` na `100 000` *zmniejszają* ilość BTC z `40.0802` na `40.0000 BTC`. Ścisła ujemna korelacja rozmiaru BTC z ceną z dokładnością do 1 kroku lota (`lot_size`) jest niemal stuprocentowym podpisem jednego algorytmu.
* **„Złoty dowód” — Przeniesienie reszty po częściowym uderzeniu (*Partial-Fill Carryover*):** Jeśli blok `40.000 BTC` na $p$ został wcześniej nadgryziony przez `trade` o `2.831 BTC` (zostało `37.169 BTC`), a chwilę później dokładnie `37.169 BTC` znika z $p$ i pojawia się na $q$, to tożsamość jest pewna niemal w `100%` — tylko pierwotny właściciel miał na liczniku dokładnie tę resztę.

### C. Niezmiennik zachowania po skoku i wielokrokowości (*Multi-Hop Tracklet & Behavioral Continuity*)
* **Reguła „tymczasowej hipotezy” dla okrągłych bloków:** Przy pojedynczym skoku okrągłego `40.000 BTC` z $\delta t > 5\text{ ms}$ nie przypisujemy jeszcze pełnej tożsamości. Dopiero **łańcuch $K \ge 2\text{--}3$ skoków** ($p_0 \to p_1 \to p_2$) o spójnym kroku/offsetcie od Microprice i tym samym rytmie opóźnień redukuje prawdopodobieństwo przypadku wykładniczo jak $P(H_0)^K$.
* **Test ciągłości „charakteru” bloku:** Jeśli blok `40 BTC` przed skokiem był statyczny (niski *Churn*, odporny na mikro-drgania indeksu), a rzekomo „przeniesione” `40 BTC` na nowym poziomie zaczyna nerwowo drgać z każdym tickiem BBO — wykrywamy **zmianę właściciela** (dwa różne silniki).

### D. Niezmienniki międzygiełdowe (*Cross-Venue Trigger & Fiber-Optic Echo*)
* **Stała latencja reakcji na lidera:** Każdy MM ma własny stały czas reakcji $\delta_v$ na zmianę zewnętrznego indeksu $\Delta F_{-v}$ oraz własny próg wyzwolenia. Jeśli `40 BTC` znika dokładnie `2.3 ms` po ticku na giełdzie wiodącej o `+15 USD` i ląduje o `+15 USD` wyżej, to silnie wspiera $H_1$.
* **Lustrzane echo multi-venue:** Instytucjonalni MM i wieloryby często przesuwają swoje ściany synchronicznie na 2–3 giełdach w oknie fizycznej propagacji światłowodu między serwerowniami giełd (np. `1–6 ms`) — równoległa migracja podobnego nominału na dwóch giełdach niemal wyklucza przypadek.

---

## 2. Spoofing / Obronna Ucieczka vs. Flipping (*Vacuum-Assisted Ignition*) w oknie `10–100 ms` przed zniknięciem ściany

Samo wycofanie ściany + agresywny sweep w Flippingu trwa często `0–15 ms` — za szybko na reakcję post-factum. Kluczem jest więc wychwycenie **fazy uzbrajania pułapki (`10–100 ms`, a często już `50–500 ms` przed detonacją)**.

Weźmy dla jasności **dużą ścianę Ask `80 BTC` na poziomie $p^{\ast}$** i rozróżnijmy trzy procesy tuż przed jej zniknięciem:
1. **Klasyczny Spoofing:** ściana Ask ma *zepchnąć cenę w dół*, żeby właściciel tanio kupił na Bidzie.
2. **Phantom Pull (Obronna ucieczka MM):** rynek wybija w górę, MM ucieka przed *adverse selection*.
3. **Flipping (*Vacuum-Assisted Ignition*):** właściciel ściany Ask trzyma ją jako tamę, by wyhodować próżnię za plecami i wciągnąć shortujących przed ścianę — za chwilę sam skasuje `80 BTC` i wystrzeli sweep kupna w górę.

Oto **pięć mikro-zdarzeń w oknie `[-100 ms, 0 ms]`**, które zdradzają Flipping przed zniknięciem ściany:

### 1. „Gotowanie pod pokrywką” po stronie przeciwnej (*Pre-Ignition Bid Compression*)
* **W Spoofingu (Ask spycha w dół):** w ostatnich `10–100 ms` cena odsuwa się w dół od ściany Ask, agresywna sprzedaż bije w **Bid**, a sama ściana Ask znika dopiero `1–30 ms` **po** wypełnieniu pasywnego Bidu spoofera.
* **W Flippingu (tama pod wystrzał w górę):** mimo gigantycznego nawisu Ask `80 BTC` (który w normalnym arkuszu powinien zgnieść Microprice w dół!), **cena odmawia spadku i przykleja się na `1 tick` pod ścianą Ask**. Na Bidzie tuż pod spodem (`p* - 1` do `p* - 3`) narasta twarde, nie-migoczące podparcie (*Bid Compression against the Cap*), które bez cofania wchłania wszystkie sprzedaże pod ścianą. Ta dywergencja (ogromny Ask + absolutna niemożność spadku ceny + twardy Bid zamykający spread do `1 ticka`) to najbardziej charakterystyczny podpis kociołka pod ciśnieniem.

### 2. Endogeniczność względem zewnętrznego indeksu $\Delta F_{-v}$
* **W Obronnej Ucieczce (Phantom Pull):** na `2–15 ms` *przed* zniknięciem lokalnej ściany giełdy wiodące już ruszyły w górę ($\Delta F_{-v} > 0$) albo widać globalną falę ucieczek po stronie Ask (Mod Dylatacji + rosnące zarażanie $n_{\text{endo}} \to 1$ z naszego poprzedniego kroku).
* **W Flippingu:** zewnętrzny indeks stoi w miejscu ($\Delta F_{-v} \approx 0$) — to *lokalna* ściana jest zapalnikiem! *(Uwaga na przypadek Multi-Venue Flippera: jego własny sweep na szybszej giełdzie może wyprzedzić lokalne wycofanie o `2–10 ms`, ale różnica wobec Phantom Pull pozostaje wyraźna — na szybszej giełdzie startuje wtedy nagły, izolowany **agresywny sweep kupna**, nie wcześniejszy dryf pasywny).*

### 3. Nienaturalne „Zamarznięcie” Ściany + Czyszczenie Próżni za Plecami (*Stiff Cap + Vacuum Carving*)
* **W Obronnej Ucieczce:** gdy cena zbliża się do `p*`, stresujący się MM zwykle **redukuje ekspozycję schodkowo** (`amend down`: `80 -> 55 -> 25 -> 0`, czyli $\eta_{\text{prox}} > 0$) albo ucieka na `2–4 ticki` przed kontaktem.
* **W Flippingu:**
  * Ściana `80 BTC` jest **nienaturalnie sztywna** ($\eta_{\text{prox}} \approx 0$, zerowe redukcje rozmiaru i brak migotania) nawet wtedy, gdy cena wciska się w nią na `1 tick` — Flipper nie może zmniejszyć tamy przed milisekundą zero, żeby nie spłoszyć shortów przed ścianą!
  * Jednocześnie **bezpośrednio za ścianą (`p* + 1 .. p* + 15 ticków`) istnieje głęboka próżnia** (*Wall-to-Backing Vacuum Ratio* $\mathcal{V}\sb{\text{vac}} = \frac{V(p^{\ast})}{\sum_{k=1}^{10} V(p^{\ast}+k)} \gg 1$), a w oknie `[-100 ms, -10 ms]` często widać dodatkowe **endogeniczne czyszczenie** dalszych Asków za ścianą (Flipper zdejmuje resztę własnych ofert za plecami lub czeka na moment minimalnego oporu w próżni).

### 4. Nasycenie „Paliwa Pułapki” przed ścianą (*Short Crowding Saturation*)
* W ostatnich `50–300 ms` przed ścianą Ask gromadzą się pasywni shortujący (skoczkowie *pennying* na `p* - 1`) oraz serie małych agresywnych sprzedaży testujących sufit — to przyszłe krótkie Stop-Lossy, które napędzą wybicie! W ostatnich `10–40 ms` napływ świeżych sprzedaży pod ścianą nagle wygasa (rynek „wyczerpał chętnych do shortowania pod mur”) — to ekonomiczny punkt spustowy detonacji.

### 5. Mikro-Sondowanie (*Pre-Ignition Ping*) i „Cisza Przed Pakietem”
* Na `10–40 ms` przed wycofaniem ściany często pojawia się mikro-transakcja agresywna (`0.001–0.05 BTC`) sprawdzająca, czy na czele poziomu `p*` lub `p* - 1` nie przyczaił się ukryty iceberg innego wieloryba, który mógłby zablokować sweep. Równolegle na samej ścianie `p*` zapada **absolutna cisza aktualizacyjna (`Churn = 0`)** — tuż przed wysłaniem zsynchronizowanego pakietu `cancel(p*) + IOC buy sweep`.

| Mikro-zdarzenie w `[-100 ms, 0 ms]` | Klasyczny Spoofing (Ask blefuje w dół) | Phantom Pull (Obronna ucieczka MM) | Flipping / Vacuum Ignition (wystrzał w górę) |
| :--- | :--- | :--- | :--- |
| **Zewnętrzny indeks $\Delta F_{-v}$** | Stoi lub spada | **Już rośnie** (wyprzedza pull) | Stoi ($\Delta F_{-v} \approx 0$ — endogeniczne) |
| **Cena i Bid pod ścianą Ask** | Cena cofa się; agresja bije w **Bid** | Cena pędzi w górę; Bid rozproszony | **Cena przyklejona na `1 tick` pod ścianą**; twarda kompresja Bidu wchłania sprzedaże |
| **Dynamika ściany $V(p^{\ast})$** | Pulsuje lub schodzi lekko niżej | Topnieje stopniowo ($\eta_{\text{prox}} > 0$) | **Zamarznięta `100%` sztywność** aż do `t = 0`, potem znika jednym cięciem |
| **Strefa ZA ścianą (`p*+1..+15`)** | Normalna głębia | Fala ucieczek wielu MM (dylatacja) | **Głęboka, statyczna lub czyszczona próżnia** ($\mathcal{V}\sb{\text{vac}} \gg 1$) |
| **Moment detonacji `[0, +15 ms]`** | Znika po fillu na **Bidzie**; brak sweepa | Znika przed kontaktem / po ukąszeniu; brak własnego sweepa | `100%` pull synchroniczny z **własnym agresywnym sweepem kupna** w próżnię |

W systemie dzielimy to na dwa odrębne wyjścia: **Wskaźnik Uzbrojenia Pułapki ($\mathcal{S}\sb{\text{arm}}$)** działający z wyprzedzeniem `10–500 ms` oraz **Detektor Zapłonu ($\mathcal{I}\sb{\text{flip}}$)** potwierdzający koincydencję `pull + sweep` w `[-2 ms, +15 ms]`.

---

## 3. Queue Jumping (*Sub-tick Pennying*) jako meta-wskaźnik i „Indeks Zaufania Algorytmów do Ściany”

### Czy zachowanie skoczków ma wyższą moc wyprzedzającą niż sama ściana?
**Tak — ale z ostrą asymetrią między fazą gromadzenia a fazą ucieczki:**
1. **Faza gromadzenia się skoczków (umiarkowana moc potwierdzająca):** Boty pennyingowe można podzielić na „proste” (skaczą ślepo przed każdy duży słupek L2 — dadzą się więc złapać również na spoofing i Flipping!) oraz „inteligentne” (weryfikują wielogiełdową toksyczność i wiarygodność poziomu). Samo pojawienie się masy przed ścianą nie dowodzi jeszcze jej autentyczności.
2. **Faza nagłej ucieczki skoczków (*Canary Flight*) — ZNACZNIE wyższa moc wyprzedzająca niż sama ściana!**
   * **Ekonomia „darmowej opcji”:** Dla 30–100 niezależnych firm HFT postawienie małego zlecenia `1–2 ticki` przed wielką ścianą $p^{\ast}$ (np. Bid `100 BTC`) to niemal darmowa opcja put o koszcie 1 ticka — zgarniają spread, a w razie czego zrzucają towar w ścianę `1 tick` niżej.
   * Każda z tych firm ma własne kolokacyjne źródła sygnałów (CME, opcje, wielogiełdowe modele *toxic flow*, własne bazy odcisków spooferów), których pojedynczy obserwator może nie widzieć.
   * Dlatego jeśli **wiele niezależnych botów jednocześnie w panice porzuca tę darmową opcję**, podczas gdy sama ściana $p^{\ast}$ **wciąż stoi nienaruszona** — dostajemy zagregowane wotum nieufności całego ekosystemu HFT, wyprzedzające pęknięcie lub wycofanie ściany o **dziesiątki do setek milisekund**.

### Jak matematycznie policzyć „Indeks Zaufania Algorytmów do Ściany” ($\mathcal{T}\sb{\text{crowd}}(p^{\ast}, t) \in [-1, +1]$)?

Najpierw definiujemy **adaptacyjną strefę pasożytniczą (buforową)** przed ścianą $p^{\ast}$:

$$
\mathcal{Z}\sb{\text{front}}(p^{\ast}, t) = \big[p^{\ast} \mp 1\text{ tick},\thickspace p^{\ast} \mp k_{\text{buf}}(\text{spread}, \sigma_{\text{loc}})\big]
$$

*(nie na sztywno `1–2 ticki`, bo przy szerokim spreadzie w zmienności skoczkowie stoją `3–5 ticków` przed ścianą!)*.

Następnie budujemy $\mathcal{T}\sb{\text{crowd}}(p^{\ast}, t)$ z **czterech komponentów** (w tym zabezpieczenia przed manipulacją *Self-Pennying*, gdy sam spoofer stawia 10 własnych małych zleceń przed ścianą):

1. **Różnorodność i Autentyczność Tłumu (*Parasitic Crowd Diversity* $D_{\text{front}}$ — filtr *Self-Pennyingu*):**
   * Z Syntetycznego L3 i surowych przyjść w $\mathcal{Z}\sb{\text{front}}$ liczymy efektywną liczbę niezależnych zleceń $\widehat{N}\sb{\text{front}}$, odwrotny indeks Herfindahla ich rozmiarów ($H_{\text{size}}^{-1}$) oraz **rozrzut czasowy pojawienia się po narodzinach ściany** ($\text{IQR}(\Delta t_{\text{join}}){}$).
   * *Prawdziwy tłum HFT:* różne rozmiary paczek, zróżnicowane opóźnienia dołączania (`2–60 ms` — różne latencje różnych firm).
   * *Self-Pennying jednego spoofera:* seria zleceń o niskiej entropii rozmiarów wrzucona w ciasnym pakiecie `< 2 ms` razem ze ścianą $\implies$ $D_{\text{front}} \to 0$ (brak premii zaufania!).

2. **Względna Lepkość Tarczy (*Shield Stickiness Ratio* $S_{\text{front}}$):**
   * Porównujemy *Duty Cycle* oraz opór przed ucieczką przy zbliżaniu ceny ($\eta_{\text{prox}}$) w strefie $\mathcal{Z}\sb{\text{front}}$ z lokalną normą BBO bez ściany w tle.
   * Jeśli skoczkowie w $\mathcal{Z}\sb{\text{front}}$ **trzymają zlecenia pewniej i z wyższym *Duty Cycle*** niż na pustym BBO, ich modele faktycznie traktują $p^{\ast}$ jako realne ubezpieczenie.

3. **Dywergencja Ucieczki Kanarków (*Canary Flight Divergence* $\mathcal{F}\sb{\text{canary}}$ — główny sygnał wyprzedzający!):**
   * W układzie współporuszającym $\tilde{p}$ (po odfiltrowaniu zdrowego repricingu pod indeks $\Delta F_{-v}$!) mierzymy w oknie $\Delta t \in [10, 100]\text{ ms}$ różnicę między endogenicznym tempem ucieczki strefy buforowej a tempem ucieczki samej ściany, ważoną **koherencją anulowań** (współczynnik Fano $F_{\text{front}} = \text{Var}(N_{\text{cancel}})/\mathbb{E}[N_{\text{cancel}}]$):

   $$\mathcal{F}\sb{\text{canary}}(p^{\ast}, t) = \left[\frac{V_{\text{pull, endo}}^-(\mathcal{Z}\sb{\text{front}}, \Delta t)}{V(\mathcal{Z}\sb{\text{front}}, t - \Delta t)} - \frac{V_{\text{pull, endo}}^-(p^{\ast}, \Delta t)}{V(p^{\ast}, t - \Delta t)}\right] \cdot \tanh\left(\frac{\max(0,\thinspace F_{\text{front}} - 1)}{F_0}\right)$$

   * Gdy `60–90%` bufora znika endogenicznie w jednym zsynchronizowanym rzucie ($F_{\text{front}} \gg 1$), a ściana $p^{\ast}$ dalej stoi nietknięta $\implies$ $\mathcal{F}\sb{\text{canary}}$ eksploduje w górę i gwałtownie tnie zaufanie do ściany.

4. **Gotowość do Odbudowy po Mikrokontakcie (*Post-Touch Re-Pennying* $R_{\text{re}}$):**
   * Jeśli agresywne zlecenie zdmuchnie warstwę skoczków z `p* ∓ 1`, obserwujemy kolejne `50–200 ms`:
     * szybki powrót nowych niezależnych skoczków przed ścianę ($R_{\text{re}} \uparrow$) $\implies$ rynek nadal wierzy, że ściana wytrzyma;
     * **Syndrom Nagiej Ściany (*Exposed Wall Syndrome*, $R_{\text{re}} \approx 0$)** mimo wolnego ticka przed ścianą $\implies$ skoczkowie nie chcą już dotykać poziomu kijem, co jest skrajnie silnym zwiastunem rychłego przełamania lub wycofania ściany!

**Interpretacja skonsolidowanego indeksu $\mathcal{T}\sb{\text{crowd}}(p^{\ast}, t) \in [-1, +1]$:**
* **Dodatni ($+0.3$ do $+1.0$):** autentyczny, zróżnicowany, lepki tłum z szybkim *re-pennyingiem* $\implies$ silna premia dla prawdopodobieństwa realności ściany $P_{\text{real}}(p^{\ast})$.
* **Bliski $0$:** brak tarczy lub zidentyfikowany *Self-Pennying* $\implies$ neutralność / ostrożność.
* **Gwałtownie ujemny ($-0.3$ do $-1.0$):** zsynchronizowana Ucieczka Kanarków ($\mathcal{F}\sb{\text{canary}} \gg 0$) lub *Exposed Wall Syndrome* $\implies$ alarm wyprzedzający przełamanie/pull ściany, zanim jeszcze zmieni się jej widoczny rozmiar w L2.

---

### Następny krok w Wątku 1

Mamy już rozpracowaną niemal całą mechanikę głęboką Wątku 1. Zostały nam dwie decyzje przed krystalizacją:
1. Czy chcesz jeszcze krótko rozpracować **Algebrę Syntezy końcowego pola $P_{\text{real}}(p, t)$** (jak bezpiecznie połączyć *Sticky Core*, dawkę zagrożenia $\mathcal{E}$, $\eta_{\text{prox}}$, $\kappa_{\text{bite}}$, entropię $C_{\text{L3}}$ i Indeks Zaufania $\mathcal{T}\sb{\text{crowd}}$ bez podwójnego zliczania skorelowanych sygnałów) oraz **odporność na *Cross-Venue Spoofing*** (gdy manipulowana jest sama giełda wiodąca)?
2. Czy przechodzimy już do **Krytycznej Selekcji narzędzi Wątku 1** i wygenerowania oficjalnej **Karty Specyfikacji Modułu Wątku 1** (zgodną z sekcją 7 [MASTER_HUB_Architektura_i_Ksiega_Zjawisk.md](file:///home/antigravity/upload/MASTER_HUB_Architektura_i_Ksiega_Zjawisk.md))?


---

## Tura 4 — Użytkownik

@[Quote] tak jez poglebiaj temat ; @[Quote]

> Czy chcesz jeszcze krótko rozpracować Algebrę Syntezy końcowego pola Preal(p,t) (jak bezpiecznie połączyć Sticky Core, dawkę zagrożenia E, ηprox, κbite, entropię CL3 i Indeks Zaufania Tcrowd bez podwójnego zliczania skorelowanych sygnałów) oraz odporność na Cross-Venue Spoofing (gdy manipulowana jest sama giełda wiodąca)?

> albo Algebra syntezy finalnego pola Preal(p,t) — jak spójnie połączyć Sticky Core, Integrated Threat Dose E, Proximity Elasticity ηprox, „Ucieczkę Kanarków” i entropię CL3 w jeden odporny estymator probabilistyczny.

## Tura 4 — Asystent

Wejdźmy głęboko w oba te filary — to one spinają wszystkie rozproszone detektory Wątku 1 w jeden odporny, dobrze skalibrowany silnik probabilistyczny, odporny zarówno na nadmierną pewność siebie (*overconfidence*), jak i na manipulację giełdą referencyjną.

---

## 1. Algebra Syntezy finalnego pola $P_{\text{real}}(p, t)$

### Dlaczego naiwne ważenie lub klasyczny Naiwny Bayes zawodzą?
W mikrostrukturze dwa błędy niszczą większość estymatorów wiarygodności ściany:
1. **Podwójne zliczanie skorelowanych sygnałów (*Collinearity Collapse*):** Gdy nadciąga toksyczna fala, jednocześnie spada $V_{\text{sticky}}/V$, rośnie $\eta_{\text{prox}}$, narasta strach MM ($n_{\text{endo}}$) i uciekają kanarki. Pomnożenie tych czynników jako niezależnych zlicza ten sam szok 3–4 razy, wyrzucając skrajnie źle skalibrowane $P_{\text{real}} \approx 0.0001$ nawet przy drobnym zawahaniu.
2. **Mylenie „braku informacji” z „dowodem na blef”:** Ściana stojąca daleko od ceny ($\mathcal{E} \approx 0$) na zatłoczonym, okrągłym poziomie o niskim zaufaniu Syntetycznego L3 ($C_{\text{L3}} = 0.2$) **nie jest fałszywa** — jest *nieprzetestowana* (wysoka niepewność epistemiczna). Z kolei ściana przyłapana na *Cross-Side Fill-to-Pull* albo z $\kappa_{\text{bite}} = 30$ jest *udowodnioną iluzją* ($P_{\text{real}} \to 0$ przy niskiej niepewności).

### Rozwiązanie: Hierarchiczny Estymator Beta / Log-Odds z Ortogonalizacją Faz

Rozdzielamy **masę bazową** $V_{\text{sticky}}(p, t)$ od **rozkładu prawdopodobieństwa jej przetrwania**, który zapisujemy jako dwuparametrowy rozkład Beta (średnia + precyzja / niepewność epistemiczna):

$$
P_{\text{real}}(p, t) \sim \text{Beta}\big(\alpha(p, t),\thinspace \beta(p, t)\big), \qquad \widehat{P}\sb{\text{real}} = \frac{\alpha}{\alpha + \beta}, \qquad U_{\text{epist}} = \frac{1}{\alpha + \beta + 1}
$$

* **Świeża ściana daleko od ceny:** $(\alpha, \beta) = (1.5, 1.5) \implies \widehat{P}\sb{\text{real}} = 0.50$, ale wysokie $U_{\text{epist}}$ („nieznana / niezweryfikowana”).
* **Zweryfikowany mur ($\mathcal{E} \gg 0$, stabilne kanarki):** $(\alpha, \beta) = (18, 2) \implies \widehat{P}\sb{\text{real}} = 0.90$, niskie $U_{\text{epist}}$ („twardy rdzeń”).
* **Udowodniony blef / skok $\kappa_{\text{bite}}$:** $(\alpha, \beta) = (1.5, 25) \implies \widehat{P}\sb{\text{real}} = 0.06$, niskie $U_{\text{epist}}$ („potwierdzona iluzja”).

Bazowy logarytm szans (*Log-Odds*) $\ell_{\text{base}}(p, t) = \ln \frac{\widehat{P}\sb{\text{real}}^{\text{base}}}{1 - \widehat{P}\sb{\text{real}}^{\text{base}}}$ budujemy sekwencyjnie w **trzech rozłącznych fazach**, stosując cztery mechanizmy chroniące przed podwójnym zliczaniem:

$$
\ell_{\text{base}}(p, t) = \underbrace{\ell_0(d_\sigma, q, \mathcal{R})}\sb{\text{Prior strukturalny}} + \underbrace{\Delta\ell_{\text{dose}}(\mathcal{E})}\sb{\text{Faza A: Przeszłość}} + \underbrace{\Delta\ell_{\text{approach}}(\eta_{\text{prox}}^{\perp}, \mathcal{T}\sb{\text{crowd}}^{\perp})}\sb{\text{Faza B: Zbliżanie}} + \underbrace{\Delta\ell_{\text{contact}}(\kappa_{\text{bite}})}\sb{\text{Faza C: Kontakt}}
$$

#### Mechanizm 1: Ortogonalizacja ról (każdy sygnał wnosi wyłącznie *nową* informację!)
* **Dawka zagrożenia $\mathcal{E}$ (Faza A — całka przeszłości $s < t$):** nagradza wyłącznie przetrwaną ekspozycję na ryzyko z przeszłości; podnosi $\alpha$ i zmniejsza niepewność $U_{\text{epist}}$.
* **Elastyczność zbliżeniowa $\eta_{\text{prox}}^{\perp}$ (Faza B — tylko gdy $\dot{d}\sb \\sigma < 0$):** liczona w układzie współporuszającym $\tilde{p}$ (po odfiltrowaniu repricingu). Ubytek wolumenu obniża *masę* $V_{\text{sticky}}$ liniowo, podczas gdy $\eta_{\text{prox}}^{\perp}$ aktualizuje *prawdopodobieństwo przetrwania pozostałej jeszcze reszty* — nie karzemy więc tej samej ucieczki dwukrotnie.
* **Indeks Zaufania Algorytmów $\mathcal{T}\sb{\text{crowd}}^{\perp}$ / $\mathcal{F}\sb{\text{canary}}$ (Faza B — informacja zewnętrzna):** ponieważ $\mathcal{F}\sb{\text{canary}}$ jest z definicji **różnicą** (ucieczka bufora minus ucieczka samej ściany), jest z konstrukcji ortogonalny do zachowania samej ściany! Jeśli ściana już ucieka, $\mathcal{F}\sb{\text{canary}} \approx 0$ i nie powiela sygnału $\eta_{\text{prox}}^{\perp}$.
* **Pierwsze ukąszenie $\kappa_{\text{bite}}$ (Faza C — wyłącznie dla $d = 0$):** do momentu kontaktu wynosi dokładnie `0`. Po pierwszym częściowym fillu przejmuje dominującą wagę dowodową, nadpisując wcześniejsze hipotezy dystansowe twardym testem empirycznym.

#### Mechanizm 2: Temperowanie Epistemiczne przez Entropię Syntetycznego L3 ($C_{\text{L3}}$)
Wskaźnik zaufania rekonstrukcji kolejki $C_{\text{L3}}(p, t) \in [0, 1]$ **nie obniża średniej $\widehat{P}\sb{\text{real}}$** (słaba widoczność kolejki nie znaczy, że ściana jest fałszywa!). Pełni rolę **wykładnika temperującego siłę dowodów** opartych na historii L2/L3 (czyli $\mathcal{E}$ oraz rozróżnienia wielkości zleceń):

$$
\Delta\ell_{\text{L2, eff}} = C_{\text{L3}}(p, t)^\gamma \cdot \Delta\ell_{\text{L2, raw}}, \qquad \Delta\nu_{\text{eff}} = C_{\text{L3}}(p, t) \cdot \Delta\nu_{\text{raw}}
$$

Gdy na okrągłym poziomie (np. `100 000 USD`) szaleje cicha rotacja `add+cancel` i $C_{\text{L3}} \to 0.2$, model automatycznie cofa estymator w stronę prioru i podnosi $U_{\text{epist}}$. Natomiast bezpośrednie obserwacje z kontaktu ($\kappa_{\text{bite}}$) oraz jawny *Cross-Side Fill-to-Pull* nie zależą od historii FIFO i zachowują pełną wagę.

#### Mechanizm 3: Korekta Korelacji Resztkowej (*Correlated Log-Opinion Pool*)
Aby uwzględnić resztkową dodatnią korelację $\bar{\rho}$ między estymatorami w okresach stresu, łączną aktualizację z grupy $M$ kanałów skalujemy współczynnikiem redundancji $w_{\text{eff}} = \frac{1}{1 + (M - 1)\bar{\rho}}$ (kalibrowanym w Wątku 7 przez minimalizację *Log-Loss* / *Brier Score*, dzięki czemu $\widehat{P}\sb{\text{real}} = 0.80$ oznacza empirycznie ~80% przeżywalności przy kontakcie).

#### Mechanizm 4: Nieliniowa Bramka Wetująca Gier Pasywnych (*Noisy-OR Veto*)
Gry manipulacyjne nie mogą być „przegłosowane” przez sam wiek ściany ani tłum naiwnych kanarków. Dlatego prawdopodobieństwa aktywnych gier działają poza sumą Log-Odds jako multiplikatywne weto:

$$
P_{\text{real}}^{\text{final}}(p, t) = \widehat{P}\sb{\text{real}}^{\text{base}}(p, t) \cdot \Big(1 - P_{\text{spoof/layer}}(p, t)\Big) \cdot \Big(1 - P_{\text{flip-arm}}(p, t)\Big)
$$

*Ważna semantyka dla Wątku 6 i 8:* gdy zadziała czynnik $(1 - P_{\text{flip-arm}})$, kapitał na poziomie $p^{\ast}$ nie „znika” z obrazu — zmienia znak z **bariery tłumiącej** na **zapalnik wybicia w stronę tej ściany**.

---

## 2. Odporność na *Cross-Venue Spoofing* (Gdy manipulowana jest sama giełda wiodąca)

### Anatomia problemu (Zatrucie układu współporuszającego $\tilde{p}$)
Wyrafinowany spoofer chce tanio kupić `50 BTC` na giełdzie B (np. Perp lub Coinbase). Zamiast stawiać fałszywy Ask na giełdzie B, wrzuca ogromną drabinkę Ask na **giełdzie wiodącej A** (np. Binance Spot/Perp), spychając jej Microprice o `-15 USD` bez realnych sprzedaży.
* MM na giełdzie B widzą ruch na giełdzie A i w `2–6 ms` przeliczają kwotowania w dół $\implies$ spoofer zbiera tanie fille na B, a po `15–40 ms` kasuje ścianę na A.
* **Luka naiwnego modelu:** Jeśli nasz układ współporuszający $\tilde{p} = p - F_{-v}$ liczy $F_{-v}$ jako średnią ważoną wolumenem zdominowaną przez giełdę A, to manipulacja na A **zatruwa układ odniesienia**. Na giełdzie B nasz filtr uznałby ucieczkę Bidów za „zdrowy repricing”, a na giełdzie A echo spadku z B mogłoby zamaskować endogeniczność anulowania!

### 5-warstwowa architektura obrony w Wątku 1

#### 1. Konsensus Odporny na Manipulację L2 (*Spoof-Resistant Fair Value* $F^{\ast}\sb{\text{clean}}$)
Układ współporuszający $\tilde{p}$ budujemy z $N$ giełd (Spot USD + Perp USDT) w dwóch warstwach:
* **Estymator Mediano-Huberowski (*Trimmed / Huber Weighted Mid*):** Zamiast średniej ważonej obrotem, każda giełda $v^{\ast}$, której odchylenie bazy od mediany reszty rynku przekracza próg $|p_{v^{\ast}} - \text{med}(p_{-v^{\ast}})| > 2.5\thinspace\sigma_{\text{basis}}$, ma miękko przycinaną wagę — pojedyncza zmanipulowana giełda (nawet największa!) nie potrafi sama przesunąć $F^{\ast}\sb{\text{clean}}$.
* **Rozdział „Ruchu Książki” od „Ruchu Taśmy” (*Quote-Only vs. Trade-Confirmed Fair Value*):** Porównujemy przesunięcie Microprice $\Delta F^{\text{quote}}\sb{A}$ z przesunięciem potwierdzonym faktycznymi transakcjami takerów $\Delta F^{\text{trade}}\sb{A}$. W *Cross-Venue Spoofingu* powstaje ostra **Dywergencja Quote-vs-Trade**: Microprice na A nurkuje pod ciężarem świeżego nawisu Ask, ale brakuje proporcjonalnej agresywnej sprzedaży w `trade` na A. Impuls czysto kwotowaniowy bez potwierdzenia taśmą otrzymuje obniżony współczynnik przeniesienia do $F^{\ast}\sb{\text{clean}}$.

#### 2. Międzygiełdowa Macierz Sprzężenia Przyczynowego (*Cross-Venue Fill-to-Pull Matrix*)
Rozszerzamy trójfazowy detektor spoofingu na wszystkie pary giełd $(v_1, v_2)$ z uwzględnieniem fizycznego czasu propagacji łącza między serwerowniami $\tau_{v_2 \to v_1}^{\text{phys}}$:

$$
\text{Iniekcja Endogeniczna}(v_1, +s, t_0) \thickspace\longrightarrow\thickspace \text{Fill Przeciwstawny}(v_2, -s, t_1) \thickspace\longrightarrow\thickspace \text{Pull Endogeniczny}(v_1, +s, t_2)
$$

w oknie kauzalnym:

$$
\tau_{v_2 \to v_1}^{\text{phys}} \thickspace\le\thickspace t_2 - t_1 \thickspace\le\thickspace \tau_{v_2 \to v_1}^{\text{phys}} + 35\text{ ms}
$$

Nawet jeśli na giełdzie A ($v_1$) nie zaszła *ani jedna* transakcja spoofera, macierz par $(v_1, v_2)$ wychwytuje powtarzalną korelację: duży fill na Bidzie giełdy B $\longrightarrow$ po czasie propagacji światłowodu + kilku milisekundach znika nawis Ask na giełdzie A.

#### 3. Test „Gumowej Bazy” (*Rubber-Band Basis Dislocation & Elastic Snapback*)
Odróżniamy prawdziwe przywództwo cenotwórcze giełdy $v_1$ od jej zatrucia spoofingiem po tym, **kto domyka powstały rozjazd bazy**:
* **Prawdziwy impuls z $v_1$:** reszta giełd dogania $v_1$ (arbitraż i taśma domykają bazę w stronę $v_1$).
* ***Cross-Venue Spoofing* na $v_1$:** po zniknięciu fałszywej ściany baza zamyka się przez **powrót samej giełdy $v_1$** do konsensusu reszty rynku (*Elastic Snapback*).
* Mierzymy kroczący **Współczynnik Odskoku (*Venue Snapback Ratio*)**: jeśli giełda $v_1$ wykazuje serię czysto kwotowaniowych odjazdów cofających się w `50–500 ms`, system dynamicznie obcina jej wagę w $F^{\ast}\sb{\text{clean}}$.

#### 4. Strażnik Echa (*Anti-Echo Guard / Strict Pre-Event Conditioning*)
Gdy spoofing na giełdzie A wywoła wtórny repricing MM na giełdzie B `+3 ms` później, nie możemy pozwolić, by ten wtórny ruch giełdy B został uznany za „zewnętrzną przyczynę” usprawiedliwiającą działania na giełdzie A!
* Dlatego przy ocenie endogeniczności zdarzenia na giełdzie $v_1$ w chwili $t_0$ warunkujemy je **wyłącznie** innowacjami pozostałych giełd $F_{-v_1}$ ze ściśle wcześniejszego okna kauzalnego $s \in [t_0 - W_{\text{lead}},\thinspace t_0 - \epsilon]$ (z poprawką na czas propagacji $\tau$). Ruch na giełdzie B pojawiający się `+3 ms` *po* iniekcji ściany na A jest klasyfikowany jako **echo (skutek)**, nigdy jako **przyczyna (repricing)**.

#### 5. Weryfikacja Twardym Rdzeniem Międzygiełdowym (*Cross-Venue Sticky Divergence*)
Prawdziwy napływ podaży instytucjonalnej odbija się na taśmie `trade` i twardym rdzeniu $V_{\text{sticky}}$ wielu rynków (szczególnie czystego Spotu USD na giełdzie referencyjnej L3). *Cross-Venue Spoofing* objawia się jako izolowana eksplozja **nieprzetestowanego surowego L2** ($\Delta V_{\text{raw}} \gg 0$, $\mathcal{E} \approx 0$) na jednej giełdzie przy braku potwierdzenia zarówno w `trade`, jak i w zmianach $V_{\text{sticky}}$ na pozostałych rynkach.

---

## Spójny Obraz Wyjść Modułu Wątku 1

Po zamknięciu powyższej algebry cały Wątek 1 tworzy czysty, bezkolizyjny potok przetwarzania, który na każdym poziomie cenowym $p$ i w czasie rzeczywistym eksportuje w górę systemu:
1. **Tomografię Masy i Niepewności:** $\big(V_{\text{sticky}}(p, t),\thickspace \widehat{P}\sb{\text{real}}^{\text{final}}(p, t),\thickspace U_{\text{epist}}(p, t)\big)$ — gotowe dla Wątku 3 (*Real Cost-to-Move*), Wątku 6 (pola prawdopodobieństwa) i Wątku 8 (ostrość/przezroczystość nakładek cTradera).
2. **Wektor Behawioralny Strachu MM:** $\big(\Phi_{\text{evap}},\thickspace n_{\text{endo}},\thickspace \xi_{\text{cancel}},\thickspace \text{Mod Geometryczny}\big)$ — oczyszczony z repricingu i *Quote Stuffingu*, zasilający *Pre-Breakout Boil Gauge* w Wątku 3.
3. **Pole Migracji Kapitału:** wektory $u(p, t)$ oraz zweryfikowane tracklety ($\ln \Lambda_{\text{id}} \ge \theta_{\text{id}}$).
4. **Wektor Aktywnych Gier i Triggerów:** natężenia 7 gier pasywnych (w tym wyprzedzające *Flip-Arming* $\mathcal{S}\sb{\text{arm}}$ i *Canary Flight* $\mathcal{F}\sb{\text{canary}}$) oraz dodatnie reszty bilansu *Cancel vs. Fill* na kontakcie (bezpośredni trigger detektorów Ciemnej Masy w Wątku 2).

---

### Następny krok: Krytyczna Selekcja i Karta Specyfikacji Modułu Wątku 1

Wszystkie kluczowe zagadnienia i przypadki brzegowe Wątku 1 są już matematycznie domknięte. Czy przechodzimy teraz do **Fazy Selekcji** — tzn. odsiewamy warianty redundantne/zbyt kruche i sporządzamy finalną **Kartę Specyfikacji Modułu Wątku 1** (w 6-punktowym formacie z [MASTER_HUB_Architektura_i_Ksiega_Zjawisk.md](file:///home/antigravity/upload/MASTER_HUB_Architektura_i_Ksiega_Zjawisk.md)), gotową do wklejenia do Wątku 0?


---

## Tura 5 — Użytkownik

Przypisz wszytskim wariantom punktacje we wszystkich obszarach i na tej podsrawie wystaw ocene od 0-10 z argumebtacja. @[Quote] tak podejdz krytycznie do selekcji

> Wszystkie kluczowe zagadnienia i przypadki brzegowe Wątku 1 są już matematycznie domknięte. Czy przechodzimy teraz do Fazy Selekcji — tzn. odsiewamy warianty redundantne/zbyt kruche i sporządzamy finalną Kartę Specyfikacji Modułu Wątku 1 (w 6-punktowym formacie z MASTER_HUB_Architektura_i_Ksiega_Zjawisk.md), gotową do wklejenia do Wątku 0?

## Tura 5 — Asystent

Przeprowadźmy bezlitosny audyt wszystkiego, co otworzyliśmy w fazie eksploracji. W mikrostrukturze krypto najczęstszy błąd architektów quant to zostawianie w systemie „eleganckiej matematyki”, która w zderzeniu z paczkowanym L2 (`10–100 ms`), jitterem sieciowym, parami zero-fee i kaskadami likwidacji generuje wyłącznie szum lub opóźnienie.

---

## I. Metodologia Krytycznej Selekcji (Skala 0–10)

Każdy wariant oceniam w **5 wymiarach cząstkowych (0–10)** z wagami dopasowanymi do celu *Rentgen Vision*:
* **K1 — Moc sygnału / Wyprzedzanie (30%):** czy realnie ujawnia intencję przed ruchem ceny, czy tylko opisuje przeszłość?
* **K2 — Odporność na anomalie krypto (25%):** jak znosi paczkowanie L2, jitter `trade` vs `depth`, `amend down`, STP, zero-fee i kaskady?
* **K3 — Ortogonalność (15%):** czy wnosi unikalną informację, czy dubluje prostszy estymator?
* **K4 — Wydajność Real-Time (15%):** czy liczy się w $O(1)$ / mikrosekundach na wielu giełdach bez niestabilności numerycznej?
* **K5 — Kalibrowalność i Falsyfikowalność (15%):** mało „magicznych” parametrów, niskie ryzyko *overfittingu* w Wątku 7.

**Progi decyzyjne:**
* **`≥ 7.5` — RDZEŃ (v1):** wchodzi do Specyfikacji Modułu Wątku 1.
* **`5.5 – 7.4` — R&D / WARUNKOWY (v2):** trafia do laboratorium Wątku 7 jako kandydat do testów lub hybryd (nie obciąża rdzenia v1).
* **`< 5.5` — ODRZUCONY (DROP):** zbyt kruchy, wolny lub redundantny — wycinamy bez sentymentu.

---

## II. Punktacja i Krytyczna Ocena Wszystkich Wariantów (Obszary 1–6)

### Obszar 1: Dekompozycja L2 (*Sticky Core* vs. *Ephemeral/Churn* + Strach MM)

| ID | Wariant / Estymator | K1 (30%) | K2 (25%) | K3 (15%) | K4 (15%) | K5 (15%) | **Ocena** | **Werdykt** |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **1.5** | Układ współporuszający $\tilde{p} = p - F^{\ast}\sb{\text{clean}}$ + Mod Geometryczny (Translacja/Dylatacja/Skew) + Parowanie $\Phi_{\text{evap}}$ | 9.5 | 8.5 | 9.5 | 9.5 | 8.5 | **9.1** | **RDZEŃ** |
| **1.2** | Algebraiczna Energia Jałowego Migotania ($E_{\text{churn}}$ & $\mathcal{I}\sb{\text{flicker}}$) | 8.0 | 8.5 | 8.5 | 10.0 | 9.0 | **8.7** | **RDZEŃ** |
| **1.1** | Morfologiczna Dolna Obwiednia Skompensowana Egzekucją ($V_{\text{sticky}}^{\text{morph}}$) | 8.0 | 8.5 | 8.5 | 9.5 | 8.0 | **8.4** | **RDZEŃ** |
| **1.7** | *Duty Cycle* + Histereza powrotu + Koherencja Fano + Penetracja $\xi_{\text{cancel}}$ | 9.0 | 7.5 | 8.0 | 8.5 | 7.5 | **8.2** | **RDZEŃ** |
| **1.6** | Trójkanałowy Proces Hawkesa Anulowań ($\Lambda_{\text{exo}}, \Lambda_{\text{tox}}, n_{\text{endo}}$) | 9.0 | 5.5 | 7.0 | 5.5 | 5.5 | **6.8** | **R&D (v2)** |
| **1.3** | Filtr Przestrzeni Stanów — Mieszanina 3 Gatunków Hazardu ($\boldsymbol{\pi}$) | 6.5 | 4.0 | 5.0 | 6.0 | 4.5 | **5.3** | **ODRZUCONY** |
| **1.4** | Transformata Falkowa w Czasie Zdarzeń (*Event-Time ModWT*) | 5.5 | 4.5 | 3.0 | 4.5 | 4.0 | **4.5** | **ODRZUCONY** |

**Krytyczna argumentacja:**
* **Dlaczego 1.5, 1.2, 1.1 i 1.7 wygrywają?** Razem tworzą niemal bezparametryczny, $O(1)$-obliczeniowy komplet: **1.5** usuwa 90% zdrowego repricingu jeszcze przed analizą, **1.1** izoluje twardą masę bez rozmycia fazowego EMA, **1.2** kwantyfikuje gęstość mgły HFT, a **1.7** dostarcza wczesnych wskaźników paniki MM bez kosztownego dopasowania modeli parametrycznych.
* **Dlaczego 1.6 (Hawkes) spada do R&D?** Koncepcyjnie fenomenalny ($n_{\text{endo}} \to 1$), ale estymacja online trzech sprzężonych jąder w niestacjonarnym środowisku krypto łatwo wpada w niestabilność numeryczną i przeuczenie okien czasowych. Warto go przetestować w Wątku 7 wyłącznie w **uproszczonej, rekurencyjnej formie wykładniczej**, ale w v1 większość jego wartości daje już Fano + $\Phi_{\text{evap}}$ + $\xi_{\text{cancel}}$.
* **Dlaczego 1.3 i 1.4 odpadają?** Mieszanina 3 gatunków (1.3) jest statystycznie **nieidentyfikowalna** na paczkowanych diffach L2 `50–100 ms` (bez `order_id` nie da się wiarygodnie rozseparować $\mu_1$ i $\mu_2$). Falka ModWT (1.4) ma efekt brzegowy dokładnie tam, gdzie nas interesuje — na prawej krawędzi „teraz” — i dubluje 1.1+1.2.

---

### Obszar 2: Rekonstrukcja „Syntetycznego L3” na giełdach L2

| ID | Wariant / Estymator | K1 (30%) | K2 (25%) | K3 (15%) | K4 (15%) | K5 (15%) | **Ocena** | **Werdykt** |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **2.1** | Deterministyczny „Rentgen Czoła” z surowego `trade` (*Execution-Driven FIFO Slicing*) | 9.0 | 8.5 | 9.5 | 10.0 | 9.5 | **9.2** | **RDZEŃ** |
| **2.3** | Model Dwuskładnikowy (*Whale-Discrete + Fluid-Continuum*) + $C_{\text{L3}}(p,t)$ z Re-Anchoringiem + `bookTicker` L1 | 8.5 | 8.5 | 9.0 | 9.0 | 8.5 | **8.7** | **RDZEŃ** |
| **2.4** | Transfer jądra $K_{\text{L3}}$ z soczewki L3 w jednostkach bezwymiarowych ($\tilde{x}, \Theta_{\text{tick}}$) | 7.5 | 6.0 | 8.0 | 8.0 | 5.5 | **7.0** | **R&D (v2)** |
| **2.5** | Rzadka dekompozycja słownikowa ($\ell_1$ *Sparse Clip Decomposition*) diffów L2 | 5.5 | 3.5 | 5.0 | 4.0 | 4.0 | **4.5** | **ODRZUCONY** |
| **2.2** | Pełny Filtr Cząsteczkowy Wirtualnej Kolejki FIFO (*Full SMC* dla wszystkich zleceń) | 5.0 | 2.5 | 4.0 | 3.0 | 3.5 | **3.7** | **ODRZUCONY** |

**Krytyczna argumentacja:**
* **Dlaczego 2.1 i 2.3 są nie do ruszenia?** **2.1** jest w 100% deterministyczne — wyciska prawdziwe L3 z każdego kontaktu bez żadnego zgadywania (jedyny twardy wymóg: strumień pojedynczych matchowań, nie `aggTrade`). **2.3** rozwiązuje problem ślepoty L2 z pełną pokorą: śledzi dyskretnie tylko duże, odporne na *Subset Sum* bloki, resztę traktuje jako continuum, a własny błąd paczkowania/rotacji raportuje jawnie przez $C_{\text{L3}}$.
* **Dlaczego 2.4 ląduje w R&D?** Mimo bezwymiarowego skalowania nadal istnieje realne ryzyko *domain shiftu* między amerykańskim Spotem L3 (Coinbase) a azjatyckim/globalnym Perpem USDT. W v1 nie chcemy uzależniać rdzenia od kalibracji cross-venue — najpierw zweryfikujemy ją empirycznie w Wątku 7.
* **Dlaczego 2.2 i 2.5 odpadają?** Pełny SMC (2.2) polegnie na okrągłych poziomach (`100 000 USD`), `amend down` i cichej rotacji `add+cancel`, pożerając CPU. Dekompozycja $\ell_1$ (2.5) zakłada stacjonarny słownik kwantów MM — w praktyce MM dodają losowy jitter do rozmiarów, czyniąc problem źle uwarunkowanym.

---

### Obszar 3: Atrybucja *Cancel vs. Fill* i Przeżywalność (*Proximity Survival*)

| ID | Wariant / Estymator | K1 (30%) | K2 (25%) | K3 (15%) | K4 (15%) | K5 (15%) | **Ocena** | **Werdykt** |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **3.1** | Asynchroniczny Rejestr Bilansu Masy z Buforem Kredytu Egzekucyjnego (*Pending-Fill Credit Buffer*) | 8.5 | 9.5 | 10.0 | 9.5 | 9.5 | **9.3** | **RDZEŃ** |
| **3.2** | Czas Wewnętrzny Zagrożenia (*Integrated Threat Dose* $\mathcal{E}$) zamiast *Wall Age* | 9.0 | 8.5 | 9.0 | 9.5 | 8.0 | **8.8** | **RDZEŃ** |
| **3.4** | Mnożnik Sympatycznej Ucieczki po Pierwszym Ukąszeniu ($\kappa_{\text{bite}}$) | 8.0 | 8.5 | 9.5 | 9.5 | 9.0 | **8.7** | **RDZEŃ** |
| **3.3** | Zregularyzowana Elastyczność Zbliżeniowa Płynności ($\eta_{\text{prox}}^{\perp}$ w układzie $\tilde{p}$) | 8.5 | 6.5 | 8.0 | 9.0 | 7.0 | **7.8** | **RDZEŃ** *(po regularyzacji)* |

**Krytyczna argumentacja:**
* To **najczystszy i najbardziej odporny filar całego Wątku 1** — wszystkie 4 elementy wchodzą do Rdzenia, ale z jednym krytycznym zastrzeżeniem dla **3.3 ($\eta_{\text{prox}}$)**:
  * Surowa pochodna logarytmiczna $\frac{\partial \ln V}{\partial \ln d_\sigma}$ eksploduje numerycznie przy $d_\sigma \to 0$ i na skokach o 1 tick (byłaby warta `< 5.0`). Dlatego do Rdzenia wchodzi **wyłącznie wersja zregularyzowana** (iloraz względnego ubytku masy przez przyrost skali $\ln(d_\sigma + \epsilon_d)$ liczony tylko na falach realnego zbliżenia $\dot{d}\sb \\sigma < -\theta_v$).
* **3.4 ($\kappa_{\text{bite}}$)** ma minimalnie niższe K1 (bo działa dopiero w chwili $d = 0$, w pierwszych `1–20 ms` kontaktu), ale nadrabia brutalną skutecznością w demaskowaniu „blefów do 1 ticka” i natychmiastowym karmieniu trójstanowego modelu kontaktu w Wątku 6.

---

### Obszar 4: Śledzenie Wędrówki Zleceń (*Optimal Transport / Optical Flow*)

| ID | Wariant / Estymator | K1 (30%) | K2 (25%) | K3 (15%) | K4 (15%) | K5 (15%) | **Ocena** | **Werdykt** |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **4.1** | *Whale-Block Unbalanced OT* z Log-Bayesem Tożsamości ($\ln \Lambda_{\text{id}}$: atomowość, USD-notional, mantysa, *partial-fill carryover*, multi-hop) | 8.5 | 8.0 | 9.5 | 8.5 | 8.0 | **8.5** | **RDZEŃ** |
| **4.4** | Międzygiełdowe Niezmienniki Migracji (*Fiber-Optic Echo* + latencja reakcji na lidera) | 7.5 | 5.0 | 7.5 | 7.5 | 5.5 | **6.6** | **R&D (v2)** |
| **4.3** | Równanie Ciągłości Eulera z Regularyzacją $\text{TV-}L^1$ (*Orderbook Optical Flow*) | 6.0 | 4.5 | 5.5 | 4.0 | 4.5 | **5.0** | **ODRZUCONY** |
| **4.2** | Pełny Optimal Transport na całej macierzy poziomów L2 (drobne + duże zlecenia) | 4.5 | 2.5 | 3.0 | 3.0 | 4.0 | **3.5** | **ODRZUCONY** |

**Krytyczna argumentacja:**
* **Dlaczego 4.1 wygrywa zdecydowanie?** Zastosowanie OT **wyłącznie na rzadkim zbiorze dyskretnych bloków wielorybich** ($K \approx 5\text{--}20$ anomalii na stronę) zabija jednocześnie problem złożoności obliczeniowej i halucynacji na drobnicy MM. Warunek progowy $\ln \Lambda_{\text{id}} \ge \theta_{\text{id}}$ chroni przed fałszywym łączeniem okrągłych paczek `40 BTC`, a przeniesienie dawki $\mathcal{E}$ po zweryfikowanym skoku daje realną przewagę (odróżnienie *Urgent Chasing* od *Staircase Retreat*).
* **Dlaczego 4.3 ($\text{TV-}L^1$ Optical Flow) odpada?** Zlecenia w książce BTC nie płyną lokalnie przez sąsiednie ticki — skaczą nielokalnie z `99 900` na `99 950`! Równanie ciągłości PDE łamie fizykę dyskretnych skoków, a iteracyjny solver $\text{TV-}L^1$ jest zbędnym narzutem CPU. Dla Warstwy 8 wizualizacji (wektory migracji) czyste strzałki z 4.1 są ostrzejsze i uczciwsze.
* **Dlaczego 4.4 trafia do R&D?** Dopóki nie powstanie kalibracja zegarów i kompensacja zmiennego jittera międzygiełdowego w Wątku 7, echo światłowodowe (`1–6 ms`) będzie miało zbyt duży odsetek błędów fazowych.

---

### Obszar 5: Detekcja 7 Gier Pasywnych i Ochrona *Cross-Venue Spoofing*

| ID | Wariant / Estymator | K1 (30%) | K2 (25%) | K3 (15%) | K4 (15%) | K5 (15%) | **Ocena** | **Werdykt** |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **5.1** | Filtr Kontrfaktyczny $F^{\ast}\sb{\text{clean}}$ (Mediano-Huber + Quote-vs-Trade + Anti-Echo + Venue Snapback) | 9.0 | 9.0 | 9.5 | 9.5 | 8.5 | **9.1** | **RDZEŃ** |
| **5.6** | Indeks Zaufania Algorytmów ($\mathcal{T}\sb{\text{crowd}}$) + Ucieczka Kanarków ($\mathcal{F}\sb{\text{canary}}$) + *Exposed Wall* + Filtr *Self-Pennying* | 9.5 | 8.0 | 9.5 | 9.0 | 8.0 | **8.9** | **RDZEŃ** |
| **5.5** | *Flipping / Vacuum Ignition*: Dualny Detektor ($\mathcal{S}\sb{\text{arm}}$ Uzbrojenie + $\mathcal{I}\sb{\text{flip}}$ Zapłon) | 9.0 | 7.5 | 9.0 | 9.0 | 7.5 | **8.4** | **RDZEŃ** |
| **5.7a** | *Quote Stuffing*: Wskaźnik Dławienia $\mathcal{J}\sb{\text{stuff}}$ + Izolacja Giełdowa (bezpiecznik higieny) | 6.5 | 9.5 | 9.0 | 10.0 | 9.0 | **8.5** | **RDZEŃ** *(bezpiecznik)* |
| **5.2a** | *Deceptive Spoofing* (Lokalny): Trójfazowy `Inject -> Fill(-s) -> Pull(+s)` + cecha wielopoziomowa (Layering) | 8.0 | 8.0 | 8.5 | 9.0 | 8.0 | **8.2** | **RDZEŃ** |
| **5.4** | *Phantom Pull*: Wieloklipowa lawina endogeniczna na ścianie | 8.0 | 8.0 | 6.5 | 9.5 | 8.0 | **7.9** | **RDZEŃ** |
| **5.2b** | *Cross-Venue Fill-to-Pull Matrix* (Spoofing międzygiełdowy $v_1 \leftrightarrow v_2$) | 8.5 | 6.0 | 8.5 | 7.5 | 6.0 | **7.3** | **R&D (v2)** |
| **5.3** | Osobny moduł *Dynamic Layering* (samodzielny detektor entropii drabinki) | 7.0 | 6.0 | 6.0 | 8.5 | 6.5 | **6.7** | **SCALONY z 5.2a** |
| **5.8** | *Corridor Pinning* ($\mathcal{K}\sb{\text{pin}}$ — jeden kontroler vs. pojedynek dwóch wielorybów) | 6.5 | 6.0 | 7.5 | 8.0 | 5.0 | **6.5** | **R&D (Hybryda W1×W4)** |
| **5.7b** | *Quote Stuffing* — analiza spektralna FFT prążków zegarowych (`0.5–2 ms`) | 4.5 | 2.5 | 5.0 | 5.0 | 4.0 | **4.1** | **ODRZUCONY** |

**Krytyczna argumentacja:**
* **Chirurgiczne cięcie 5.7 (Stuffing):** Prosty iloraz $\mathcal{J}\sb{\text{stuff}}$ z izolacją giełdową (**5.7a**, `8.5`) to genialny, darmowy bezpiecznik chroniący resztę systemu przed zatrutymi danymi jednej giełdy. Natomiast **FFT prążków zegarowych (5.7b, `4.1`) odpada** — w realnym krypto jitter transportowy TCP/WebSocket i grupowanie klatek giełdy kompletnie rozmazują prążki `0.5–1.0 ms` w biały szum.
* **Scalenie Layeringu (5.3) z 5.2a:** Samodzielny detektor równych schodków w L2 ma zbyt wysoki odsetek fałszywych alarmów przez legalne *grid-boty* i symetryczne drabinki MM. Jako **cecha wzmacniająca** przy synchronicznym kolapsie lub sprzężeniu z `Fill(-s)` w **5.2a** działa bez porównania lepiej.
* **Dlaczego *Cross-Venue Matrix* (5.2b) i *Corridor Pinning* (5.8) idą do R&D / v2?**
  * **5.2b** wymaga skalibrowanej macierzy opóźnień propagacji $\tau_{v_2 \to v_1}^{\text{phys}}$ z Wątku 7 — w v1 bazujemy na ochronie konsensusowej z **5.1** (Mediano-Huber + Quote-vs-Trade + Snapback), która już neutralizuje zatrucie indeksu!
  * **5.8** z samego L2 ma niską falsyfikowalność (trudno bezbłędnie odróżnić korytarzowanie jednego podmiotu od równowagi popytu/podaży) — nabiera prawdziwej mocy dopiero jako **hybryda z mapą GEX/strike'ów opcyjnych i zegarem fundingu z Wątku 4**.

---

### Obszar 6: Algebra Syntezy Pola $P_{\text{real}}(p, t)$

| ID | Wariant / Estymator | K1 (30%) | K2 (25%) | K3 (15%) | K4 (15%) | K5 (15%) | **Ocena** | **Werdykt** |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **6.1** | Hierarchiczny Estymator Beta / Ortogonalny Log-Odds + Temperowanie $C_{\text{L3}}$ + *Correlated Log-Opinion Pool* + *Noisy-OR Veto* | 9.0 | 8.5 | 9.5 | 9.0 | 8.5 | **8.9** | **RDZEŃ** |
| **6.2** | Naiwne mnożenie / liniowe ważenie punktacji (punkt odniesienia) | 5.0 | 4.0 | 3.0 | 10.0 | 6.0 | **5.3** | **ODRZUCONY** |

**Krytyczna argumentacja:**
* **6.1** jest jedyną architekturą, która rozwiązuje jednocześnie trzy zabójcze problemy: (1) nie myli ściany „niezweryfikowanej” z „fałszywą” (dzięki parze $(\widehat{P}\sb{\text{real}}, U_{\text{epist}}){}$), (2) eliminuje podwójne zliczanie skorelowanych alarmów w stresie, (3) pozwala Flippingowi zmienić znak ściany z bariery na zapalnik wybicia.

---

### Podsumowanie Przesiewu
* **ODRZUCONE (6 wariantów):** *Event-Time ModWT*, *Mieszanina 3 Gatunków Hazardu*, *Pełny SMC FIFO*, $\ell_1$ *Sparse Clip Decomposition*, *Pełny OT całej książki*, $\text{TV-}L^1$ *Optical Flow*, *FFT prążków Quote Stuffingu*, *Naiwne ważenie* $P_{\text{real}}$.
* **PRZESUNIĘTE DO R&D / v2 (4 warianty):** *Uproszczony wykładniczy Hawkes anulowań*, *Bezwymiarowy transfer jądra* $K_{\text{L3}}$, *Fiber-Optic Echo migracji*, *Cross-Venue Fill-to-Pull Matrix* oraz *Corridor Pinning* (jako hybryda z W4).
* **TWARDY RDZEŃ v1 (12 czystych, ortogonalnych, szybkich estymatorów)** — skondensowany poniżej w oficjalnej Karcie Specyfikacji Modułu.

---
---

# KARTA SPECYFIKACJI MODUŁU — WĄTEK 1 (DO WKLEJENIA DO WĄTKU 0)

### 1. Nazwa Wątku / Modułu i wybrane narzędzia (estymatory Rdzenia v1)
**Moduł W1: Tomografia Widocznej Książki L2/L3, Odsiew Iluzji i Gry Kolejkowe**

Wyselekcjonowany Rdzeń v1 (12 narzędzi w 5 blokach):
1. **Higiena i Układ Odniesienia:**
   * *Pending-Fill Credit Buffer* (asynchroniczny rejestr *Cancel vs. Fill*),
   * *Spoof-Resistant Fair Value* $F^{\ast}\sb{\text{clean}}$ (Mediano-Huber + dywergencja Quote-vs-Trade + Anti-Echo + Venue Snapback),
   * Bezpiecznik *Quote Stuffingu* ($\mathcal{J}\sb{\text{stuff}}$ + izolacja giełdowa).
2. **Dekompozycja L2 i Strach MM:**
   * *Fill-Compensated Morphological Erosion* ($V_{\text{sticky}}$),
   * *Zero-Sum Churn Energy* ($E_{\text{churn}}, \mathcal{I}\sb{\text{flicker}}$),
   * *Co-Moving Fear Tensor* (Mod Geometryczny Translacja/Dylatacja/Skew + Bilans Parowania $\Phi_{\text{evap}}$ + *Duty Cycle* / Fano / Penetracja $\xi_{\text{cancel}}$).
3. **Pragmatyczne Syntetyczne L3:**
   * *Execution-Driven FIFO Slicing* (deterministyczny odczyt czoła z surowego `trade`),
   * *Whale-Discrete + Fluid-Continuum Queue* z jawnym Indeksem Zaufania $C_{\text{L3}}(p, t)$ i *Re-Anchoringiem* (wspierany przez `bookTicker` na L1).
4. **Przeżywalność i Migracja Bloków:**
   * *Integrated Threat Dose* ($\mathcal{E}$) + Zregularyzowana Elastyczność Zbliżeniowa ($\eta_{\text{prox}}^{\perp}$) + Mnożnik Pierwszego Ukąszenia ($\kappa_{\text{bite}}$),
   * *Whale-Block Unbalanced Optimal Transport* z Log-Bayesem Tożsamości ($\ln \Lambda_{\text{id}}$).
5. **Detektory Gier i Synteza $P_{\text{real}}$:**
   * *Canary Flight & Crowd Trust Index* ($\mathcal{T}\sb{\text{crowd}}, \mathcal{F}\sb{\text{canary}}$, *Exposed Wall* z filtrem *Self-Pennyingu*),
   * *Flipping Dual Detector* ($\mathcal{S}\sb{\text{arm}}$ Uzbrojenie + $\mathcal{I}\sb{\text{flip}}$ Zapłon), *Local Spoofing/Layering* (`Fill(-s) -> Pull(+s)`), *Phantom Pull*,
   * *Hierarchiczny Estymator Beta / Ortogonalny Log-Odds* z temperowaniem $C_{\text{L3}}$ i *Noisy-OR Veto*.

*(Kandydaci R&D v2 do testów w W7: rekurencyjny wykładniczy Hawkes* $n_{\text{endo}}$*, bezwymiarowy transfer* $K_{\text{L3}}$*, Cross-Venue Fill-to-Pull Matrix, Fiber-Optic Echo, Corridor Pinning).*

---

### 2. Wymagane wejścia
* **Strumienie surowe (Multi-Venue: Spot USD/USDT + Perp USDT):**
  * `depth` (pełne diffy L2 + snapshoty z `exchange_ts`, `local_ts`, `sequence_id`),
  * `bookTicker` (unthrottled BBO sub-10ms dla każdej giełdy — do $F^{\ast}\sb{\text{clean}}$ i mostkowania L1),
  * `trade` (**surowe pojedyncze matchowania** z `trade_id`, `exchange_ts`, `isBuyerMaker` — krytyczne dla FIFO Slicing i Credit Buffera; `aggTrade` degraduje moduł 2.1!),
  * Referencyjny strumień pełnego **L3** (Coinbase / Kraken / Bitstamp) — do walidacji $C_{\text{L3}}$ oraz opcjonalnej kalibracji v2 ($K_{\text{L3}}$).
* **Sprzężenia zwrotne z wyższych wątków (pętla adaptacji):**
  * Z **Wątku 5 (Reżimy):** lokalna zmienność $\sigma_{\text{loc}}$ (do bezwymiarowego dystansu $d_\sigma$) oraz adaptacyjne progi anomalii rozmiaru bloku $\theta_{\text{anom}}$ i szerokości strefy buforowej $k_{\text{buf}}$.
  * Z **Wątku 7 (Higiena czasowa):** estymowany bieżący jitter `trade` vs `depth` ($\epsilon_2$) oraz opóźnienia propagacji międzygiełdowej $\tau_{v_1 \leftrightarrow v_2}$.

---

### 3. Kluczowe formuły koncepcyjne i mechanizmy detekcji (esencja matematyczna)
* **Układ współporuszający i czysty bilans pasywny:**

  $$\tilde{p}(t) = p - F^{\ast}\sb{\text{clean}}(t - \delta_v), \qquad \Delta V^{\text{nt}}(p, t) = \Delta V_{\text{L2}}(p, t) + V_{\text{trade, matched}}(p, t)$$

  (z buforem kredytu egzekucyjnego absorbującym jitter między `trade` i `depth`).
* **Energia jałowego migotania i Twardy Rdzeń:**

  $$E_{\text{churn}}(p, t; W) = \sum |\Delta V^{\text{nt}}| - \left|\sum \Delta V^{\text{nt}}\right|, \qquad \Phi_{\text{evap}} = \frac{\sum V_{\text{pull}}^- - \sum V_{\text{add}}^+}{\sum V_{\text{pull}}^- + \sum V_{\text{add}}^+}$$

* **Dawka zagrożenia zamiast wieku zegarowego i szok pierwszego ukąszenia:**

  $$\mathcal{E}(p, t) = \int_{t_0}^{t} e^{-d_\sigma(p,s)/\xi}\big(1 + \alpha [v_{\text{close}}]\sb{+} + \beta\thinspace\text{Tox}(s)\big)\thinspace ds, \qquad \kappa_{\text{bite}}(p) = \frac{V_{\text{pull}}^-(p, [t_{\text{hit}}, t_{\text{hit}}+\Delta\tau])}{V_{\text{fill}}(p, t_{\text{hit}})}$$

* **Tożsamość migracji bloków (Unbalanced OT):** połączenie $(p \to q)$ akceptowane wyłącznie gdy Log-Bayes $\ln \Lambda_{\text{id}}(p \to q, \delta t) \ge \theta_{\text{id}}$ (atomowość `amend`, asymetria $\delta t > 0$, samoinformacja mantysy $I(q)$, niezmiennik nominału USD $|p q_p - q q_q|$ lub *partial-fill carryover*).
* **Ucieczka Kanarków (wyprzedzający meta-sygnał):**

  $$\mathcal{F}\sb{\text{canary}}(p^{\ast}, t) = \left[\frac{V_{\text{pull, endo}}^-(\mathcal{Z}\sb{\text{front}})}{V(\mathcal{Z}\sb{\text{front}})} - \frac{V_{\text{pull, endo}}^-(p^{\ast})}{V(p^{\ast})}\right] \cdot \tanh\left(\frac{\max(0, F_{\text{front}}-1)}{F_0}\right)$$

* **Ortogonalna synteza pola $P_{\text{real}}$ z temperowaniem $C_{\text{L3}}$ i wetem gier:**

  $$\ell_{\text{base}}(p, t) = \ell_0 + w_{\text{eff}}\Big[C_{\text{L3}}^\gamma\thinspace\Delta\ell_{\text{dose}}(\mathcal{E}) + \Delta\ell_{\text{approach}}(\eta_{\text{prox}}^{\perp}, \mathcal{T}\sb{\text{crowd}}^{\perp}) + \Delta\ell_{\text{contact}}(\kappa_{\text{bite}})\Big]$$

  $$P_{\text{real}}^{\text{final}}(p, t) = \sigma(\ell_{\text{base}}) \cdot (1 - P_{\text{spoof/layer}}) \cdot (1 - P_{\text{flip-arm}}), \quad \text{wraz z niepewnością } U_{\text{epist}}(p, t)$$

---

### 4. Wyjścia modułu (wektory stanu i pola przekazywane wyżej)
1. **Pole Tomografii Płynności (na poziom $p$ i czas $t$):** $\big(V_{\text{sticky}}(p,t),\thickspace P_{\text{real}}^{\text{final}}(p,t),\thickspace U_{\text{epist}}(p,t),\thickspace \mathcal{I}\sb{\text{flicker}}(p,t)\big)$ $\longrightarrow$ do **W3, W6, W8**.
2. **Wektor Behawioralny Strachu MM (na stronę Bid/Ask i giełdę):** $\big(\Phi_{\text{evap}},\thickspace \text{Mod}\sb{\text{geom}},\thickspace \Delta\text{DutyCycle},\thickspace F_{\text{cancel}},\thickspace \xi_{\text{cancel}},\thickspace \text{Flag}\sb{\text{stuffing}}\big)$ $\longrightarrow$ do **W3** (*Pre-Breakout Boil Gauge*) i **W5** (Reżimy).
3. **Strumień Triggerów Ukrytej Masy i Profil Kolejki:** nieskompensowane dodatnie reszty po rozliczeniu *Credit Buffera* na kontakcie + deterministyczny profil wielkości zleceń z *FIFO Slicing* $\longrightarrow$ bezpośrednio do **W2** (detekcja icebergów i wielorybów).
4. **Pole Wektorowe Migracji Bloków:** zweryfikowane wektory przemieszczeń $\big(p \to q,\thickspace q_{\text{block}},\thickspace \ln\Lambda_{\text{id}},\thickspace \text{Klasa: Chasing / Pegging / Retreat}\big)$ $\longrightarrow$ do **W2, W6, W8**.
5. **Wektor Zdarzeń i Napięć Gier Pasywnych:** $\big(\mathcal{T}\sb{\text{crowd}}, \mathcal{F}\sb{\text{canary}}, \mathcal{S}\sb{\text{arm}}, \mathcal{I}\sb{\text{flip}}, P_{\text{spoof/layer}}, P_{\text{phantom\textunderscore pull}}\big)$ $\longrightarrow$ do **W6** (modyfikacja $P_{\text{bounce/break/pin}}$) i **W8** (alerty HUD).

---

### 5. Kandydaci na Hybrydy (skrzyżowania z innymi wątkami)
* **W1 × W2 (Tomografia L2 + Ciemna Masa):** Połączenie *Pending-Fill Credit Buffera* (W1) z detektorem *Jittered API Iceberg* (W2) oraz skrzyżowanie migracji *Urgent Chasing* (W1) ze *Stepping-Up Absorption* (W2) w detektor **Aktywnej Akumulacji Instytucjonalnej**.
* **W1 × W3 (Strach MM + Fizyka Rozbieżności):** Skrzyżowanie *Co-Moving Fear Tensor* (W1: skok $\Phi_{\text{evap}}$, $F_{\text{cancel}}$, $\xi_{\text{cancel}}$) z zamrożoną ceną i zerowym spreadem z W3 $\implies$ **Radar Wrzenia Przed-Wybiciowego (*Pre-Breakout Boil Gauge*)**; wykorzystanie $V_{\text{sticky}} \cdot P_{\text{real}}^{\text{final}}$ do liczenia czystego **Real Cost-to-Move** (W3).
* **W1 × W4 (Gry Pasywne + Ekologia Derywatów/Opcji):** Skrzyżowanie *Corridor Pinning* (W1) z mapą **Positive Gamma / 0DTE Strikes** i zegarem 8h fundingu (W4); skrzyżowanie *Flipping Arming* ($\mathcal{S}\sb{\text{arm}}$ z W1) z **klastrami likwidacji/Stop-Lossów** bezpośrednio za ścianą (W4) $\implies$ hybrydowy **Detektor Wybuchowego Stop-Runu**.
* **W1 × W5 (Przeżywalność + Blizny):** Ściana, która wywołała ekstremalny *Phantom Pull* lub *Flipping* z dużą próżnią (W1), staje się kandydatem na **Bliznę Mikrostruktury** (W5), a jej $\kappa_{\text{bite}}$ i *Canary Flight* pomagają ustalać polaryzację (magnes vs bariera).
* **W1 × W6 (Prawdopodobieństwo Kontaktu):** $\mathcal{F}\sb{\text{canary}}$, $\eta_{\text{prox}}^{\perp}$ i $\kappa_{\text{bite}}$ (W1) stanowią bezpośrednie aktualizacje bayesowskie w czasie rzeczywistym dla trójstanowego pola $P_{\text{bounce}} / P_{\text{break}} / P_{\text{pin}}$ (W6).

---

### 6. Hipotezy falsyfikacyjne dla Laboratorium Walidacji (Wątek 7)
Każdy filar Wątku 1 musi przejść w Wątku 7 twardy test statystyczny na danych historycznych (z podziałem na reżimy zmienności i *walk-forward out-of-sample*) — w przeciwnym razie zostaje odrzucony lub uproszczony:

1. **H1 (Wyższość $\mathcal{E}$ i $P_{\text{real}}^{\text{final}}$ nad *Wall Age* i surowym L2):** Czy przy kontakcie ceny ze ścianą ($d \to 0$) estymator $P_{\text{real}}^{\text{final}}$ osiąga istotnie niższy *Brier Score* i *Log-Loss* w przewidywaniu realnie wchłoniętego wolumenu (*Realized Fill Ratio* $= V_{\text{fill}} / V_{\text{pre-approach}}$) niż: (a) surowe L2, (b) EMA wolumenu, (c) sam *Wall Age*?
2. **H2 (Separacja Repricingu od Strachu MM):** Czy w układzie współporuszającym $\tilde{p}$ wysoki stan *Co-Moving Fear Tensor* (Mod Dylatacji/Skew + $\Phi_{\text{evap}}$ + Fano) przy jeszcze stacjonarnej cenie przewiduje skok zmienności lub kierunkowy ruch ceny w horyzoncie `100 ms – 5 s` z istotnie wyższą precyzją niż surowy wolumen anulowań?
3. **H3 (Moc wyprzedzająca „Ucieczki Kanarków” $\mathcal{F}\sb{\text{canary}}$):** Czy w chwilach, gdy $\mathcal{F}\sb{\text{canary}}$ przekracza 95. percentyl przy wciąż nienaruszonej ścianie $p^{\ast}$, prawdopodobieństwo przełamania lub wycofania $p^{\ast}$ w ciągu kolejnych `50 ms – 3 s` rośnie statystycznie istotnie względem ściany o identycznym rozmiarze i $\mathcal{E}$, ale stabilnym buforze $\mathcal{Z}\sb{\text{front}}$?
4. **H4 (Kalibracja Syntetycznego L3 przeciwko Prawdzie L3):** Czy na danych referencyjnej giełdy L3 (po sztucznym zdegradowaniu jej strumienia do paczkowanego L2 `10/50/100 ms` + `trade`!) błędy rekonstrukcji modelu *Whale-Discrete + Fluid-Continuum* są monotonicznie ujemnie skorelowane z wyliczanym wskaźnikiem zaufania $C_{\text{L3}}(p, t)$ (czyli czy nasz model uczciwie wie, kiedy nie wie)?
5. **H5 (Falsyfikacja *Unbalanced OT* i $\ln \Lambda_{\text{id}}$ na danych L3):** Na tym samym zdegradowanym strumieniu L3 z jawnymi `order_id` (prawda referencyjna!) — jaki jest wskaźnik *Precision/Recall* rozpoznawania prawdziwych modyfikacji/migracji jednego podmiotu względem przypadkowych sąsiednich par `(cancel, add)`?
6. **H6 (Przewaga predykcyjna *Flipping Arming* $\mathcal{S}\sb{\text{arm}}$):** Czy stany alarmowe $\mathcal{S}\sb{\text{arm}}$ (sztywna ściana + kompresja przeciwnej strony + próżnia za ścianą) generują istotnie wyższy *hit-rate* gwałtownych wybić w kierunku ściany w oknie `0.1–5 s` niż losowe testy oporów o porównywalnym rozmiarze, przy kontrolowanym odsetku fałszywych alarmów?

---

**Wątek 1 jest zamknięty i skrystalizowany.** Masz gotową **Kartę Specyfikacji Modułu W1**, którą możesz wkleić bezpośrednio do Wątku 0 (*Master Hub*) jako oficjalny fundament pod Wątek 2 (Ciemna Masa i Algorytmy Wielorybów) oraz Wątek 3 (Fizyka i Termodynamika Rozbieżności). Jeśli chcesz jeszcze doprecyzować któryś próg lub punkt Karty przed przeniesieniem jej do Wątku 0 — daj znać.
