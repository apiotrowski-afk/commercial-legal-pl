---
type: Klauzula
title: Kod tworzony z użyciem AI — wkład twórczy, prawa, roszczenia osób trzecich, dane
tags: [AI, vibecoding, kod, prawa-autorskie, wkład-twórczy, zapewnienie, roszczenia-osób-trzecich, dokumentowanie-wkładu, open-source, narzędzia-AI, AI-Act]
contract_types: [umowa-wdrożeniowa, umowa-o-dzieło-IT, umowa-ramowa-IT, zlecenie-IT, body-leasing]
risk_level: wysoki
mandatory_for: [umowy o wytworzenie oprogramowania z użyciem narzędzi AI — rozpoznanie ryzyk]
requires: [03-definicje.md, 08-prawa-autorskie-ip.md, 09-poufnosc.md, 11-odpowiedzialnosc.md, 21-polityka-ai.md]
timestamp: 2026-11-28
---

# Kod tworzony z użyciem AI — wkład twórczy, prawa, roszczenia osób trzecich, dane

## Kiedy stosować i na co uważać

Gdy oprogramowanie, dokumentacja lub inne rezultaty powstają z użyciem narzędzi AI, w tym w modelu określanym jako vibecoding, a umowa przenosi „autorskie prawa majątkowe do Rezultatu”. Przeniesienie jest skuteczne tylko w zakresie praw istniejących, przysługujących wykonawcy i objętych umową. Zgodnie z dominującym stanowiskiem wynik wygenerowany przez AI bez twórczego wkładu człowieka nie tworzy nowej ochrony prawnoautorskiej — prawa, które nie powstały, nie przejdą na zamawiającego. Nie wyklucza to występowania w wyniku elementów chronionych prawami osób trzecich.

Obowiązkowe jest rozpoznanie tych ryzyk. Dobór klauzul zależy od zakresu świadczenia, kontroli wykonawcy nad sposobem jego wykonania i znaczenia ochrony prawnoautorskiej dla zamawiającego. Przy udostępnianiu personelu (body leasing) zapewnienia odnoś do wskazanych rezultatów, za które wykonawca odpowiada, a nie automatycznie do całego systemu.

