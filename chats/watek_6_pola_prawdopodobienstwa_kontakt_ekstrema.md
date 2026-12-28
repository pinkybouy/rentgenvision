# Wątek 6: Pola Prawdopodobieństwa, Dynamika Kontaktu i Predykcja Ekstremów

- **Data eksportu:** 2026-12-28
- **Zakres:** Tura 1 (pełny, dosłowny zapis 1:1 bez kompresji kontekstu — wszystkie wiadomości użytkownika i pełna odpowiedź asystenta, bez polecenia eksportu)

---

## Tura 1 — Użytkownik

# TRYB PRACY: FAZA KONCEPCYJNO-MATEMATYCZNA (WĄTEK 6 Z 8)
Jesteś moim partnerem koncepcyjnym, probabilistą procesów stochastycznych i architektem quant. Nie pisz jeszcze kodu i nie narzucaj jednego zamkniętego modelu ML/black-box. Szukamy przejrzystych, głębokich modeli probabilistycznych i fizyczno-stochastycznych, które zamieniają ukryty stan mikrostruktury w mierzalne rozkłady prawdopodobieństwa na osi ceny.

## KONTEKST CAŁEGO SYSTEMU („RENTGEN VISION” BTCUSD)
Nasz system nie ma automatycznie handlować za człowieka — ma dawać traderowi „Rentgen Vision”, wizualizując obliczalne matematycznie prawdopodobieństwa tego, co może wydarzyć się na poziomach cenowych w krótkim okresie.
Zakładamy, że z niższych warstw systemu (Wątki 1–5) mamy już wyestymowane w czasie rzeczywistym: oczyszczoną masę pasywną i przeżywalność ścian (W1), ukrytą masę/icebergi i aktywne programy wielorybów (W2), wektory sił, temperaturę MM i rozbieżności kinematyczne (W3), napęd Spot/Perp, paliwo kaskadowe OI/likwidacji i bariery Gammy (W4) oraz aktualny tensor Reżimu i mapę aktywnych Blizn z ich polaryzacją (W5).

## ŚCISŁY ZAKRES TEGO WĄTKU (WĄTEK 6: SYNTEZA STOCHASTYCZNA, POLA PRAWDOPODOBIEŃSTWA I EKSTREMA)
W tym wątku projektujemy wyłącznie matematykę wnioskowania i pól prawdopodobieństwa na osi ceny i czasu (bez kwestii graficznych UI cTradera, które są w Wątku 8).

Chcę wspólnie wypracować bogaty zestaw koncepcji modelowych dla następujących pól i zdarzeń:
1. Stochastyczne modelowanie ruchu ceny w niejednorodnym ośrodku książki: jak ująć ruch ceny (np. dyfuzja ze zmiennym dryfem, skokami Hawkesa i lepkością zależną od ceny $p$), gdzie lokalna masa obrony $M(p)$ hamuje ruch, a próżnie płynności i klastry likwidacji/stopów nieliniowo go przyspieszają.
2. Pole Prawdopodobieństwa Dotarcia i Czasu Pierwszego Przejścia $P_{reach}(p, \tau)$: jak konstruować dynamiczną chmurę prawdopodobieństwa na horyzonty $\tau$ (sekundy / minuty), wyznaczającą tunele szybkiego przelotu, strefy grzęźnięcia ceny oraz kierunek najmniejszego oporu.
3. Dynamika Kontaktu z Barierą / Blizną — rozkład trójstanowy $P_{bounce}(p)$ vs. $P_{break}(p)$ vs. $P_{pin}(p)$: jak w miarę zbliżania się ceny do ściany, klastra lub blizny na bieżąco aktualizować (np. bayesowsko w każdym ticku kontaktu!) szanse na: (a) absorpcję i odbicie, (b) przełamanie i akcelerację w próżnię, (c) przyklejenie i mielenie ceny wokół poziomu.
4. Teoretyczne Szczyty, Dołki i Horyzont Wyczerpania Impulsu $P_{exhaustion}(p, t)$: jak matematycznie wyznaczać strefę cenową, w której trwający właśnie impuls wytraci paliwo (równanie bilansu energii kinetycznej agresorów i wyzwalanych kaskad względem skumulowanej pracy tarcia absorpcyjnego, wygasania przyspieszenia, drenażu agresji i dywergencji Spot vs Perp) — czyli dynamiczne szacowanie ekstremum fali zanim ona wygaśnie.
5. Inne nieszablonowe pola probabilistyczne warte dodania do arsenału: zaproponuj dodatkowe rozkłady lub miary niepewności/asymetrii (np. prawdopodobieństwo fałszywego wybicia / pułapki płynnościowej, rozkład oczekiwanego poślizgu kierunkowego, indeks kruchości poziomu), które wzbogacą „Rentgen Vision”.

Przedstaw szerokie spektrum podejść matematycznych (analitycznych, procesów punktowych, bayesowskich, fizycznych), które możemy później testować pojedynczo i łączyć w hybrydy.

## Tura 1 — Asystent

