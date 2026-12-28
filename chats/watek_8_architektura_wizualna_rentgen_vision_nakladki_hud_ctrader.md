# Wątek 8: Architektura Wizualna „Rentgen Vision” — Zakotwiczone Nakładki i Ergonomia HUD na cTraderze

- **Data eksportu:** 2026-12-28
- **Zakres:** Tura 1 (pełny, dosłowny zapis 1:1 bez kompresji kontekstu — zawiera pełną wiadomość użytkownika, pełną odpowiedź czatową asystenta oraz pełną, nieokrojoną treść interaktywnego artefaktu `rentgen_vision_ux_lab.html` wygenerowanego w Turze 1, bez polecenia eksportu)

---

## Tura 1 — Użytkownik

# TRYB PRACY: FAZA KONCEPCYJNO-PROJEKTOWA UX/QUANT (WĄTEK 8 Z 8)
Jesteś moim partnerem koncepcyjnym łączącym wiedzę architekta quant, projektanta systemów wizualizacji danych czasu rzeczywistego (situational awareness / mission-critical HUD) oraz eksperta możliwości graficznych platformy cTrader. Nie pisz jeszcze kodu C# / cAlgo — najpierw projektujemy kompletną koncepcję wizualną, semantykę obrazu i architekturę warstw.

## KONTEKST CAŁEGO SYSTEMU („RENTGEN VISION” BTCUSD)
Budujemy zaawansowany system wspomagania decyzji dla tradera BTCUSD na cTraderze. Narzędzie NIE podejmuje decyzji za człowieka — jego zadaniem jest stworzenie „Rentgen Vision”: zwizualizowanie na wykresie tego, czego nie widać gołym okiem (prawdziwej masy po odcięciu 90–95% szumu HFT, ukrytych icebergów, śladów wielorybów, rozbieżności fizycznych, przewodnictwa Spot/Perp/Opcje, pamięci blizn oraz obliczonych matematycznie pól prawdopodobieństwa poziomów cenowych i punktów wyczerpania ruchu).

## ŚCISŁY ZAKRES TEGO WĄTKU (WĄTEK 8: ZAKOTWICZONE NAKŁADKI WIZUALNE, SYNTEZA GRAFICZNA I ERGONOMIA HUD)
Wyzwanie tego wątku: mamy potężny, wielowymiarowy strumień informacji matematycznej z Wątków 1–6. Jeśli wyrzucimy go na wykres w postaci 15 klasycznych oscylatorów i setek migających prostokątów, zabijemy czytelność i czas reakcji człowieka. Chcemy przełożyć tę matematykę na **zakotwiczone, zsynchronizowane z osią ceny i czasu nakładki bezpośrednio na wykresie oraz kompaktowy, intuicyjny HUD**.

Chcę wspólnie zaprojektować kreatywne i ergonomiczne rozwiązania dla następujących zagadnień:
1. Gramatyka wizualna „Rentgen Vision” na osi ceny (zakotwiczone nakładki przestrzenne): jak jednym rzutem oka pokazać różnicę między:
   - Twardym Rdzeniem realnej ściany ($P_{real}$) a „mgłą iluzji/spoofingu HFT”,
   - Ciemną Masą (wykrytymi ukrytymi icebergami, poduszkami strefowymi, snajperami IOC i barierami Gammy),
   - Tunelami Próżni Płynności (ścieżką najmniejszego oporu) oraz Zapalnikami Kaskad/Squeeze’u,
   - Aktywnymi Bliznami Rynkowymi wraz z ich polaryzacją (magnes przyciągający vs bariera odrzucająca) i stopniem rozładowania,
   - Wektorami migracji kapitału (ściany goniące cenę vs uciekające).
2. Wizualizacja Pól Prawdopodobieństwa i Horyzontów Wyczerpania: jak czytelnie renderować na prawo od bieżącej ceny (oraz na kluczowych poziomach) chmurę dotarcia $P_{reach}(p, \tau)$, trójstanowe szanse na kontakcie ($P_{bounce}$ / $P_{break}$ / $P_{pin}$) oraz dynamiczną strefę wyczerpania bieżącego impulsu $P_{exhaustion}$ (teoretyczne szczyty i dołki fali), nie zasłaniając samych świec.
3. Architektura zsynchronizowanego HUD (Heads-Up Display): jak skondensować globalny stan rynku (bieżący Reżim, kompas napędu Spot vs Perp vs Arbitraż + Lead-Lag, termometr wrzenia książki / przejścia fazowego MM, aktywne w tle programy TWAP/POV wielorybów oraz kluczowe alerty Fizyki Rozbieżności) w zwięzły, błyskawiczny w odbiorze panel kokpitowy.
4. Modularyzacja, soczewki tematyczne i higiena percepcyjna: koncepcja przełączalnych „trybów/soczewek” (np. widok czystej płynności, widok predykcyjno-probabilistyczny, widok hybrydowy, wygaszanie nieistotnych warstw, gdy nic się na nich nie dzieje — Context-Triggered Visibility).
5. Architektura płynności renderowania pod cTradera (koncepcyjnie): jak oddzielić wewnętrzny silnik sub-sekundowy (>100–1000 Hz) od inteligentnego wygładzania wizualnego (np. 10–30 FPS, histereza wizualna zapobiegająca epileptycznemu migotaniu nakładek na ekranie bez utraty szybkości ostrzeżeń o nagłych zdarzeniach typu Phantom Pull).

Zaproponuj kilka nieszablonowych wariantów układu wizualnego, kodowania graficznego (kształt, gradient, przezroczystość, dynamika) oraz organizacji HUD, które zamienią wykres cTradera w czytelny skaner tomograficzny rynku.

## Tura 1 — Asystent