Moduł uzupełnia `08-prawa-autorskie-ip.md` (pola eksploatacji, forma przeniesienia, komponenty open source) — nie zastępuje go. Omówienie testu wkładu twórczego: artykuł KTZR [Prawa autorskie do kodu AI (vibecoding)](https://www.ktzr.pl/prawa-autorskie-do-kodu-ai-vibecoding/) i `references/baza-wiedzy/15-ochrona-utworu-test.md`. Definicje pojęć: `references/slownik-pojec.md`.

## Test: czy wkład człowieka wystarcza do uznania rezultatu za utwór

Przeprowadź przed oceną albo redakcją klauzuli IP — dla rezultatu jako całości i dla jego istotnych części. Zakres twórczego wkładu człowieka i zakres ochrony wymagają oceny konkretnego rezultatu; ochrona całości nie oznacza ochrony każdego fragmentu. Nie istnieje próg procentowy ręcznej edycji przesądzający o ochronie.

### Krok 1 — model pracy z AI (wstępne rozpoznanie)

| Model | Jak wygląda praca | Wstępny wniosek |
|---|---|---|
| **1. Wysoki wkład** | człowiek podejmuje konkretne, swobodne wybory dotyczące końcowego sposobu wyrażenia: projektuje architekturę i struktury, istotnie przerabia i łączy fragmenty z AI | możliwa ochrona elementów odzwierciedlających te wybory — wymaga analizy rezultatu |
| **2. Wkład mieszany** | ogólne polecenia, niewielkie zmiany, ale dobór i układ fragmentów | możliwa ochrona twórczego doboru i układu; nie obejmuje automatycznie wszystkich składników |
| **3. Wkład minimalny** | ogólne polecenie i przyjęcie wyniku bez twórczych decyzji | co do zasady brak podstaw do przypisania człowiekowi autorstwa wyniku; nadal zbadaj prawa osób trzecich |

Model nie zastępuje oceny konkretnego rezultatu. O ochronie decyduje całokształt okoliczności; pojedynczy element procesu jej nie przesądza. Człowiek, który nie napisał żadnej linii kodu, może mieć twórczy wkład przez decyzje architektoniczne, jeżeli przesądziły one o strukturze i organizacji kodu. Sama koncepcja architektury, funkcje i wymagania nie podlegają ochronie; odrębnie oceń sposób ich opisania oraz to, czy decyzje człowieka ukształtowały chroniony sposób wyrażenia programu, czy jedynie jego idee, zasady działania lub rozwiązania techniczne. Odrębnie ocenia się kod pisany przez człowieka i jedynie sprawdzany przez AI oraz sytuacje mieszane, np. wcześniejszy kod pisany ręcznie, włączony do kodu generowanego przez AI (`references/baza-wiedzy/15-ochrona-utworu-test.md`, sekcja „Ocena wkładu człowieka przy udziale AI”).

### Krok 2 — cztery pytania do konkretnego fragmentu

1. Czy sposób zapisu był zdeterminowany funkcją, standardem lub składnią? Fragment narzucony technicznie nie jest twórczy — także gdy napisał go człowiek.
2. Czy inny kompetentny programista, z tym samym zadaniem, napisałby to tak samo? To wskazówka pomocnicza, a nie samodzielne kryterium odmowy ochrony.
3. Czy wynik AI został realnie przekształcony (architektura, struktura, brzmienie)? Istotna przeróbka jest dowodem wkładu, ale nie jest warunkiem koniecznym ani wystarczającym — refaktoryzacja bywa mechaniczna.
4. Czy jest ślad ludzkich wyborów (dobór, układ, przekształcenie), które mogły wypaść inaczej i które widać w ocenianym rezultacie?

O ochronie nie przesądzają: samo użycie polecenia (promptu), samo wygenerowanie wyniku, liczba iteracji, czas pracy ani rozmiar zmian. Ogólny prompt opisujący cel lub funkcję zwykle nie wykazuje autorstwa wyniku; szczegółowe materiały wejściowe (np. własny kod w poleceniu) wymagają odrębnej oceny. Nawet jedno polecenie może prowadzić do utworu, jeżeli jego twórcza treść przesądziła o kształcie wyniku. Pytanie pomocnicze: czy model bez tego konkretnego wkładu człowieka doszedłby do wyniku o tych samych twórczych cechach? Odpowiedź jest tylko wskazówką; rozstrzyga ustalenie, które cechy sposobu wyrażenia wynikają z udokumentowanych twórczych wyborów człowieka (zob. `references/baza-wiedzy/15-ochrona-utworu-test.md`).

### Krok 3 — dowody wkładu

Strona wywodząca skutki z ochrony prawnoautorskiej powinna mieć dowody istnienia chronionego sposobu wyrażenia i swojego uprawnienia. Brak dokumentacji może być naruszeniem umowy, ale sam nie przesądza o braku ochrony. Dokumentuj przede wszystkim związek między decyzją człowieka a końcowym kształtem kodu:

- historię zmian w repozytorium, wersje kodu i opisy powodów zmian (sam autor commitu nie dowodzi, kto twórczo ukształtował kod);
- istotne fragmenty sesji z narzędziami AI — co zaproponowało AI, co człowiek zmienił, odrzucił, połączył;
- specyfikacje i zapisy decyzji architektonicznych (ADR) powiązane z konkretną implementacją;
- prompty i materiały wejściowe istotne dla sposobu wyrażenia;
- rzetelne oznaczenia autorstwa i zakresu użycia AI w plikach i dokumentacji, np. „Wersję początkową przygotowano z użyciem [narzędzie]. [Osoba] opracowała [konkretne elementy lub zmiany]”. Oznaczenie wskazujące osobę jako twórcę może uruchomić domniemanie z art. 8 ust. 2 PrAut; nie przypisuj autorstwa osobie, która jedynie zatwierdziła wynik.

W sporze ekspertyza techniczna pomaga ustalić proces powstania kodu; o kwalifikacji prawnej rozstrzyga sąd.

### Wynik testu → klauzule

- **Zidentyfikowano twórczy wkład człowieka** — można zaproponować zapewnienie twórczego charakteru oznaczonych Jednostek Rezultatu (§ C–D), po ustaleniu praw do nich i zasad odpowiedzialności.
- **Ocena niepewna** — przedstaw niepewność, zakres możliwej ochrony i wariant przejęcia tego ryzyka przez wykonawcę; sam wykaz wyłączeń nie rozstrzyga kwalifikacji.
- **Nie zidentyfikowano wkładu** — nie przedstawiaj przeniesienia praw jako zapewniającego wyłączność. Jeżeli ochrona jest wymaganiem zamawiającego, zmień sposób wykonania lub zakres świadczenia; w pozostałych przypadkach oprzyj się na § F (elementy niechronione) i § G (roszczenia osób trzecich). Po stronie wykonawcy użyj wariantu bez zapewnienia twórczego charakteru (po § D).

## ⚠️ Red flags

- **(zamawiający)** Umowa zakłada nabycie ochrony istotnej gospodarczo, ale nie określa chronionych elementów, zasad dokumentowania ani odpowiedzialności za brak tej ochrony.
- **(zamawiający)** Brak zasad ujawniania komponentów osób trzecich, przestrzegania ich licencji i obsługi roszczeń. Copyleft wymaga oceny zgodności z planowanym wykorzystaniem; nie oznacza automatycznie naruszenia.
- **(wykonawca)** Zapewnienie twórczego charakteru obejmuje nieoznaczony zakres rezultatu, a wykonawca nie ma dowodów ani kontroli nad sposobem jego powstania.
- **(wykonawca)** Nieograniczone pokrywanie roszczeń i kosztów bez określonego zakresu, zasad obrony i zawierania ugód.
- **(obie strony)** Zakaz albo dopuszczenie AI bez określenia narzędzi, sposobu użycia i procedury zmian.
- **(obie strony)** Brak zasad ochrony informacji, danych osobowych i danych dostępowych, także przy automatycznym przekazywaniu kontekstu do narzędzia.

## Klauzule wzorcowe

Oznaczenia § A–H są robocze — przy wklejaniu do umowy zastąp je numeracją umowy i uzupełnij odesłania. Definicje z części „Definicje” umieść w słowniczku umowy.

### Definicje

> 1. **Rezultat** — wszelkie wyniki prac Wykonawcy wytworzone na podstawie Umowy, w szczególności kod źródłowy i wynikowy, dokumentacja, testy i konfiguracja, w każdej wersji przekazanej Zamawiającemu.
> 2. **Jednostka Rezultatu** — wyodrębniona część Rezultatu, w szczególności moduł, komponent, biblioteka, interfejs lub dokument, wskazana w Załączniku nr [_] przez nazwę, zakres funkcjonalny i miejsce przechowywania, w szczególności lokalizację w repozytorium kodu, wraz z przypisaną jej częścią wynagrodzenia. Jeżeli Załącznik nie wskazuje Jednostek Rezultatu, odrębną Jednostkę Rezultatu stanowi część Rezultatu odpowiadająca każdej pozycji harmonogramu podlegającej odrębnemu odbiorowi. Przypisaną jej część wynagrodzenia określa harmonogram, a jeżeli jej nie określono — Strony uzgadniają ją w formie dokumentowej przed rozpoczęciem prac nad tą częścią.
> 3. **Narzędzia AI** — wykorzystywane przy wykonywaniu Umowy: a) systemy AI w rozumieniu art. 3 pkt 1 rozporządzenia Parlamentu Europejskiego i Rady (UE) 2024/1689 z dnia 13 czerwca 2024 r. (akt w sprawie sztucznej inteligencji), w tym systemy AI ogólnego przeznaczenia w rozumieniu art. 3 pkt 66 tego rozporządzenia, oraz b) modele AI ogólnego przeznaczenia w rozumieniu art. 3 pkt 63 tego rozporządzenia wykorzystywane bezpośrednio, w tym lokalnie lub za pośrednictwem interfejsu programistycznego (API) — w szczególności asystenci programistyczni zintegrowani z edytorem, agenci programistyczni i czaty AI. Narzędziami AI nie są systemy oparte na zasadach określonych wyłącznie przez osoby fizyczne w celu automatycznego wykonywania operacji; wyłączenie obejmuje również kompilatory, lintery i formatery kodu, o ile spełniają ten warunek. Z zastrzeżeniem zdania poprzedniego, w razie uzasadnionych wątpliwości, których nie usuwa dostępna dokumentacja techniczna, oprogramowanie lub usługę uważa się na potrzeby Umowy za Narzędzie AI. Kwalifikacja przyjęta na potrzeby Umowy nie zmienia kwalifikacji wynikającej z przepisów prawa ani obowiązków nałożonych przez te przepisy.
> 4. **Informacje Poufne** — informacje objęte obowiązkiem poufności na podstawie § [_] Umowy.

