# Słownik pojęć umownych

Wspólna baza definicji dla generatora umów, audytu i kontroli spójności. Hasła są ułożone alfabetycznie; każde ma definicję wzorcową, warianty, zakres użycia, pułapki i powiązania. Słownik rośnie razem z modułami bazy klauzul — każdy nowy moduł dopisuje swoje hasła.

Przykłady definicji z konkretnych typów umów zostają w `baza-klauzul/03-definicje.md`; tu jest wersja do ponownego użycia.

## Zasady stosowania

1. **Generator** (`workflows/generator-umow.md`) bierze definicje ze słownika, a nie tworzy własnych. Jeżeli hasła brakuje — powiedz to i zaproponuj brzmienie do akceptacji użytkownika.
2. **Jedno pojęcie, jedno znaczenie.** Pojęcie pisane wielką literą ma definicję i jest używane w tym samym znaczeniu w całej umowie i jej załącznikach. Sprawdza to `workflows/weryfikacja-spojnosci-odeslan.md`.
3. **Audyt:** definicja w umowie sprzeczna ze słownikiem albo z definicją ustawową, do której umowa odsyła, to ustalenie do raportu — z cytatem obu brzmień.
4. **„W szczególności” i „w tym”** oznaczają wyliczenie przykładowe. Jeżeli katalog ma być zamknięty (np. pola eksploatacji — art. 41 ust. 2 PrAut), nie używaj tych zwrotów.
5. **Odesłanie do ustawy** podawaj z nazwą aktu i jednostką redakcyjną; brzmienie przepisu sprawdź w `legal-cite` przed użyciem (reguła R1 w `rdzen-ktzr.md`).

## Hasła

### Dzień Roboczy
**Definicja:** dzień od poniedziałku do piątku, z wyjątkiem dni ustawowo wolnych od pracy.
**Kiedy używać:** każda umowa, w której terminy liczone są w dniach roboczych (odbiory, zgłoszenia wad, SLA).
**Pułapki:** bez definicji powstaje spór o soboty. Jeżeli umowa ma kontrahenta zagranicznego, wskaż, według jakiego kalendarza liczy się dni wolne.
**Powiązane:** `baza-klauzul/07-terminy-kamienie-milowe.md`.

### Informacje Poufne
**Definicja (NDA, umowa samodzielna):** wszelkie informacje techniczne, technologiczne, handlowe, finansowe, prawne i organizacyjne posiadające wartość gospodarczą, przekazane przez Stronę Ujawniającą — niezależnie od formy przekazu oraz niezależnie od tego, czy zostały wyraźnie oznaczone jako poufne.
**Definicja (moduł w umowie z klauzulą poufności):** informacje objęte obowiązkiem poufności na podstawie § [_] Umowy.
**Warianty:** strona ujawniająca może dodać domniemanie „w razie wątpliwości informację uznaje się za Informację Poufną”; strona otrzymująca — wymóg oznaczenia informacji jako poufnej.
**Pułapki:** Informacje Poufne to pojęcie umowne — nie są tożsame z tajemnicą przedsiębiorstwa w rozumieniu art. 11 ust. 2 u.z.n.k., która wymaga m.in. działań służących zachowaniu poufności. Definicja zbyt szeroka bez wyjątków (informacje publiczne, uzyskane niezależnie) utrudnia wykonanie umowy.
**Powiązane:** `baza-klauzul/09-poufnosc.md`, `baza-klauzul/24-kod-z-ai.md` § H.

