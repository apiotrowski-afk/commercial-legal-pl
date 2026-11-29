🇵🇱 PL | [🇬🇧 EN →](./README.en.md)

# Polish Commercial Legal

**Przykład, jak może wyglądać praca z Claude'em nad polskimi umowami.**
Może stanowić punkt wyjścia, jak powinny wyglądać praktyczne narzędzia AI dla prawników.

Powstał w naszej kancelarii (**Kancelaria Radców Prawnych Żurawska Piotrowski i Wspólnicy**, [ktzr.pl](https://ktzr.pl)), na bazie codziennej praktyki przy umowach B2B, IP i IT.

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![Prawo](https://img.shields.io/badge/Prawo-Polska-red)](https://github.com/apiotrowski-afk/commercial-legal-pl)
[![Status](https://img.shields.io/badge/Status-v0.8_(rozwojowa)-yellow)](https://github.com/apiotrowski-afk/commercial-legal-pl)
[![Claude Skill](https://img.shields.io/badge/Claude-Skill-orange)](https://claude.ai)

> ⚠️ **Zastrzeżenie:** Skill nie zastępuje porady prawnej, jest narzędziem operacyjnym wspomagającym pracę prawnika, a każda konkretna sprawa wymaga indywidualnej weryfikacji przez uprawnioną osobę.

## Po co to publikujemy

O AI w polskim Legaltech mówi się bardzo dużo, szczególnie na konferencjach i w postach w social mediach, ale realnych wdrożeń, które faktycznie pomagają w codziennej praktyce kancelarii, jest znacznie mniej.

Naszym zdaniem najlepsze narzędzia nie powstają z prezentacji konferencyjnych ani z konsultingowych PoC'ów, ale z codziennego użycia. Robimy coś dla siebie, używamy, poprawiamy w trakcie i — gdy zaczyna działać — dzielimy się z innymi.

Tu zaczęliśmy od konkretu, czyli od redakcji umów B2B, IP i IT, którą zapakowaliśmy w skilla Claude'a i pokazujemy publicznie — nie po to, żeby ogłosić *„produkcyjne narzędzie KTZR"*, tylko żeby pokazać jeden z możliwych sposobów podejścia do tematu, otwarty na krytykę, fork i dyskusję.

Może komuś:
- dać pomysł, jak zbudować własny skill dla innego obszaru prawa albo innej kancelarii
- posłużyć za punkt wyjścia do rozmowy *„jak powinno wyglądać claude-for-legal po polsku"*, bo na razie ekosystem Anthropic to przede wszystkim US/UK common law

Jeśli zechcesz w to wejść (issues, PR-y, komentarze, fork, własna wersja dla innej dziedziny), wszystko mile widziane.

## Co warto wiedzieć, zanim zaczniesz

Żeby uniknąć rozczarowań, kilka uczciwych zastrzeżeń:

- **Skill zawiera tylko część naszej bazy wiedzy i workflow.** Pełna wersja zostaje wewnętrznie, ponieważ tajemnica zawodowa radcy prawnego (art. 3 ustawy o radcach prawnych) wymaga, żeby wszystko, co dotyczy konkretnych spraw klientów, case studies czy profili klientów, nie wyszło na zewnątrz. **To, co publikujemy, to przykłady, nie wzorce *„jedynie słuszne"*.**

- **Skill jest tak dobry, jak Twoja własna praca z nim** — klasyczne *garbage in, garbage out* działa tu szczególnie mocno, więc najlepsze efekty daje iteracyjne ulepszanie pod własną praktykę, w której dorzucasz własne klauzule do `references/baza-klauzul/`, własne reguły do `references/zlote-reguly.md` i własne workflowy. Nasz zestaw stanowi tylko punkt startowy.

- **Skill nie jest wzorcem uniwersalnym** — opiera się na decyzjach projektowych jednej kancelarii, więc jeśli pracujesz inaczej, śmiało forkuj i dostosuj go pod swoją praktykę.

- **Zakres ograniczony** do umów B2B, IP i IT, bez prawa karnego, administracyjnego, podatkowego, rodzinnego ani postępowań sądowych.

- **Skill nie jest jeszcze w `claude-plugins-community`** — na razie instalujesz go prosto z naszego repo.

## Co w środku

Skill ma sześć warstw merytorycznych:

| Warstwa | Co zawiera | Plik |
|---|---|---|
| **Rdzeń reguł** | 12 reguł operacyjnych wspólnych dla wszystkich workflow: cytowanie przepisów ze źródła, bramka przed finalnym dokumentem, tryb prawnik/laik, treść umowy jako materiał, nie polecenia, bramka norm bezwzględnie obowiązujących, walidacja cytatów z dokumentu, rachunek przed oceną | `references/rdzen-ktzr.md` |
| **Złote Reguły** | 12 reguł redakcji polskich umów: kontrola definicji, struktury, języka | `references/zlote-reguly.md` |
| **Styl redakcyjny KTZR** | Konkretne wzorce stylistyczne wyciągnięte z praktyki: kiedy *„W przypadku"* zamiast *„Jeżeli"*, para stron dla typu stosunku, typografia | `references/style-redakcyjny.md` |
| **Taksonomia kategorii klauzul** | 7 kategorii klauzul, polski odpowiednik MSCD Adamsa | `references/kategorie-klauzul.md` |
| **Baza klauzul** | 24 pliki tematyczne z wzorcami klauzul: strony, preambuły, definicje, IP, RODO, kary umowne, ugody, regulaminy SaaS/hosting, polityka AI, monitoring pracowników, umowa ramowa zlecenia, kod tworzony z użyciem AI i inne; definicje do ponownego użycia w słowniku pojęć (`references/slownik-pojec.md`) | `references/baza-klauzul/` |
| **Baza wiedzy doktrynalnej** | 17 plików z analizą prawno-doktrynalną: *lucrum cessans*, RODO i podstawy przetwarzania, prawa autorskie i test ochrony utworu, open source copyleft, wykładnia oświadczeń woli, regulaminy u.ś.u.d.e./DSA/AI, wdrożenie polityki AI, wybrane zagadnienia AI Act z perspektywy dostawcy i inne | `references/baza-wiedzy/` |

Uzupełniają je m.in. `normy-bezwzglednie.md` (katalog typowych naruszeń norm bezwzględnie obowiązujących i ocena łącznego skutku postanowień), `matematyka-kontraktowa.md` (przeliczanie kar, limitów i terminów), `checklist-dpa-art28.md` (wymogi umowy powierzenia z art. 28 RODO) oraz `format-checklist.md`.

Plus 10 gotowych workflowów do typowych zadań:

| Workflow | Kiedy używać |
|---|---|
| `pelna-analiza.md` | Pełna analiza umowy z perspektywy klienta |
| `triage-szybki.md` | Szybka kategoryzacja GREEN / YELLOW / RED w 5–10 minut |
| `generator-umow.md` | Generowanie nowej umowy od zera |
| `popraw-fragment.md` | Doprecyzowanie konkretnej klauzuli |
| `audyt-ryzyk.md` | Identyfikacja ryzyk w umowie kontrahenta |
| `ocena-2-strony.md` | Analiza umowy oczami drugiej strony (devil's advocate) |
| `cold-start-klienta.md` | Onboarding nowego klienta, wywiad na ok. 10–15 minut |
| `weryfikacja-spojnosci-odeslan.md` | Sprawdzenie spójności odesłań § / ust. / pkt |
| `generator-regulaminu.md` | Regulamin usług elektronicznych (u.ś.u.d.e., DSA) — najpierw pytania diagnostyczne, potem treść |
| `konfiguracja-kancelarii.md` | Wywiad konfiguracyjny, który tworzy lokalny profil kancelarii `practice-profile.md` (profil jest przeznaczony do użytku lokalnego; wzorzec w `.gitignore` ma zapobiegać jego przypadkowemu dodaniu do repozytorium) |

## Testy i przykłady

- **[`examples/testowe-akta/`](./examples/testowe-akta/)** — 3 fikcyjne umowy (NDA, body leasing IT, SaaS z DPA) z listą ryzyk do wykrycia. Pozwalają wypróbować skill bez danych klientów.
- **[`examples/benchmark/`](./examples/benchmark/)** — benchmark na fikcyjnych umowach z celowo wprowadzonymi wadami: opis metody ([`METODA-v2.md`](./examples/benchmark/METODA-v2.md); `METODA-v3-propozycja.md` to dopiero propozycja), manifesty oczekiwanych ustaleń, kryteria, skrypty sędziowskie i wyniki pomiarów. Służy do oceny wyników i sprawdzania regresji. Same umowy testowe nie są publikowane w repozytorium.
- **[`prompt-standalone.md`](./prompt-standalone.md)** — skrócona wersja do wklejenia do czatu, bez instalowania skilla (bez bazy klauzul i bez MCP). Jakość wyniku zależy od modelu.

## Komplementarne narzędzie: legal-cite-pl

Skill działa najlepiej w parze z **[legal-cite-pl](https://github.com/apiotrowski-afk/legal-cite-pl)** — serwerem MCP, który pobiera treść cytowanego przepisu z oficjalnych źródeł (Sejm ELI / EUR-Lex) i informuje o nowelizacjach po dacie tekstu jednolitego. Narzędzie nie gwarantuje, że pobrane brzmienie jest właściwe dla danej sprawy — wersję i datę stanu prawnego trzeba sprawdzić.

Gdy podłączysz go w Claude (stdio lokalnie albo jako serwer zdalny), instrukcje skilla każą sprawdzać cytowane przepisy (k.c., RODO, pr. aut., u.ś.u.d.e. itd.) w źródle, a nie polegać na pamięci modelu. Pomaga to ograniczyć błędy w cytatach:

```
verify_article("art. 385¹ KC")   → tekst przepisu ze źródła (niedozwolone postanowienia umowne)
verify_article("art. 28 ust. 3 RODO")
```

Instalacja i szczegóły: **[github.com/apiotrowski-afk/legal-cite-pl](https://github.com/apiotrowski-afk/legal-cite-pl)**.

**Pozostałe z ekosystemu** (otwarte narzędzia LegalTech PL):
- **[krs-verify](https://github.com/apiotrowski-afk/krs-verify)** — weryfikacja danych podmiotów wpisanych do KRS. Przed finalnym dokumentem skill przewiduje sprawdzenie danych stron (`verify_entity()` albo ręcznie); dla stron spoza KRS, np. przedsiębiorców z CEIDG, potrzebne jest inne źródło.
- **[anon-legal-pl](https://github.com/apiotrowski-afk/anon-legal-pl)** — lokalna anonimizacja akt prawnych (PESEL/NIP, sygnatury) na bazie Presidio.
- **[kancelaria-dms](https://github.com/apiotrowski-afk/kancelaria-dms)** — DMS/CRM dla kancelarii (Google Workspace).
- **[okf-legal](https://github.com/apiotrowski-afk/okf-legal)** — profil prawniczy nad Open Knowledge Format (Google): jednostka pod-dokumentowa „racja kierunkowa", relacje typowane z kierunkiem, reguły anty-halucynacyjne. Struktura klauzul tego skilla (frontmatter, `risk_level`, `mandatory_for`) jest jednym z dwóch niezależnych systemów, z których profil został zdestylowany.

## Dla kogo

W praktyce skill najlepiej sprawdza się dla:

- **radców prawnych i adwokatów** obsługujących umowy B2B, IP i IT
- **in-house counsel** w firmach IT, startupach, działach prawnych
- **prawników korzystających z Claude'a** w codziennej pracy nad umowami
- **autorów innych skilli legal** — jako referencyjny przykład struktury

Studenci prawa też skorzystają, ale to nie zastąpi podręcznika; narzędzie jest do pracy nad konkretnymi klauzulami.

## Quick start

### Wymagania

Jedno z:
- Konto [Claude.ai](https://claude.ai/) w planie z obsługą skilli — do użycia w Claude.ai
- [Claude Code](https://www.anthropic.com/claude-code) — do użycia lokalnie
- Integracja przez API Anthropic — skill trzeba wtedy udostępnić zgodnie z dokumentacją Agent Skills

### Instalacja

**Opcja 0 — CLI (najszybciej)**

```bash
npx skills add apiotrowski-afk/commercial-legal-pl
```

Instaluje wprost z repo przez narzędzie `skills`; obsługiwane środowiska opisuje jego dokumentacja.

**Opcja 1 — Claude.ai (web)**

```bash
git clone https://github.com/apiotrowski-afk/commercial-legal-pl.git
```

Następnie dodaj skill w ustawieniach Claude.ai (sekcja Skills). Aktualną ścieżkę i wymagany format paczki podaje dokumentacja Anthropic.

**Opcja 2 — Claude Code (CLI)**

```bash
git clone https://github.com/apiotrowski-afk/commercial-legal-pl.git \
  ~/.claude/skills/commercial-legal-pl
```

Claude Code wykryje skill w nowej sesji i może go użyć, gdy zadanie dotyczy umów.

**Opcja 3 — Manualne wskazanie**

Sklonuj repo do dowolnego katalogu i w sesji Claude'a wskaż ścieżkę do `SKILL.md` jako kontekst startowy.

**Opcja 4 — Bez instalacji**

Skopiuj treść [`prompt-standalone.md`](./prompt-standalone.md) do rozmowy z modelem, który przyjmuje długie instrukcje. To wersja okrojona, bez bazy klauzul i bez weryfikacji przepisów przez MCP; jakość wyniku zależy od modelu.

### Pierwsze użycie

Trzy typowe scenariusze startowe:

**Analiza umowy od kontrahenta:**
> *„Klient dostał umowę od kontrahenta. Pomóż mi ją przeanalizować i zidentyfikować ryzyka."*

Przewidziany workflow: `workflows/pelna-analiza.md` albo — przy bardziej standardowej umowie — `workflows/triage-szybki.md`.

**Generowanie nowej umowy:**
> *„Potrzebuję wygenerować NDA dla startupu (strony, czas, kary umowne 50 000 zł)."*

Przewidziany workflow: `workflows/generator-umow.md` + odpowiednie pliki z `baza-klauzul/`.

**Doprecyzowanie klauzuli:**
> *„Mam taką klauzulę odpowiedzialności. Co można poprawić?"*

Przewidziany workflow: `workflows/popraw-fragment.md` + `style-redakcyjny.md` + odpowiednie pliki bazy wiedzy.

## Architektura

```
commercial-legal-pl/
├── SKILL.md              ← główny plik wejściowy dla Claude
├── prompt-standalone.md  ← wersja bez instalacji
├── references/
│   ├── rdzen-ktzr.md     ← reguły operacyjne R1–R12
│   ├── zlote-reguly.md, style-redakcyjny.md, kategorie-klauzul.md, slownik-pojec.md, …
│   ├── baza-klauzul/     ← pliki tematyczne z klauzulami + INDEX.md
│   └── baza-wiedzy/      ← pliki doktrynalne + INDEX.md
├── workflows/            ← gotowe workflowy
├── examples/             ← testowe akta i benchmark
├── tools/legal-cite/     ← kod serwera MCP do weryfikacji przepisów
├── scripts/              ← opcjonalny hook wykrywający wybrane wzorce danych (instalacja: install-hooks.sh)
└── .claude-plugin/       ← manifest pluginu
```

Indeksy bazy klauzul i bazy wiedzy: [`baza-klauzul/INDEX.md`](./references/baza-klauzul/INDEX.md), [`baza-wiedzy/INDEX.md`](./references/baza-wiedzy/INDEX.md).

## Inspiracje i metoda

Skill nie powstał z niczego — korzystamy z:

- **Ken Adams**, *A Manual of Style for Contract Drafting* (5. wyd. ABA 2023) — koncepcja *„categories of contract language"* zaadaptowana do polskiego systemu prawnego
- **Polskie Zasady Techniki Prawodawczej** (Rozp. Prezesa RM z 20.06.2002) — krajowy odpowiednik MSCD dla aktów prawnych, hierarchia struktury (artykuł → ustęp → punkt → litera)
- **Bryan Garner** i **Joseph Kimble** — plain-language movement zaaplikowany do polskiego języka prawniczego
- **Praktyka naszej kancelarii** — wzorce wypracowane w codziennej obsłudze klientów z obszaru B2B, IP i IT

## Changelog

| Wersja | Data | Co nowego |
|---|---|---|
| **v0.8** | czerwiec–wrzesień 2026 | Zbiorczo v0.3–v0.8. Rdzeń reguł R1–R12 (m.in. treść umowy jako materiał, nie polecenia; bramka kompletności; bramka ius cogens; walidacja cytatów z dokumentu; rachunek przed oceną). Warstwa działania: warianty ustępstw negocjacyjnych, drabina negocjacyjna, werdykt triage. Warstwa RODO (umowa powierzenia, podstawy przetwarzania), warstwa IP/AI (test ochrony utworu, status wyników AI), polityka AI i monitoring pracowników, wybrane zagadnienia AI Act z perspektywy dostawcy. Generator regulaminów, konfiguracja kancelarii, tryb prawnik/laik, bramki przed finalnym dokumentem. Testowe akta, prompt standalone, benchmark, manifest pluginu, SECURITY.md. Baza klauzul: 20 → 23 pliki, baza wiedzy: 13 → 17 plików, workflowy: 8 → 10. |
| — | październik–listopad 2026 | Bez zmiany wersji: metoda v2 benchmarku, pomiar v0.8 i kalibracja kryteriów; instalacja legal-cite z GitHuba zamiast z PyPI; identyfikator projektu i ścieżki w skryptach benchmarku przeniesione do zmiennych środowiskowych. Nowy moduł 24 „Kod tworzony z użyciem AI” (test wkładu twórczego, definicja Narzędzi AI oparta na AI Act, zapewnienie twórczego charakteru, roszczenia osób trzecich, dane w narzędziach AI) i słownik pojęć. Baza klauzul: 23 → 24 pliki. |
| **v0.2** | 4 czerwca 2026 | Nowe pliki bazy wiedzy: wykładnia oświadczeń woli (SN 2024–2025), regulaminy u.ś.u.d.e./DSA/AI. Nowe klauzule: gwarancja czystości IP, zapewnienia dotyczące kodu tworzonego z użyciem AI, SLA, exit plan IT, zakaz konkurencji IT z okresowym oświadczeniem o jego przestrzeganiu, regulamin hosting/SaaS/domeny/AI. Baza klauzul: 19 → 20 plików, baza wiedzy: 11 → 13 plików. |
| **v0.1** | 31 maja 2026 | Pierwsze publiczne wydanie — Złote Reguły, baza klauzul (19 plików), baza wiedzy (11 plików), 8 workflowów. |

## Co dalej

Kolejne moduły publikujemy w miarę gotowości; celem (niewiążącym) jest mniej więcej jeden tygodniowo. Najbliższe w kolejce (kolejność może się zmienić):

- prawa do kodu w aplikacjach budowanych z AI, dalsza część: modele licencjonowania i tajemnica przedsiębiorstwa (test wkładu twórczego, zapewnienia i roszczenia osób trzecich są już w module 24)
- spójność pakietu dokumentów: czy polityka prywatności, umowa powierzenia, rejestr systemów AI i umowy klienta sobie nie przeczą
- poprawki jako śledzone zmiany w pliku Word
- test obejścia — rozszerzenie obecnej oceny oczami drugiej strony: kontrahent, który już podpisał umowę i szuka luki przy jej wykonaniu, oraz atak na regulamin stosowany wobec wielu klientów
- rozbudowa istniejących wzorców umowy ramowej i utrzymania do kompletnego pakietu IT/AI (umowa ramowa, warunki usług, wzór zamówienia, SLA)

Dłuższa perspektywa: zgłoszenie do `claude-plugins-community`, rozszerzenie bazy klauzul (sektor finansowy, e-commerce), szablon adaptowalny do innych jurysdykcji civil law.

Pominięte (świadomie, na razie):
- prawo karne, administracyjne, podatkowe, rodzinne — to inne obszary praktyki
- postępowania sądowe — skill jest zaprojektowany pod redakcję i analizę umów, nie litigation support

## Jak współtworzyć

Wkład każdej osoby jest dla nas wartościowy, niezależnie od formy:

- **Zauważyłeś brak lub błąd?** Otwórz issue. Szczególnie cenne są konkretne klauzule, nowsze orzeczenia, błędne odesłania.
- **Masz pomysł na nowy workflow albo całą warstwę?** PR mile widziany.
- **Po prostu chcesz zapytać czy podyskutować?** GitHub Discussions albo bezpośredni kontakt.

Każdy PR przed merge'em sprawdzamy ręcznie, przede wszystkim pod kątem braku poufnych danych. Opcjonalny hook (`scripts/pre-commit-sanitizer.py`, instalacja: [`scripts/install-hooks.sh`](./scripts/install-hooks.sh)) wykrywa lokalnie wybrane wzorce danych, ale nie zastępuje przeglądu treści. Zasady wkładu: [CONTRIBUTING.md](./CONTRIBUTING.md); zgłoszenia bezpieczeństwa i poufności: [SECURITY.md](./SECURITY.md). Plus dobrze, jeśli styl trzyma się [Złotych Reguł](./references/zlote-reguly.md) i [Stylu redakcyjnego](./references/style-redakcyjny.md), choć jeśli proponujesz coś zupełnie innego, otwarci jesteśmy na dyskusję.

## Licencja

**Apache License 2.0** (zobacz [LICENSE](./LICENSE)).

Możesz używać swobodnie, komercyjnie i niekomercyjnie. Zachowaj notę o licencji w plikach, które wykorzystujesz lub modyfikujesz.

## Autor i utrzymanie

**Adam Piotrowski** — radca prawny, specjalizacja LegalTech, AI i prawo umów IT.

Kancelaria Radców Prawnych **Żurawska Piotrowski i Wspólnicy** ([ktzr.pl](https://ktzr.pl))

GitHub: [@apiotrowski-afk](https://github.com/apiotrowski-afk)

## Zastrzeżenie zawodowe

Skill **nie stanowi porady prawnej**. Jest narzędziem operacyjnym wspomagającym pracę uprawnionego prawnika (radcy prawnego, adwokata lub doradcy podatkowego), odpowiednio do zakresu konkretnego zlecenia.

Każda sprawa wymaga indywidualnej analizy przez uprawnioną osobę. Kancelaria KTZR oraz Adam Piotrowski nie ponoszą odpowiedzialności za jakiekolwiek skutki użycia skilla bez stosownej weryfikacji prawniczej.

---

🇵🇱 PL | [🇬🇧 EN →](./README.en.md)