**Wariant wykonawcy pkt 3** (zamiast zdania o uzasadnionych wątpliwościach):

> Oprogramowanie i usługi wymienione w Załączniku nr [_] jako niebędące Narzędziami AI nie są Narzędziami AI na potrzeby Umowy.

⚠️ Wyłączenie systemów opartych na regułach przejmuje kryterium z motywu 12 AI Act. Modele AI ogólnego przeznaczenia są wymienione osobno, bo AI Act odróżnia model od systemu — bez tego bezpośrednie wywołanie modelu mogłoby wypaść poza definicję. Domniemanie rozszerza zakres obowiązków umownych (§ A, § H); nie wiąże organów nadzoru. Definicja Informacji Poufnych odsyła do klauzuli poufności Umowy — jeżeli Umowa jej nie zawiera, dodaj ją (zob. `09-poufnosc.md`) albo opisz w § H chronione informacje przez ich cechy (np. informacje przekazane przez Zamawiającego lub go dotyczące, które nie są publicznie dostępne).

### § A. Narzędzia AI

> 1. Wykonawca może korzystać przy wykonywaniu Umowy wyłącznie z Narzędzi AI wskazanych w Załączniku nr [_], który dla każdego narzędzia określa sposób wdrożenia (usługa zewnętrzna albo instalacja w infrastrukturze Strony), dostawcę, a jeżeli występują — usługę i plan, dopuszczone zastosowania oraz kategorie przekazywanych informacji.
> 2. Dodanie Narzędzia AI albo planowana przez Wykonawcę istotna zmiana warunków przetwarzania informacji przez Narzędzie AI wymaga uprzedniej akceptacji Zamawiającego w formie dokumentowej. Pozostałe zmiany planowane przez Wykonawcę zgłasza on z wyprzedzeniem [_] dni. O zmianach wprowadzonych przez dostawcę Narzędzia AI Wykonawca zawiadamia Zamawiającego niezwłocznie, nie później niż w terminie [_] dni od uzyskania o nich informacji; jeżeli zmiana dotyczy istotnych warunków przetwarzania informacji, do czasu akceptacji Zamawiającego Wykonawca nie przekazuje temu narzędziu informacji, o których mowa w § H ust. 1. W takim przypadku Wykonawca ocenia także wpływ zmiany na informacje przekazane temu narzędziu wcześniej, w szczególności przechowywany kontekst, indeksy repozytoriów, pliki i historię sesji, informuje Zamawiającego o wyniku tej oceny i podejmuje dostępne działania ograniczające ryzyko, w szczególności wyłącza integrację, ogranicza dostęp, zachowuje dotychczasowe warunki usługi albo żąda usunięcia tych informacji. Wynik oceny Wykonawca przedstawia niezwłocznie, nie później niż w terminie [_] dni od uzyskania informacji o zmianie, a działania konieczne do ograniczenia rozpoznanego ryzyka podejmuje niezwłocznie, bez oczekiwania na zakończenie oceny. Jeżeli usunięcie jest niemożliwe albo koliduje z obowiązkiem przechowywania wynikającym z przepisów prawa, Strony uzgadniają dalsze postępowanie.
> 3. Aktualizacja wykazu Narzędzi AI, dopuszczonych zastosowań i kategorii informacji następuje w formie dokumentowej; do tej aktualizacji nie stosuje się wymogu surowszej formy przewidzianego dla innych zmian Umowy.

**Opcjonalnie — Narzędzia AI udostępniane przez Zamawiającego** (body leasing, praca w środowisku Zamawiającego):