### Jednostka Rezultatu
**Definicja:** wyodrębniona część Rezultatu, w szczególności moduł, komponent, biblioteka, interfejs lub dokument, wskazana w Załączniku nr [_] przez nazwę, zakres funkcjonalny i miejsce przechowywania, w szczególności lokalizację w repozytorium kodu, wraz z przypisaną jej częścią wynagrodzenia. Jeżeli Załącznik nie wskazuje Jednostek Rezultatu, odrębną Jednostkę Rezultatu stanowi część Rezultatu odpowiadająca każdej pozycji harmonogramu podlegającej odrębnemu odbiorowi. Przypisaną jej część wynagrodzenia określa harmonogram, a jeżeli jej nie określono — Strony uzgadniają ją w formie dokumentowej przed rozpoczęciem prac nad tą częścią.
**Kiedy używać:** umowy o wytworzenie oprogramowania z zapewnieniem twórczego charakteru albo z rozliczeniem części rezultatu.
**Pułapki:** bez przypisanej części wynagrodzenia obniżki za Jednostkę nie da się policzyć. „Rezultat jako całość” jako Jednostka osłabia ochronę zamawiającego — program jako całość łatwiej uznać za utwór niż każdy jego moduł.
**Powiązane:** Rezultat; `baza-klauzul/24-kod-z-ai.md` § C–D.

### Know-how
**Definicja:** poufny, istotny i zidentyfikowany zbiór nieopatentowanych informacji praktycznych, posiadających wartość gospodarczą, wynikających z wiedzy i doświadczenia [Strony], obejmujący w szczególności [opis], stanowiący tajemnicę przedsiębiorstwa [Strony] w rozumieniu art. 11 ust. 2 ustawy o zwalczaniu nieuczciwej konkurencji.
**Kiedy używać:** umowy licencyjne i doradcze, franczyza, przekazanie wiedzy.
**Pułapki:** „zidentyfikowany” wymaga opisu — najlepiej w załączniku. Bez działań poufnościowych know-how nie będzie tajemnicą przedsiębiorstwa.
**Powiązane:** `baza-klauzul/09-poufnosc.md`, `baza-klauzul/08-prawa-autorskie-ip.md`.

### Narzędzia AI
**Definicja:** wykorzystywane przy wykonywaniu Umowy: a) systemy AI w rozumieniu art. 3 pkt 1 rozporządzenia Parlamentu Europejskiego i Rady (UE) 2024/1689 z dnia 13 czerwca 2024 r. (akt w sprawie sztucznej inteligencji), w tym systemy AI ogólnego przeznaczenia w rozumieniu art. 3 pkt 66 tego rozporządzenia, oraz b) modele AI ogólnego przeznaczenia w rozumieniu art. 3 pkt 63 tego rozporządzenia wykorzystywane bezpośrednio, w tym lokalnie lub za pośrednictwem interfejsu programistycznego (API) — w szczególności asystenci programistyczni zintegrowani z edytorem, agenci programistyczni i czaty AI. Narzędziami AI nie są systemy oparte na zasadach określonych wyłącznie przez osoby fizyczne w celu automatycznego wykonywania operacji; wyłączenie obejmuje również kompilatory, lintery i formatery kodu, o ile spełniają ten warunek. Z zastrzeżeniem zdania poprzedniego, w razie uzasadnionych wątpliwości, których nie usuwa dostępna dokumentacja techniczna, oprogramowanie lub usługę uważa się na potrzeby Umowy za Narzędzie AI. Kwalifikacja przyjęta na potrzeby Umowy nie zmienia kwalifikacji wynikającej z przepisów prawa ani obowiązków nałożonych przez te przepisy.
**Wariant wykonawcy:** zamiast zdania o uzasadnionych wątpliwościach — „Oprogramowanie i usługi wymienione w Załączniku nr [_] jako niebędące Narzędziami AI nie są Narzędziami AI na potrzeby Umowy.”
**Kiedy używać:** umowy o wytworzenie oprogramowania, wdrożeniowe, body leasing — gdy strony regulują użycie AI.
**Pułapki:** sama definicja z AI Act nie obejmuje wprost modelu wywoływanego bezpośrednio (AI Act odróżnia model od systemu). Domniemanie działa na potrzeby umowy — nie zmienia kwalifikacji regulacyjnej.
**Powiązane:** `baza-klauzul/24-kod-z-ai.md` § A, § H; `baza-klauzul/21-polityka-ai.md`.