Wchodzimy w serce wnioskowania całego systemu **BTCUSD „Rentgen Vision”** (zgodnie z architekturą w [MASTER_HUB_Architektura_i_Ksiega_Zjawisk.md](file:///home/antigravity/upload/MASTER_HUB_Architektura_i_Ksiega_Zjawisk.md)). Wątki 1–5 wykonują tomografię stanu ukrytego rynku *tu i teraz*, natomiast **Wątek 6** działa jak **silnik propagacji stochastycznej**: zamienia chwilowy przekrój sił, mas, paliwa kaskadowego i blizn w rygorystyczne, dynamiczne rozkłady prawdopodobieństwa na osi ceny $p$ i horyzontu $\tau$.

Aby żadna formuła nie wisiała w próżni, przyjmijmy najpierw spójną reprezentację wejścia z niższych warstw — **chwilowego tensora pola mikrostruktury** $\mathcal{F}\sb{t}(p)$ wzdłuż osi ceny $p$:

* **Ośrodek oporu (W1 + W2 + W4):** widoczny Twardy Rdzeń $M_{\text{sticky}}(p, t)$ z prawdopodobieństwem przeżycia zbliżenia $S_{\text{prox}}(p, t) \in [0,1]$, rozkład ukrytej rezerwy $\widehat{M}\sb{\text{dark}}(p, t)$ (z hazardem wyczerpania $h_{\text{depl}}$) oraz dodatnia ekspozycja opcyjna $\Gamma_{\text{GEX}}^+(p, t)$ tłumiąca ruch.
* **Ośrodek aktywny / paliwo endogeniczne (W1 + W2 + W4):** gęstość wymuszonej płynności agresywnej wyzwalanej przez sam fakt dotarcia ceny do $p$ — klastry likwidacji i Stop-Lossów $\rho_{\text{fuel}}^\pm(p, t)$, ujemna Gamma $\Gamma_{\text{GEX}}^-(p, t)$ oraz potencjał *Flippingu* (*Vacuum-Assisted Ignition*).
* **Siły napędowe i termodynamika (W2 + W3 + W4):** aktywny dryf algorytmów wielorybów $\Phi_{\text{algo}}(t)$ [USD/s], przekoszenie inwentarza market makerów $Q_{\text{MM}}(t)$, wielokanałowa kinematyka $(v_p, \Pi_\Delta, a_\Delta, j_\Delta)$, temperatura wrzenia książki $T_{\text{MM}}(t)$, atrybucja jakości napędu ($\alpha_{\text{spot}}$ vs $\alpha_{\text{perp}}$) i wektor anomalii z Macierzy Fizyki Rozbieżności $\mathbf{D}\sb{t}$.
* **Geometria czasu i pamięci (W5):** ciągły tensor Reżimu $\mathbf{R}\sb{t}$ (narzucający naturalną skalę zmiennościową siatki $\delta_\sigma$) oraz pole Blizn $B_{\text{scar}}(p, t)$ z polaryzacją $\pi_{\text{scar}}(p) \in [-1, +1]$ ($+1$ = magnes/atraktor; $-1$ = bariera odrzucenia).

> **Kluczowy aksjomat dla Wątku 6 (Bimodalność Ośrodka):** Ściana o masie $100\text{ BTC}$ i przeżywalności $S_{\text{prox}} = 0.40$ **nie jest** fizycznie równoważna deterministycznej ścianie o masie $40\text{ BTC}$! Wartość oczekiwana gubi istotę zjawiska: w rzeczywistości ośrodek jest **losową mieszanką** (z szansą $0.40$ twardy mur $100\text{ BTC}$, z szansą $0.60$ ucieczka *Phantom Pull* otwierająca próżnię $0\text{ BTC}$). Nasze modele muszą przenosić tę wielomodalność aż do wynikowych pól prawdopodobieństwa.

Poniżej zestawiam szerokie spektrum podejść matematycznych dla wszystkich 5 obszarów.

---

## 1. Stochastyczne Modelowanie Ruchu Ceny w Niejednorodnym Ośrodku Książki

Klasyczna geometria ruchu Browna zakłada przestrzeń jednorodną i brak pamięci pędu. Na sub-sekundowym BTC książka zleceń jest **niejednorodnym, aktywnym ośrodkiem lepkosprężystym** (*random excitable medium*). Mamy tu cztery komplementarne paradygmaty modelowe:

### Koncepcja 1A: Inercyjna Dynamika Langevina II Rzędu ze Zmienną Lepkością i Potencjałem (Underdamped Microstructure SDE)
Dyfuzja I rzędu w samej cenie $P_t$ jest „ślepa” na to, z jakim pędem cena uderza w poziom. Wprowadzamy układ sprzężony położenia ceny $P_t$ i ukrytego pędu przepływu netto $u_t$:

$$
dP_t = \frac{u_t}{\eta(P_t, t)} \thinspace dt
$$

$$
du_t = \Big( F_{\text{drive}}(t) - \nabla_p U_{\text{struct}}(P_t, t) + \Phi_{\text{casc}}(P_t, u_t) - \zeta(P_t, t) u_t \Big) dt + \Sigma(P_t, T_{\text{MM}}) \thinspace dW_t + dJ_t
$$

* **Lokalna gęstość bezwładna (lepkość ośrodka) $\eta(p, t) = M_{\text{eff}}(p, t) + \epsilon_0$:** ten sam pęd agresorów $u_t$ w gęstej ścianie daje minimalny przyrost ceny $\dot{P}\sb{t}$, natomiast po wpadnięciu w próżnię płynności ($\eta \to \epsilon_0$) prędkość ceny eksploduje hiperbolicznie bez potrzeby dokładania nowego wolumenu.
* **Potencjał strukturalny $U_{\text{struct}}(p, t)$:** Blizny-Magnesy ($\pi_{\text{scar}} > 0$) i strefy *Positive Gamma* tworzą lokalne studnie potencjału ($-\nabla_p U$ ściąga cenę do środka kanału), a Blizny-Bariery ($\pi_{\text{scar}} < 0$) tworzą strome progi potencjału odpychającego.
* **Kierunkowy człon nadkrytyczny $\Phi_{\text{casc}}(p, u_t) = \kappa_+ \mathbf{1}\sb{\lbrace u_t > 0\rbrace} \rho_{\text{fuel}}^+(p) - \kappa_- \mathbf{1}\sb{\lbrace u_t < 0\rbrace} \rho_{\text{fuel}}^-(p)$:** aktywuje się wyłącznie zgodnie z wektorem ruchu — wejście ceny w klaster stopów/likwidacji zamienia tarcie w ujemne tłumienie (dopalacz pędu).

### Koncepcja 1B: Przestrzennie Modulowany Dwukierunkowy Proces Skokowy Hawkesa (Position-Coupled Marked Hawkes)
W skali 10–1000 Hz cena porusza się dyskretnymi skokami tickowymi $P_t = P_0 + \delta_p (N_t^+ - N_t^-)$. Intensywności skoków w górę $\lambda_t^+$ i w dół $\lambda_t^-$ sprzęgamy jednocześnie z historią czasową zdarzeń oraz aktualnym położeniem $P_t$ na mapie masy:

$$
\lambda_t^+ = \frac{\mu_{\text{algo}}^+(t) + \int_0^t \phi_{\text{trade}}(t-s) w_s \thinspace dN_s^+ + \int_0^t \phi_{\text{pull}}(t-s) \thinspace dC_s^{\text{ask}} + \alpha_{\text{ign}} \rho_{\text{fuel}}^+(P_t) v_p^+(t)}{1 + \beta \thinspace M_{\text{eff}}^{\text{ask}}(P_t^+, t)}
$$

* **Wzbudzenie krzyżowe przez ucieczki płynności ($dC_s^{\text{ask}}$):** fala anulowań po stronie Ask (*Phantom Pull*) podbija intensywność skoków w górę $\lambda_t^+$ na milisekundy *zanim* na taśmie `trade` pojawi się pierwsza agresywna transakcja.
* **Lokalny współczynnik rozgałęzienia $\mathcal{R}\sb{\text{loc}}(p)$:** w mianowniku stoi impedancja masy $M_{\text{eff}}^{\text{ask}}$, a w liczniku paliwo kaskadowe $\rho_{\text{fuel}}^+(p)$. Gdy cena wchodzi w obszar, gdzie $\alpha_{\text{ign}}\rho_{\text{fuel}}^+ / (1 + \beta M_{\text{eff}}) \ge 1$, proces Hawkesa staje się lokalnie **nadkrytyczny** — matematycznie generuje lawinę (*flash sweep*).

### Koncepcja 1C: Subordynacja Przestrzenna — Transformacja do Zegara Masy Skumulowanej $z(p)$ (Intrinsic Liquidity Coordinate)
Zamiast modelować skomplikowane SDE w krzywej przestrzeni ceny $p$, prostujemy samą przestrzeń! Definiujemy monotoniczną współrzędną skumulowanego oporu (tożsamą z krzywą *Real Cost-to-Move* z Wątku 3):

$$
z(p) = \text{sign}(p - P_t) \int_{P_t}^{p} M_{\text{eff}}(x, t) \thinspace dx
$$

W układzie współrzędnych masy $z$ ośrodek pasywny staje się **jednorodny**: skumulowany przepływ netto agresorów $Z_{t+\tau}$ ewoluuje jako znacznie prostszy proces z dryfem i skokami (np. proces Lévy'ego / Inverse Gaussian z dodatnimi skokami kaskadowymi $\Delta Z_{\text{casc}}$ po przekroczeniu progów $z(p_{\text{trig}}){}$). Powrót na oś ceny przez odwrotność $P_{t+\tau} = z^{-1}(Z_{t+\tau})$ z jakobianem $\frac{dp}{dz} = \frac{1}{M_{\text{eff}}(p)}$ automatycznie rozciąga próżnie w błyskawiczne przeloty i ściska twarde mury w płaskie plateau.

### Koncepcja 1D: Stochastyczny Układ Hybrydowy z Przełączaniem Stanu Ścian (PDMP / Latent Barrier-Switching Diffusion)
Każdej istotnej ścianie $p_k$ przypisujemy ukryty zmienny stan $\xi_k(t) \in \lbrace\text{Hold}, \text{Pull}, \text{Flip}\rbrace$ z intensywnością przejścia zależną od malejącego dystansu $|P_t - p_k|$ i temperatury $T_{\text{MM}}$. Trajektoria ceny jest mieszanką reżimów ośrodka — to jedyna klasa modeli, która analitycznie oddaje zjawisko *Vacuum-Assisted Ignition* (ściana najpierw hamuje cenę, a w chwili przełączenia $\text{Hold} \to \text{Flip}$ znika z mianownika i dodaje impuls agresywny do licznika).

---

## 2. Pole Prawdopodobieństwa Dotarcia i Czasu Pierwszego Przejścia $P_{\text{reach}}(p, \tau)$

Na starcie rozdzielmy ściśle dwie wielkości probabilistyczne, bo ich zestawienie daje ogromną wartość informacyjną:
1. **Gęstość położenia końcowego** $f(p, \tau) = \frac{\partial}{\partial p}\mathbb{P}(P_{t+\tau} \le p \mid \mathcal{F}\sb{t})$ — gdzie cena *znajdzie się* dokładnie w chwili $t+\tau$.
2. **Pole Dotarcia (First-Passage Probability)** $P_{\text{reach}}(p, \tau) = \mathbb{P}(\tau_p \le \tau \mid \mathcal{F}\sb{t})$, gdzie $\tau_p = \inf\lbrace s > 0 : (P_{t+s}-p)(P_t-p) \le 0\rbrace$ — szansa, że cena *przynajmniej raz dotknie lub przebije* poziom $p$ w oknie $[0, \tau]$.

> **Diagnostyka różnicy pól:** Jeśli dla poziomu $p$ mamy wysokie $P_{\text{reach}}(p, \tau) \approx 0.75$, ale bardzo niską gęstość przebywania $f(p, \tau) \approx 0$, matematyka mówi wprost: **„Poziom $p$ zostanie zahaczony szybkim knotem (sweep), ale cena zostanie z niego natychmiast wyrzucona”**.

### Podejście 2A: Funkcja Skali $s(p)$, Miara Prędkości $m(p)$ i Równanie Kołmogorowa Wstecz
Dla niejednorodnej dyfuzji z efektywnym dryfem $\mu_{\text{eff}}(p)$ i zmiennością lokalną $\sigma_{\text{eff}}(p) \propto \frac{\sigma_{\text{flow}}(t)}{M_{\text{eff}}(p)}$ klasyczna teoria dyfuzji jednowymiarowych daje dwie fundamentalne miary geometryczne ośrodka:

1. **Funkcja Skali (Scale Function — dokładny Kierunek Najmniejszego Oporu):**

   $$s(p) = \int_{P_t}^{p} \exp\left( -2 \int_{P_t}^{y} \frac{\mu_{\text{eff}}(x)}{\sigma_{\text{eff}}^2(x)} \thinspace dx \right) dy$$

   Szansa dotarcia do górnego celu $P_t + \Delta p$ *zanim* cena dotknie symetrycznego dolnego celu $P_t - \Delta p$ wynosi dokładnie:

   $$\mathbb{P}(\tau_{P_t + \Delta p} < \tau_{P_t - \Delta p}) = \frac{s(P_t) - s(P_t - \Delta p)}{s(P_t + \Delta p) - s(P_t - \Delta p)}$$

2. **Miara Prędkości (Speed Measure — detektor Tuneli Przelotu i Stref Grzęźnięcia):**

   $$m(p) = \frac{2}{\sigma_{\text{eff}}^2(p) \thinspace s'(p)}$$

   Gęstość oczekiwanego czasu przebywania ceny (*Green's occupation density*) wokół poziomu $p$ jest wprost proporcjonalna do $m(p)$!
   * **Strefy grzęźnięcia (lepkości):** duże $m(p)$ (wysoka masa $M_{\text{eff}}(p)$ + siła przywracająca dodatniej Gammy lub korytarza MM).
   * **Tunele szybkiego przelotu:** $m(p) \to 0$ (próżnia płynności lub klaster likwidacji), gdzie czas tranzytu przez przedział $[p_1, p_2]$ dąży do zera.
3. **Pełna ewolucja czasowa $P_{\text{reach}}(p^{\ast}, \tau)$:** rozwiązanie równania Kołmogorowa wstecz $\partial_\tau G = \mathcal{L} G$ z warunkiem absorbującym w $p^{\ast}$ (lub jego transformaty Laplace’a $\mathcal{L}\tilde{u}(p; \lambda) = \lambda \tilde{u}$ dla wiązki horyzontów $\tau \in \lbrace5\text{s}, 15\text{s}, 60\text{s}, 300\text{s}\rbrace$).

### Podejście 2B: Supremum Bieżące w Przestrzeni Bilansu Kosztu Netto (Cliff-and-Plateau First-Passage)
Wprowadźmy profil skumulowanej bariery energetycznej netto od $P_t$ do $y$:

$$
B_{\text{net}}(y) = \int_{P_t}^{y} \Big( M_{\text{eff}}(x, t) - \eta_{\text{casc}} \rho_{\text{fuel}}^+(x, t) \Big) dx
$$

Zauważmy rzecz niezwykłą: gdy za ścianą na $y_1$ leży próżnia lub klaster likwidacji ($\eta_{\text{casc}} \rho_{\text{fuel}}^+ > M_{\text{eff}}$), funkcja $B_{\text{net}}(y)$ **maleje** na odcinku $(y_1, y_2)$! Warunkiem dotarcia ceny do dowolnego $p > P_t$ jest pokonanie **najwyższego grzbietu po drodze**, czyli:

$$
P_{\text{reach}}(p, \tau) = \mathbb{P}\left( \sup_{0 \le s \le \tau} Z_s \ge \sup_{P_t \le y \le p} B_{\text{net}}(y) \thickspace\middle|\thickspace \mathcal{F}\sb{t} \right)
$$

Ponieważ $\sup_{P_t \le y \le p} B_{\text{net}}(y)$ jest stałe na całym odcinku próżni/kaskady za przełamaną ścianą $y_1$, pole $P_{\text{reach}}(p, \tau)$ tworzy charakterystyczny **uskok na ścianie $y_1$, a tuż za nią płaski tunel stałego prawdopodobieństwa aż do kolejnej zapory $y_2$** (jeśli przebijesz $y_1$, dostajesz przelot do $y_2$ niemal „za darmo”).

### Podejście 2C: Generator Łańcucha Markowa w Czasie Ciągłym z Nielokalnymi Skokami ($\mathbf{Q}\sb{t}$-Matrix Propagation)
Na dynamicznej siatce $K$ kubełków cenowych z Wątku 5 budujemy macierz intensywności przejść $\mathbf{Q}\sb{t}$: elementy trójdiagonalne opisują dyfuzję tick-po-ticku, natomiast elementy pozadiagonalne $q_{i, i+m}$ opisują **nielokalne przeskoki sweepów** przez próżnie oraz warunkowe zapadnięcie się ściany (*Phantom Pull*). Wyzerowanie wiersza docelowego kubełka $j^{\ast}$ (stan pochłaniający) pozwala jednym eksponensem macierzowym $\exp(\tau \mathbf{Q}\sb{t}^{(j^{\ast})})$ uzyskać dokładny rozkład $P_{\text{reach}}(p_{j^{\ast}}, \tau)$ uwzględniający skoki i ucieczki płynności.

### Podejście 2D: Całki po Trajektoriach i Działanie Onsagera–Machlupa ( Tunele Instantonowe )
Minimalizacja funkcjonału działania Freidlina–Wentzella $\mathcal{S}\sb \\tau[p(\cdot)] = \frac{1}{2}\int_0^\tau \left(\frac{\dot{p} - \mu_{\text{eff}}(p)}{\sigma_{\text{eff}}(p)}\right)^2 ds$ wyznacza **najbardziej prawdopodobną trajektorię przelotu (ścieżkę najmniejszego działania)** oraz wychwytuje rzadkie, nieliniowe scenariusze „zapłonu przez cienką przegrodę” (*instanton tunneling*): mały fluktuacyjny docisk przebija wąską ścianę, za którą ujemny koszt kaskady sam niesie cenę o kilkaset USD.

---

## 3. Dynamika Kontaktu z Barierą / Blizną: Rozkład Trójstanowy $P_{\text{bounce}}$ vs. $P_{\text{break}}$ vs. $P_{\text{pin}}$

Aby rozkład trójstanowy dla bariery lub blizny $p_B$ był matematycznie jednoznaczny (i twardo falsyfikowalny w Wątku 7!), definiujemy zdarzenia na lokalnym oknie czasoprzestrzennym wokół strefy kontaktu $[p_B - \Delta_{\text{bounce}}, \thinspace p_B + \Delta_{\text{break}}] \times [0, \tau_{\text{pin}}]$ (gdzie progi $\Delta$ są skalowane zmiennością reżimu $\delta_\sigma$ z Wątku 5; zapis dla ataku od dołu na opór $p_B$):

* **$\mathcal{E}\sb{\text{break}}$ (Przełamanie):** pierwsze wyjście ceny górą przez $p_B + \Delta_{\text{break}}$ przed czasem $\tau_{\text{pin}}$.
* **$\mathcal{E}\sb{\text{bounce}}$ (Odbicie):** pierwsze wyjście ceny dołem przez $p_B - \Delta_{\text{bounce}}$ (po uprzednim wejściu w strefę oddziaływania bariery) przed czasem $\tau_{\text{pin}}$.
* **$\mathcal{E}\sb{\text{pin}}$ (Przyklejenie / Mielenie):** utrzymanie ceny wewnątrz pasa $[p_B - \Delta_{\text{bounce}}, p_B + \Delta_{\text{break}}]$ przez cały horyzont $\tau_{\text{pin}}$ (lub przekroczenie krytycznego **czasu lokalnego / obrotu mielenia** $L_t(p_B) \ge L_{\text{pin}}$ przy zerowym przemieszczeniu netto).

Zdarzenia te są rozłączne i wyczerpujące: $P_{\text{bounce}} + P_{\text{break}} + P_{\text{pin}} \equiv 1$. Jak aktualizować je w czasie rzeczywistym, tick po ticku?

### Model 3A: Sekwencyjny Filtr Bayesowski Ukrytego Typu i Rezerwy Bariery (Tick-by-Tick SMC / Conjugate Updating)
Traktujemy barierę na $p_B$ jako nieobserwowalny w pełni wektor stanu $(\Theta_B, R_t)$, gdzie:
* $\Theta_B \in \lbrace\mathcal{H}\sb{\text{spoof}} \text{ (Iluzja)}, \thinspace \mathcal{H}\sb{\text{sticky}} \text{ (Skończony Mur)}, \thinspace \mathcal{H}\sb{\text{dark}} \text{ (Odnawialny Iceberg / Snajper IOC)}, \thinspace \mathcal{H}\sb{\text{corridor}} \text{ (Dwustronny Pin MM / Dodatnia Gamma)}\rbrace$,
* $R_t \ge 0$ to bieżący rozkład a posteriori **pozostałej rezerwy obronnej** [BTC].

1. **Prior (z daleka):** inicjowany przez przeżywalność $S_{\text{prox}}$ (W1), estymację $\widehat{M}\sb{\text{dark}}$ (W2), profil $\Gamma_{\text{GEX}}(p_B)$ (W4) oraz polaryzację Blizny $\pi_{\text{scar}}(p_B)$ (W5: blizna-magnes podbija prior $\mathcal{H}\sb{\text{corridor}}$, blizna-bariera podbija $\mathcal{H}\sb{\text{dark}}$).
2. **Aktualizacja w fazie zbliżania (zanim dojdzie do kontaktu!):** każdy krok zmniejszający dystans $d_t = |p_B - P_t|$ dostarcza obserwacji zachowania kolejki $\mathbf{y}\sb{t}$. Ucieczka drobnicy stojącej 1–2 ticki przed ścianą (*Queue-Jumping flight*) lub drgania anulowań mnożą wiarygodność $\mathcal{H}\sb{\text{spoof}}$, podnosząc $P_{\text{break}}$ zanim padnie pierwszy strzał.
3. **Aktualizacja w każdym ticku zwarcia ($k$-ta paczka uderzająca o wolumenie $\delta v_k$):** porównujemy rozmiar agresji $\delta v_k$ ze zmianą widocznej głębi $\Delta L_k$ w oknie $\Delta t \le 50\text{ ms}$:
   * $\Delta L_k > \delta v_k$ (uderzenie wywołuje paniczne anulowania współuczestników kolejki) $\implies$ skokowy drenaż rozkładu $R_t$ i gwałtowny wzrost $P_{\text{break}}$.
   * $\Delta L_k \approx \delta v_k$ (czysty liniowy pobór masy bez dolewek) $\implies$ przesunięcie rozkładu rezerwy $R_k = R_{k-1} - \delta v_k$ (widzimy na żywo zamianę ściany w *Hollow Wall*!).
   * $\Delta L_k \ll \delta v_k$ lub natychmiastowa kontra zleceniem IOC $\implies$ wykładniczy skok prawdopodobieństwa a posteriori $\mathbb{P}(\mathcal{H}\sb{\text{dark}} \mid \mathcal{F}\sb{t_k})$, rewizja rezerwy $R_t$ w górę i dominacja $P_{\text{bounce}}$.
   * Symetryczne dokładanie płynności z obu stron po kontakcie + gasnąca temperatura $T_{\text{MM}}$ $\implies$ dominacja $\mathcal{H}\sb{\text{corridor}}$ i wzrost $P_{\text{pin}}$.

### Model 3B: Model Trzech Ryzyk Konkurencyjnych (Continuous-Time Competing Risks Survival)
Modelujemy czas trwania zwarcia przez dwa chwilowe, zależne od mikrostruktury hazardy wyjścia z pasa kontaktu:
* **Hazard przełamania** $h_{\text{break}}(t) = \Phi_1\left(\frac{\lambda_{\text{agg}}^+(t)\bar{v}}{\mathbb{E}[R_t] + \epsilon}, \thinspace a_\Delta^+(t), \thinspace h_{\text{depl}}(t), \thinspace \rho_{\text{fuel}}^+(p_B + \delta)\right)$,
* **Hazard odbicia** $h_{\text{bounce}}(t) = \Phi_2\left(\frac{\Pi_\Delta^+(t)}{|v_p(t)| + \epsilon}\text{ [absorpcja]}, \thinspace -j_\Delta(t), \thinspace I_{\text{IOC\textunderscore counter}}(t), \thinspace Q_{\text{MM}}(t)\right)$.

Niech $S_{\text{contact}}(s) = \exp\left(-\int_t^s [h_{\text{break}}(u) + h_{\text{bounce}}(u)]\thinspace du\right)$ oznacza prawdopodobieństwo pozostania w zwarciu do chwili $s$. Wówczas trójstanowy rozkład wynika z czystego rachunku przeżycia (bez sztucznego normowania!):

$$
P_{\text{break}}(t) = \int_t^{t+\tau_{\text{pin}}} h_{\text{break}}(s) S_{\text{contact}}(s) \thinspace ds, \qquad P_{\text{bounce}}(t) = \int_t^{t+\tau_{\text{pin}}} h_{\text{bounce}}(s) S_{\text{contact}}(s) \thinspace ds
$$

$$
P_{\text{pin}}(t) = S_{\text{contact}}(t + \tau_{\text{pin}}) = \exp\left(-\int_t^{t+\tau_{\text{pin}}} \big[h_{\text{break}}(u) + h_{\text{bounce}}(u)\big] du\right)
$$

Gdy agresja i kontra wzajemnie się znoszą przy silnym tłumieniu *Positive Gamma*, oba hazardy $h_{\text{break}}, h_{\text{bounce}} \to 0$, przez co $P_{\text{pin}}(t)$ naturalnie dąży do $1$.

### Model 3C: Dyfuzja z Lepkim Brzegiem Fellera (Feller’s Sticky Diffusion & Local Time)
W rachunku procesów Markowa istnieje dokładny model przyklejania się trajektorii do punktu: **Sticky Brownian Motion Fellera**, zadany warunkiem brzegowym w punkcie bariery $p_B$:

$$
\vartheta_{\text{stick}}(p_B) \thinspace \frac{\partial u}{\partial t}(p_B, t) = \frac{1}{2}\sigma^2 \frac{\partial^2 u}{\partial p^2}(p_B, t) + \mu \frac{\partial u}{\partial p}(p_B, t)
$$

Parametr lepkości punktowej $\vartheta_{\text{stick}}(p_B) \ge 0$ (sterowany przez ekspozycję $\Gamma_{\text{GEX}}^+(p_B)$, siłę *Corridor Pinning* oraz polaryzację Blizny-Magnesu) sprawia, że proces spędza na poziomie $p_B$ dodatni wymiar czasu Lebesgue’a! Analityczne rozwinięcie problemu wyjścia z przedziału $[-\Delta_{\text{bounce}}, +\Delta_{\text{break}}]$ w czasie $\tau_{\text{pin}}$ daje zamknięte wzory na $(P_{\text{bounce}}, P_{\text{break}}, P_{\text{pin}})$.

### Model 3D: Mechanika Zderzeń Sprężystych vs. Plastycznych (Elastic vs. Plastic Microstructure Collision)
Fizycznie odróżniamy tu **odbicie** od **przyklejenia**:
* Jeśli impuls atakujących $\mathcal{I}\sb{\text{att}}$ przekracza wytrzymałość na kruche pęknięcie $\mathcal{W}\sb{\text{wall}}$ $\implies$ **Break**.
* Jeśli $\mathcal{I}\sb{\text{att}} < \mathcal{W}\sb{\text{wall}}$ i zderzenie ma wysoki **współczynnik restytucji sprężystej** $e_{\text{rest}} \in (0,1]$ (obecność snajpera IOC, agresywnego rozładowania inwentarza MM lub uwięzionych spóźnionych longów na szczycie) $\implies$ **Bounce**.
* Jeśli $\mathcal{I}\sb{\text{att}} \le \mathcal{W}\sb{\text{wall}}$, lecz zderzenie jest **całkowicie niesprężyste / plastyczne** ($e_{\text{rest}} \to 0$: pasywny iceberg pochłania cały pęd, ale nikt nie inicjuje agresywnej kontry, a cena akceptuje nową wycenę) $\implies$ **Pin**.

---

## 4. Teoretyczne Szczyty, Dołki i Horyzont Wyczerpania Impulsu $P_{\text{exhaustion}}(p, t)$

Chcemy w trakcie trwającego impulsu (załóżmy fali wzrostowej z aktualną ceną $P_t$ i prędkością $v_p > 0$) wyznaczyć rozkład gęstości jego ostatecznego ekstremum $f_{P_{\max}}(p \mid \mathcal{F}\sb{t})$ oraz dystrybuantę wygaśnięcia fali $P_{\text{exhaustion}}(p, t) = \mathbb{P}(P_{\max} \le p \mid \mathcal{F}\sb{t})$ **zanim** fala zawróci.

### Koncepcja 4A: Stochastyczne Twierdzenie o Bilansie Energii Kinetycznej, Paliwa i Pracy Tarcia Absorpcyjnego
Trwający impuls dysponuje w chwili $t$ losowym zasobem **energii napędowej** $\mathcal{E}\sb{t}$:

$$
\mathcal{E}\sb{t} = \Big( \mathcal{E}\sb{\text{kin}}(\Pi_\Delta(t), v_p(t)) + \mathcal{E}\sb{\text{parent}}(\Phi_{\text{algo}}(t), \hat{\tau}\sb{\text{rem}}) \Big) \cdot \Psi_{\text{driver}}(\alpha_{\text{spot}}, \alpha_{\text{perp}}, \delta_{\text{mark}})
$$

gdzie mnożnik jakości napędu $\Psi_{\text{driver}} \in (0, 1]$ silnie dyskontuje tzw. *Perp-Led Hollow Move* (z Wątku 4: rajd napędzany samym lewarem Perp przy pasywnej sprzedaży na Spocie USD ma wysoką stopę rozpadu energii).

Przesunięcie ceny z $P_t$ do kandydata na szczyt $p > P_t$ wymaga wykonania skumulowanej **pracy netto przeciwko siłom oporu i sprężystości MM, pomniejszonej o wyzwalane po drodze kaskady**:

$$
\mathcal{W}\sb{\text{net}}(P_t \to p) = \int_{P_t}^{p} \Big[ \underbrace{M_{\text{sticky}}(x)S_{\text{prox}}(x) + \widehat{M}\sb{\text{dark}}(x) + \gamma_+\Gamma_{\text{GEX}}^+(x) + \kappa_{\text{inv}} Q_{\text{MM}}(x)}\sb{\text{tarcie absorpcyjne + naciąg sprężyny inwentarza MM}} - \underbrace{\eta_{\text{conv}}\big(\rho_{\text{fuel}}^+(x) + \gamma_-\Gamma_{\text{GEX}}^-(x)\big)}\sb{\text{doładowanie paliwem likwidacji/stopów/neg-Gammy}} \Big] dx
$$

Teoretyczny szczyt fali $P_{\max}$ to **punkt pierwszego wyzerowania energii resztkowej**:

$$
P_{\max} = \inf \big\lbrace p > P_t : \mathcal{E}\sb{t} - \mathcal{W}\sb{\text{net}}(P_t \to p) + \widetilde{\varepsilon}(p) \le 0 \big\rbrace
$$

> **Niezwykła własność topograficzna tego równania:** Wewnątrz klastra likwidacji shortów podcałkowa praca $\mathcal{W}\sb{\text{net}}$ jest *ujemna* (ośrodek dodaje energii zamiast ją odbierać). W efekcie gęstość zatrzymania fali $f_{P_{\max}}(p)$ spada w pasie likwidacji niemal do **zera** (*strefa zakazana dla szczytu*), po czym tworzy ostry pik gęstości dokładnie tam, gdzie paliwo likwidacyjne się kończy i uderza w pierwszą twardą ścianę Spot / Positive Gamma!

### Koncepcja 4B: Zanik Współczynnika Rozgałęzienia Lawiny Hawkesa (Branching Extinction Projection)
Każdy impuls i squeeze można opisać jako proces rozgałęziony o chwilowym efektywnym współczynniku reprodukcji agresji $\mathcal{R}\sb{t}$ (ile jednostek kolejnego agresywnego wolumenu generuje 1 jednostka bieżącej agresji).
Gdy z Wątku 3 wykrywamy wczesną fazę hamowania (cena $P_t$ wciąż rośnie, $\Pi_\Delta > 0$, ale przyspieszenie $a_\Delta(t) < 0$, zryw $j_\Delta(t) < 0$, a odstępy między paczkami sweepów się wydłużają), współczynnik spada poniżej progu krytycznego: $\mathcal{R}\sb{t} < 1$.
Z teorii procesów rozgałęzionych Galtona–Watsona–Hawkesa rozkład **całkowitego pozostałego wolumenu lawiny do momentu jej wygaśnięcia** $V_{\text{rem}}$ jest znany analitycznie (rozkład Borela–Tannera / asymptotyka Inverse Gaussian):

$$
\mathbb{E}[V_{\text{rem}} \mid \mathcal{F}\sb{t}] = \frac{V_{\text{active}}(t)\thinspace\mathcal{R}\sb{t}}{1 - \mathcal{R}\sb{t}}, \qquad \text{Var}(V_{\text{rem}} \mid \mathcal{F}\sb{t}) = \frac{V_{\text{active}}(t)\thinspace\mathcal{R}\sb{t}}{(1 - \mathcal{R}\sb{t})^3}\thinspace\sigma_{\text{child}}^2
$$

Rzutowanie rozkładu pozostałego paliwa wolumenowego $V_{\text{rem}}$ przez odwrotną krzywą rzeczywistego kosztu ruchu z Wątku 3:

$$
P_{\max} = C_{\text{move}}^{-1}(V_{\text{rem}})
$$

natychmiast wyznacza pełny przedział ufności (np. pasmo kwantyli $q_{50}, q_{80}, q_{95}$) strefy cenowej, w której impuls wyda ostatnie tchnienie!

### Koncepcja 4C: Punkt Zwrotny w Przestrzeni Fazowej Kinematyki i Fizyki Rozbieżności $(P_t, v_t, a_t)$
Modelujemy trajektorię w przestrzeni fazowej z nieliniowym tłumieniem zależnym od dywergencji z Wątku 3:
* **Scenariusz I — Dywergencja Absorpcyjna na Szczycie** ($\Pi_\Delta \uparrow\uparrow$, ale $v_p \downarrow 0$): współczynnik tarcia ukrytego $\zeta_{\text{hidden}}(t)$ gwałtownie rośnie $\implies$ rozkład czasu zatrzymania $\tau_{\text{turn}} = \inf\lbrace s > t : v_p(s) \le 0\rbrace$ zapada się do ułamków sekund, a chmura $f_{P_{\max}}(p)$ kondensuje w wąski „niewidzialny sufit” kilka dolarów nad $P_t$.
* **Scenariusz II — Próżniowy Lot bez Paliwa** ($v_p \uparrow$, ale $\Pi_\Delta \downarrow$ i $\alpha_{\text{spot}} \downarrow$): masa pędu jest znikoma („wydmuszka kinetyczna”) $\implies$ model prognozuje wyczerpanie dokładnie na krawędzi najbliższego nawisu płynności pasywnej lub odchylenia bazy Mark–Last.

### Koncepcja 4D: Faktoryzacja Wienera–Hopfa i Lokalny Hazard Wyczerpania $h_{\text{exh}}(p)$
Dla procesu ze skokami wchodzącego w obszar rosnącego dryfu powrotnego $-\mu_{\text{revert}}(p)$ (naciąg bazy, ekstremum fundingu, przeciążenie $Q_{\text{MM}}$), rozkład supremum $\overline{P}\sb \\tau = \sup_{0 \le s \le \tau} P_{t+s}$ wyznaczamy przez faktoryzację Wienera–Hopfa (lub funkcję skali $s(p){}$). Pochodna logarytmiczna ogona:

$$
h_{\text{exh}}(p) = -\frac{\partial}{\partial p} \ln \mathbb{P}(\overline{P}\sb \\tau \ge p \mid \mathcal{F}\sb{t})
$$

tworzy **Lokalną Gęstość Hazardu Zwrotu** — wskazuje konkretne pasma cenowe, na których warunkowe prawdopodobieństwo zakończenia fali na każdego kolejnego dolara ruchu osiąga lokalne maksimum.

---

## 5. Dodatkowe Nieszablonowe Pola Probabilistyczne do Arsenału „Rentgen Vision”

Poza powyższą czwórką proponuję włączyć do architektury Wątku 6 sześć wysoce asymetrycznych miar, które bezpośrednio przekładają ukrytą mechanikę HFT na przewagę decyzyjną tradera:

### 5.1. Pole Pułapki Płynnościowej i Fałszywego Wybicia — $P_{\text{trap}}(p_B, \tau_1, \tau_2)$ (*Engineered Stop-Run & Reversal Field*)
Łączy zjawisko #16 (*Engineered Stop-Run* z W2) i #18 (*Perp-Led Hollow Move* z W4). Jest to prawdopodobieństwo **zdarzenia ścieżkowo złożonego**: cena najpierw przebija kluczowy opór/wsparcie $p_B$ w krótkim oknie $\tau_1$, wpadając w kieszeń Stop-Lossów $[p_B + \delta_1, p_B + \delta_{\text{cap}}]$, po czym w oknie $\tau_2$ gwałtownie wraca z powrotem pod $p_B - \Delta_{\text{rev}}$:

$$
P_{\text{trap}}^+(p_B) = \mathbb{P}\left( \sup_{0 \le s \le \tau_1} P_{t+s} \in [p_B + \delta_1, \thinspace p_B + \delta_{\text{cap}}] \thickspace \cap \thickspace \inf_{\tau_1 < u \le \tau_1+\tau_2} P_{t+u} \le p_B - \Delta_{\text{rev}} \thickspace\middle|\thickspace \mathcal{F}\sb{t} \right)
$$

Pole świeci ekstremalnie wysoko, gdy tuż za widocznym szczytem $p_B$ leży łatwy do sięgnięcia przez próżnię klaster stopów $\rho_{\text{fuel}}^+$, ale bezpośrednio nad nim na $p_B + \delta_{\text{cap}}$ czai się potężna ciemna masa $\widehat{M}\sb{\text{dark}}^{\text{spot}}$ (instytucjonalny wieloryb używający wywołanej lawiny kupna stopów do wypełnienia swojego dużego shorta!).

### 5.2. Indeks Kruchości Strukturalnej i Podatności Lawinowej — $\mathcal{F}\sb{\text{frag}}(p, t)$ (*Avalanche Susceptibility*)
Inspirowany fizyką układów samoorganizującej się krytyczności: mierzy **pochodną wrażliwości (pochodną Frécheta)** pola dotarcia względem niewielkiego szoku agresywnego przepływu $\delta Q$:

$$
\mathcal{F}\sb{\text{frag}}(p, t) = \frac{\partial P_{\text{reach}}(p, \tau)}{\partial Q_{\text{shock}}}\Bigg|\sb{Q_{\text{shock}}=0}
$$

Odsłania „ciche miny” na wykresie: sytuacje, gdy rynek wygląda na spokojny, ale stoi na krawędzi kaskady domina (*Phantom Pull* $\to$ próżnia $\to$ klaster likwidacji $\to$ *Negative Gamma*), gdzie pojedynczy rynkowy sweep o wielkości 20–30 BTC jest w stanie wywołać przesunięcie ceny o kilkaset USD.

### 5.3. Wskaźnik Bifurkacji / Rozszczepienia Chmury — $\mathcal{B}\sb{\text{bif}}(\tau)$ (*Knife-Edge Bimodality Gauge*)
Zwykła miara zmienności (odchylenie standardowe) nie odróżnia **szerokiego szumu gaussowskiego** (mielenie w konsolidacji) od **rozszczepienia dwumodalnego** (układ na ostrzu noża przed gwałtownym wybiciem w górę *albo* w dół, z zerową szansą pozostania w miejscu — np. podczas wrzenia książki *Pre-Breakout Boil* z W3).
Mierząc ujemną krzywiznę log-gęstości w bieżącej cenie $-\partial_{pp} \ln f(P_t, \tau) > 0$ (lub odległość Wassersteina $W_2$ od najbliższego rozkładu jednomodalnego), $\mathcal{B}\sb{\text{bif}}(\tau)$ ostrzega tradera: *„Bieżąca cena* $P_t$ *przestała być punktem równowagi — zamieniła się w niestabilne siodło potencjału”*.

### 5.4. Pole Grawitacji Powrotnej (Domknięcia Anomalii) — $P_{\text{revert}}(p, \tau)$ (*Magnet Pullback Field*)
Gdy gwałtowny impuls przelatuje przez próżnię, zostawiając za sobą niedokończoną aukcję, niezhedgowany nawis market makerów $Q_{\text{MM}}$ oraz świeżą Bliznę-Magnes ($\pi_{\text{scar}} > 0$ z W5), $P_{\text{revert}}(p, \tau)$ szacuje prawdopodobieństwo powrotnego retestu poziomu $p$ po wygaśnięciu bieżącego pędu. Pozwala odróżnić **trwałe wybicie strukturalne** (napęd Spot USD, wyczyszczone OI, brak długu inwentarzowego MM $\implies P_{\text{revert}} \ll 1$) od **gumowego rozciągnięcia**, które musi wrócić po płynność ($\implies P_{\text{revert}} \gg 0.7$).

### 5.5. Pole Toksyczności Wypełnienia Pasywnego i Poślizgu Egzekucyjnego — $P_{\text{toxic}}(p, \tau)$ & $\text{CVaR}\sb{\text{slip}}(V, \pm)$
Narzędzie ochrony egzekucji samego tradera:
* **$P_{\text{toxic}}(p, \tau) = \mathbb{P}\big(\text{przebicie } p \text{ o } > \Delta_{\text{loss}} \text{ w } \Delta t \text{ po dotknięciu } p \mid \tau_p \le \tau\big)$:** prawdopodobieństwo *adverse selection* przy stawianiu własnego zlecenia Limit na poziomie $p$. Odpowiada na pytanie: *„Jeśli rynek wypełni mój Limit na* $p$*, to czy będzie to zdrowe dotknięcie z szansą na odbicie, czy zostanę rozjechany przez rozpędzony pociąg kaskady?”*
* **$\text{CVaR}\sb{\text{slip}}(V, \pm)$:** warunkowy ogon (95. percentyl) poślizgu przy wejściu/wyjściu zleceniem Market o wielkości $V$, uwzględniający prawdopodobieństwo jednoczesnej ucieczki płynności ($1 - S_{\text{prox}}$) w milisekundzie egzekucji.

### 5.6. Powierzchnia Czystej Przewagi Mikrostrukturalnej nad Martyngałem — $\mathcal{E}\sb{\text{edge}}(r_{\text{up}}, r_{\text{down}}, \tau)$
Dla dowolnej pary odległości docelowej $+r_{\text{up}}$ (Target) i obronnej $-r_{\text{down}}$ (Stop) wokół bieżącej ceny $P_t$, w procesie bezdryfowego martyngału szansa uderzenia w $+r_{\text{up}}$ przed $-r_{\text{down}}$ wynosi $\frac{r_{\text{down}}}{r_{\text{up}} + r_{\text{down}}}$. Definiujemy **znormalizowany iloraz przewagi pierwszego wyjścia**:

$$
\mathcal{E}\sb{\text{edge}}(r_{\text{up}}, r_{\text{down}}, \tau) = \frac{\mathbb{P}\big(\tau_{P_t + r_{\text{up}}} < \min(\tau_{P_t - r_{\text{down}}}, \tau) \mid \mathcal{F}\sb{t}\big)}{\mathbb{P}\big(\tau_{P_t - r_{\text{down}}} < \min(\tau_{P_t + r_{\text{up}}}, \tau) \mid \mathcal{F}\sb{t}\big)} \cdot \frac{r_{\text{up}}}{r_{\text{down}}}
$$

Dla losowego błądzenia $\mathcal{E}\sb{\text{edge}} \equiv 1.0$ dla każdej pary $(r_{\text{up}}, r_{\text{down}})$. Mapa odchyleń $\mathcal{E}\sb{\text{edge}} \gg 1$ (lub $\ll 1$) bezpośrednio wskazuje traderowi, **gdzie dokładnie ustawienie Stopa (za prawdziwą ścianą/blizną) i Targetu (przed horyzontem wyczerpania $P_{\text{exhaustion}}$) daje maksymalną matematyczną wartość oczekiwaną względem szumu rynkowego**.

---

## Jak możemy łączyć te cegiełki w Hybrydy Wyższego Rzędu? (Mapa Syntezy)

Zauważ, jak poszczególne rodziny matematyczne uzupełniają swoje słabe strony i tworzą naturalnych kandydatów na hybrydy do przetestowania w Wątku 7:

1. **Hybryda Szybkiego Pola Dotarcia (`Subordynacja z(p)` + `Proces Hawkesa` + `Przełączanie PDMP`):** Transformacja przestrzeni przez masę $z(p)$ (1C / 2B) daje błyskawiczną analityczną geometrię tuneli próżniowych i klifów na ścianach, proces Hawkesa (1B) zasila ją nieliniowym pędem i wzbudzeniem od anulowań, a przełącznik bimodalny $S_{\text{prox}}$ (1D) rozszczepia wynik na scenariusz „ściana trzyma” vs „ściana ucieka”.
2. **Hybryda Kontaktu z Barierą (`Filtr Bayesowski Rezerwy 3A` $\to$ `Hazardy Konkurencyjne 3B`):** Filtr bayesowski (3A) w każdym ticku kontaktu aktualizuje rozkład ukrytej rezerwy $R_t$ i prawdopodobieństwa typów ściany $\Theta_B$, a te z kolei na bieżąco sterują chwilowymi hazardami $h_{\text{break}}(t)$ i $h_{\text{bounce}}(t)$ w modelu przeżycia (3B), gwarantując spójny rozkład $(P_{\text{bounce}}, P_{\text{break}}, P_{\text{pin}})$ z uwzględnieniem *Sticky Pinning* (3C).
3. **Hybryda Ekstremum Impulsu (`Bilans Pracy i Energii 4A` $\times$ `Wygasanie Rozgałęzienia Hawkesa 4B`):** Podkrytyczny Hawkes ($\mathcal{R}\sb{t} < 1$ z 4B) wyznacza rozkład pozostałego paliwa wolumenowego agresorów $V_{\text{rem}}$, który wstawiony jako budżet energii $\mathcal{E}\sb{t}$ do równania pracy tarcia i doładowań kaskadowych (4A) precyzyjnie rzutuje strefę szczytu/dołka na niejednorodną mapę ścian, blizn i Gammy.

### Pytania do wspólnego zawężenia i pogłębienia w kolejnym kroku:
1. **Rozdzielczość horyzontów $\tau$ dla $P_{\text{reach}}(p, \tau)$:** Czy celujemy w wielohoryzontową wiązkę dyskretną (np. mikro-skala egzekucyjna $\tau \in \lbrace5\text{s}, 15\text{s}, 60\text{s}\rbrace$ + skala taktyczna $\lbrace3\text{m}, 10\text{m}\rbrace$), gdzie na krótkich $\tau$ dominuje czysta mechanika kolejki i Hawkesa (1B/1C), a na dłuższych $\tau$ wagi przechodzą w stronę potencjału Blizn, Gammy i bazy Spot/Perp (1A/2A)?
2. **Architektura $P_{\text{bounce/break/pin}}$:** Czy podoba Ci się połączenie **dwufazowego filtra bayesowskiego ukrytego typu ściany (3A)** z **ciągłym modelem ryzyk konkurencyjnych (3B)**, i czy doprecyzowujemy matematycznie dokładne funkcje wiarygodności $\mathcal{L}(\mathbf{y}\sb{k} \mid \Theta_B, R_k)$ dla pojedynczego ticku kontaktu?
3. **Wybór dodatkowych pól z punktu 5:** Które z zaproponowanych 6 nieszablonowych pól ($P_{\text{trap}}$, $\mathcal{F}\sb{\text{frag}}$, $\mathcal{B}\sb{\text{bif}}$, $P_{\text{revert}}$, $P_{\text{toxic}}$, $\mathcal{E}\sb{\text{edge}}$) uznajesz za absolutny priorytet do rozwinięcia do pełnych równań estymatorów przed sporządzeniem Karty Specyfikacji Wątku 6?