> 4. Jeżeli Narzędzie AI udostępnia Zamawiający, w szczególności w ramach własnej licencji lub środowiska, Zamawiający odpowiada w stosunkach między Stronami za wybór usługi i planu oraz za konfigurację pozostającą pod jego kontrolą, w tym za zapewnienie w tym zakresie spełnienia warunku z § H ust. 1 lit. b. Wykonawca korzysta z narzędzia zgodnie z Umową i instrukcjami Zamawiającego. Udostępnienie narzędzia stanowi akceptację w rozumieniu § H ust. 1 lit. a pod warunkiem ujęcia go w Załączniku nr [_] lub jego aktualizacji zgodnie z ust. 1–3, wyłącznie w zakresie wskazanych tam zastosowań i kategorii informacji. Postanowienie nie uchyla warunków dopuszczalności przekazywania informacji określonych w § H ani obowiązków każdej ze Stron wynikających z RODO. Wykonawca uprzedza Zamawiającego o ryzykach, które rozpoznał lub powinien był rozpoznać przy zachowaniu zawodowej staranności.

**Wariant wykonawcy ust. 2:**

> Wykonawca zgłasza planowaną zmianę z wyprzedzeniem [_] dni; Zamawiający może w tym terminie zgłosić uzasadniony sprzeciw. Brak sprzeciwu w tym terminie oznacza akceptację zgłoszonej zmiany. W razie sprzeciwu Wykonawca nie wdraża zmiany do czasu uzgodnienia jej z Zamawiającym. Brak sprzeciwu nie zastępuje akceptacji wymaganej przez § H ust. 1 lit. a. O zmianach wprowadzonych przez dostawcę Narzędzia AI Wykonawca zawiadamia Zamawiającego w terminie [_] dni od uzyskania o nich informacji. Jeżeli taka zmiana dotyczy istotnych warunków przetwarzania informacji, Wykonawca w tym samym terminie przedstawia Zamawiającemu ocenę jej wpływu na informacje przekazane temu narzędziu wcześniej, a na żądanie Zamawiającego wyłącza integrację albo żąda od dostawcy usunięcia tych informacji, w zakresie, w jakim jest to możliwe.

⚠️ Sama lista nazw narzędzi nie wystarcza — liczy się dostawca, plan usługi i warunki przetwarzania. Nie wymagaj raportu z każdego polecenia: taki obowiązek jest nieproporcjonalny i w praktyce martwy. W body leasingu i przy pracy w środowisku Zamawiającego rozważ ust. 4; podział obowiązków dostosuj do rzeczywistej kontroli nad wyborem usługi, planem, konfiguracją i sposobem użycia. Samo udostępnienie konta nie zastępuje określenia dopuszczonych zastosowań i kategorii informacji ani spełnienia warunków z § H.

### § B. Dokumentowanie wkładu człowieka

> 1. Wykonawca dokumentuje na bieżąco wkład człowieka w Jednostki Rezultatu objęte zapewnieniem z § C, prowadząc: a) historię zmian w repozytorium kodu z opisami zmian; b) zapisy istotnych decyzji dotyczących architektury i sposobu implementacji; c) ewidencję wykorzystania Narzędzi AI, wskazującą Jednostkę Rezultatu, zakres użycia Narzędzi AI i osoby, które opracowały wynik.
> 2. Przy odbiorze Wykonawca przekazuje repozytorium z historią zmian, zapisy decyzji i ewidencję. Na uzasadnione żądanie Zamawiającego Wykonawca udostępnia w terminie [_] dni istotne zapisy sesji z Narzędziami AI albo równoważne materiały, które przechowuje przez [_] od odbioru; dostawca Narzędzia AI nie może być jedynym miejscem ich przechowywania.
> 3. Zakres dokumentowania ogranicza się do informacji potrzebnych do wykazania wkładu człowieka. Zasady dostępu, zabezpieczenia i usuwania tych materiałów określa Załącznik nr [_].

⚠️ Zapisy sesji i repozytorium mogą zawierać informacje poufne obu stron, sekrety i dane osobowe — ustal role, dostęp i okresy przechowywania (zob. `09-poufnosc.md`). Okresu przechowywania nie ustalaj jedną liczbą lat dla wszystkich materiałów.

### § C. Zapewnienie twórczego charakteru

> 1. Wykonawca zapewnia, że każda Jednostka Rezultatu objęta zapewnieniem, w wersji przekazanej do odbioru, stanowi utwór w rozumieniu art. 1 ust. 1 ustawy o prawie autorskim i prawach pokrewnych, a w przypadku programu komputerowego podlega ochronie zgodnie z art. 74 tej ustawy, dzięki twórczemu wkładowi człowieka odzwierciedlonemu w jej sposobie wyrażenia — także jeżeli przy jej tworzeniu korzystano z Narzędzi AI.
> 2. Zapewnieniem objęte są Jednostki Rezultatu wskazane w Załączniku nr [_]. Jeżeli Załącznik nie określa zakresu Jednostek Rezultatu objętych zapewnieniem, zapewnienie obejmuje wszystkie Jednostki Rezultatu, z uwzględnieniem wyłączeń z ust. 3.
> 3. Zapewnienie nie obejmuje elementów wskazanych w Załączniku nr [_] przy zawarciu Umowy albo w zmianie zaakceptowanej przez obie Strony przed włączeniem elementu do Rezultatu. Wykonawca nie może jednostronnie rozszerzyć wyłączeń przy odbiorze. Wyłączenie z zapewnienia nie wyłącza obowiązków dotyczących praw do Rezultatu, praw osób trzecich ani przekazania Rezultatu.
> 4. Wykonawca odpowiada za niezgodność z zapewnieniem z ust. 1 niezależnie od winy, także jeżeli dochował należytej staranności.