Aby przełożyć 12 warstw matematycznych z [MASTER_HUB_Architektura_i_Ksiega_Zjawisk.md](file:///home/antigravity/upload/MASTER_HUB_Architektura_i_Ksiega_Zjawisk.md) na wykres BTCUSD bez wywołania paraliżu decyzyjnego, musimy najpierw odwrócić fundamentalny błąd klasycznych narzędzi orderflow (typu surowy Bookmap). W tradycyjnych heatmapach **najjaśniej świeci największe zlecenie limit — czyli najczęściej największy blef/spoof HFT**, podczas gdy cicha absorpcja ukrytego iceberga, pusta bariera snajpera IOC czy narastające przed wybiciem wrzenie entropii MM są wizualnie niewidoczne.

Projektujemy **„Rentgen Vision”** w oparciu o dwie zasady inżynierii systemów krytycznych (*situational awareness* z awioniki myśliwców oraz obrazowania tomograficznego):
1. **Rozdział kanałów przeduwagowych (*Pre-Attentive Channels*)** — mózg ludzki dekoduje w `< 150 ms` kształt, wypełnienie (bryła vs kontur), ostrość krawędzi, asymetrię i ruch, zanim w ogóle przeczyta jakąkolwiek liczbę. Każda klasa zjawiska dostaje więc **własny wymiar geometryczno-optyczny**, a nie kolejny kolor tęczy.
2. **Dyscyplina 4 Stref Osi Czasu (`X-Axis Spatial Partitioning`)** — świece cenowe nigdy nie są przykrywane „zupą” nakładek, ponieważ cTrader pozwala wydzielić po prawej stronie wykresu (przez *Chart Shift / Right Offset*) dedykowaną **Strefę Przyszłości i Tomografii (`t > t_now`)**, zsynchronizowaną co do piksela ze skalą ceny `Y(p)`.

> Obok poniższej architektury przygotowałem interaktywne laboratorium wizualne [rentgen_vision_ux_lab.html](file:///home/antigravity/.gemini/jetski/brain/v1/default/jetski_remote_agents_3p_devbox/444e1311-0068-46cc-aeda-7b32d0ff58ab/rentgen_vision_ux_lab.html), w którym możesz na żywo przetestować proponowane soczewki, warianty HUD, porównać surowe migotanie L2 z filtrem Rentgena oraz wyzwolić poświatę fosforową zdarzenia *Phantom Pull*.

---

## 0. Fundament Przestrzenny: Podział Wykresu na 4 Strefy Czasowe

Zamiast nakładać wszystkie warstwy na bieżące świece, dzielimy oś poziomą wokół aktualnej świecy `t_now` na cztery niekolizyjne pasy:
* **Strefa I — Pamięć Strukturalna (`t < t_now - K`):** czyste świece historyczne. Brak martwego szumu L2 sprzed kilkunastu minut; jedynymi elementami ciągnącymi się z przeszłości są **Aktywne Blizny Rynkowe** (wygasające wraz z rozładowaniem ich masy pamięciowej).
* **Strefa II — Bezpośredni Kilwater (`t_now - K ... t_now`):** ślady dynamiczne na ostatnich kilku świecach — wyłącznie **Wstęgi Migracji Ścian** (*Optical Flow*) oraz punktowe markery uderzeń wielorybów (konstelacje SOR / *Ping-then-Pounce*).
* **Strefa III — Strefa Kontaktu i Hamowania (`t_now ... t_now + Δx_1`, bufor ok. `120–160 px` na prawo od świecy):** tu żyje asymetryczne pole dotarcia $P_{\text{reach}}(p, \tau)$, dynamiczny łuk wyczerpania impulsu $P_{\text{exhaustion}}(p, t)$ oraz kapsuły kontaktu ($P_{\text{bounce}}$ / $P_{\text{break}}$ / $P_{\text{pin}}$).
* **Strefa IV — Dwustronny Grzbiet Tomograficzny (`t_now + Δx_1` do prawej osi ceny, ok. `110–140 px`):** pionowy skaner przekroju książki zleceń, rozdzielający widoczny Rdzeń od Mgły HFT oraz Ciemnej Masy.

---

## 1. Gramatyka Wizualna „Rentgen Vision” na Osi Ceny

Kluczowa zasada semantyczna: **gęstość optyczna (wypełnienie) odpowiada wyłącznie realnemu kapitałowi, a faktura krawędzi koduje mechanikę obrony lub ataku**.

### A. Twardy Rdzeń ($P_{\text{real}}$) vs. Mgła Iluzji / Spoofingu HFT — „Osteotomografia (Rdzeń i Duch)”
* **Kodowanie podwójnej obwiedni (*Core-and-Ghost Bar*):** na prawym skrzydle Grzbietu Tomograficznego całkowity widoczny wolumen L2 na poziomie `p` rysuje jedynie **cienką, przerywaną ramkę zewnętrzną („Ducha”)** o niskim kryciu (`alpha = 18%`), natomiast wyestymowana masa realna $M_{\text{real}}(p) = V_{\text{L2}}(p) \cdot P_{\text{real}}(p)$ wypełnia od osi grzbietu **litą, nasyconą bryłę („Kość”)**.
  * *Odczyt w ułamku sekundy:* prawdziwy mur instytucjonalny 150 BTC to pełny, lity sztab. Z kolei spoof 450 BTC wygląda jak **ogromna pusta klatka z malutkim, 15-bitcoinowym rdzeniem w środku**. Gdy klasyfikator z Wątku 1 potwierdzi *Deceptive Spoofing / Layering*, pusta klatka przebarwia się na ostrzegawczy bursztyn — trader od razu widzi nie tylko blef, ale i kierunek manipulacji Microprice’em.
* **Ściana-Wydmuszka (*Hollow Wall Survival*):** jeśli poziom formalnie obronił cenę, ale hazard wyczerpania rezerwy z Wątku 2 przekracza próg krytyczny (`> 75%`), lita bryła dostaje **wewnętrzne pęknięcia (pionowe żebrowanie)**. Sygnał: *„Poziom wytrzymał pierwszy test, ale jest wydrenowany — nie stawiaj przed nim zleceń”*.
* **Menisk Drobnicy (*Queue Jumping / Pennying Halo*):** cienka jasna warga o 1–2 ticki przed ścianą pokazuje boty ustawiające się przed murem (potwierdzenie autentyczności); jej gwałtowne cofnięcie się do wnętrza ściany ostrzega o pęknięciu muru na dziesiątki milisekund przed przełamaniem.

### B. Ciemna Masa ($\widehat{M}_{\text{dark}}$) — „Podwodny Kil i Topologia Krawędzi”
Aby trader nigdy nie pomylił widocznego zlecenia limit z płynnością ukrytą, stosujemy **asymetrię lewo–prawo na Grzbiecie Tomograficznym**: widoczne L2 rośnie od osi grzbietu **w prawo**, a zrekonstruowana Ciemna Masa $\widehat{M}_{\text{dark}}(p)$ wyrasta od osi grzbietu **w lewo (w stronę świec) jako zaostrzony podwodny kil**:
1. **Icebergi (Natywne i API z Jitterem):** ostry, geometryczny kil krystaliczny (morski błękit/cyjan) z wbudowanym mikro-paskiem paliwa `[███░░ 62%]`, pokazującym szacowaną pozostałą pod wodą rezerwę rodzica oraz mikro-puls zsynchronizowany z intensywnością dolewek Hawkesa.
2. **Elastyczne Poduszki Strefowe (*Elastic Zone Cushioning*):** brak pojedynczej ostrej linii — miękki, półprzezroczysty gradient o strukturze plastra miodu rozpięty na całym pasie cenowym, komunikujący „żelową” strefę tłumienia pędu.
3. **Bariery Snajperów Agresywnych (*IOC Counter-Sniper*):** na osi L2 widać pustkę, ale przez strefę przyszłą biegnie **cienka linia z zębami piły (`▲▼▲▼`)** skierowanymi przeciw nadchodzącej cenie — wizualny odpowiednik drutu potykacza (*„Książka pusta, poziom broniony ogniem rynkowym IOC”*).
4. **Ściany Syntetyczne (*Arbitrage-Backed Perp Wall*):** oznaczone symbolem mostka `⇌` — ostrzeżenie, że obrona na Perpie jest tylko cieniem ściany ze Spotu i zniknie natychmiast, gdy baza osiągnie limit lub ściana Spot zostanie zdjęta.
5. **Bariery Opcji (*Deribit Gamma GEX*):** wydzielone na niezależną oś barwną (poza zielenią/czerwienią Bid/Ask):
   * **Positive Gamma (`+GEX`):** złoto-bursztynowe **Klamry Tłumiące `]=[`** (lepki miód przyklejający cenę — *Pinning*).
   * **Negative Gamma (`-GEX`):** fioletowo-magentowe **Szyny Akceleracji `» »`** (mechaniczny delta-hedging animatorów przyspieszający ruch po wybiciu).

### C. Tunele Próżni Płynności vs. Zapalniki Kaskad ($P_{\text{cascade}}$)
* **Tunel Próżni (*Slip Corridor*):** zamiast rysować kolejny kolorowy prostokąt, próżnię kodujemy **optycznym wycięciem tła** z subtelnymi pionowymi liniami prądu (*streamlines*) łączącymi aktualną cenę z następną realną barierą tam, gdzie *Real Cost-to-Move* spada do minimum.
* **Rozróżnienie Obrony od Paliwa Kaskady przez Zwrot Wektora:**
  * Pasywna ściana obronna ma geometrię **płaskiej zapory poziomej (`═══`)** stawiającej opór cenie.
  * Klastry wymuszonych likwidacji i Stop-Lossów ($P_{\text{cascade}}$) są renderowane jako **kierunkowe groty dopalaczy (`▲▲` powyżej ceny dla likwidacji Shortów, `▼▼` poniżej ceny dla likwidacji Longów)** — groty wskazują **Z RUCHEM ceny**, dzięki czemu nawet w ułamku sekundy widać, że dany poziom nie zatrzyma impulsu, lecz zadziała jak paliwo rakietowe.

### D. Aktywne Blizny Rynkowe — Polaryzacja i Pierścień Rozładowania
Aby uniknąć „makaronu” poziomych linii wsparcia/oporu:
* **Blizna-Magnes (*Atraktor / Niedokończona Aukcja / Nawis MM*):** rysowana od momentu narodzin anomalii jako **podwójna cienka szyna zbieżna zakończona symbolem `><`** (wizualna „szczelina grawitacyjna” zasysająca cenę do domknięcia nieefektywności).
* **Blizna-Bariera (*Strefa Odrzucenia / Broniona Pozycja Wieloryba*):** pojedyncza **pancerna krawędź z jednostronnym cieniem odpychającym** zwróconym w stronę bieżącej ceny.
* **Cykl życia i rozładowanie:** grubość i krycie linii są proporcjonalne do pozostałej masy pamięciowej, a na jej prawym końcu (na granicy Strefy III) znajduje się **kołowy wskaźnik naładowania** (`●` 100% → `◕` 75% → `◑` 50% → `◔` 25%). Każdy częściowy retest na oczach tradera „spuszcza ładunek” z pierścienia; poniżej 15% blizna automatycznie sublimuje i znika z wykresu.

### E. Wektory Migracji Kapitału (*Orderflow Optical Flow*)
Śledzenie transportu optymalnego na drabince L2 (Wątek 1) rysuje na ostatnich świecach (Strefa II) **Wstęgi Kometowe**:
* **Ściana Goniąca Cenę (*Stepping-Up / Down Absorption*):** ciągła, rozjaśniająca się schodkowa wstęga podążająca za ruchem ceny (`↗` pod rosnącymi świecami) — sygnatura agresywnej akumulacji pasywnej.
* **Ściana Uciekająca (*Staircase Retreat*):** przerywany, blednący ślad odchylający się *od* zbliżającej się ceny (`↘` pod spadającymi świecami) — sygnatura strachu MM przed toksycznym przepływem.
* **Corridor Pinning:** delikatna pionowa klamra spinająca górną i dolną ścianę, gdy ich ruchy wykazują zsynchronizowaną kowariancję jednego podmiotu.

---

## 2. Wizualizacja Pól Prawdopodobieństwa i Horyzontów Wyczerpania (Strefa III)

Wszystkie rozkłady stochastyczne z Wątku 6 lokujemy w buforze `t > t_now`, całkowicie odsłaniając świece. Proponuję **3 warianty projekcji chmury dotarcia $P_{\text{reach}}(p, \tau)$**:

1. **Wariant 2A — Asymetryczny Wachlarz Izochronowy (*Isochrone Contour Fan*, rekomendowany do widoku taktycznego):**
   * Dwie lub trzy ostre poziomice kwantylowe (np. `50%` i `80%` szans pierwszego przejścia na horyzoncie $\tau \in [15\text{s}, 3\text{ min}]$) wyrastające z bieżącej Microprice w prawo.
   * **Siła czytelności:** ponieważ model uwzględnia lokalną lepkość $M(p)$, kształt stożka sam opowiada historię rynku — od strony twardego iceberga stożek **spłaszcza się jak dym uderzający w szklany sufit**, natomiast od strony Tunelu Próżni **wybrzusza się w szeroki lejek**, pokazując ścieżkę najmniejszego oporu czystą geometrią.
2. **Wariant 2B — Wielokolumnowy Pasek Termograficzny (*First-Passage Horizon Strips*):**
   * Ultrakompaktowy wariant zajmujący zaledwie `24 px` szerokości tuż przed Grzbietem Tomograficznym: trzy wąskie pionowe słupki intensywności dla horyzontów `15s | 1m | 5m`. Zostawia niemal pustą przestrzeń po prawej stronie świec.
3. **Wariant 2C — Linie Prądu Dryfu (*Stochastic Streamlines*):**
   * 5–7 cienkich krzywych balistycznych wybiegających z aktualnej ceny; ich zagęszczenie i grubość odpowiadają wadze prawdopodobieństwa ścieżki, zakrzywiając się wokół stref wysokiej lepkości i przyspieszając przez zapalniki kaskad. Zero wypełnień powierzchniowych = maksymalny kontrast na ciemnym tle.

### Trójstanowa Kapsuła Kontaktu ($P_{\text{bounce}}$ / $P_{\text{break}}$ / $P_{\text{pin}}$)
* **Bramkowanie bliskością (*Proximity Awakening*):** kapsuła budzi się **wyłącznie na 1–2 najbliższych aktywnych barierach/bliznach**, dla których $P_{\text{reach}}$ przekracza próg (np. `30%`). Brak zaśmiecania dalekich poziomów.
* **Forma graficzna:** kompaktowa kapsuła zawieszona na krawędzi bariery w Strefie III, łącząca dominujący wektor (`↩ ODBICIE`, `⚡ PRZEBICIE` lub `═ PIN`) z trójsegmentowym paskiem proporcji aktualizowanym bayesowsko w każdym ticku kontaktu. Trader widzi na żywo, jak podczas uderzenia w ścianę-wydmuszkę zielony segment `↩` topnieje, a fioletowy grot `⚡` puchnie na ułamki sekund przed pęknięciem poziomu.

### Horyzont Wyczerpania Impulsu $P_{\text{exhaustion}}(p, t)$ — „Paraboliczna Siatka Hamowania”
* W fazie konsolidacji warstwa jest **całkowicie wygaszona** (`alpha = 0`).
* Gdy wybucha kierunkowy impuls, przed czołem fali (obejmując ostatnią świecę i początek Strefy III) materializuje się **zakrzywiony łuk wyhamowania (*Kinetic Arrestor Arc*)** rozpięty między medianą $Q_{50}$ a pułapem $Q_{90}$ wyczerpania energii kinetycznej:
  * Gdy w trakcie ruchu narasta rozbieżność (np. cena Perp rośnie, ale delta Spot słabnie, zryw staje się ujemny, a tarcie absorpcyjne rośnie), łuk **zaciska się ku cenie i gęstnieje optycznie**, sygnalizując wyczerpanie paliwa zanim powstanie świeca odwrotu.
  * Gdy do ruchu dołącza świeży sweep SOR na Spocie lub paliwo `-GEX`, łuk płynnie **odsuwa się dalej**, chroniąc tradera przed przedwczesnym łapaniem szczytu/dołka.

---

## 3. Architektura Zsynchronizowanego HUD (*Dark-Cockpit Philosophy*)

Stosujemy regułę kokpitów lotniczych **„Dark Cockpit”**: przez 85% czasu, gdy wielkości fizyczne są normalnie skorelowane, kafelki diagnostyczne pozostają **przygaszone i monochromatyczne**. Kolor i wysoki kontrast zapalają się wyłącznie przy anomalii, przejściu fazowym lub aktywnym algorytmie wieloryba.

### 5 Mikro-Instrumentów Kokpitu:
1. **Pigułka i Pierścień Reżimu (`REŻIM`):** pokazuje dominujący stan z Wątku 5 wraz z mini-paskiem wag mieszaniny ciągłego tensora (widać płynne narastanie udziału `CASCADE` z 20% do 65%, zanim zmieni się główna etykieta) oraz automatycznym odliczaniem zegarowym (`FUNDING -04:15`, `CME OPEN`), pojawiającym się tylko w oknie `±15 min` od zdarzenia.
2. **Kompas Napędu i Lead–Lag (`DRIVER COMPASS`):** poziomy wektor przeciągania liny `SPOT USD ◄───┼───► PERP USDT` z dwoma kluczowymi detalami:
   * Jeśli ruch ciągnie Spot USD — słupek wektora jest **pełny (zdrowy trend)**. Jeśli ciągnie sam lewarowany Perp przy pasywnej sprzedaży na Spocie — słupek staje się **pusty/kreskowany (*Hollow Move Warning*)**.
   * Pierścień filtru `ARB ⇌` pokazuje odsetek obrotu będący neutralnym deltowo arbitrażem Cash & Carry, chroniąc przed fałszywym odczytem kierunkowym, a obok wyświetla się aktualny lider czasowy (np. `CB Spot +19ms`).
3. **Termometr Wrzenia Książki (`MM PHASE BOIL`):** skala stanów skupienia `[❄️ KRYSTAŁ] → [💧 PŁYN] → [🔥 WRZENIE] → [💥 PRÓŻNIA]`. Jego największa wartość ujawnia się, gdy **świeca stoi w miejscu**, a skok entropii anulowań i zapadnięcie czasu życia BBO rozpalają wskaźnik do stanu `🔥 WRZENIE`, dając kilkusekundowe ostrzeżenie przed wybiciem.
4. **Sonar Algorytmów Wielorybów (`WHALE ALGO SONAR`):** domyślnie zwinięty; otwiera się przy detekcji rytmicznego śladu rodzica (np. `▲ TWAP/POV BUY • $420k/min • Paczka $50k • SORx4`) wraz z **pulsującą kropką metronomu** migającą dokładnie w rytmie wykrytego algorytmu (nagłe zatrzymanie metronomu = koniec programu instytucjonalnego!).
5. **Matryca Alertów „Fizyki Rozbieżności” (`DIVERGENCE TILES`):** 4–5 zwięzłych kafelków (`ABSORPTION`, `VACUUM SLIP`, `PHANTOM PULL`, `SPOT/PERP SPLIT`, `GAMMA SQUEEZE`), które świecą wyłącznie w owych 15% momentów rozszczepienia wielkości fizycznych z Wątku 3.

### 3 Warianty Układu Przestrzennego HUD na cTraderze:
* **Wariant HUD-A: „Fighter Reticle” (Celownik zakotwiczony przy bieżącej cenie + 1-wierszowy pasek górny `28 px`):**
  * Wokół znacznika aktualnej ceny na styku ze Strefą III rysowany jest mikro-pierścień (kolor i grubość pierścienia = temperatura wrzenia MM, strzałka wewnątrz = natychmiastowy wektor Microprice/OFI). Wzrok tradera podczas skalpowania **w ogóle nie musi odrywać się od bieżącej świecy**.
* **Wariant HUD-B: „Tomographic Right-Rail” (Zintegrowana Prawa Szyna `200–240 px`):**
  * Pionowa kolumna przyklejona po prawej stronie osi ceny, tworząca z Grzbietem Tomograficznym i Strefą Przyszłości jedno skupione centrum dowodzenia po prawej stronie ekranu (100% lewej części wykresu jest wolne od jakichkolwiek paneli).
* **Wariant HUD-C: „Modularny Kokpit Narożny 2×2” (`260 × 130 px` w lewym górnym rogu):**
  * Półprzezroczysty moduł w martwej strefie lewego górnego narożnika wykresu, pozostawiający całą prawą krawędź wyłącznie dla osi ceny i tomografii.

---

## 4. Modularyzacja, Soczewki Tematyczne i Matematyka Higieny Percepcyjnej

Aby nie przekraczać pojemności roboczej percepcji wzrokowej (`4 ± 1` aktywne obiekty o wysokim kontraście), wprowadzamy **4 Soczewki („X-Ray Lenses”)** przełączane jednym klawiszem (`1–4`) na wykresie cTradera:

| Soczewka | Przeznaczenie taktyczne | Warstwy pierwszoplanowe (100% ostrości) | Warstwy wyciszone / zagregowane |
| :--- | :--- | :--- | :--- |
| **`[1] AUTO-TAKTYCZNA (CTV)`** | Domyślny tryb bojowy | Automatyczna synteza sterowana Reżimem i bliskością ceny | Wszystko poza `Top-K` anomalii wygaszone do tła |
| **`[2] TOMOGRAFIA MASY`** | Mapowanie struktury pola bitwy | Rdzeń $P_{\text{real}}$ vs Duch HFT, wszystkie klasy Ciemnej Masy, Blizny, Migracja | Chmura $P_{\text{reach}}$ zredukowana do cienkiego konturu |
| **`[3] RADAR PROBABILISTYCZNY`** | Prowadzenie pozycji i szukanie ekstremów | Wachlarz $P_{\text{reach}}$, Kapsuły Kontaktu, Siatka $P_{\text{exhaustion}}$, Kaskady | L2 i Ciemna Masa zsumowane w jeden czysty profil oporu |
| **`[4] PREDATOR & FLOW`** | Śledzenie ataku instytucji i pułapek | Konstelacje SOR, *Ping-then-Pounce*, TWAP/POV, Gamma GEX, Alerty Rozbieżności | Dalekie ściany pasywne i stare blizny |

### Mechanizm *Context-Triggered Visibility (CTV)* i Budżet Uwagi:
1. **Bramkowanie osiągalnością i kwantylem anomalii:** przezroczystość dowolnego obiektu na poziomie `p` jest ciągłą funkcją prawdopodobieństwa dotarcia w bieżącym reżimie oraz siły anomalii:

   $$
   \alpha_{\text{vis}}(p, t) = \alpha_{\max} \cdot \sigma\!\left(\frac{P_{\text{reach}}(p, \tau^*) - \theta_r}{\kappa_r}\right) \cdot \sigma\!\left(\frac{Z_{\text{mass}}(p) - \theta_z}{\kappa_z}\right)
   $$

   Ściana oddalona o `1200 USD` w spokojnej kompresji ma `alpha < 8%` (nie rozprasza), ale w sekundzie otwarcia Tunelu Próżni jej $P_{\text{reach}}$ skacze i poziom samoczynnie wyłania się z mroku.
2. **Automatyczna modulacja przez Reżim (sprzężenie z Wątkiem 5):** w reżimie `CASCADE / -GEX SQUEEZE` system automatycznie tłumi drobne pasywne ściany L2 (które rynek przebija jak papier), a podbija kontrast Tuneli Próżni, klastrów likwidacji $P_{\text{cascade}}$ oraz dalekich siatek hamowania $P_{\text{exhaustion}}$. W reżimie `GAMMA PIN / CRYSTAL` priorytet dostają klamry `+GEX`, korytarzowanie MM i poduszki icebergowe.
3. **Sztywny limit *Top-K Salience*:** w widocznym oknie ceny jednocześnie może być w pełni rozwiniętych maksymalnie `5` Blizn, `2` Kapsuły Kontaktu (najbliższa góra i najbliższy dół) oraz `2` najmocniejsze kafelki Rozbieżności.

---

## 5. Architektura Płynności Renderowania pod cTradera (Koncepcja Silnika Graficznego)

Platforma cTrader posiada dwa zupełnie różne podsystemy rysowania: obiekty wykresu (`Chart.Draw...` zakotwiczone w `DateTime, Price`) oraz warstwę kontrolek wektorowych/bitmapowych UI (`Canvas` / `CustomControl` nakładane na viewport i mapowane przez `Chart.TopY`, `Chart.BottomY`, `ScrollChanged`, `ZoomChanged`). Masowa kreacja/modyfikacja tysięcy obiektów `ChartRectangle` z częstotliwością strumienia L2 (`>100 Hz`) zadławi wątek UI cTradera i wywoła opóźnienia egzekucji zleceń.

Rozwiązujemy to **Trójwarstwową Architekturą Asynchroniczną z Dwutorową Histerezą Percepcyjną**:

```mermaid
flowchart LR
    A["Strumienie Sub-ms (100–1000 Hz)\nL2 Diffs, Trades, BookTicker, GEX"] --> B["Tier 1: Silnik Quant (Tło / IPC)\nCiągłe estymatory Wątków 1–7\nZero referencji do UI"]
    B -->|"Lock-Free Triple Buffer\n(Atomowy Snapshot Stanu)"| C["Tier 2: Projektor Percepcyjny (20–30 FPS)\n• Filtr Schmitta i Wygładzanie Masy\n• Szybki Tor Alarmowy 0-Lag (Poświata Fosforowa)"]
    C -->|"Tylko delty > JND (Dirty State)\nPula gotowych prymitywów (Zero GC)"| D["Tier 3: Hybrydowy Renderer cTradera\n• Canvas Viewportu: Strefa III–IV + HUD\n• Pula rzadkich obiektów: Blizny w Strefie I"]
```

### Kluczowe mechanizmy inżynieryjne:
1. **Rozdział Siatki Obliczeniowej od Siatki Pikselowej:** Tier 1 liczy mikrostrukturę na pełnej precyzji tickowej i ciągłym czasie, ale Tier 2 rzutuje obraz na **Adaptacyjne Wiadra Zmiennościowe z Wątku 5** (`40–65` poziomych plastrów tomograficznych pokrywających aktualny zakres `[BottomY, TopY]`). Aktualizacja pre-alokowanej puli `60` prostokątów/ścieżek na `Canvas` cTradera zajmuje `< 0.4 ms` na klatkę (zero alokacji pamięci i zero wywołań Garbage Collectora).
2. **Asymetryczne Wygładzanie + Histereza Schmitta (Tor Wolny dla Masy i Pól):**
   * Szerokości słupków $P_{\text{real}}$, kontury $P_{\text{reach}}$ i wskaźniki HUD przechodzą przez filtr dolnoprzepustowy z progiem **JND (*Just Noticeable Difference*)** — jeśli zmiana szerokości na ekranie wynosi `< 1.5 px` lub zmiana `alpha < 4%`, element UI nie jest dotykany.
   * Zmiany stanów dyskretnych (np. kolor dominujący w Kapsule Kontaktu albo próg „Wiarygodny Rdzeń”) posiadają pętlę histerezy Schmitta (np. zapalenie przy `0.70`, zgaszenie dopiero przy `0.55`), co całkowicie eliminuje epileptyczne migotanie na granicy progu.
3. **Szybki Tor Zdarzeń Nagłych + „Poświata Fosforowa” (*0-Lag Fast-Path & Phosphor Afterglow*):**
   * Paradoks ludzkiego oka: jeśli *Phantom Pull* lub *Flipping* zdejmuje ścianę 300 BTC w `4 milisekundy`, to zwykłe wygładzanie opóźniłoby sygnał, a natychmiastowe skasowanie piksela sprawiłoby, że podczas mrugnięcia okiem (`~150 ms`) trader w ogóle nie zauważyłby, co zniknęło!
   * Dlatego nagłe zdarzenia ewakuacji/podpalenia **omijają filtr wygładzający (`0 klatek opóźnienia`)** i wyzwalają na `Canvas` **1.8-sekundową Poświatę Fosforową (*Rupture Silhouette*)**: w miejscu nagle wyrwanej ściany natychmiast zapala się czerwono-bursztynowy, przerywany kontur jej przed-ucieczkowego rozmiaru ze strzałkami zapadania `»«`, który płynnie wygasa przez `1.8 s`. Zdarzenie trwające `4 ms` staje się natychmiastowo i bezbłędnie czytelne dla ludzkiej siatkówki, bez ciągłego szumu na ekranie.
4. **Niezależne Przewijanie 60 FPS:** zdarzenia `Chart.ScrollChanged` i `Chart.ZoomChanged` przeliczają jedynie mapowanie `PriceToY(p)` na ostatnim zamrożonym snapshocie bez czekania na cykl obliczeniowy silnika quant, gwarantując maślaną płynność przesuwania wykresu.

---

## Kierunki do wspólnego doprecyzowania (Kolejny Krok)

Zajrzyj do interaktywnej makiety [rentgen_vision_ux_lab.html](file:///home/antigravity/.gemini/jetski/brain/v1/default/jetski_remote_agents_3p_devbox/444e1311-0068-46cc-aeda-7b32d0ff58ab/rentgen_vision_ux_lab.html) (przetestuj przełącznik `RENTGEN ON` vs `SUROWE L2`, 4 scenariusze oraz przycisk impulsu *Phantom Pull*) i daj znać, w którą stronę skręcamy przy selekcji docelowej architektury:

1. **Układ HUD podczas szybkiego handlu:** wolisz **Wariant A (Celownik przy cenie + ultracienki pasek górny)** minimalizujący ruch gałek ocznych, **Wariant B (Zintegrowaną Prawą Szynę)** skupiającą wszystko po prawej stronie wykresu, czy hybrydę obu?
2. **Reprezentacja chmury $P_{\text{reach}}(p, \tau)$:** bardziej przemawia do Ciebie **Asymetryczny Wachlarz Izochronowy** (natychmiastowe wyczucie kształtu bariery vs próżni), **Pionowe Paski Horyzontów (`15s/1m/5m`)**, czy **Linie Prądu Dryfu**?
3. **Interakcja myszą (*Hover / Inspection*):** czy projektujemy warstwę całkowicie pasywną (*Zero-Mouse*, ręce spoczywają wyłącznie na panelu egzekucji zleceń), czy dodajemy tryb **„Lupy Rentgenowskiej” po najechaniu kursorem na ścianę/bliznę** (rozwijający mikro-kartę z dokładnym składem: rozkład wieku zleceń syntetycznego L3, giełda dominująca Spot vs Perp i historia narodzin blizny)?

---

> **[Pełna treść artefaktu wygenerowanego w Turze 1: `rentgen_vision_ux_lab.html`]**

```html
<!DOCTYPE html>
<html lang="pl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>BTCUSD Rentgen Vision — Laboratorium Architektury Wizualnej i HUD (Wątek 8)</title>
  <script src="https://www.gstatic.com/antigravity/web/dev/tailwindcss.min.js"></script>
  <style>
    * { box-sizing: border-box; }
    .tab-btn {
      transition: all 0.15s ease;
    }
    .tab-btn.active {
      background: var(--primary);
      color: var(--primary-foreground);
      border-color: var(--primary);
      font-weight: 600;
    }
    canvas {
      display: block;
      width: 100%;
    }
  </style>
</head>
<body class="bg-[var(--background)] text-[var(--foreground)] antialiased p-3 sm:p-5 m-0">
  <div class="max-w-7xl mx-auto space-y-4">
    <!-- Header -->
    <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-3 pb-3 border-b border-[var(--border)]">
      <div>
        <div class="flex items-center gap-2">
          <span class="px-2 py-0.5 text-xs font-mono uppercase rounded bg-[var(--secondary)] text-[var(--secondary-foreground)] border border-[var(--border)]">Wątek 8 • UX / Quant Lab</span>
          <h1 class="text-base sm:text-lg font-semibold tracking-tight">BTCUSD „Rentgen Vision” — Symulator Tomografii i HUD (cTrader)</h1>
        </div>
        <p class="text-xs text-[var(--muted-foreground)] mt-1">
          Interaktywna makieta koncepcyjna: 4 strefy osi czasu, separacja Rdzenia od Mgły HFT, podwodny kil Ciemnej Masy, stożki izochronowe P_reach, poświata fosforowa Phantom Pull i Dark-Cockpit HUD.
        </p>
      </div>
      <!-- Master X-Ray Toggle -->
      <div class="flex items-center gap-2 self-start sm:self-auto">
        <button id="btnToggleRaw" class="px-3 py-1.5 rounded text-xs font-mono border border-[var(--border)] bg-[var(--primary)] text-[var(--primary-foreground)] font-semibold shadow-sm transition">
          🔬 RENTGEN + HISTEREZA: ON
        </button>
      </div>
    </div>

    <!-- Control Bar Grid -->
    <div class="grid grid-cols-1 lg:grid-cols-3 gap-3">
      <!-- Scenarios -->
      <div class="bg-[var(--card)] border border-[var(--border)] rounded-lg p-2.5 space-y-1.5">
        <div class="text-xs font-medium text-[var(--muted-foreground)] flex items-center justify-between">
          <span>1. Scenariusz Mikrostruktury (Symulacja 25 FPS)</span>
          <span id="scenarioTag" class="font-mono text-xs text-[var(--foreground)]">SCENARIUSZ 1</span>
        </div>
        <div class="grid grid-cols-2 gap-1.5" id="scenarioBtns">
          <button data-scenario="absorption" class="tab-btn active px-2 py-1.5 rounded text-xs border border-[var(--border)] bg-[var(--background)] text-left truncate">1. Absorpcja + Spoof</button>
          <button data-scenario="boil_pull" class="tab-btn px-2 py-1.5 rounded text-xs border border-[var(--border)] bg-[var(--background)] text-left truncate">2. Wrzenie + Phantom Pull</button>
          <button data-scenario="squeeze" class="tab-btn px-2 py-1.5 rounded text-xs border border-[var(--border)] bg-[var(--background)] text-left truncate">3. -GEX Squeeze w Próżnię</button>
          <button data-scenario="pin_scar" class="tab-btn px-2 py-1.5 rounded text-xs border border-[var(--border)] bg-[var(--background)] text-left truncate">4. Korytarz +GEX & Blizna</button>
        </div>
      </div>

      <!-- Lenses -->
      <div class="bg-[var(--card)] border border-[var(--border)] rounded-lg p-2.5 space-y-1.5">
        <div class="text-xs font-medium text-[var(--muted-foreground)] flex items-center justify-between">
          <span>2. Soczewka Tematyczna (Higiena Percepcyjna)</span>
          <span class="font-mono text-xs text-[var(--muted-foreground)]">Skróty [1-4]</span>
        </div>
        <div class="grid grid-cols-2 gap-1.5" id="lensBtns">
          <button data-lens="auto" class="tab-btn active px-2 py-1.5 rounded text-xs border border-[var(--border)] bg-[var(--background)] text-left truncate">[1] Auto-Taktyczna (CTV)</button>
          <button data-lens="mass" class="tab-btn px-2 py-1.5 rounded text-xs border border-[var(--border)] bg-[var(--background)] text-left truncate">[2] Tomografia Masy</button>
          <button data-lens="prob" class="tab-btn px-2 py-1.5 rounded text-xs border border-[var(--border)] bg-[var(--background)] text-left truncate">[3] Radar Prawdopodob.</button>
          <button data-lens="flow" class="tab-btn px-2 py-1.5 rounded text-xs border border-[var(--border)] bg-[var(--background)] text-left truncate">[4] Wieloryby & Rozbieżn.</button>
        </div>
      </div>

      <!-- HUD Layout Variants -->
      <div class="bg-[var(--card)] border border-[var(--border)] rounded-lg p-2.5 space-y-1.5">
        <div class="text-xs font-medium text-[var(--muted-foreground)] flex items-center justify-between">
          <span>3. Architektura Układu Kokpitu HUD</span>
          <span class="font-mono text-xs text-[var(--muted-foreground)]">3 Warianty</span>
        </div>
        <div class="grid grid-cols-3 gap-1.5" id="hudBtns">
          <button data-hud="reticle" class="tab-btn active px-2 py-1.5 rounded text-xs border border-[var(--border)] bg-[var(--background)] text-center truncate">A: Celownik</button>
          <button data-hud="rail" class="tab-btn px-2 py-1.5 rounded text-xs border border-[var(--border)] bg-[var(--background)] text-center truncate">B: Prawa Szyna</button>
          <button data-hud="cockpit" class="tab-btn px-2 py-1.5 rounded text-xs border border-[var(--border)] bg-[var(--background)] text-center truncate">C: Kokpit 2x2</button>
        </div>
      </div>
    </div>

    <!-- Main Simulated cTrader Viewport -->
    <div class="bg-[var(--card)] border border-[var(--border)] rounded-lg overflow-hidden shadow-sm">
      <!-- Top Micro Status Ribbon (Part of Variant A & B, contextual info) -->
      <div id="topRibbon" class="flex flex-wrap items-center justify-between gap-2 px-3 py-1.5 border-b border-[var(--border)] bg-[var(--background)] text-xs font-mono">
        <div class="flex flex-wrap items-center gap-3">
          <span class="font-bold">BTCUSD • Tick/Sub-1s</span>
          <span id="ribRegime" class="px-2 py-0.5 rounded bg-[var(--secondary)] text-[var(--secondary-foreground)]">REŻIM: ABSORPTION / COMPRESSION</span>
          <span id="ribDriver" class="text-[var(--muted-foreground)]">NAPĘD: SPOT USD +68% (Lead +19ms)</span>
          <span id="ribBoil" class="px-2 py-0.5 rounded border border-[var(--border)]">MM: KRYSTALICZNY (T=0.28)</span>
        </div>
        <div class="flex items-center gap-2">
          <span id="ribWhale" class="text-xs px-2 py-0.5 rounded bg-[var(--card)] border border-[var(--border)]">🐋 TWAP BUY $380k/m • SOR(4)</span>
        </div>
      </div>

      <!-- Canvas Container -->
      <div class="relative w-full overflow-x-auto">
        <canvas id="chartCanvas" height="500"></canvas>
      </div>

      <!-- Live Scenario Diagnostic Readout -->
      <div class="px-3 py-2 border-t border-[var(--border)] bg-[var(--background)] flex flex-col sm:flex-row sm:items-center sm:justify-between gap-2 text-xs">
        <div id="diagnosticText" class="text-[var(--foreground)]">
          <strong>Diagnoza Rentgena:</strong> Nawis 420 BTC na Ask (95,400) to w 93% pusta ramka spoofingu HFT — pcha Microprice w dół prosto w ukryty podwodny kil Iceberga Bid (190 BTC ciemnej masy na 95,050).
        </div>
        <button id="btnTriggerPull" class="shrink-0 px-2.5 py-1 rounded border border-[var(--border)] bg-[var(--card)] hover:bg-[var(--secondary)] font-mono text-xs transition">
          ⚡ Wyzwól impuls Phantom Pull (Test Poświaty 1.8s)
        </button>
      </div>
    </div>

    <!-- Visual Semiotics Legend -->
    <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3 text-xs">
      <div class="bg-[var(--card)] border border-[var(--border)] rounded-lg p-3 space-y-1">
        <div class="font-semibold">Rdzeń vs Mgła Iluzji HFT</div>
        <p class="text-[var(--muted-foreground)]">
          <strong>Pełne wypełnienie</strong> = kapitał realny (Sticky P_real). <strong>Pusta przerywana ramka</strong> = rozmiar nominalny L2 (spoof/migotanie). Duża pusta ramka z małym rdzeniem natychmiast demaskuje blef.
        </p>
      </div>
      <div class="bg-[var(--card)] border border-[var(--border)] rounded-lg p-3 space-y-1">
        <div class="font-semibold">Podwodny Kil Ciemnej Masy</div>
        <p class="text-[var(--muted-foreground)]">
          Widoczne L2 rośnie <strong>w prawo</strong> od grzbietu tomografii, natomiast zrekonstruowana Ciemna Masa (Icebergi, Poduszki, Snajperzy IOC ▲▼, Gamma) wyrasta <strong>w lewo jako krystaliczny kil</strong> z paskiem rezerwy.
        </p>
      </div>
      <div class="bg-[var(--card)] border border-[var(--border)] rounded-lg p-3 space-y-1">
        <div class="font-semibold">Blizny: Magnes vs Bariera</div>
        <p class="text-[var(--muted-foreground)]">
          <strong>Blizna-Magnes</strong> = podwójna szyna zbieżna <code>&gt;&lt;</code> (atraktor niedokończonej aukcji). <strong>Blizna-Bariera</strong> = pojedyncza pancerna płyta obronna z pierścieniem naładowania pamięci <code>◕</code>.
        </p>
      </div>
      <div class="bg-[var(--card)] border border-[var(--border)] rounded-lg p-3 space-y-1">
        <div class="font-semibold">Pola P_reach, Kontakt i Poświata</div>
        <p class="text-[var(--muted-foreground)]">
          Po prawej od świecy: asymetryczny <strong>stożek izochronowy P_reach</strong>, kapsuła <strong>Bounce / Break / Pin</strong> na najbliższej ścianie, łuk wyhamowania <strong>P_exhaustion</strong> oraz ślad <strong>Phantom Pull</strong>.
        </p>
      </div>
    </div>
  </div>

  <script>
    (function () {
      const canvas = document.getElementById('chartCanvas');
      const ctx = canvas.getContext('2d');

      let state = {
        scenario: 'absorption',
        lens: 'auto',
        hud: 'reticle',
        rentgenOn: true,
        t: 0,
        pullFlashTimer: 0 // 1.0 -> 0.0 over ~1.8s
      };

      const scenarioDescriptions = {
        absorption: {
          tag: 'SCENARIUSZ 1: ABSORPCJA',
          regime: 'REŻIM: ABSORPTION / COMPRESSION',
          driver: 'NAPĘD: SPOT USD +68% (Lead +19ms)',
          boil: 'MM: KRYSTALICZNY (T=0.28)',
          whale: '🐋 TWAP BUY $380k/m • SOR(4)',
          diag: 'Diagnoza Rentgena: Nawis 420 BTC na Ask (95,380) to w 93% pusta ramka spoofingu HFT — spycha Microprice w dół prosto w podwodny kil Iceberga Bid (195 BTC ciemnej masy na 95,040, zużycie rezerwy 36%). Świeci kafelek Fizyki Rozbieżności: ABSORPTION (wysoka delta sprzedaży, zerowa prędkość ceny).'
        },
        boil_pull: {
          tag: 'SCENARIUSZ 2: WRZENIE & PULL',
          regime: 'REŻIM: PRE-BREAKOUT BOIL',
          driver: 'NAPĘD: PERP + SPOT SYNC (Lead +11ms)',
          boil: '🔥 MM: WRZENIE FAZOWE (T=0.89!)',
          whale: '🐋 PING-THEN-POUNCE DETECTED (12ms)',
          diag: 'Diagnoza Rentgena: Cena jeszcze stoi, ale entropia anulowań i kurczenie życia BBO rozpalają termometr MM do WRZENIA (0.89). Ściana Ask (95,280) nagle ewakuuje się przed kontaktem (Phantom Pull) — szybka ścieżka 0-lag zostawia 1.8-sekundową czerwoną sylwetkę implozji »« i odsłania Tunel Próżni w górę!'
        },
        squeeze: {
          tag: 'SCENARIUSZ 3: -GEX SQUEEZE',
          regime: 'REŻIM: CASCADE / -GEX SQUEEZE',
          driver: 'NAPĘD: SPOT SWEEP + FORCED LIQ (+84%)',
          boil: '💥 MM: EWAKUACJA / PRÓŻNIA (T=0.96)',
          whale: '🐋 MULTI-VENUE SOR SWEEP $1.4M/m',
          diag: 'Diagnoza Rentgena: Przebicie bariery otwiera Tunel Próżni Płynności ze strefą Negative Gamma (fioletowe szyny akceleracji ») i zapalnikami likwidacji Shortów (▲▲ grotami Z RUCHEM ceny). Nad falą formuje się paraboliczna Siatka Wyhamowania P_exhaustion (95,460–95,510), gdzie energia kinetyczna zrówna się z tarciem.'
        },
        pin_scar: {
          tag: 'SCENARIUSZ 4: +GEX & BLIZNA',
          regime: 'REŻIM: GAMMA PINNING (+GEX)',
          driver: 'NAPĘD: ARB BAZY 64% (Neutralny ⇌)',
          boil: '❄️ MM: KRYSTALICZNY PIN (T=0.19)',
          whale: '🐋 BRAK AKTYWNYCH ALGO KIERUNKOWYCH',
          diag: 'Diagnoza Rentgena: Złote klamry Positive Gamma (+GEX) tłumią zmienność, a 64% obrotu to neutralny deltowo arbitraż Cash & Carry (odfiltrowany z sygnału kierunkowego). Cena domyka historyczną Bliznę-Magnes (95,220 ><), rozładowując jej pierścień pamięci z 70% do 35% przy wysokim P_pin (68%).'
        }
      };

      // Setup UI Buttons
      document.querySelectorAll('#scenarioBtns button').forEach(btn => {
        btn.addEventListener('click', () => {
          document.querySelectorAll('#scenarioBtns button').forEach(b => b.classList.remove('active'));
          btn.classList.add('active');
          state.scenario = btn.dataset.scenario;
          if (state.scenario === 'boil_pull') state.pullFlashTimer = 1.0;
          syncTopBar();
        });
      });

      document.querySelectorAll('#lensBtns button').forEach(btn => {
        btn.addEventListener('click', () => {
          document.querySelectorAll('#lensBtns button').forEach(b => b.classList.remove('active'));
          btn.classList.add('active');
          state.lens = btn.dataset.lens;
        });
      });

      document.querySelectorAll('#hudBtns button').forEach(btn => {
        btn.addEventListener('click', () => {
          document.querySelectorAll('#hudBtns button').forEach(b => b.classList.remove('active'));
          btn.classList.add('active');
          state.hud = btn.dataset.hud;
        });
      });

      window.addEventListener('keydown', (e) => {
        if (['1', '2', '3', '4'].includes(e.key)) {
          const map = { '1': 'auto', '2': 'mass', '3': 'prob', '4': 'flow' };
          state.lens = map[e.key];
          document.querySelectorAll('#lensBtns button').forEach(b => {
            b.classList.toggle('active', b.dataset.lens === state.lens);
          });
        }
      });

      const btnToggleRaw = document.getElementById('btnToggleRaw');
      btnToggleRaw.addEventListener('click', () => {
        state.rentgenOn = !state.rentgenOn;
        if (state.rentgenOn) {
          btnToggleRaw.textContent = '🔬 RENTGEN + HISTEREZA: ON';
          btnToggleRaw.className = 'px-3 py-1.5 rounded text-xs font-mono border border-[var(--border)] bg-[var(--primary)] text-[var(--primary-foreground)] font-semibold shadow-sm transition';
        } else {
          btnToggleRaw.textContent = '⚠️ SUROWE L2 (95% SZUM HFT)';
          btnToggleRaw.className = 'px-3 py-1.5 rounded text-xs font-mono border border-[var(--border)] bg-[var(--secondary)] text-[var(--secondary-foreground)] font-semibold shadow-sm transition';
        }
      });

      document.getElementById('btnTriggerPull').addEventListener('click', () => {
        state.pullFlashTimer = 1.0;
      });

      function syncTopBar() {
        const info = scenarioDescriptions[state.scenario];
        document.getElementById('scenarioTag').textContent = info.tag;
        document.getElementById('ribRegime').textContent = info.regime;
        document.getElementById('ribDriver').textContent = info.driver;
        document.getElementById('ribBoil').textContent = info.boil;
        document.getElementById('ribWhale').textContent = info.whale;
        document.getElementById('diagnosticText').innerHTML = '<strong>Diagnoza:</strong> ' + info.diag.replace('Diagnoza Rentgena: ', '');
      }
      syncTopBar();

      function isLightTheme() {
        if (document.documentElement.classList.contains('light')) return true;
        if (document.documentElement.classList.contains('dark')) return false;
        const bg = getComputedStyle(document.body).backgroundColor;
        const m = bg.match(/\d+/g);
        if (m && m.length >= 3) {
          const lum = (0.299 * +m[0] + 0.587 * +m[1] + 0.114 * +m[2]) / 255;
          return lum > 0.55;
        }
        return false;
      }

      function priceToY(p, pMin, pMax, topPad, plotH) {
        return topPad + plotH * (1 - (p - pMin) / (pMax - pMin));
      }

      function generateCandles(scenario, t) {
        // 28 candles up to t_now
        const base = [
          [95240, 95275, 95210, 95260],
          [95260, 95310, 95245, 95295],
          [95295, 95340, 95270, 95280],
          [95280, 95290, 95190, 95210],
          [95210, 95235, 95160, 95175],
          [95175, 95215, 95150, 95195],
          [95195, 95240, 95180, 95220],
          [95220, 95265, 95205, 95245],
          [95245, 95255, 95170, 95185],
          [95185, 95200, 95120, 95140],
          [95140, 95175, 95110, 95165],
          [95165, 95195, 95135, 95150],
          [95150, 95180, 95095, 95115],
          [95115, 95145, 95070, 95090],
          [95090, 95135, 95055, 95120],
          [95120, 95165, 95100, 95145],
          [95145, 95170, 95085, 95100],
          [95100, 95125, 95045, 95065],
          [95065, 95110, 95040, 95095],
          [95095, 95135, 95075, 95110],
          [95110, 95130, 95050, 95068],
          [95068, 95115, 95042, 95088]
        ];
        const res = base.map(c => [...c]);
        const wobble = Math.sin(t * 2.4) * 8;

        if (scenario === 'absorption') {
          res.push([95088, 95120, 95044, 95065]);
          res.push([95065, 95105, 95040, 95082]);
          res.push([95082, 95115, 95043, 95094 + wobble]);
        } else if (scenario === 'boil_pull') {
          res.push([95088, 95195, 95080, 95185]);
          res.push([95185, 95255, 95175, 95242]);
          res.push([95242, 95272, 95228, 95258 + wobble * 0.6]);
        } else if (scenario === 'squeeze') {
          res.push([95088, 95210, 95085, 95200]);
          res.push([95200, 95335, 95195, 95320]);
          res.push([95320, 95428 + Math.abs(wobble), 95310, 95405 + wobble * 1.3]);
        } else {
          // pin_scar
          res.push([95088, 95175, 95082, 95165]);
          res.push([95165, 95230, 95155, 95205]);
          res.push([95205, 95235, 95185, 95214 + wobble * 0.5]);
        }
        return res;
      }

      function drawRoundedRect(x, y, w, h, r) {
        const rr = Math.min(r, w / 2, h / 2);
        ctx.beginPath();
        ctx.moveTo(x + rr, y);
        ctx.arcTo(x + w, y, x + w, y + h, rr);
        ctx.arcTo(x + w, y + h, x, y + h, rr);
        ctx.arcTo(x, y + h, x, y, rr);
        ctx.arcTo(x, y, x + w, y, rr);
        ctx.closePath();
      }

      function render() {
        const dpr = window.devicePixelRatio || 1;
        const cssW = Math.max(720, canvas.parentElement.clientWidth);
        const cssH = 500;
        if (canvas.width !== Math.floor(cssW * dpr) || canvas.height !== Math.floor(cssH * dpr)) {
          canvas.width = Math.floor(cssW * dpr);
          canvas.height = Math.floor(cssH * dpr);
          canvas.style.height = cssH + 'px';
        }
        ctx.save();
        ctx.scale(dpr, dpr);

        const light = isLightTheme();
        const pal = light ? {
          bg: '#f8fafc',
          grid: 'rgba(15, 23, 42, 0.06)',
          zoneLine: 'rgba(15, 23, 42, 0.14)',
          text: '#0f172a',
          muted: '#64748b',
          panelBg: 'rgba(255, 255, 255, 0.90)',
          panelBorder: 'rgba(15, 23, 42, 0.16)',
          bull: '#0d9488',
          bear: '#e11d48',
          bidCore: '#0d9488',
          askCore: '#e11d48',
          darkKeel: '#0284c7',
          spoof: '#d97706',
          gammaPos: '#d97706',
          gammaNeg: '#9333ea',
          vacuum: 'rgba(14, 165, 233, 0.07)',
          reachFill: 'rgba(14, 165, 233, 0.13)',
          reachStroke: 'rgba(2, 132, 199, 0.65)',
          scarMag: '#0284c7',
          scarBar: '#dc2626'
        } : {
          bg: '#090d16',
          grid: 'rgba(148, 163, 184, 0.06)',
          zoneLine: 'rgba(148, 163, 184, 0.18)',
          text: '#e2e8f0',
          muted: '#94a3b8',
          panelBg: 'rgba(15, 23, 42, 0.86)',
          panelBorder: 'rgba(148, 163, 184, 0.24)',
          bull: '#14b8a6',
          bear: '#f43f5e',
          bidCore: '#14b8a6',
          askCore: '#f43f5e',
          darkKeel: '#38bdf8',
          spoof: '#f59e0b',
          gammaPos: '#fbbf24',
          gammaNeg: '#c084fc',
          vacuum: 'rgba(56, 189, 248, 0.07)',
          reachFill: 'rgba(56, 189, 248, 0.12)',
          reachStroke: 'rgba(56, 189, 248, 0.68)',
          scarMag: '#38bdf8',
          scarBar: '#fb7185'
        };

        // Background
        ctx.fillStyle = pal.bg;
        ctx.fillRect(0, 0, cssW, cssH);

        // Layout Partitioning (4 Temporal-Spatial X-Zones + Optional Right HUD Rail)
        const hudRailW = (state.hud === 'rail' && state.rentgenOn) ? 205 : 0;
        const priceAxisW = 64;
        const chartRight = cssW - hudRailW - priceAxisW;
        const spineW = 128; // Tomographic Bilateral Spine
        const spineCenterX = chartRight - spineW * 0.52;
        const futureMarginLeft = chartRight - spineW - 145; // Zone III & IV boundary (t_now)
        const candleAreaLeft = 18;
        const candleAreaW = futureMarginLeft - candleAreaLeft - 14;

        const topPad = 30;
        const botPad = 24;
        const plotH = cssH - topPad - botPad;
        const pMin = 94950;
        const pMax = 95550;

        // Horizontal Price Grid
        ctx.font = '12px ui-monospace, SFMono-Regular, Menlo, monospace';
        for (let p = 95000; p <= 95500; p += 100) {
          const y = priceToY(p, pMin, pMax, topPad, plotH);
          ctx.strokeStyle = pal.grid;
          ctx.lineWidth = 1;
          ctx.beginPath();
          ctx.moveTo(0, y);
          ctx.lineTo(chartRight, y);
          ctx.stroke();

          ctx.fillStyle = pal.muted;
          ctx.textAlign = 'left';
          ctx.fillText(p.toLocaleString('en-US'), chartRight + 6, y + 4);
        }

        // Zone Headers (when Rentgen ON)
        if (state.rentgenOn) {
          ctx.strokeStyle = pal.zoneLine;
          ctx.setLineDash([3, 4]);
          ctx.beginPath();
          ctx.moveTo(futureMarginLeft, topPad - 12);
          ctx.lineTo(futureMarginLeft, cssH - botPad);
          ctx.stroke();
          ctx.setLineDash([]);

          ctx.fillStyle = pal.muted;
          ctx.font = '12px sans-serif';
          ctx.textAlign = 'left';
          ctx.fillText('STREFA I–II: ŚWIECE, BLIZNY & ŚLADY MIGRACJI (t ≤ t_now)', candleAreaLeft, 18);
          ctx.fillText('STREFA III–IV: POLE P_reach & TOMOGRAFIA (t > t_now)', futureMarginLeft + 8, 18);
        } else {
          ctx.fillStyle = pal.spoof;
          ctx.font = 'bold 12px monospace';
          ctx.textAlign = 'left';
          ctx.fillText('TRYB SUROWEGO L2: BRAK ODSIEWU SZUMU HFT (90-95% MIGOTANIA I SPOOFINGU ZALEWA WYKRES)', candleAreaLeft, 18);
        }

        const candles = generateCandles(state.scenario, state.t);
        const lastC = candles[candles.length - 1];
        const livePrice = lastC[3];
        const liveY = priceToY(livePrice, pMin, pMax, topPad, plotH);
        const stepX = candleAreaW / candles.length;
        const lastCandleX = candleAreaLeft + (candles.length - 0.5) * stepX;

        const showMass = state.lens === 'auto' || state.lens === 'mass';
        const showProb = state.lens === 'auto' || state.lens === 'prob';
        const showFlow = state.lens === 'auto' || state.lens === 'flow';

        // =====================================================================
        // 1. HISTORICAL SCARS & GAMMA BANDS & VACUUM TUNNELS (Background Layer)
        // =====================================================================
        if (state.rentgenOn) {
          // Vacuum Tunnel (Scenarios 2 & 3)
          if ((state.scenario === 'boil_pull' || state.scenario === 'squeeze') && (showMass || showProb)) {
            const vacTop = priceToY(95480, pMin, pMax, topPad, plotH);
            const vacBot = priceToY(95285, pMin, pMax, topPad, plotH);
            ctx.fillStyle = pal.vacuum;
            ctx.fillRect(futureMarginLeft, vacTop, chartRight - futureMarginLeft, vacBot - vacTop);

            // Vertical slip streamlines
            ctx.strokeStyle = pal.reachStroke;
            ctx.globalAlpha = 0.28;
            ctx.setLineDash([2, 6]);
            for (let sx = futureMarginLeft + 18; sx < spineCenterX - 30; sx += 24) {
              ctx.beginPath();
              ctx.moveTo(sx, vacBot - 4);
              ctx.lineTo(sx, vacTop + 4);
              ctx.stroke();
            }
            ctx.setLineDash([]);
            ctx.globalAlpha = 1.0;

            ctx.fillStyle = pal.darkKeel;
            ctx.font = '12px monospace';
            ctx.fillText('TUNEL PRÓŻNI (Niski Koszt Ruchu)', futureMarginLeft + 8, (vacTop + vacBot) / 2);
          }

          // Gamma Zones
          if (state.scenario === 'squeeze' && (showFlow || showMass)) {
            const gTop = priceToY(95450, pMin, pMax, topPad, plotH);
            const gBot = priceToY(95310, pMin, pMax, topPad, plotH);
            ctx.fillStyle = light ? 'rgba(147, 51, 234, 0.08)' : 'rgba(192, 132, 252, 0.09)';
            ctx.fillRect(candleAreaLeft, gTop, chartRight - candleAreaLeft, gBot - gTop);
            ctx.fillStyle = pal.gammaNeg;
            ctx.font = 'bold 12px monospace';
            ctx.fillText('» -GEX NEGATIVE GAMMA SQUEEZE RAIL »', candleAreaLeft + 8, gTop + 15);
          }

          if (state.scenario === 'pin_scar' && (showFlow || showMass)) {
            [95310, 95115].forEach((gp, idx) => {
              const gy = priceToY(gp, pMin, pMax, topPad, plotH);
              ctx.fillStyle = light ? 'rgba(217, 119, 6, 0.14)' : 'rgba(251, 191, 36, 0.13)';
              ctx.fillRect(candleAreaLeft, gy - 8, chartRight - candleAreaLeft, 16);
              ctx.strokeStyle = pal.gammaPos;
              ctx.lineWidth = 1.5;
              ctx.beginPath();
              ctx.moveTo(candleAreaLeft, gy);
              ctx.lineTo(chartRight, gy);
              ctx.stroke();
              ctx.fillStyle = pal.gammaPos;
              ctx.font = 'bold 12px monospace';
              ctx.fillText(idx === 0 ? '=[ +GEX CALL WALL / PIN CLAMP ]=' : '=[ +GEX PUT FLOOR / PIN CLAMP ]=', candleAreaLeft + 8, gy - 11);
            });
          }

          // Active Structural Scars (Magnet vs Barrier)
          if (showMass || state.scenario === 'pin_scar') {
            // Magnet Scar at 95,220 (Unfinished Auction)
            const magY = priceToY(95220, pMin, pMax, topPad, plotH);
            const startX = candleAreaLeft + stepX * 6;
            ctx.strokeStyle = pal.scarMag;
            ctx.lineWidth = 1.3;
            ctx.setLineDash([6, 4]);
            ctx.beginPath();
            ctx.moveTo(startX, magY - 2.5);
            ctx.lineTo(futureMarginLeft, magY - 2.5);
            ctx.moveTo(startX, magY + 2.5);
            ctx.lineTo(futureMarginLeft, magY + 2.5);
            ctx.stroke();
            ctx.setLineDash([]);

            // Magnet convergence glyph >< & discharge ring
            const charge = state.scenario === 'pin_scar' ? 0.35 : 0.72;
            ctx.fillStyle = pal.scarMag;
            ctx.font = '12px monospace';
            ctx.fillText(`>< BLIZNA-MAGNES (${Math.round(charge * 100)}%)`, startX + 6, magY - 7);

            // Charge Ring
            ctx.beginPath();
            ctx.arc(futureMarginLeft - 10, magY, 5, -Math.PI / 2, -Math.PI / 2 + Math.PI * 2 * charge);
            ctx.lineWidth = 2.2;
            ctx.stroke();

            // Barrier Scar at 95,485 (Armored Repulsor)
            const barY = priceToY(95490, pMin, pMax, topPad, plotH);
            const barStartX = candleAreaLeft + stepX * 2;
            const grad = ctx.createLinearGradient(0, barY, 0, barY - 12);
            grad.addColorStop(0, light ? 'rgba(220, 38, 38, 0.25)' : 'rgba(251, 113, 133, 0.24)');
            grad.addColorStop(1, 'rgba(220, 38, 38, 0)');
            ctx.fillStyle = grad;
            ctx.fillRect(barStartX, barY - 12, futureMarginLeft - barStartX, 12);
            ctx.strokeStyle = pal.scarBar;
            ctx.lineWidth = 2;
            ctx.beginPath();
            ctx.moveTo(barStartX, barY);
            ctx.lineTo(futureMarginLeft, barY);
            ctx.stroke();
            ctx.fillStyle = pal.scarBar;
            ctx.fillText('🛡️ BLIZNA-BARIERA (85%)', barStartX + 4, barY - 14);
          }
        }

        // =====================================================================
        // 2. OPTICAL FLOW MIGRATION RIBBON (Stepping-Up / Retreating Wall)
        // =====================================================================
        if (state.rentgenOn && (showMass || showFlow) && (state.scenario === 'absorption' || state.scenario === 'squeeze')) {
          ctx.save();
          ctx.strokeStyle = pal.bidCore;
          ctx.lineWidth = 2.5;
          ctx.globalAlpha = 0.75;
          ctx.beginPath();
          const pSteps = state.scenario === 'squeeze'
            ? [[18, 95045], [20, 95090], [22, 95180], [24, 95290]]
            : [[16, 95010], [19, 95025], [22, 95040], [24.5, 95042]];
          pSteps.forEach(([idx, pr], i) => {
            const x = candleAreaLeft + idx * stepX;
            const y = priceToY(pr, pMin, pMax, topPad, plotH);
            if (i === 0) ctx.moveTo(x, y);
            else ctx.lineTo(x, y);
          });
          ctx.stroke();
          const lastPt = pSteps[pSteps.length - 1];
          ctx.fillStyle = pal.bidCore;
          ctx.font = '12px monospace';
          ctx.fillText('↗ Migracja Ściany (Goniąca)', candleAreaLeft + (lastPt[0] - 8.5) * stepX, priceToY(lastPt[1], pMin, pMax, topPad, plotH) + 16);
          ctx.restore();
        }

        // =====================================================================
        // 3. CANDLESTICKS (Always Crisp & Unobstructed!)
        // =====================================================================
        candles.forEach((c, i) => {
          const [open, high, low, close] = c;
          const cx = candleAreaLeft + (i + 0.5) * stepX;
          const yO = priceToY(open, pMin, pMax, topPad, plotH);
          const yH = priceToY(high, pMin, pMax, topPad, plotH);
          const yL = priceToY(low, pMin, pMax, topPad, plotH);
          const yC = priceToY(close, pMin, pMax, topPad, plotH);
          const bull = close >= open;
          const col = bull ? pal.bull : pal.bear;

          ctx.strokeStyle = col;
          ctx.lineWidth = 1.4;
          ctx.beginPath();
          ctx.moveTo(cx, yH);
          ctx.lineTo(cx, yL);
          ctx.stroke();

          const bTop = Math.min(yO, yC);
          const bH = Math.max(2.5, Math.abs(yC - yO));
          const bW = Math.max(5, stepX * 0.58);
          ctx.fillStyle = col;
          ctx.fillRect(cx - bW / 2, bTop, bW, bH);
        });

        // =====================================================================
        // 4. PROBABILITY REACH CLOUD P_reach(p, tau) & EXHAUSTION ARC (Zone III-IV)
        // =====================================================================
        if (state.rentgenOn && showProb) {
          // Asymmetric Isochrone Reach Cone from (lastCandleX + 8, liveY) into Future Margin
          const coneStartX = futureMarginLeft + 2;
          const coneW = (spineCenterX - 36) - coneStartX;

          let upSpan50 = 75, dnSpan50 = 75, upSpan80 = 135, dnSpan80 = 135;
          if (state.scenario === 'absorption') {
            // Hard ceiling below spoof? Actually floor is solid iceberg at 95040 -> downward flattened!
            dnSpan50 = 38; dnSpan80 = 52; // Blocked by Iceberg keel at 95,040!
            upSpan50 = 115; upSpan80 = 185; // Path of least resistance upward once spoof pulls
          } else if (state.scenario === 'boil_pull' || state.scenario === 'squeeze') {
            upSpan50 = 145; upSpan80 = 210; // Bulges upward into Liquidity Vacuum!
            dnSpan50 = 42; dnSpan80 = 68;
          } else if (state.scenario === 'pin_scar') {
            upSpan50 = 48; upSpan80 = 82; // Clamped symmetrically by +GEX!
            dnSpan50 = 48; dnSpan80 = 82;
          }

          // Outer 80% Isochrone Fan
          ctx.beginPath();
          ctx.moveTo(coneStartX, liveY);
          ctx.quadraticCurveTo(
            coneStartX + coneW * 0.45,
            priceToY(livePrice + upSpan80 * 0.72, pMin, pMax, topPad, plotH),
            coneStartX + coneW,
            priceToY(livePrice + upSpan80, pMin, pMax, topPad, plotH)
          );
          ctx.lineTo(
            coneStartX + coneW,
            priceToY(livePrice - dnSpan80, pMin, pMax, topPad, plotH)
          );
          ctx.quadraticCurveTo(
            coneStartX + coneW * 0.45,
            priceToY(livePrice - dnSpan80 * 0.72, pMin, pMax, topPad, plotH),
            coneStartX,
            liveY
          );
          ctx.closePath();
          ctx.fillStyle = pal.reachFill;
          ctx.fill();
          ctx.strokeStyle = pal.reachStroke;
          ctx.lineWidth = 1;
          ctx.setLineDash([3, 3]);
          ctx.stroke();

          // Inner 50% Core Cone
          ctx.beginPath();
          ctx.moveTo(coneStartX, liveY);
          ctx.quadraticCurveTo(
            coneStartX + coneW * 0.5,
            priceToY(livePrice + upSpan50 * 0.75, pMin, pMax, topPad, plotH),
            coneStartX + coneW,
            priceToY(livePrice + upSpan50, pMin, pMax, topPad, plotH)
          );
          ctx.lineTo(
            coneStartX + coneW,
            priceToY(livePrice - dnSpan50, pMin, pMax, topPad, plotH)
          );
          ctx.quadraticCurveTo(
            coneStartX + coneW * 0.5,
            priceToY(livePrice - dnSpan50 * 0.75, pMin, pMax, topPad, plotH),
            coneStartX,
            liveY
          );
          ctx.closePath();
          ctx.fillStyle = pal.reachFill;
          ctx.fill();
          ctx.setLineDash([]);
          ctx.stroke();

          // Exhaustion Horizon P_exhaustion Parabolic Arrestor Net (Active during Squeezeimpulse)
          if (state.scenario === 'squeeze') {
            const exhY50 = priceToY(95480, pMin, pMax, topPad, plotH);
            const exhY90 = priceToY(95522, pMin, pMax, topPad, plotH);
            const arcL = lastCandleX - 18;
            const arcR = futureMarginLeft + 95;
            const gradEx = ctx.createLinearGradient(0, exhY90, 0, exhY50 + 8);
            gradEx.addColorStop(0, light ? 'rgba(217, 119, 6, 0.34)' : 'rgba(251, 191, 36, 0.34)');
            gradEx.addColorStop(1, 'rgba(251, 191, 36, 0.0)');
            ctx.fillStyle = gradEx;
            ctx.fillRect(arcL, exhY90, arcR - arcL, exhY50 - exhY90 + 8);

            ctx.strokeStyle = pal.gammaPos;
            ctx.lineWidth = 2.2;
            ctx.beginPath();
            ctx.moveTo(arcL, exhY50 + 8);
            ctx.quadraticCurveTo((arcL + arcR) / 2, exhY50 - 5, arcR, exhY50 + 8);
            ctx.stroke();
            ctx.fillStyle = pal.gammaPos;
            ctx.font = 'bold 12px monospace';
            ctx.fillText('⌒ P_exhaustion (Horyzont Wyczerpania Impulsu)', arcL, exhY90 - 5);
          }
        }

        // =====================================================================
        // 5. BILATERAL TOMOGRAPHIC DEPTH SPINE (P_real vs HFT Ghost vs Dark Keel)
        // =====================================================================
        // Spine Center Axis
        ctx.strokeStyle = pal.zoneLine;
        ctx.lineWidth = 1;
        ctx.beginPath();
        ctx.moveTo(spineCenterX, topPad);
        ctx.lineTo(spineCenterX, cssH - botPad);
        ctx.stroke();

        if (state.rentgenOn) {
          ctx.fillStyle = pal.muted;
          ctx.font = '12px monospace';
          ctx.textAlign = 'right';
          ctx.fillText('← Kil Ciemny', spineCenterX - 4, topPad + 10);
          ctx.textAlign = 'left';
          ctx.fillText('L2 Rdzeń →', spineCenterX + 4, topPad + 10);
        }

        const levels = [
          { p: 95490, l2: 140, real: 125, dark: 40, type: 'sticky' },
          { p: 95440, l2: 55, real: 15, dark: 0, type: 'cascade_short' },
          { p: 95380, l2: state.scenario === 'absorption' ? 420 : 85, real: state.scenario === 'absorption' ? 28 : 50, dark: 0, type: state.scenario === 'absorption' ? 'spoof' : 'normal' },
          { p: 95330, l2: 65, real: 22, dark: 0, type: state.scenario === 'squeeze' ? 'cascade_short' : 'normal' },
          { p: 95280, l2: state.scenario === 'boil_pull' ? 35 : 160, real: state.scenario === 'boil_pull' ? 12 : 110, dark: 0, type: 'pull_target' },
          { p: 95220, l2: 70, real: 48, dark: 25, type: 'normal' },
          { p: 95160, l2: 95, real: 60, dark: state.scenario === 'pin_scar' ? 95 : 15, type: 'cushion' },
          { p: 95110, l2: 80, real: 55, dark: 110, type: 'ioc_sniper' },
          { p: 95040, l2: 65, real: 58, dark: state.scenario === 'absorption' ? 210 : 90, type: 'iceberg' },
          { p: 94990, l2: 150, real: 130, dark: 35, type: 'sticky' }
        ];

        const maxBarPx = 56;
        levels.forEach((lv, idx) => {
          const y = priceToY(lv.p, pMin, pMax, topPad, plotH);
          const isAsk = lv.p > livePrice;

          if (!state.rentgenOn) {
            // RAW L2 MODE: Violent HFT flickering + huge deceptive spoof looks solid bright!
            const flicker = 0.55 + 0.45 * Math.sin(state.t * 19 + idx * 3.7);
            const noisyW = Math.min(115, (lv.l2 / 420) * 110 * flicker + (Math.random() * 18));
            ctx.fillStyle = isAsk ? pal.askCore : pal.bidCore;
            ctx.globalAlpha = 0.85;
            ctx.fillRect(chartRight - noisyW, y - 6, noisyW, 12);
            ctx.globalAlpha = 1.0;
            return;
          }

          if (!showMass && state.lens !== 'prob') return;

          // Context-Triggered Visibility (CTV) distance modulation
          const dist = Math.abs(lv.p - livePrice);
          const ctvAlpha = state.lens === 'auto' ? Math.max(0.32, Math.min(1.0, 1.15 - dist / 460)) : 0.95;
          ctx.save();
          ctx.globalAlpha = ctvAlpha;

          // RIGHT OF SPINE: Visible L2 Nominal Ghost Frame vs Solid Real Core (P_real)
          const ghostW = Math.min(maxBarPx, (lv.l2 / 420) * maxBarPx);
          const coreW = Math.min(maxBarPx, (lv.real / 420) * maxBarPx);
          const coreCol = isAsk ? pal.askCore : pal.bidCore;

          // Ghost Wireframe (HFT / Spoof outer envelope)
          ctx.strokeStyle = lv.type === 'spoof' ? pal.spoof : coreCol;
          ctx.lineWidth = lv.type === 'spoof' ? 1.6 : 1.0;
          ctx.setLineDash([3, 2]);
          ctx.strokeRect(spineCenterX + 1, y - 6, ghostW, 12);
          ctx.setLineDash([]);

          // Solid Bone-Core (Sticky Real Capital)
          ctx.fillStyle = coreCol;
          ctx.fillRect(spineCenterX + 1, y - 6, coreW, 12);

          if (lv.type === 'spoof') {
            ctx.fillStyle = pal.spoof;
            ctx.font = 'bold 12px monospace';
            ctx.textAlign = 'left';
            ctx.fillText('SPOOF 93%', spineCenterX - 62, y - 9);
          }

          // LEFT OF SPINE: Reconstructed Dark Mass Underwater Keel (Iceberg / Cushion / IOC)
          if (lv.dark > 0) {
            const darkW = Math.min(maxBarPx, (lv.dark / 230) * maxBarPx);
            ctx.fillStyle = pal.darkKeel;
            ctx.beginPath();
            ctx.moveTo(spineCenterX - 1, y - 6);
            ctx.lineTo(spineCenterX - 1 - darkW, y - 4);
            ctx.lineTo(spineCenterX - 5 - darkW, y);
            ctx.lineTo(spineCenterX - 1 - darkW, y + 4);
            ctx.lineTo(spineCenterX - 1, y + 6);
            ctx.closePath();
            ctx.fill();

            if (lv.type === 'iceberg') {
              // Reserve fuel bar inside/under iceberg
              ctx.fillStyle = pal.darkKeel;
              ctx.font = 'bold 12px monospace';
              ctx.textAlign = 'right';
              ctx.fillText('ICEBERG [███░ 64%]', spineCenterX - darkW - 8, y + 4);
            }
          }

          // IOC Counter-Sniper Sawtooth Tripwire
          if (lv.type === 'ioc_sniper' && state.scenario !== 'squeeze') {
            ctx.strokeStyle = pal.darkKeel;
            ctx.lineWidth = 1.4;
            ctx.beginPath();
            for (let tx = futureMarginLeft + 12; tx < spineCenterX - 18; tx += 8) {
              ctx.lineTo(tx, y - 3);
              ctx.lineTo(tx + 4, y + 3);
            }
            ctx.stroke();
          }

          // Cascade Liquidation Detonators (Directional Boosters ▲▲ WITH price move!)
          if (lv.type === 'cascade_short' && (state.scenario === 'squeeze' || state.scenario === 'boil_pull')) {
            ctx.fillStyle = pal.gammaNeg;
            ctx.font = 'bold 12px monospace';
            ctx.textAlign = 'right';
            ctx.fillText('▲▲ LIQ FUEL', spineCenterX - 8, y + 4);
          }

          // PHANTOM PULL PHOSPHOR AFTERGLOW (Fast-Path 0-lag rupture silhouette!)
          if (lv.type === 'pull_target' && state.pullFlashTimer > 0.02) {
            const a = state.pullFlashTimer;
            ctx.save();
            ctx.globalAlpha = a;
            ctx.strokeStyle = '#ef4444';
            ctx.lineWidth = 2;
            ctx.setLineDash([4, 3]);
            ctx.strokeRect(spineCenterX + 1, y - 8, 52, 16);
            ctx.setLineDash([]);
            ctx.fillStyle = '#ef4444';
            ctx.font = 'bold 12px monospace';
            ctx.textAlign = 'right';
            ctx.fillText(`⚡ PHANTOM PULL »« (${(a * 1.8).toFixed(1)}s)`, spineCenterX - 6, y + 4);
            ctx.restore();
          }

          ctx.restore();
        });

        // =====================================================================
        // 6. TRI-STATE CONTACT CAPSULE (P_bounce / P_break / P_pin) on Nearest Wall
        // =====================================================================
        if (state.rentgenOn && (showProb || state.lens === 'auto')) {
          let targetP = 95040, pBounce = 74, pBreak = 14, pPin = 12;
          if (state.scenario === 'boil_pull') {
            targetP = 95280; pBounce = 16; pBreak = 72; pPin = 12;
          } else if (state.scenario === 'squeeze') {
            targetP = 95490; pBounce = 58; pBreak = 24; pPin = 18;
          } else if (state.scenario === 'pin_scar') {
            targetP = 95220; pBounce = 20; pBreak = 12; pPin = 68;
          }
          const ty = priceToY(targetP, pMin, pMax, topPad, plotH);
          const pillX = futureMarginLeft + 8;
          const pillY = ty - 24;
          const pillW = 152;
          const pillH = 20;

          ctx.fillStyle = pal.panelBg;
          ctx.strokeStyle = pal.panelBorder;
          ctx.lineWidth = 1;
          drawRoundedRect(pillX, pillY, pillW, pillH, 5);
          ctx.fill();
          ctx.stroke();

          ctx.font = 'bold 12px monospace';
          ctx.textAlign = 'left';
          const dominant = pBounce >= pBreak && pBounce >= pPin
            ? `↩ ODBICIE ${pBounce}%`
            : (pBreak >= pPin ? `⚡ PRZEBICIE ${pBreak}%` : `═ PIN ${pPin}%`);
          ctx.fillStyle = pBreak > 50 ? pal.gammaNeg : (pBounce > 50 ? pal.bidCore : pal.gammaPos);
          ctx.fillText(dominant, pillX + 7, pillY + 14);

          // Mini 3-segment bar on right of capsule
          const bx = pillX + 108, by = pillY + 6, bw = 36, bh = 8;
          const w1 = (pBounce / 100) * bw;
          const w2 = (pBreak / 100) * bw;
          const w3 = bw - w1 - w2;
          ctx.fillStyle = pal.bidCore; ctx.fillRect(bx, by, w1, bh);
          ctx.fillStyle = pal.gammaNeg; ctx.fillRect(bx + w1, by, w2, bh);
          ctx.fillStyle = pal.gammaPos; ctx.fillRect(bx + w1 + w2, by, w3, bh);
        }

        // =====================================================================
        // 7. LIVE PRICE LINE & HUD ARCHITECTURE VARIANTS (A: Reticle, B: Rail, C: Cockpit)
        // =====================================================================
        ctx.strokeStyle = pal.text;
        ctx.globalAlpha = 0.4;
        ctx.setLineDash([2, 2]);
        ctx.beginPath();
        ctx.moveTo(lastCandleX, liveY);
        ctx.lineTo(chartRight, liveY);
        ctx.stroke();
        ctx.setLineDash([]);
        ctx.globalAlpha = 1.0;

        // Live Price Tag on Y-Axis
        ctx.fillStyle = pal.text;
        drawRoundedRect(chartRight + 2, liveY - 10, priceAxisW - 4, 20, 4);
        ctx.fill();
        ctx.fillStyle = pal.bg;
        ctx.font = 'bold 12px monospace';
        ctx.textAlign = 'left';
        ctx.fillText(Math.round(livePrice).toLocaleString('en-US'), chartRight + 7, liveY + 4);

        if (state.rentgenOn) {
          // Determine active Dark-Cockpit Divergence Tiles
          const tiles = [
            { id: 'ABSORPTION', active: state.scenario === 'absorption', col: pal.darkKeel },
            { id: 'PHANTOM PULL', active: state.scenario === 'boil_pull' || state.pullFlashTimer > 0.1, col: '#ef4444' },
            { id: 'VACUUM / -GEX', active: state.scenario === 'squeeze', col: pal.gammaNeg },
            { id: 'ARB MASK 64%', active: state.scenario === 'pin_scar', col: pal.gammaPos }
          ];

          if (state.hud === 'reticle') {
            // VARIANT A: Fighter Reticle tethered right to live candle + Microprice Vector!
            const boilLevel = state.scenario === 'boil_pull' || state.scenario === 'squeeze' ? 0.9 : 0.25;
            ctx.strokeStyle = boilLevel > 0.7 ? '#ef4444' : pal.bidCore;
            ctx.lineWidth = 2.5;
            ctx.beginPath();
            ctx.arc(lastCandleX + 16, liveY, 10, 0, Math.PI * 2);
            ctx.stroke();

            // Microprice Vector Arrow inside reticle
            const vecDir = state.scenario === 'absorption' || state.scenario === 'squeeze' ? -13 : (state.scenario === 'boil_pull' ? -15 : 0);
            ctx.beginPath();
            ctx.moveTo(lastCandleX + 16, liveY);
            ctx.lineTo(lastCandleX + 16, liveY + vecDir);
            ctx.stroke();

            // Compact Annunciator Strip top-left (Dark Cockpit: dim unless active!)
            let tx = candleAreaLeft + 4;
            tiles.forEach(tl => {
              const tw = 112;
              ctx.save();
              ctx.globalAlpha = tl.active ? 0.96 : 0.22;
              ctx.fillStyle = pal.panelBg;
              ctx.strokeStyle = tl.active ? tl.col : pal.panelBorder;
              ctx.lineWidth = tl.active ? 1.8 : 1;
              drawRoundedRect(tx, topPad + 8, tw, 22, 4);
              ctx.fill();
              ctx.stroke();
              ctx.fillStyle = tl.active ? tl.col : pal.muted;
              ctx.font = 'bold 12px monospace';
              ctx.textAlign = 'center';
              ctx.fillText(tl.id, tx + tw / 2, topPad + 23);
              ctx.restore();
              tx += tw + 6;
            });
          } else if (state.hud === 'rail') {
            // VARIANT B: Integrated Tomographic Right-Rail Dock
            const rx = cssW - hudRailW + 4;
            const rw = hudRailW - 8;
            ctx.fillStyle = pal.panelBg;
            ctx.strokeStyle = pal.panelBorder;
            ctx.lineWidth = 1;
            drawRoundedRect(rx, 8, rw, cssH - 16, 8);
            ctx.fill();
            ctx.stroke();

            ctx.fillStyle = pal.text;
            ctx.font = 'bold 12px monospace';
            ctx.textAlign = 'left';
            ctx.fillText('KOKPIT TOMOGRAFII', rx + 10, 28);

            // 1. Driver Tug-of-War Bar
            ctx.fillStyle = pal.muted;
            ctx.font = '12px sans-serif';
            ctx.fillText('Kompas Napędu (Spot vs Perp)', rx + 10, 52);
            ctx.fillStyle = pal.grid;
            ctx.fillRect(rx + 10, 60, rw - 20, 10);
            const spotShare = state.scenario === 'absorption' ? 0.72 : (state.scenario === 'squeeze' ? 0.82 : 0.50);
            ctx.fillStyle = pal.bidCore;
            ctx.fillRect(rx + 10, 60, (rw - 20) * spotShare, 10);
            ctx.fillStyle = pal.text;
            ctx.font = '12px monospace';
            ctx.fillText(`SPOT ${Math.round(spotShare * 100)}% | Lead +18ms`, rx + 10, 85);

            // 2. MM Phase Boil Thermometer
            ctx.fillStyle = pal.muted;
            ctx.font = '12px sans-serif';
            ctx.fillText('Wrzenie Fazowe MM (Entropia)', rx + 10, 112);
            const boil = (state.scenario === 'boil_pull' || state.scenario === 'squeeze') ? 0.91 : 0.24;
            ctx.fillStyle = pal.grid;
            ctx.fillRect(rx + 10, 120, rw - 20, 10);
            ctx.fillStyle = boil > 0.7 ? '#ef4444' : pal.darkKeel;
            ctx.fillRect(rx + 10, 120, (rw - 20) * boil, 10);
            ctx.fillStyle = boil > 0.7 ? '#ef4444' : pal.text;
            ctx.font = 'bold 12px monospace';
            ctx.fillText(boil > 0.7 ? `🔥 WRZENIE T=${boil}` : `❄️ KRYSTAL T=${boil}`, rx + 10, 145);

            // 3. Whale Algo Metronome
            ctx.fillStyle = pal.muted;
            ctx.font = '12px sans-serif';
            ctx.fillText('Sonar Algorytmów Wieloryba', rx + 10, 175);
            const pulse = 0.4 + 0.6 * Math.abs(Math.sin(state.t * 4));
            ctx.fillStyle = pal.bidCore;
            ctx.globalAlpha = pulse;
            ctx.beginPath();
            ctx.arc(rx + 17, 192, 5, 0, Math.PI * 2);
            ctx.fill();
            ctx.globalAlpha = 1.0;
            ctx.fillStyle = pal.text;
            ctx.font = '12px monospace';
            ctx.fillText(state.scenario === 'pin_scar' ? 'IDLE (Tylko Arb)' : 'TWAP/SOR $380k/m', rx + 28, 196);

            // 4. Dark-Cockpit Divergence Matrix
            ctx.fillStyle = pal.muted;
            ctx.font = '12px sans-serif';
            ctx.fillText('Fizyka Rozbieżności (Alerty)', rx + 10, 228);
            tiles.forEach((tl, idx) => {
              const ty = 238 + idx * 32;
              ctx.save();
              ctx.globalAlpha = tl.active ? 0.98 : 0.25;
              ctx.strokeStyle = tl.active ? tl.col : pal.panelBorder;
              ctx.lineWidth = tl.active ? 1.8 : 1;
              drawRoundedRect(rx + 10, ty, rw - 20, 25, 4);
              ctx.stroke();
              ctx.fillStyle = tl.active ? tl.col : pal.muted;
              ctx.font = 'bold 12px monospace';
              ctx.fillText(tl.id, rx + 18, ty + 17);
              ctx.restore();
            });
          } else if (state.hud === 'cockpit') {
            // VARIANT C: Modular 2x2 Corner Cockpit (Top-Left)
            const cx = candleAreaLeft + 6, cy = topPad + 8, cw = 266, ch = 128;
            ctx.fillStyle = pal.panelBg;
            ctx.strokeStyle = pal.panelBorder;
            ctx.lineWidth = 1;
            drawRoundedRect(cx, cy, cw, ch, 8);
            ctx.fill();
            ctx.stroke();

            ctx.fillStyle = pal.text;
            ctx.font = 'bold 12px monospace';
            ctx.textAlign = 'left';
            ctx.fillText('HUD KOKPIT • DARK-COCKPIT', cx + 10, cy + 20);

            const boil = (state.scenario === 'boil_pull' || state.scenario === 'squeeze') ? 0.91 : 0.24;
            ctx.font = '12px monospace';
            ctx.fillStyle = pal.bidCore;
            ctx.fillText('• Napęd: SPOT +68% (+19ms)', cx + 10, cy + 42);
            ctx.fillStyle = boil > 0.7 ? '#ef4444' : pal.darkKeel;
            ctx.fillText(`• Fazowość MM: ${boil > 0.7 ? 'WRZENIE 0.91!' : 'KRYSTAL 0.24'}`, cx + 10, cy + 62);
            ctx.fillStyle = pal.text;
            ctx.fillText('• Algo: TWAP $380k/m [SORx4]', cx + 10, cy + 82);

            // Bottom strip inside cockpit: Active Divergence
            const activeTile = tiles.find(x => x.active) || tiles[0];
            ctx.fillStyle = activeTile.col;
            drawRoundedRect(cx + 10, cy + 94, cw - 20, 24, 4);
            ctx.globalAlpha = 0.18;
            ctx.fill();
            ctx.globalAlpha = 1.0;
            ctx.strokeStyle = activeTile.col;
            ctx.stroke();
            ctx.fillStyle = activeTile.col;
            ctx.font = 'bold 12px monospace';
            ctx.textAlign = 'center';
            ctx.fillText('⚡ ROZBIEŻNOŚĆ: ' + activeTile.id, cx + cw / 2, cy + 110);
          }
        }

        ctx.restore();
      }

      // 25 FPS Perceptual Render Loop (simulating Tier 2 Visual Projector)
      let lastTime = performance.now();
      function loop(now) {
        const dt = (now - lastTime) / 1000;
        if (dt >= 0.04) { // ~25 FPS smooth perceptual cadence
          state.t += dt;
          if (state.pullFlashTimer > 0) {
            state.pullFlashTimer = Math.max(0, state.pullFlashTimer - dt / 1.8);
          } else if (state.scenario === 'boil_pull' && Math.sin(state.t * 0.9) > 0.96) {
            // Auto-demonstrate periodic Phantom Pull rupture in scenario 2
            state.pullFlashTimer = 1.0;
          }
          render();
          lastTime = now;
        }
        requestAnimationFrame(loop);
      }

      window.addEventListener('resize', render);
      window.addEventListener('themechange', render);
      render();
      requestAnimationFrame(loop);
    })();
  </script>
</body>
</html>
```