### Rezultat
**Definicja:** wszelkie wyniki prac Wykonawcy wytworzone na podstawie Umowy, w szczególności kod źródłowy i wynikowy, dokumentacja, testy i konfiguracja, w każdej wersji przekazanej Zamawiającemu.
**Kiedy używać:** umowy o wytworzenie oprogramowania lub innych rezultatów pracy twórczej.
**Pułapki:** Rezultat to pojęcie szersze niż Utwór — część rezultatów może nie być utworem (zob. `baza-wiedzy/15-ochrona-utworu-test.md`). Klauzula przenosząca prawa „do Rezultatu” obejmuje tylko te części, które są utworami.
**Powiązane:** Utwór, Jednostka Rezultatu; `baza-klauzul/08-prawa-autorskie-ip.md`, `baza-klauzul/24-kod-z-ai.md`.

### Siła Wyższa
**Definicja:** zdarzenie zewnętrzne, niemożliwe do przewidzenia i niemożliwe do zapobiegnięcia, takie jak wojna, klęski żywiołowe, strajki o zasięgu ogólnokrajowym, akty władzy państwowej, które uniemożliwia jednej ze Stron wykonanie jej zobowiązań.
**Kiedy używać:** każda umowa o świadczenia ciągłe lub z odległym terminem.
**Pułapki:** Kodeks cywilny posługuje się pojęciem siły wyższej, ale go nie definiuje — definicja umowna rozstrzyga spory o zakres. Określ też skutki: obowiązek zawiadomienia, zawieszenie terminów, prawo rozwiązania po przedłużeniu.
**Powiązane:** `baza-wiedzy/06-sila-wyzsza-i-podwykonawcy.md`.

### Specjalista
**Definicja:** osoba fizyczna prowadząca działalność gospodarczą lub współpracująca z Usługodawcą na podstawie umowy cywilnoprawnej, delegowana lub wskazana do świadczenia Usług na rzecz Usługobiorcy.
**Kiedy używać:** body leasing, outsourcing personelu IT.
**Pułapki:** deklaracja, że Specjalista „nie jest pracownikiem”, nie przesądza o braku stosunku pracy — rozstrzygają faktyczne warunki wykonywania pracy (art. 22 § 1 i 1¹ KP).
**Powiązane:** `baza-klauzul/04-przedmiot-umowy.md`, `baza-klauzul/13-non-solicitation.md`.

### Utwór
**Definicja:** każdy rezultat pracy Wykonawcy stanowiący utwór w rozumieniu ustawy z dnia 4 lutego 1994 r. o prawie autorskim i prawach pokrewnych, w tym kod źródłowy, dokumentacja techniczna, oprogramowanie, projekty graficzne.
**Kiedy używać:** umowy z przeniesieniem praw autorskich lub licencją.
**Pułapki:** „w tym kod źródłowy” nie przesądza, że każdy kod jest utworem — o tym decyduje art. 1 ust. 1 PrAut. Przy kodzie tworzonym z AI zob. test w `baza-klauzul/24-kod-z-ai.md`.
**Powiązane:** Rezultat; `baza-klauzul/08-prawa-autorskie-ip.md`, `baza-wiedzy/15-ochrona-utworu-test.md`.

### Wada
**Definicja:** niezgodność działania Oprogramowania ze Specyfikacją, przy czym Strony wyróżniają: Wadę Krytyczną (uniemożliwia korzystanie), Wadę Istotną (ogranicza funkcjonalność), Wadę Kosmetyczną (nie wpływa na działanie).
**Kiedy używać:** umowy wdrożeniowe, utrzymaniowe, SaaS z SLA.
**Pułapki:** definicja odsyła do Specyfikacji — bez niej kategorie wad są nieostre. Powiąż kategorie z czasem reakcji i naprawy.
**Powiązane:** `baza-klauzul/07-terminy-kamienie-milowe.md`.