⚠️ To umowne przejęcie przez wykonawcę ryzyka kwalifikacji prawnej rezultatu (art. 353¹, art. 473 § 1 KC) — nie tworzy praw autorskich, które nie powstały, i nie wiąże osób trzecich. O charakterze zobowiązania decyduje jego treść (art. 65 KC), a nie nazwa. Po stronie wykonawcy przyjmuj je tylko wtedy, gdy sam dokumentuje wkład (§ B) i może z góry uzgodnić wyłączenia (ust. 3) — np. kod zdeterminowany funkcją, który nie jest utworem nawet przy pisaniu ręcznie.

### § D. Skutki niezgodności z zapewnieniem

> 1. Jeżeli Jednostka Rezultatu objęta zapewnieniem nie ma cechy określonej w § C ust. 1, Zamawiający może:
>    a) żądać jej zastąpienia albo zmiany na koszt Wykonawcy, w terminie [_] dni, w sposób usuwający niezgodność z zapewnieniem, bez pogorszenia uzgodnionej funkcjonalności, bezpieczeństwa i współdziałania z pozostałymi elementami Rezultatu, wraz z dokumentacją wkładu zgodnie z § B i przeniesieniem praw zgodnie z Umową; albo
>    b) zamiast żądać zastąpienia albo zmiany, obniżyć wynagrodzenie przez oświadczenie złożone Wykonawcy w formie dokumentowej o pełną kwotę przypisaną tej Jednostce Rezultatu zgodnie z [Definicje pkt 2]. Wykonawca zwróci wynikającą z obniżenia nadpłatę w terminie [_] dni od otrzymania oświadczenia.
> 2. Jeżeli zastąpienie albo zmiana są niemożliwe albo nie nastąpią w terminie, Zamawiający może obniżyć wynagrodzenie zgodnie z ust. 1 lit. b. Obniżenie nie ogranicza prawa Zamawiającego do dalszego korzystania z przekazanego Rezultatu.
> 3. Zgłaszając żądanie albo składając oświadczenie o obniżeniu wynagrodzenia, Zamawiający wskazuje Jednostkę Rezultatu i przyczyny zakwestionowania cechy określonej w § C ust. 1; Wykonawca w terminie [_] dni przedstawia stanowisko i posiadane dowody. Prawomocne orzeczenie nie jest warunkiem zgłoszenia żądania ani złożenia oświadczenia.
> 4. Niezależnie od uprawnień z ust. 1 Wykonawca naprawi szkodę wynikającą z niezgodności z zapewnieniem. Przy ustalaniu odszkodowania uwzględnia się świadczenia otrzymane na podstawie ust. 1 i innych postanowień Umowy w zakresie, w jakim pokrywają ten sam uszczerbek.
> 5. Łączna odpowiedzialność odszkodowawcza Wykonawcy na podstawie ust. 4 jest ograniczona do [_]. Limit ten zastępuje ogólny limit odpowiedzialności z § [_] Umowy i nie dotyczy szkody wyrządzonej umyślnie. Koszty wykonania obowiązków z ust. 1 lit. a oraz zwrot wynagrodzenia na podstawie ust. 1 lit. b nie podlegają temu limitowi ani go nie pomniejszają. Do świadczeń z § G stosuje się wyłącznie zasady ograniczenia odpowiedzialności określone w § G.

⚠️ Odpowiedzialność niezależna od winy nie zwalnia zamawiającego z wykazania szkody i związku przyczynowego (art. 361, 471 KC). Szkodą mogą być np. koszty zastąpienia elementu albo wykazane utracone korzyści — nie wystarczy hipotetyczna niższa wycena spółki. Obniżenie wynagrodzenia o pełną kwotę Jednostki to świadoma decyzja ekonomiczna — rezultat może mimo braku ochrony zachować wartość użytkową. Ograniczenia odpowiedzialności za szkodę wyrządzoną umyślnie nie da się zastrzec (art. 473 § 2 KC). Uprawnienia z § D nie wyłączają rękojmi za wady — jeżeli mają działać obok niej albo zamiast niej, zapisz to wprost, żeby uniknąć sporu o zbieg uprawnień.

### Wariant wykonawcy — bez zapewnienia twórczego charakteru

Zastępuje § C–D. Przy tym wariancie usuń § F ust. 4 i sprawdź, czy Specyfikacja ani ogólna klauzula IP nie ustanawiają równoległego zapewnienia.

> 1. Wykonawca informuje, że przy wykonywaniu Umowy korzysta z Narzędzi AI na zasadach określonych w § A. Przeniesienie autorskich praw majątkowych następuje na zasadach określonych w Umowie i obejmuje istniejące prawa do tych elementów Rezultatu, które stanowią utwory i zgodnie z Umową są objęte przeniesieniem.
> 2. Wykonawca nie zapewnia, że Rezultat lub jego poszczególne elementy stanowią utwór. Postanowienie to nie uchyla obowiązków ani odpowiedzialności Wykonawcy wynikających z pozostałych postanowień Umowy, w szczególności § E, § F i § G.

Zamiast § B — **Dokumentowanie zmian i użycia AI:**

> 1. Wykonawca prowadzi historię zmian Rezultatu w repozytorium kodu, z opisami zmian. Wraz z przekazaniem Rezultatu albo jego części do odbioru udostępnia Zamawiającemu odpowiadającą im historię zmian oraz informację o zakresie użycia Narzędzi AI przy poszczególnych częściach Rezultatu.
> 2. Zasady dostępu, zabezpieczenia i okresy przechowywania tych materiałów określa Załącznik nr [_].

