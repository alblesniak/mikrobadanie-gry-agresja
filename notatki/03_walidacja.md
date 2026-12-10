# 03. Walidacja: kodowanie ręczne nowej próby

Etap 4 (Issue #7), 10.12.2026. Próba: 50 losowych komentarzy spośród 1170, których nie było w próbce z etapu 2 (`random_state=2026`): 31 komentarzy głównych i 19 odpowiedzi. Plik: [`data/processed/walidacja_probka.csv`](../data/processed/walidacja_probka.csv), kody: [`data/processed/kody_walidacja.csv`](../data/processed/kody_walidacja.csv).

**Kodowane przed uruchomieniem modelu na całości.** Kody są w osobnym commicie, wcześniejszym niż `kodowanie_v3.csv`.

## 1. Kłopot przy losowaniu

Copilot w notatniku `05_walidacja.ipynb` szukał tekstu komentarza nadrzędnego tylko wśród 1170 komentarzy, czyli bez setki z etapu 2. Jedna z 19 odpowiedzi dostała przez to „[Nie znaleziono]” zamiast kontekstu. Wyszło przy sprawdzeniu pliku po uruchomieniu (liczba wierszy z „[Nie znaleziono]”: 1, po poprawce: 0). Wniosek: po każdym notatniku od Copilota sprawdzać wynik, a nie tylko to, czy komórki przeszły bez błędu.

## 2. Jak kodowałem

Według karty v3, razem z uwagą dla kodujących ręcznie (podziękowanie za film bez tezy o grach: `brak`). Odpowiedzi czytałem z komentarzem nadrzędnym, ale kodowałem tylko odpowiedź.

Rozkład: 30 z 50 dotyczy gier i agresji (w etapie 2: 58 ze 100). Stanowisko: 23 odrzuca, 4 niuansuje, 1 popiera, 22 brak. Ironia: 10 z 50.

## 3. Trudne przypadki

- **1** „Oczywiście, że agresja to wina gier!”: bez kontekstu nie wiadomo, czy to sarkazm. Dałem ironię i `odrzuca`, bo tak brzmi większość takich komentarzy pod tym filmem, ale to zgadywanie.
- **2** „Tak. Gry wywołują agresję”, bo frustracja, gniew, lagi. Jedyny w próbie komentarz, który tezę przyjmuje wprost. `popiera`, choć agresja tu znaczy raczej złość na grę niż przemoc.
- **21** „Dokładnie tak jest.” pod komentarzem „to nie gry powodują agresję w życiu, to życie powoduje agresję w grach”. Odpowiedź przejmuje stanowisko komentarza nadrzędnego, więc `odrzuca`. To inny przypadek niż żarty pod cudzym komentarzem (58, 65, 75 w etapie 3), w których model dopowiadał stanowisko.
- **5** „lagi, kicki, frezzy, disconnecty” pod „gry nie wywołują agresji, wysoki ping wywołuje”. Żart, który sam niczego nie twierdzi: `brak`. Zobaczymy, co z tym zrobi model.
- **22** „Agresja to wina polityków.” i **36** „Agresja to wina Tuska.”: krótkie i może ironiczne. Oba tak samo: `odrzuca`, winny `politycy`.
- **44** „Czy przemoc w domu wpływa na agresję dzieci, które tej przemocy doświadczają? Hmm ciekawe.” Gier nie wymienia, ale pytanie retoryczne wskazuje inną przyczynę: `odrzuca`, winny `rodzice`.

## 4. Ten sam tekst siedem razy

Komentarz **30** ma dosłownie ten sam tekst co komentarz 29 z etapu 2 („badanie, które ten dezinformator opisał jako dobre, jest zupełnie bez sensu…”), tylko pod innym komentarzem. Sprawdziłem całość:

- jeden autor napisał 23 odpowiedzi, z czego 21 to **trzy teksty wklejone po 7 razy**, wszystkie 20.10.2026, pod różnymi komentarzami;
- to najaktywniejszy autor pod filmem;
- poza nim powtórzony dłuższy tekst ma jeszcze tylko jeden autor (2 razy).

Te trzy teksty krytykują film i jego autora. Jeśli liczymy komentarze, jeden człowiek waży w nich jak 21 osób, a rzadkie kategorie (`niuansuje`, `popiera`) mogą być przez niego mocno zawyżone. **Pytanie do analizy:** liczyć komentarze czy autorów? Zapisane w Issue #7.

Kod 30 dałem taki sam jak 29 w etapie 2 (`niuansuje`, `badania`), żeby sprawdzić, czy model zakoduje dwa identyczne teksty tak samo.
