# Czy wytwór IT jest utworem — test ochrony prawnoautorskiej

**Źródło:** opracowanie KTZR — Kancelaria Radców Prawnych Żurawska Piotrowski i Wspólnicy, Gdańsk (ktzr.pl).
**Powiązania:** `baza-klauzul/08-prawa-autorskie-ip.md`, `baza-wiedzy/02-przeniesienie-praw-oprogramowanie.md`, `baza-klauzul/21-polityka-ai.md`.
**Status:** zatwierdzone do bazy wiedzy KTZR.

## TL;DR — co Claude musi wiedzieć

1. Klauzula IP przenosi prawa **do utworu**. Jeśli wytwór **nie jest utworem**, przeniesienie praw autorskich jest **bezprzedmiotowe** — nie ma czego przenieść. To luka, którą łatwo przeoczyć: umowa mówi „przenosi prawa do wszystkich rezultatów", a część rezultatów w ogóle nie podlega ochronie.
2. **Zanim** ocenisz pola eksploatacji i moment przejścia — sprawdź, czy wytwór spełnia przesłanki utworu (art. 1 ust. 1 PrAut).
3. **Sam nakład pracy nie tworzy utworu** („sweat of the brow" nie wystarcza — zgodnie z prawem UE i polskim). Liczy się twórczy, indywidualny wybór człowieka.
4. **Wytwór wygenerowany w całości przez AI, bez twórczego wkładu człowieka, nie jest utworem** — nie ma czego przenosić ani licencjonować jako prawo autorskie.

> **Dyscyplina cytatów (R1):** numery artykułów i sygnatury (art. 1, 74 PrAut; orzecznictwo TSUE) to mapa referencyjna. W raporcie każdy cytat przepisu przepuść przez `verify_article()` lub oznacz `[NIEZWERYFIKOWANE]`; sygnatur TSUE nie podawaj z pamięci. Orzeczenia z sekcji „Orzecznictwo i stanowiska organów” pochodzą z artykułu KTZR. Przed powołaniem się na orzeczenie lub artykuł w umowie, opinii albo piśmie przeczytaj jego pełny tekst, a orzeczenie wraz z uzasadnieniem (R1).

## Test dwustopniowy — czy to utwór (art. 1 ust. 1 PrAut)

Utwór to **przejaw działalności twórczej o indywidualnym charakterze, ustalony w jakiejkolwiek postaci**. Rozłóż to na dwa kroki:

**Krok 1 — Określony, identyfikowalny sposób wyrażenia + ustalenie.** Czy istnieje dostatecznie określony i obiektywnie identyfikowalny sposób wyrażenia (nie sama idea, wrażenie, ogólna koncepcja), który został ustalony w jakiejkolwiek postaci? Unijny wymóg „wyrażenia z wystarczającą precyzją i obiektywnością" (Levola Hengelo C-310/17) jest funkcjonalnie zbliżony do polskiego „ustalenia", ale to **nie te same pojęcia** — mapowanie jest prounijną wykładnią doktrynalną, nie literalnym brzmieniem ustawy.

**Krok 2 — Oryginalność: swobodne, twórcze wybory człowieka.** Czy wytwór jest rezultatem **swobodnych, twórczych wyborów** odzwierciedlających osobowość autora — a nie rezultatem z góry zdeterminowanym? Odpowiada „własnej twórczości intelektualnej" z linii Infopaq C-5/08, Painer C-145/10, Cofemel C-683/17 (dwa elementy: oryginalny przedmiot + jego wyrażenie), którą w prawie polskim odczytuje się przez przesłanki „działalności twórczej" i „indywidualnego charakteru".

Obie przesłanki muszą być spełnione łącznie. Brak którejkolwiek → **nie utwór**.

**Formy i granice, o których łatwo zapomnieć:** przeniesienie autorskich praw majątkowych wymaga **formy pisemnej pod rygorem nieważności** (art. 53 PrAut), tak samo licencja wyłączna (art. 67 ust. 5); umowa może dotyczyć tylko pól eksploatacji **znanych** w chwili jej zawarcia (art. 41 ust. 4). Program stworzony przez **pracownika** w ramach obowiązków — prawa majątkowe przysługują pracodawcy, o ile umowa nie stanowi inaczej (art. 74 ust. 3), ale reguła ta **nie stosuje się automatycznie do kontraktorów B2B** — tu potrzebne jest przeniesienie w umowie.

## Cztery podstawy wyłączenia ochrony

Wytwór **nie jest utworem** (lub ochrona jest wyłączona), gdy zachodzi którakolwiek:

| Podstawa | Na czym polega | Podstawa prawna |
|---|---|---|
| **Determinacja funkcją/techniką** | Kształt podyktowany wyłącznie funkcją techniczną — brak pola na twórczy wybór | art. 1 ust. 2¹ PrAut (ochrona tylko sposobu wyrażenia, nie idei/procedur/metod) |
| **Determinacja regułą/standardem** | Wytwór narzucony przez normę, standard, wymóg interoperacyjności, składnię języka | art. 74 ust. 2 PrAut (idee i zasady, w tym interfejsów, poza ochroną) |
| **Sam nakład pracy (sweat of the brow)** | Sam nakład pracy, umiejętności lub środków nie przesądza o utworze, jeżeli rezultat nie wyraża swobodnych i twórczych wyborów (np. mechaniczne zestawienie danych) | art. 1 ust. 1 — brak oryginalności rozumianej jako własna twórczość intelektualna |
| **Idea, a nie wyrażenie** | Chroniony jest sposób wyrażenia, nie sama koncepcja, algorytm, funkcjonalność | art. 1 ust. 2¹ PrAut |

## Decyzyjnik dla typowych wytworów IT

| Wytwór | Utwór? | Uwaga |
|---|---|---|
| **Kod źródłowy** (autorski, nieszablonowy) | zwykle TAK | program komputerowy chroniony jak utwór literacki (art. 74 ust. 1 PrAut); ochrona obejmuje formy wyrażenia, **nie** idee i zasady będące podstawą elementów programu, w tym „łączy" — interfejsów (art. 74 ust. 2; por. SAS Institute C-406/10, BSA C-393/09) |
| **Kod generyczny / boilerplate / wygenerowany z szablonu** | często NIE | brak twórczego wyboru — kod zdeterminowany frameworkiem/standardem |
| **GUI / układ interfejsu** | zależnie | GUI **nie jest formą wyrażenia programu**, ale może być **odrębnym utworem**, jeśli jego konkretny sposób wyrażenia jest oryginalny (BSA C-393/09); sama funkcjonalność, logika działania, język programowania i formaty danych nie są formami wyrażenia programu (SAS C-406/10); ewentualną ochronę języka programowania lub formatu danych jako odrębnych utworów oceń osobno, co nie oznacza ochrony samych idei, funkcjonalności ani zasad działania |
| **Baza danych** | możliwa **kumulacja** | twórczy dobór/układ/zestawienie → utwór (art. 3 PrAut); niezależnie od tego baza wymagająca istotnego nakładu na **sporządzenie, weryfikację lub prezentację zawartości** → ochrona **sui generis** (ustawa o ochronie baz danych). Oba reżimy **mogą występować łącznie**; inwestycja w samo wytworzenie danych nie wystarcza |
| **Dokumentacja techniczna** | zwykle TAK | jeśli ma indywidualny charakter; czysto techniczne, szablonowe zestawienia — wątpliwe |
| **Konfiguracja / pliki ustawień** | zwykle NIE | zdeterminowane technicznie, brak twórczego wyboru |
| **Wytwór wygenerowany przez AI bez twórczego wkładu człowieka** | co do zasady NIE | wg dominującego stanowiska brak twórcy-człowieka i twórczych wyborów w końcowym wyrażeniu (zob. niżej); obszar w rozwoju, bez rozstrzygającego orzecznictwa PL/UE |

## Wytwór AI a ochrona — konsekwencje dla klauzuli IP

To gorący punkt w umowach IT. Reguły:

1. **Wynik wygenerowany przez AI bez twórczego wkładu człowieka** zgodnie z **dominującym stanowiskiem** nie stanowi utworu w rozumieniu PrAut (antropocentryczna konstrukcja ustawy, art. 8 ust. 1). W tym zakresie nie powstają autorskie prawa majątkowe, które można by przenieść. O twórczym wkładzie nie decyduje liczba poleceń. Nawet jedno polecenie może wystarczyć, jeżeli jego treść ma twórczy charakter i przesądza o kształcie wyniku; wiele ogólnych poleceń może nie wystarczyć. Pytanie pomocnicze: czy model bez tego konkretnego wkładu człowieka sam doszedłby do wyniku o tych samych twórczych cechach? Odpowiedź twierdząca wskazuje, że te cechy mogą pochodzić od modelu; przecząca, że mogły o nich przesądzić treść polecenia, materiały wejściowe albo wybory człowieka. Pytanie nie rozstrzyga sprawy: podobny wynik może powstać niezależnie, a różnice między wynikami bywają skutkiem losowości generowania. Rozstrzyga ustalenie, które konkretne cechy sposobu wyrażenia wynikają z udokumentowanych, swobodnych i twórczych wyborów człowieka. **Zastrzeżenie:** brak rozstrzygającego orzecznictwa polskiego i unijnego; próg i charakter wkładu człowieka pozostają w doktrynie sporne. **Nie pisz szeroko „nie ma czego przenieść"** — odrębnie oceń prawa do wkładów ludzkich, materiałów wejściowych, twórczej selekcji/kompozycji/modyfikacji wyniku, bazy danych i innych komponentów rezultatu.
2. **Wytwór AI-assisted** — ochrona zależy od **zakresu twórczego wkładu człowieka**: jeśli końcowy sposób wyrażenia odzwierciedla dostatecznie konkretne, swobodne wybory człowieka (dobór, selekcja, kompozycja, istotna modyfikacja), rezultat może być utworem w części odzwierciedlającej ten wkład. **Samo wydanie ogólnego polecenia (promptu) nie przesądza o autorstwie.**
3. **Konsekwencja dla umowy:** przy wytworach z udziałem AI klauzula IP nie może opierać się wyłącznie na przeniesieniu praw autorskich. Rozważ:
   - **dokumentowanie wkładu twórczego** człowieka (historia zmian, decyzje projektowe) — zob. `baza-klauzul/21-polityka-ai.md` § 5,
   - **alternatywne tytuły** do wytworu nie-utworu — z kwalifikatorami: **tajemnica przedsiębiorstwa** tylko po spełnieniu przesłanek art. 11 ust. 2 u.z.n.k. (w tym podjęcie z należytą starannością działań poufnościowych); **zobowiązania umowne** (poufność, wyłączność, niekorzystanie) mają skutek **względny** między stronami, nie tworzą prawa wyłącznego wobec wszystkich i podlegają art. 3531/58 KC oraz prawu konkurencji; przeniesienie **własności egzemplarza/nośnika** samo w sobie nie przenosi praw autorskich,
   - **oświadczenie o wkładzie** i zapewnienie co do praw osób trzecich — wynik AI **nie powinien być domyślnie traktowany** jako wolny od praw osób trzecich: może zawierać chronione elementy cudzych utworów lub kodu; przy kodzie open source mogą powstać obowiązki licencyjne wymagające odrębnej analizy (nie każde podobieństwo = naruszenie). Nie utożsamiaj korzystania z AI, kontroli nad procesem ani nakładu pracy z autorstwem rezultatu; oświadczenia o wkładzie człowieka powinny odpowiadać ustaleniom i dostępnym dowodom. Niezależnie od tego strony mogą uzgodnić, że wykonawca zapewnia twórczy charakter oznaczonych części rezultatu i odpowiada za brak tej cechy także niezależnie od winy — to umowne przejęcie ryzyka, które nie tworzy nieistniejących praw i nie wiąże osób trzecich (wzór: `references/baza-klauzul/24-kod-z-ai.md` § C–D).

## Ocena wkładu człowieka przy udziale AI: całokształt okoliczności

O ochronie nie przesądza pojedynczy element procesu, np. to, kto napisał linie kodu, ile poleceń wydano, jak długo trwała praca albo czy w ogóle użyto AI. Ocenia się całokształt okoliczności powstania konkretnego rezultatu i jego istotnych części. Rozstrzyga, czy w końcowym sposobie wyrażenia widać swobodne i twórcze wybory człowieka (Painer C-145/10). Typowe sytuacje:

| Sytuacja | Jak oceniać |
|---|---|
| **Człowiek nie napisał żadnej linii kodu, ale podjął decyzje architektoniczne** | Twórczy wkład jest możliwy, jeżeli decyzje człowieka (podział na moduły, struktura, organizacja i powiązania elementów, dobór i układ rozwiązań) przesądziły o konkretnym kształcie kodu, a AI je wykonało. Trzeba wykazać, że te decyzje widać w rezultacie. Sama koncepcja architektury, funkcje i wymagania nie podlegają ochronie (art. 1 ust. 2¹ i art. 74 ust. 2 PrAut; SAS Institute C-406/10). Odrębnie oceń sposób ich opisania oraz to, czy decyzje człowieka ukształtowały chroniony sposób wyrażenia programu, czy jedynie jego idee, zasady działania lub rozwiązania techniczne. Orzecznictwo nie rozstrzygnęło jeszcze tej sytuacji. |
| **Kod pisze człowiek, AI go sprawdza** (przegląd, wyszukiwanie błędów, testy, sugestie) | Kod napisany przez człowieka oceniaj według zwykłych zasad; sam przegląd przez AI nie wpływa na tę ocenę. Osobno oceń fragmenty, w których przyjęto poprawki albo kod zaproponowany przez AI. |
| **Sytuacja mieszana: wcześniejszy kod pisany ręcznie, włączony do kodu generowanego przez AI** | Każdą część oceń osobno: wcześniejszy kod według zwykłych zasad, część wygenerowaną według testu dla AI, a całość także pod kątem twórczego doboru i układu. Ustal, komu przysługują prawa do wcześniejszego kodu (np. pracodawcy, wykonawcy albo poprzedniemu klientowi) i na jakiej podstawie można go wykorzystać, w tym na warunkach licencji open source. Oznacz go w umowie jako komponent istniejący wcześniej i określ zasady przeniesienia praw albo korzystania z niego na podstawie licencji; dla komponentów licencjonowanych i komponentów osób trzecich zob. [24-kod-z-ai.md](../baza-klauzul/24-kod-z-ai.md) § E ust. 2. |
| **Ogólne polecenie i przyjęcie wyniku** | Co do zasady brak podstaw do przypisania człowiekowi autorstwa (zob. sekcję wyżej). |

Kwalifikację ustala się zawsze indywidualnie, dla konkretnego rezultatu i jego części (test w trzech krokach: [24-kod-z-ai.md](../baza-klauzul/24-kod-z-ai.md)). W jednym rezultacie część kodu może być utworem, a część nie. Fragment programu może podlegać ochronie samodzielnie (por. NSA II FSK 812/22, w kontekście podatkowym). Umowa powinna to uwzględniać: przeniesienie praw obejmie części chronione, a do pozostałych stosuje się zobowiązania umowne ([24-kod-z-ai.md](../baza-klauzul/24-kod-z-ai.md) § F).

### Kwestia dowodowa

Nawet gdy kod jest utworem, strona, która wywodzi z tego skutki, musi to wykazać: jakie twórcze wybory podjął człowiek, kto je podjął i że widać je w kodzie. Dowody nie zastępują przesłanek ochrony; służą wykazaniu, że są spełnione. W praktyce brak dowodów działa w sporze podobnie jak brak ochrony (por. Sąd Miejski w Pradze, 10 C 13/2023: powód nie udowodnił autorstwa). Dowodami są w szczególności:

- historia zmian w repozytorium (commity, ich opisy, porównania wersji);
- zapisy rozmów z modelem, w tym polecenia i wersje wyników, z widocznym udziałem człowieka: co przyjął, co zmienił, co odrzucił;
- specyfikacje i zapisy decyzji architektonicznych sporządzone przed napisaniem kodu;
- oznaczenia autorstwa i zakresu użycia AI w plikach; wskazanie osoby jako twórcy może uruchomić domniemanie z art. 8 ust. 2 PrAut;
- opinia biegłego, która pomaga ustalić, które fragmenty pochodzą od modelu (por. SN V CSK 180/13).

Dowody trzeba gromadzić na bieżąco, w trakcie prac. Po fakcie zwykle nie da się ich odtworzyć, zwłaszcza zapisów sesji przechowywanych tylko u dostawcy narzędzia. Obowiązki dokumentowania w umowie: [24-kod-z-ai.md](../baza-klauzul/24-kod-z-ai.md) § B.

## Orzecznictwo i stanowiska organów

Orzeczenia i stanowiska, na które powołuje się artykuł KTZR [Prawa autorskie do kodu AI (vibecoding)](https://www.ktzr.pl/prawa-autorskie-do-kodu-ai-vibecoding/) (stan prawny na 2.07.2026). Tezy streszczono według artykułu; to skrót naszego odczytania orzeczeń, a inne odczytania są możliwe. Przed powołaniem się na orzeczenie w umowie, opinii albo piśmie przeczytaj jego pełny tekst wraz z uzasadnieniem i sprawdź, czy stan faktyczny przystaje do sprawy (R1).

| Sąd / organ, data | Sygnatura, sprawa | Teza | Uwagi do użycia |
|---|---|---|---|
| SN | II CSK 281/13 | Twórcą może być wyłącznie człowiek (art. 8 ust. 1 PrAut). | Polska podstawa zasady, że wynik AI sam nie jest utworem. |
| SN | I CK 281/05 | Praca techniczna różni się od twórczej przewidywalnym i powtarzalnym wynikiem. | Kod zdeterminowany funkcją lub standardem. |
| SN | V CSK 180/13 | W sprawach wymagających wiadomości specjalnych sąd korzysta z opinii biegłego. | Ustalenie w sporze, które fragmenty kodu pochodzą z modelu. |
| NSA, 7.12.2023 | II FSK 812/22 | Fragment kodu (podprogram) może być samodzielnie chroniony na podstawie art. 74 PrAut, jeżeli ma twórczy i indywidualny charakter. | Kontekst podatkowy (IP Box); argument za oceną ochrony fragmentami. |
| TSUE, 16.07.2009 | C-5/08 Infopaq | Ochrona wymaga, żeby fragment był własną twórczością intelektualną autora. | Unijny punkt wyjścia dla oryginalności. |
| TSUE, 1.12.2011 | C-145/10 Painer | Utwór odzwierciedla swobodne i twórcze wybory autora. | Test oddzielający wkład człowieka od automatycznego generowania. |
| TSUE, 2.05.2012 | C-406/10 SAS Institute | Funkcjonalność programu, język programowania i format plików danych nie stanowią jako takie form wyrażenia programu chronionych w reżimie ochrony programów komputerowych. | Ewentualna ochrona języka lub formatu jako odrębnych utworów wymaga osobnej oceny. |
| TSUE, 17.10.2024 | C-159/23 Sony Computer Entertainment Europe v Datel | Ochrona programu nie obejmuje treści zmiennych zapisywanych w pamięci w czasie działania programu, w zakresie, w jakim ta treść nie umożliwia zwielokrotnienia programu ani jego późniejszego stworzenia. | Zakres ochrony programu; nie dotyczy oryginalności ani AI. |
| Sąd Apelacyjny USA dla Dystryktu Kolumbii, 18.03.2025 | No. 23-5233 Thaler v. Perlmutter | Rejestracja utworu wymaga autorstwa człowieka; system AI nie może być autorem. Sąd Najwyższy USA odmówił rozpoznania sprawy 2.03.2026. | Prawo USA, argument porównawczy. Nie rozstrzyga utworów tworzonych z udziałem AI. |
| Sąd Miejski w Pradze, 11.10.2023 | 10 C 13/2023 | Obraz wygenerowany w DALL-E nie jest wynikiem twórczości osoby fizycznej; powód nie udowodnił autorstwa. | Według artykułu KTZR sąd nie wykluczył autorstwa przy odpowiednich dowodach. Sprawa wskazuje na znaczenie wykazania własnego wkładu; samo udokumentowanie polecenia nie przesądza o ochronie wyniku. |
| Sąd w Zhangjiagang (Chiny), 19.03.2025; apelacja oddalona 17.04.2025 | Feng v. Dongshan | Odmowa ochrony obrazów z Midjourney wygenerowanych z jednego polecenia: wynik powstał głównie autonomicznie, był losowy i nie wykazano udokumentowanych twórczych wyborów. | Argument porównawczy; znaczenie dowodów. |
| Dyrektor KIS, 29.04.2025 | 0115-KDIT1.4011.190.2025.1.MN | Wytwory wygenerowane wyłącznie przez AI nie są utworami, więc nie przysługują do nich 50% koszty uzyskania przychodu. | Interpretacja podatkowa, niewiążąca w sprawach cywilnych. |
| Dyrektor KIS, 25.04.2025 | 0114-KDIP3-1.4011.236.2025.2.EC | Praca z AI jako narzędziem może być twórcza, jeżeli człowiek zachowuje decydujący wpływ (złożone polecenia dziedzinowe, selekcja wyników). | Interpretacja podatkowa; stan faktyczny dotyczył prac badawczo-rozwojowych nad algorytmami. |

## Jak używać w umowie

1. **Przed klauzulą IP** (audyt lub generowanie) — dla każdej kategorii rezultatu przejdź decyzyjnik: utwór / nie-utwór / sui generis / AI-output.
2. **Rezultat nie-utwór** → nie opieraj się na przeniesieniu praw autorskich; określ obowiązki przekazania, dopuszczalnego korzystania, poufności i ewentualnego niekorzystania przez wykonawcę; odrębnie oceń tajemnicę przedsiębiorstwa. Nie ustanawiaj licencji prawnoautorskiej do elementu niechronionego (wzór: `references/baza-klauzul/24-kod-z-ai.md` § F).
3. **Rezultat AI-assisted** → ustal zakres dokumentowania wkładu, ewentualnego zapewnienia twórczego charakteru, zapewnień o prawach wykonawcy i odpowiedzialności za roszczenia osób trzecich; zamiast ogólnej „czystości prawnej” wskaż konkretne zapewnienia, wyjątki i skutki (wzór: `references/baza-klauzul/24-kod-z-ai.md`).
4. Wpięcie w audyt: brak rozróżnienia utwór/nie-utwór przy szerokiej klauzuli „przenosi prawa do wszystkich rezultatów" → flaga 🟠 (klauzula częściowo bezprzedmiotowa, ryzyko sporu o zakres nabytych praw).