⚠️ Brak zapewnienia twórczego charakteru nie uchyla obowiązku przekazania Rezultatu. § F reguluje przekazanie elementów niechronionych i zobowiązania Wykonawcy dotyczące korzystania z nich w zakresie uzgodnionym w Umowie; nie tworzy praw wyłącznych ani nie wiąże osób trzecich. § G reguluje skutki roszczeń osób trzecich zgodnie z wybranym wariantem odpowiedzialności. Jeżeli Zamawiający wymaga zapewnienia twórczego charakteru, po ocenie wkładu człowieka zaproponuj je dla oznaczonych Jednostek Rezultatu (§ C–D), z uzgodnionymi wyłączeniami i odrębnym limitem odpowiedzialności odszkodowawczej zgodnie z § D ust. 5.

### § E. Prawa do Rezultatu

> 1. Wykonawca zapewnia, że najpóźniej w chwili przeniesienia praw przewidzianego Umową będą mu przysługiwać autorskie prawa majątkowe objęte przeniesieniem, wolne od kolidujących z nim rozporządzeń i obciążeń, także do wkładów pracowników i podwykonawców Wykonawcy. Na uzasadnione żądanie Zamawiającego Wykonawca przedstawi dokumenty potwierdzające nabycie tych praw, z możliwością zasłonięcia informacji nieistotnych.
> 2. Komponenty, do których Wykonawca udziela licencji zamiast przeniesienia praw, oraz komponenty osób trzecich wraz z ich licencjami wskazuje Załącznik nr [_].
> 3. Wykonawca zapewni, w zakresie prawnie dopuszczalnym, że twórcy nie będą wykonywać autorskich praw osobistych w sposób utrudniający korzystanie z Rezultatu zgodnie z Umową.

⚠️ Postanowienie nie zastępuje klauzuli przenoszącej prawa: pola eksploatacji (art. 41 ust. 2 PrAut) i forma pisemna pod rygorem nieważności (art. 53 PrAut) — zob. `08-prawa-autorskie-ip.md`. Autorskie prawa majątkowe do programu stworzonego przez pracownika w wyniku wykonywania obowiązków ze stosunku pracy przysługują pracodawcy, o ile umowa nie stanowi inaczej (art. 74 ust. 3 PrAut) — sprawdź zakres obowiązków i postanowienia umowne. Reguła nie obejmuje współpracowników B2B ani podwykonawców; tu potrzebny jest łańcuch umów.

### § F. Elementy niechronione

> 1. Brak ochrony prawnoautorskiej elementu Rezultatu nie uchyla obowiązku przekazania go Zamawiającemu w uzgodnionych postaciach, w tym kodu źródłowego i dokumentacji.
> 2. Wykonawca przez [_] od odbioru nie będzie wykorzystywać na rzecz osób trzecich ani udostępniać elementów niechronionych opracowanych wyłącznie dla Zamawiającego i wskazanych w Załączniku nr [_]. Zobowiązanie nie obejmuje ogólnej wiedzy i umiejętności zawodowych ani komponentów przeznaczonych do wielokrotnego wykorzystania, wskazanych w Załączniku nr [_].
> 3. Wykonawca nie będzie dochodzić wobec Zamawiającego ani osób korzystających za jego zgodą roszczeń związanych z korzystaniem z elementów niechronionych w zakresie uzgodnionym w Umowie. Postanowienie nie ogranicza roszczeń o zapłatę wynagrodzenia ani roszczeń wynikających z naruszenia obowiązków określonych w Umowie.
> 4. Postanowienia ust. 1–3 nie zwalniają Wykonawcy z odpowiedzialności przewidzianej w § C i § D.

⚠️ Te zobowiązania wiążą tylko strony i nie tworzą prawa wyłącznego wobec osób trzecich. Ochrona tajemnicy przedsiębiorstwa może działać niezależnie od prawa autorskiego, jeżeli spełnione są przesłanki art. 11 ust. 2 u.z.n.k. (m.in. wartość gospodarcza i działania służące zachowaniu poufności); nie daje monopolu na rozwiązania opracowane przez innych zgodnie z prawem. Do elementu, który nie jest utworem, nie udziela się licencji prawnoautorskiej.

### § G. Roszczenia osób trzecich

> 1. Wykonawca, niezależnie od winy, ponosi wobec Zamawiającego skutki roszczeń osób trzecich opartych na zarzucie, że Rezultat albo korzystanie z niego zgodnie z Umową narusza prawa własności intelektualnej, tajemnicę przedsiębiorstwa albo warunki licencji komponentów, w tym w związku ze sposobem korzystania z Narzędzi AI przez Wykonawcę.
> 2. Wykonawca pokrywa w całości:
>    a) uzasadnione koszty obrony, w tym wynagrodzenie pełnomocników i ekspertów oraz opłaty sądowe — także jeżeli roszczenie okaże się bezzasadne;
>    b) kwoty podlegające zapłacie przez Zamawiającego na podstawie wykonalnego orzeczenia, także nieprawomocnego, albo ugody zawartej zgodnie z ust. 5;
>    c) uzasadnione koszty zaprzestania naruszeń i zastąpienia spornej części Rezultatu.
> 3. Koszty nie są ograniczone do kwot zasądzonych tytułem zwrotu kosztów procesu. Wykonawca zwraca udokumentowane wydatki w terminie [_] dni od wezwania, a na żądanie Zamawiającego wpłaca zaliczkę na uzasadnione koszty obrony. Zaliczkę zalicza się na koszty, o których mowa w ust. 2 lit. a; na żądanie Wykonawcy Zamawiający przedstawia zestawienie kosztów pokrytych z zaliczki. Niewykorzystaną część zaliczki Zamawiający zwraca w terminie [_] dni od zakończenia obrony albo ustania potrzeby jej finansowania. Jeżeli podstawa zapłaty następnie odpadnie, Zamawiający podejmie uzasadnione działania w celu odzyskania zapłaconych kwot i zwróci Wykonawcy kwoty odzyskane w części przez niego sfinansowanej.
> 4. Zamawiający zawiadamia Wykonawcę o roszczeniu bez zbędnej zwłoki i udostępnia informacje potrzebne do obrony. Opóźnienie zawiadomienia ogranicza obowiązki Wykonawcy tylko o wykazany wzrost kosztów spowodowany opóźnieniem. Zamawiający zachowuje kontrolę nad swoim stanowiskiem procesowym; Wykonawca może uczestniczyć w przygotowaniu obrony i, jeżeli jest to dopuszczalne, przystąpić do postępowania.
> 5. Ugoda finansowana przez Wykonawcę wymaga jego zgody, której nie może on bezzasadnie odmówić ani opóźniać. Jeżeli Wykonawca nie odpowie w terminie [_] dni od otrzymania projektu ugody wraz z informacjami potrzebnymi do oceny jej warunków, Zamawiający może zawrzeć ugodę na obiektywnie uzasadnionych warunkach. Każda Strona może bez zgody drugiej Strony podejmować we własnym imieniu pilne czynności niezbędne do zachowania terminów, zabezpieczenia dowodów lub zapobieżenia zwiększeniu szkody; wyjątek ten nie obejmuje zawarcia ugody, uznania roszczenia ani zrzeczenia się prawa i nie upoważnia do działania w imieniu drugiej Strony.
> 6. Do świadczeń z niniejszego paragrafu nie stosuje się limitów kwotowych ani wyłączeń kategorii szkód przewidzianych w § [_].

