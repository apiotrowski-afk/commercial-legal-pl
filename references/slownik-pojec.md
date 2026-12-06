# Słownik pojęć umownych

Wspólna baza definicji dla generatora umów, audytu i kontroli spójności. Hasła są ułożone alfabetycznie; każde zawiera definicję wzorcową, zakres użycia, pułapki i powiązania; wybrane hasła zawierają także warianty. Słownik rośnie razem z modułami bazy klauzul — każdy nowy moduł dopisuje swoje hasła.

Przykłady definicji z konkretnych typów umów zostają w `baza-klauzul/03-definicje.md`; tu jest wersja do ponownego użycia.

## Zasady stosowania

1. **Generator** (`workflows/generator-umow.md`) bierze definicje ze słownika, a nie tworzy własnych. Jeżeli hasła brakuje — powiedz to i zaproponuj brzmienie do akceptacji użytkownika.
2. **Jedno pojęcie, jedno znaczenie.** Pojęcie pisane wielką literą ma definicję i jest używane w tym samym znaczeniu w całej umowie i jej załącznikach. Sprawdza to `workflows/weryfikacja-spojnosci-odeslan.md`.
3. **Audyt definicji umownych.** Definicja w umowie może brzmieć inaczej niż w słowniku; sama różnica brzmienia nie jest uchybieniem. Przy pojęciu, które ma hasło w słowniku, sprawdź, czy definicja nie zawiera błędów opisanych w punkcie „Pułapki”. Uwagę zgłoś, gdy definicja jest niejasna, sprzeczna z innymi postanowieniami umowy albo stwarza istotne ryzyko dla reprezentowanej strony. W uwadze przytocz definicję z umowy i wskaż hasło słownika. Brak hasła w słowniku nie jest powodem do zgłoszenia uwagi.
4. **Audyt definicji odsyłających do ustawy** („w rozumieniu art. …”). Sprawdź, czy umowa zawęża lub rozszerza pojęcie ustawowe albo dodaje do niego warunki. Przytocz brzmienie z umowy i brzmienie przepisu sprawdzone w `legal-cite` (R1). Odróżnij niezgodne odtworzenie pojęcia ustawowego od wyraźnego określenia zakresu zastosowania w umowie (np. „Utwory” oznaczają tylko utwory wykonane w ramach danego Zamówienia). Rozbieżność zgłoś, jeżeli powoduje niejasność, kolizję z ustawą albo istotne ryzyko dla reprezentowanej strony, i wskaż jej skutek. Jednoznacznego i dopuszczalnego zawężenia zakresu umownego nie oceniaj jako uchybienia.
5. **„W szczególności” i „w tym”** oznaczają wyliczenie przykładowe. Pola eksploatacji wymień wyraźnie (art. 41 ust. 2 PrAut); tych zwrotów możesz używać do podania przykładów w obrębie oznaczonego pola, ale nie zastępują one wskazania dodatkowych pól.
6. **Odesłanie do ustawy** podawaj z nazwą aktu i jednostką redakcyjną; brzmienie przepisu sprawdź w `legal-cite` przed użyciem (reguła R1 w `rdzen-ktzr.md`).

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

### Odbiór
**Definicja:** przyjęcie przez Zamawiającego Rezultatu albo jego części na zasadach określonych w Umowie, potwierdzone w Protokole Odbioru albo następujące wskutek upływu terminu, jeżeli Umowa wyraźnie przewiduje taki skutek.
**Warianty:** zamawiający — Odbiór wymaga zgodności ze Specyfikacją, a Wady Kosmetyczne go nie wstrzymują (wymaga zdefiniowania kategorii wad, zob. Wada); wykonawca — „Brak zgłoszenia niezgodności uprawniających zgodnie z Umową do odmowy Odbioru w terminie [_] Dni Roboczych od udostępnienia Rezultatu albo jego części objętej odbiorem, wraz z materiałami niezbędnymi do przeprowadzenia testów odbiorczych, oznacza Odbiór. Odbiór w tym trybie nie wyłącza roszczeń dotyczących wad, których nie można było wykryć podczas prawidłowo przeprowadzonych testów odbiorczych.”
**Kiedy używać:** gdy Umowa przewiduje weryfikację i przyjęcie wyników prac (umowy o dzieło, wdrożeniowe, o wytworzenie oprogramowania).
**Pułapki:** utożsamienie Odbioru wyłącznie z podpisaniem protokołu, bez określenia przesłanek odbioru i odmowy, rodzi spór o obowiązek podpisania i skutki jego braku. Przy odbiorach częściowych i końcowym wskaż, z którym zdarzeniem związane są płatności i przejście praw.
**Powiązane:** Protokół Odbioru, Specyfikacja, Rezultat, Jednostka Rezultatu, Wada; `baza-klauzul/07-terminy-kamienie-milowe.md`.

