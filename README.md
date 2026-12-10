# Agresja to wina gier? Na czym komentujący opierają swoje zdanie

**Zespół:** Albert Leśniak (prowadzący), mikro-badanie pokazowe na zajęcia 10.12.2026
**Zajęcia:** Nowa humanistyka, kulturoznawstwo, studia magisterskie
**Strona projektu:** nie publikujemy (repozytorium prywatne, przykład na zajęcia)

> [!NOTE]
> **Na laboratorium:** instrukcje krok po kroku są w [podręczniku laboratorium](docs/podrecznik/README.md).
> Prezentacja z zajęć: [„Lalka” 1887–2026: projekt od podstaw](https://claude.ai/artifact/ThG9USc6EBTba2iqBGSgz8).
> Zgłoszenia projektów: [Issues w repozytorium szablonu](https://github.com/alblesniak/szablon-projektu/issues).

---

## Karta projektu

Wypełniajcie kartę na bieżąco. Pola 1–4 przygotowujecie na start, resztę uzupełniacie w trakcie pracy.

### 1. Zjawisko i pytanie badawcze
*O co pytam?*

**Pytanie główne:** na czym komentujący pod filmem popularnonaukowym „Agresja to wina gier?” (kanał Uwaga! Naukowy Bełkot) opierają swoje zdanie o związku gier z agresją: na badaniach, na własnym doświadczeniu czy na autorytecie autora filmu?

**Pytania pomocnicze:**
- Czy komentujący, którzy powołują się na własne doświadczenie („gram od dziecka…”), zajmują inne stanowisko niż ci, którzy powołują się na badania?
- Kogo komentujący obwiniają za agresję, jeśli nie gry (rodziców, media, polityków)?

### 2. Pojęcie lub teoria
*Co oświetli wynik?*

**Wiedza ekspercka a wiedza z doświadczenia:** kto i na jakiej podstawie ma prawo wypowiadać się o nauce. Komentarze pod filmem popularnonaukowym pokazują, jak odbiorcy przyjmują, przekładają albo odrzucają przekaz naukowy.

**Panika moralna** (Stanley Cohen): pomocniczo, bo spór o gry powtarza dawne spory o komiksy, rock i telewizję.

### 3. Źródło tekstów
*Skąd, ile i czy wolno pobrać?*

Jak pobrać: [przepisy](docs/przepisy/README.md) (plik, API, YouTube, scraping).

| Źródło | Co z niego bierzemy | Ile tekstów | Regulamin / prawo sprawdzone? |
|---|---|---|---|
| YouTube, film [„Agresja to wina gier?”](https://www.youtube.com/watch?v=qgzB7Pkx0kg) (Uwaga! Naukowy Bełkot, 19.10.2026) | wszystkie komentarze i odpowiedzi pod filmem | 1270 komentarzy: 869 głównych i 401 odpowiedzi (stan 9.12.2026) | tak: YouTube Data API v3, [zasady dla deweloperów](https://developers.google.com/youtube/terms/developer-policies); dane usuwamy albo pobieramy od nowa po 30 dniach; karta źródła: [prompts/karta_zrodla_v1.md](prompts/karta_zrodla_v1.md) |

### 4. Jednostka analizy
*Cały tekst czy fragment?*

Komentarz: komentarz główny albo odpowiedź pod komentarzem (kolumna `typ`). Odpowiedzi zostawiamy, bo pod tym filmem toczą się w nich spory.

### 5. Karta kodowa
*Pola, kategorie, definicje.*

| Pole | Wartości | Definicja |
|---|---|---|
| `temat` | gry_i_agresja / film_i_autor / polityka / inne | o czym jest komentarz |
| `stanowisko` | odrzuca / niuansuje / popiera / brak | stosunek do tezy „brutalne gry powodują agresję” (według intencji, nie dosłownego sensu) |
| `podstawa` | badania / wlasne_doswiadczenie / obserwacja_innych / analogia_historyczna / autorytet / brak | główne uzasadnienie stanowiska |
| `ironia` | tak / nie | dosłowny sens jest odwrotny do intencji |
| `winny` | rodzice / politycy / media_spolecznosciowe / szkola_panstwo / inne / brak | kogo komentarz obwinia zamiast gier |
| `evidence_quote` | dosłowny cytat | fragment, na którym model oparł decyzję |

Szkic z czytania 100 losowych komentarzy (#2): [notatki z czytania](notatki/01_czytanie_probki.md); całość notatek badawczych w [`notatki/`](notatki/).

### 6. Walidacja
*Ile tekstów sprawdzę ręcznie?*

Na zajęciach: wszyscy kodują ręcznie te same 10 komentarzy, liczymy zgodność między osobami i z modelem. Potem: losowa próba 50 komentarzy kodowana ręcznie bez patrzenia na wynik modelu; procent zgodności i kappa Cohena.

### 7. Wizualizacja
*Jaki wykres odpowie na pytanie?*

Wykres słupkowy: podstawa wiedzy (badania / doświadczenie / autorytet / brak) w podziale na stanowisko, z liczebnością (n).

### 8. Analiza i porównania
*Z czym porównam? Co policzę zwykłym liczeniem słów?*

Komentarze główne a odpowiedzi; komentarze z pierwszych dni po premierze a późniejsze; liczba polubień według podstawy wiedzy.

### 9. Etyka i prawo
*Dane osobowe, prawa autorskie, wybór modelu.*

Nicków nie zapisujemy: zamiast nich jest `user_id` (identyfikator kanału autora z API). Repozytorium jest prywatne, bo zawiera pełne teksty komentarzy; na zewnątrz pokazujemy tylko dane zbiorcze i krótkie cytaty bez nicków. Dane z YouTube API usuwamy albo pobieramy od nowa po 30 dniach. Do modelu językowego wysyłamy tylko tekst komentarza, bez `user_id`.

### 10. Czego ten projekt nie powie?

Komentujący pod jednym filmem jednego kanału popularnonaukowego to nie są „gracze” ani „Polacy”: to widzowie tego kanału, którzy zdecydowali się napisać komentarz. Komentarzy usuniętych i ukrytych przez YouTube nie widzimy.

---

## Dziennik decyzji

Zapisujcie tu każdą decyzję, która wpływa na wynik: definicję sceny, sposób łączenia imion postaci, wersję modelu, datę pobrania danych.

| Data | Decyzja | Dlaczego |
|---|---|---|
| 2026-12-09 | Film: „Agresja to wina gier?” (Uwaga! Naukowy Bełkot) | spośród filmów o grach i agresji ma najdłuższe komentarze (mediana 22 słowa w próbie 100) i najwięcej dyskusji w odpowiedziach |
| 2026-12-09 | Pobieramy wszystkie komentarze główne i wszystkie odpowiedzi | spory toczą się w odpowiedziach (282 odpowiedzi pod 100 komentarzami w próbie) |
| 2026-12-09 | Zamiast pseudonimów kolumna `user_id` (authorChannelId), bez nicków | prostszy kod, a `user_id` pozwala liczyć powracających autorów; repozytorium prywatne |
| 2026-12-09 | Pobrano całość: 1270 komentarzy (869 głównych, 401 odpowiedzi), 983 autorów, `data/processed/komentarze.csv` | zgadza się z licznikiem YouTube; dane usunąć albo pobrać od nowa do 2027-01-08 (30 dni) |
| 2026-12-10 | Do czytania: 100 losowych komentarzy ze wszystkich (`random_state=42`), nie 100 najnowszych | próbka z etapu 1 zawierała tylko najnowsze komentarze główne |
| 2026-12-10 | Kategorie z czytania: temat, stanowisko, podstawa, ironia, winny | tylko 58/100 komentarzy dotyczy gier; ironia w 32/100; stanowisko prawie zawsze „odrzuca”, więc ciekawsza jest podstawa |
| 2026-12-10 | Akcent pytania badawczego: nie „czy się zgadzają”, tylko „czym uzasadniają” | 45 z 56 komentarzy ze stanowiskiem odrzuca tezę; badania przywołane tylko 4 razy, choć film jest o badaniach (#2) |
| 2026-12-10 | Model `gpt-6-luna`, `temperature=0` i `reasoning_effort="none"` | wybrany z listy modeli dostępnych dla klucza; według dokumentacji OpenAI najtańszy do prostych zadań na dużej liczbie tekstów (0,1 USD za 1 mln tokenów wejścia); bez `reasoning_effort="none"` model odrzuca `temperature=0` |
| 2026-12-10 | Do kodowania całości: `prompts/karta_kodowa_v3.md` | test na 100 komentarzach, zgodność z kodami ręcznymi: temat 83%, stanowisko 78%, podstawa 77%, ironia 89%, winny 87%; v2 wypadła gorzej (zawężona ironia); w v3 tylko 1 cytat na 100 niezgodny z tekstem |
| 2026-12-10 | Wynik modelu traktujemy jako zmienny | dwa przebiegi tego samego promptu przy `temperature=0` dały różne stanowisko w 9 na 100 komentarzy; różnica kilku punktów między wersjami promptu to szum |
| 2026-12-10 | Kategoria „popiera” wymaga ręcznego sprawdzenia | model w v3 nie przypisał jej ani razu (ręcznie: 2 na 100), daje zamiast niej „niuansuje” |

---

## Jak powstał ten projekt

Projekt pokazowy: Claude (asystent AI) wykonał go tak, jak zrobiłby to student, a prowadzący dawał zadania, pytał i rozstrzygał. Cała rozmowa jest w Issues; wpisy Claude'a kończą się podpisem „— Claude”. Błędy i poprawki są prawdziwe.

| Etap | Issue | Problemy po drodze | Wynik |
|---|---|---|---|
| 1. Pobranie komentarzy z API YouTube | #1 | #4 zerwane połączenie | `data/processed/komentarze.csv` (1270) |
| 2. Czytanie próbki bez AI | #2 | | [`notatki/01_czytanie_probki.md`](notatki/01_czytanie_probki.md), pole 5 |
| 3. Prompt systemowy i test na próbce | #3 | #5 czat Copilota, #6 `temperature` | [`prompts/karta_kodowa_v3.md`](prompts/karta_kodowa_v3.md), [`notatki/02_test_promptu.md`](notatki/02_test_promptu.md) |
| 4. Kodowanie całości, analiza, wykresy | (w toku) | | |
| 5. Przeglądarka komentarzy na GitHub Pages | | | |

Zrzuty ekranu użyte w Issues: `docs/kuchnia/`.

---

## Struktura repozytorium

```
README.md               karta projektu i dziennik decyzji (ten plik)
AGENTS.md               zasady pracy asystentów AI (Copilot, Codex, Claude); CLAUDE.md odsyła tutaj
notebooks/
  00_start.ipynb        test środowiska: biblioteki i klucz API
  01_pobranie.ipynb     pobranie tekstów i metadanych
  02_przetwarzanie      (dodacie sami) sieć, role, kodowanie przez LLM
  03_wizualizacja       (dodacie sami) wykresy i grafy
data/
  raw/                  surowe dane: NIE trafiają do repozytorium (.gitignore)
  processed/            tabele po pseudonimizacji i wyniki: publikujemy
prompts/                prompty, karta kodowa i karty źródeł w wersjach
docs/index.html         strona projektu (GitHub Pages)
docs/podrecznik/        podręcznik laboratorium: ćwiczenia krok po kroku
docs/przepisy/          przepisy na pobieranie danych: plik, API, YouTube, scraping
.github/skills/         polecenia /zrodlo, /pobierz, /koduj, /wykres, /wyjasnij (pliki SKILL.md)
.devcontainer/          przepis na środowisko Codespaces
requirements.txt        lista bibliotek Pythona
```

---

## Jak pracować

1. **Start:** zielony przycisk **Code** → zakładka **Codespaces** → **Create codespace on main**. Pierwsze uruchomienie trwa kilka minut, bo instalują się biblioteki.
2. **Powrót do pracy:** wchodzisz na [github.com/codespaces](https://github.com/codespaces) i otwierasz istniejący codespace. Nie zakładaj nowego za każdym razem.
3. **Zapis pracy:** ikona **Kontrola źródła** (*Source Control*) po lewej → opis zmiany → **Zatwierdź** (*Commit*) → **Synchronizuj zmiany** (*Sync Changes*). Zrzuty ekranu krok po kroku: [ćwiczenie 5](docs/podrecznik/05_commit_i_sync.md). Codespace to biurko, repozytorium to teczka: co nie zostało zapisane commitem i zsynchronizowane, nie istnieje w repozytorium.
4. **Praca w zespole:** przed pracą zrób **Sync**, żeby pobrać zmiany innych. Jeden plik edytuje naraz jedna osoba.
5. **Koniec pracy:** zatrzymaj codespace (lista na github.com/codespaces → **Stop codespace**). Sam zatrzyma się po 30 minutach bezczynności.

### Klucz API

Klucza nigdy nie wpisujemy do kodu ani do notatnika. Przy tworzeniu codespace GitHub może zapytać o sekrety `OPENAI_API_KEY` (model językowy) i `YOUTUBE_API_KEY` (tylko projekty z YouTube, [jak go założyć](docs/przepisy/02_youtube.md)). Można go też dodać później: **Settings → Secrets and variables → Codespaces → New repository secret**. Po dodaniu sekretu codespace trzeba uruchomić ponownie.

### Strona projektu

**Settings → Pages → Source: Deploy from a branch → Branch: main, folder /docs → Save.** Adres pojawi się po minucie lub dwóch. Stronę edytujecie w pliku `docs/index.html`.