**Wariant wykonawcy:** zastąpić ust. 6 poniższym brzmieniem i dodać ust. 7; opcjonalnie zastąpić także ust. 1 brzmieniem opartym na zasadzie winy. W wariancie podstawowym ust. 7 nie występuje.

> 1. *(opcjonalnie, zamiast ust. 1)* Wykonawca ponosi wobec Zamawiającego skutki roszczeń osób trzecich opartych na zarzucie, że Rezultat albo korzystanie z niego zgodnie z Umową narusza prawa własności intelektualnej, tajemnicę przedsiębiorstwa albo warunki licencji komponentów, chyba że naruszenie jest następstwem okoliczności, za które Wykonawca nie ponosi odpowiedzialności.
>
> 6. Łączna odpowiedzialność Wykonawcy z niniejszego paragrafu, obejmująca również koszty obrony, jest ograniczona do większej z następujących kwot: a) [_]% wynagrodzenia netto określonego w Umowie [przy umowie ramowej: za wszystkie Zamówienia, których dotyczą roszczenia objęte niniejszym paragrafem; każde Zamówienie uwzględnia się jeden raz, także jeżeli dotyczy go kilka roszczeń]; b) [_] zł. Limit jest wspólny dla wszystkich roszczeń objętych niniejszym paragrafem. Na wykorzystanie limitu zalicza się wyłącznie świadczenia objęte tym limitem, pomniejszone o zwrócone Wykonawcy kwoty tych świadczeń, w tym niewykorzystaną część zaliczki; zaliczkę i koszty pokryte z niej uwzględnia się jeden raz. Świadczenia dotyczące szkody wyrządzonej umyślnie nie podlegają limitowi ani nie pomniejszają kwoty dostępnej w jego ramach. Limit ten zastępuje ogólny limit odpowiedzialności z § [_] Umowy. Do świadczeń z niniejszego paragrafu nie stosuje się wyłączeń kategorii szkód przewidzianych w § [_].
> 7. Obowiązki Wykonawcy wynikające z niniejszego paragrafu nie obejmują skutków wynikających wyłącznie z materiałów dostarczonych przez Zamawiającego, wyboru usługi lub planu Narzędzia AI dokonanego przez Zamawiającego albo konfiguracji tego narzędzia pozostającej pod kontrolą Zamawiającego, zmian dokonanych bez udziału Wykonawcy albo korzystania z Rezultatu poza zakresem Umowy, chyba że Wykonawca przy zachowaniu zawodowej staranności powinien był rozpoznać ryzyko i nie uprzedził o nim Zamawiającego.

**Opcjonalnie (zamawiający) — ubezpieczenie:**

> [_]. Wykonawca zobowiązuje się posiadać, z zachowaniem ciągłości ochrony, przez cały okres wykonywania Umowy oraz przez [_] od późniejszego z następujących zdarzeń: ostatniego Odbioru albo zakończenia wykonywania Umowy (także wskutek jej rozwiązania, wygaśnięcia lub odstąpienia od niej bez dokonania Odbioru), ubezpieczenie odpowiedzialności cywilnej obejmujące odpowiedzialność za naruszenie praw własności intelektualnej osób trzecich, w tym odpowiedzialność przyjętą w Umowie, na sumę gwarancyjną nie niższą niż [_] zł, oraz na żądanie Zamawiającego przedstawić dokument potwierdzający.

⚠️ Roszczenia osób trzecich wynikają zwykle nie z tego, że kod nie jest utworem, ale z naruszenia — wynik AI może odtwarzać fragmenty cudzego kodu albo kodu na licencji copyleft. Postanowienie reguluje rozliczenia między stronami; nie pozbawia osoby trzeciej roszczeń wobec zamawiającego. Punktem odniesienia jest przyrzeczenie zwolnienia z długu (art. 392 KC), ale samo ono nie reguluje finansowania obrony ani ugód — stąd ust. 2–5. Ochrona bez limitu jest warta tyle, ile wypłacalność wykonawcy — przy jednoosobowej działalności rozważ wymóg polisy OC (ustęp opcjonalny). Wykonawca: sprawdź, czy polisa obejmuje naruszenia IP i odpowiedzialność przyjętą umownie; „suma gwarancyjna” to termin ubezpieczeniowy, nie gwarancja wykonawcy. Sprawdź też zakres czasowy polisy: jeżeli ochrona zależy od zgłoszenia roszczenia w okresie ubezpieczenia, ustal datę retroaktywną i okres na zgłaszanie roszczeń po wygaśnięciu umowy ubezpieczenia. W umowie ramowej limit z wariantu wykonawcy (ust. 6) może wzrastać wraz z łączną wartością Zamówień objętych roszczeniami, gdy część procentowa przekroczy kwotę stałą; jeżeli strony wolą limit odrębny dla każdego Zamówienia, zapisz także, jak rozliczyć roszczenie dotyczące kilku Zamówień.