### Protokół Odbioru
**Definicja:** dokument utrwalający wynik procedury odbioru, w szczególności dokonanie Odbioru albo odmowę Odbioru, wraz ze wskazaniem stwierdzonych niezgodności ze Specyfikacją i ich kategorii określonych w Umowie.
**Warianty:** wykonawca — ten sam co przy haśle Odbiór: „Brak zgłoszenia niezgodności uprawniających zgodnie z Umową do odmowy Odbioru w terminie [_] Dni Roboczych od udostępnienia Rezultatu albo jego części objętej odbiorem, wraz z materiałami niezbędnymi do przeprowadzenia testów odbiorczych, oznacza Odbiór. Odbiór w tym trybie nie wyłącza roszczeń dotyczących wad, których nie można było wykryć podczas prawidłowo przeprowadzonych testów odbiorczych.”
**Kiedy używać:** gdy wynik procedury odbioru ma być dokumentowany.
**Pułapki:** odmowa Odbioru bez wskazania niezgodności blokuje wykonawcę — wymagaj ich wskazania i kategorii. Ustal formę protokołu; e-mail może spełniać formę dokumentową, nie zastępuje jednak formy wymaganej dla zawartych w nim odrębnych czynności, np. przeniesienia autorskich praw majątkowych.
**Powiązane:** Odbiór, Specyfikacja, Dzień Roboczy.

### Rezultat
**Definicja:** wszelkie wyniki prac Wykonawcy wytworzone na podstawie Umowy, w szczególności kod źródłowy i wynikowy, dokumentacja, testy i konfiguracja, w każdej wersji przekazanej Zamawiającemu.
**Kiedy używać:** umowy o wytworzenie oprogramowania lub innych rezultatów pracy twórczej.
**Pułapki:** Rezultat to pojęcie szersze niż Utwór — część rezultatów może nie być utworem (zob. `baza-wiedzy/15-ochrona-utworu-test.md`). Klauzula przenosząca prawa „do Rezultatu” obejmuje tylko te części, które są utworami.
**Powiązane:** Utwór, Jednostka Rezultatu; `baza-klauzul/08-prawa-autorskie-ip.md`, `baza-klauzul/24-kod-z-ai.md`.

### Siła Wyższa
**Definicja:** zdarzenie zewnętrzne, niemożliwe do przewidzenia, którego skutkom nie można zapobiec mimo zachowania należytej staranności, takie jak wojna, klęski żywiołowe, strajki o zasięgu ogólnokrajowym, akty władzy państwowej, które uniemożliwia jednej ze Stron wykonanie jej zobowiązań.
**Kiedy używać:** każda umowa o świadczenia ciągłe lub z odległym terminem.
**Pułapki:** Kodeks cywilny posługuje się pojęciem siły wyższej, ale go nie definiuje — definicja umowna doprecyzowuje zakres pojęcia na potrzeby umowy i ogranicza ryzyko sporów. Określ też skutki: obowiązek zawiadomienia, zawieszenie terminów, prawo rozwiązania umowy, jeżeli przeszkoda trwa dłużej niż uzgodniony okres.
**Powiązane:** `baza-wiedzy/06-sila-wyzsza-i-podwykonawcy.md`.