### § H. Dane w Narzędziach AI

> 1. Wykonawca nie przekazuje Narzędziom AI Informacji Poufnych ani danych osobowych przetwarzanych w związku z wykonywaniem Umowy — także przez automatyczne pobieranie kontekstu, indeksowanie repozytoriów lub telemetrię — chyba że spełnione są łącznie następujące warunki:
>    a) Zamawiający uprzednio zaakceptował dane Narzędzie AI, zastosowanie i kategorie informacji w Załączniku nr [_] lub w jego aktualizacji dokonanej zgodnie z § A;
>    b) warunki usługi i jej konfiguracja, a przy narzędziu zainstalowanym w infrastrukturze Strony — konfiguracja, kontrola dostępu, telemetria i retencja, zapewniają poufność, bezpieczeństwo, uzgodnioną retencję oraz niewykorzystywanie informacji do trenowania ani dostrajania modeli;
>    c) w przypadku danych osobowych spełniono wymagania RODO, w tym dotyczące dalszego powierzenia przetwarzania (art. 28 ust. 2 i 4) i przekazywania danych do państw trzecich.
> 2. Wykonawca nie umieszcza haseł, kluczy API, tokenów ani innych danych dostępowych w materiałach udostępnianych Narzędziom AI, w szczególności w poleceniach, plikach, dziennikach zdarzeń ani automatycznie pobieranym kontekście, i stosuje zabezpieczenia ograniczające ich automatyczne przekazanie. Zakaz nie dotyczy użycia poświadczenia przez zatwierdzony mechanizm uwierzytelnienia, jeżeli nie jest ono ujawniane modelowi.

⚠️ Weryfikuj konkretną usługę, plan i konfigurację: trenowanie, retencję, dostęp personelu dostawcy, dalszych procesorów, lokalizację przetwarzania i usuwanie danych. Deklaracja „bez trenowania” nie oznacza braku przechowywania ani pełnej zgodności z RODO. Wewnętrzne zasady korzystania z AI: `21-polityka-ai.md`.

## Dwie perspektywy — punkt wyjścia do negocjacji

| Temat | Interes zamawiającego | Interes wykonawcy | Możliwe uzgodnienie |
|---|---|---|---|
| Wkład twórczy | ochrona gospodarczo istotnych elementów | oznaczony zakres przejętego ryzyka | zapewnienie dla określonych Jednostek, uprzednio uzgodnione wyłączenia, dokumentowanie |
| Brak ochrony | usunięcie niezgodności i pokrycie szkody | przewidywalne środki i ekspozycja finansowa | zastąpienie albo zmiana, obniżka według załącznika, odszkodowanie bez podwójnej kompensaty, odrębny limit |
| Roszczenia osób trzecich | pełne finansowanie obrony i następstw | określony zakres, udział w obronie, limit | brak limitu albo osobny limit, procedura obrony, ugód i usuwania naruszeń |
| Dokumentowanie | materiał wystarczający do dochodzenia praw | proporcjonalny nakład i ochrona informacji | repozytorium, zapisy decyzji, ewidencja AI, istotne zapisy sesji z uzgodnioną retencją |
| Użycie AI | kontrola ryzyk narzędzi | sprawna realizacja projektu | lista dopuszczonych narzędzi i zastosowań, procedura istotnych zmian |
| Dane | zgodne z prawem, bezpieczne przetwarzanie | jasne zasady dopuszczalnego użycia | minimalizacja danych, akceptacja usług, wymagania poufności i RODO |

## Jak używać

1. **Audyt** (`workflows/audyt-ryzyk.md`, `workflows/triage-szybki.md`): ustal rezultat, wymagany zakres ochrony, sposób użycia AI, źródła komponentów i łańcuch nabycia praw. Przeprowadź test dla istotnych Jednostek. Odrębnie oceń ryzyko braku ochrony i ryzyko naruszenia cudzych praw. Wskaż, której strony dotyczy każde ryzyko — reprezentowana strona wpływa na priorytet rekomendacji, nie na istnienie ryzyka.
2. **Generowanie** (`workflows/generator-umow.md`): dobierz wariant do uzgodnionego podziału ryzyka. Przed przedstawieniem tekstu jako gotowego ustal Jednostki objęte zapewnieniem, wyłączenia, kwoty przypisane Jednostkom, terminy, limity, procedurę obrony, narzędzia i zasady przetwarzania danych. Jeżeli brakuje informacji, oznacz decyzję do uzgodnienia. **Nie wymyślaj list komponentów, twórców, narzędzi ani wyników kontroli.**
3. **Kontrola spójności**: sprawdź zgodność z postanowieniami o przeniesieniu praw, licencjach, odbiorze, wadach, rozwiązaniu umowy, odpowiedzialności, poufności i danych oraz zadbaj o jednolite definicje (zob. `references/slownik-pojec.md`). Nie przedstawiaj wyniku skanera podobieństwa ani analizy licencji jako dowodu „pełnej czystości prawnej” kodu.