### Specjalista
**Definicja:** osoba fizyczna prowadząca działalność gospodarczą lub współpracująca z Usługodawcą na podstawie umowy cywilnoprawnej, delegowana lub wskazana do świadczenia Usług na rzecz Usługobiorcy.
**Kiedy używać:** body leasing, outsourcing personelu IT.
**Pułapki:** deklaracja, że Specjalista „nie jest pracownikiem”, nie przesądza o braku stosunku pracy — rozstrzygają faktyczne warunki wykonywania pracy (art. 22 § 1 i 1¹ KP).
**Powiązane:** `baza-klauzul/04-przedmiot-umowy.md`, `baza-klauzul/13-non-solicitation.md`.

### Specyfikacja
**Definicja:** dokument stanowiący Załącznik nr [_] do Umowy, określający wymagania funkcjonalne, techniczne i jakościowe Rezultatu [oraz harmonogram prac].
**Warianty:** brak odrębnego wariantu stron; zakres dostosuj do przedmiotu Umowy.
**Kiedy używać:** gdy wymagania służą ustaleniu zakresu świadczenia i kryteriów odbioru.
**Pułapki:** przywołanie Specyfikacji bez jej załączenia lub jednoznacznego oznaczenia uzgodnionej wersji utrudnia ustalenie zakresu świadczenia i kryteriów odbioru, a gdy nie wynikają one również z innych postanowień — może uniemożliwić dostateczne oznaczenie przedmiotu zobowiązania. Ustal procedurę zmian (wniosek, wycena, akceptacja) i hierarchię dokumentów przy sprzeczności z Umową.
**Powiązane:** Rezultat, System, Odbiór; `baza-klauzul/04-przedmiot-umowy.md`.

### System
**Definicja:** oprogramowanie [krótki opis przeznaczenia], wykonane [i wdrożone] przez Wykonawcę na podstawie Umowy zgodnie ze Specyfikacją, wraz z dokumentacją.
**Warianty:** brak odrębnego wariantu stron; zakres dostosuj do przedmiotu Umowy.
**Kiedy używać:** gdy potrzebna jest nazwa konkretnego oprogramowania objętego pracami.
**Pułapki:** nie mieszaj nazw (System, Oprogramowanie, Aplikacja) dla tego samego przedmiotu. Ustal, czy System wraz z dokumentacją wyczerpuje zakres Rezultatu, czy stanowi tylko jego część. Rozróżnij elementy wytworzone w ramach Umowy, komponenty istniejące wcześniej oraz komponenty osób trzecich i określ właściwe dla nich zasady przeniesienia praw lub licencjonowania (`baza-klauzul/24-kod-z-ai.md` § E).
**Powiązane:** Rezultat, Specyfikacja; `baza-klauzul/08-prawa-autorskie-ip.md`.

### Utwór
**Definicja:** każdy rezultat pracy Wykonawcy stanowiący utwór w rozumieniu ustawy z dnia 4 lutego 1994 r. o prawie autorskim i prawach pokrewnych, w tym kod źródłowy, dokumentacja techniczna, oprogramowanie, projekty graficzne.
**Kiedy używać:** umowy z przeniesieniem praw autorskich lub licencją.
**Pułapki:** „w tym kod źródłowy” nie przesądza, że każdy kod jest utworem — o tym decyduje art. 1 ust. 1 PrAut. Przy kodzie tworzonym z AI zob. test w `baza-klauzul/24-kod-z-ai.md`.
**Powiązane:** Rezultat; `baza-klauzul/08-prawa-autorskie-ip.md`, `baza-wiedzy/15-ochrona-utworu-test.md`.

### Wada
**Definicja:** niezgodność Systemu ze Specyfikacją, dotycząca jego działania lub wyglądu, przy czym Strony wyróżniają: Wadę Krytyczną (uniemożliwia korzystanie), Wadę Istotną (ogranicza funkcjonalność), Wadę Kosmetyczną (nie wpływa na działanie).
**Kiedy używać:** umowy wdrożeniowe, utrzymaniowe, SaaS z SLA.
**Pułapki:** definicja odsyła do Specyfikacji — bez niej kategorie wad są nieostre. Powiąż kategorie z czasem reakcji i naprawy. To klasyfikacja wad technicznych; wady prawne, kwestie bezpieczeństwa i dokumentacji wymagają odrębnego uregulowania, jeżeli nie mieszczą się w tej definicji.
**Powiązane:** `baza-klauzul/07-terminy-kamienie-milowe.md`.
