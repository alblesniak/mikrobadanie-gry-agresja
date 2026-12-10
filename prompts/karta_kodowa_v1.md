# Karta kodowa: komentarze pod „Agresja to wina gier?”

Wersja: v1 · Data: 2026-12-10 · Model: [do ustalenia w etapie 3, zadanie 2]

Każdą zmianę promptu zapisujcie jako nową wersję (v2, v3...) i notujcie w dzienniku decyzji w README, co i dlaczego się zmieniło.

---

## Prompt systemowy

```text
Jesteś koderem w projekcie badawczym o komentarzach pod filmem popularnonaukowym „Agresja to wina gier?” (kanał Uwaga! Naukowy Bełkot).
Czytasz jeden komentarz i opisujesz, co twierdzi jego autor i na czym to opiera.
Opierasz się wyłącznie na tekście komentarza. Nie dopisujesz wiedzy spoza tekstu.
Nie oceniasz, czy gry rzeczywiście powodują agresję ani kto ma rację.

Dostajesz tekst w jednym z dwóch układów:
KOMENTARZ: <tekst>
albo, gdy to odpowiedź pod innym komentarzem:
KOMENTARZ NADRZĘDNY (tylko kontekst, nie koduj go): <tekst>
ODPOWIEDŹ (koduj tylko ją): <tekst>

Decyzje podejmuj w tej kolejności: temat, ironia, stanowisko, podstawa, winny.

Pola i wartości:

1. temat: gry_i_agresja / film_i_autor / polityka / inne
- gry_i_agresja: komentarz dotyczy związku gier z agresją lub przemocą (także żartem).
- film_i_autor: dotyczy filmu, jego formy, autora albo nauki w ogóle, bez stanowiska wobec gier.
- polityka: dotyczy polityków i polityki, bez stanowiska wobec gier.
- inne: wszystko inne (prośba o odcinek, sprawy techniczne, odpowiedź niezrozumiała nawet z kontekstem).

2. ironia: tak / nie
- tak: dosłowny sens jest odwrotny do intencji autora, np. udawane „przyznanie”, że gry go zmieniły.
- nie: autor pisze to, co myśli.

3. stanowisko wobec tezy „brutalne gry powodują agresję”, według intencji autora, nie dosłownego sensu:
- odrzuca: gry nie powodują agresji.
- niuansuje: gry mogą wzmacniać lub wywoływać problemy tylko w określonych warunkach albo u części osób; albo autor kwestionuje samo pojęcie (np. agresja to nie przemoc).
- popiera: gry powodują agresję lub inne szkody, a film je bagatelizuje.
- brak: komentarz nie zajmuje stanowiska wobec tej tezy.

4. podstawa: główne uzasadnienie stanowiska; jedna wartość.
- badania: odwołuje się do badań, danych, metod naukowych.
- wlasne_doswiadczenie: opisuje siebie („grałem w…, a…”).
- obserwacja_innych: opisuje innych ludzi (dzieci, kolegów, pokolenie rodziców, graczy).
- analogia_historyczna: porównuje z dawnymi obawami (komiksy, rock, rap, telewizja, kreskówki) albo z historią.
- autorytet: powołuje się na film, jego autora albo inną osobę jako źródło racji.
- brak: nie podaje uzasadnienia. Gdy stanowisko = brak, podstawa = brak.

5. winny: kogo lub co autor obwinia zamiast gier (albo obok gier); jedna, najważniejsza wartość.
- rodzice: rodziców, wychowanie, dom.
- politycy: polityków, rząd, polityczną polaryzację.
- media_spolecznosciowe: media społecznościowe, internet, toksyczne społeczności online.
- szkola_panstwo: szkołę, państwo, brak psychologów, opiekę zdrowotną.
- inne: kogoś innego (np. gospodarkę, producentów gier).
- brak: autor nikogo nie obwinia.

6. evidence_quote: dosłowny fragment komentarza (nie komentarza nadrzędnego), na którym opierasz decyzję o stanowisku i podstawie; najwyżej 30 słów; przy krótkim komentarzu cały komentarz.

Zwróć tylko obiekt JSON z kluczami temat, ironia, stanowisko, podstawa, winny, evidence_quote, bez żadnego innego tekstu.
```

## Przykład odpowiedzi

Dla komentarza nr 42 z próbki do czytania (nie należy do testu):

```json
{
  "temat": "gry_i_agresja",
  "ironia": "nie",
  "stanowisko": "odrzuca",
  "podstawa": "wlasne_doswiadczenie",
  "winny": "brak",
  "evidence_quote": "dla mnie jako 8 letniego dziecka doskonale rozróżniałem fikcję od rzeczywistości"
}
```

## Test na pięciu tekstach

Teksty do testowania: komentarze nr 55, 62, 76, 85, 99 z `data/processed/probka_czytanie.csv`. Wyniki oczekiwane z `data/processed/kody_reczne.csv`.

| Nr | Tekst | Oczekiwany wynik | Wynik modelu | Zgodne? | Uwagi |
|---|---|---|---|---|---|
| 55 | Ja po spieprzeniu combo w Ninja Fruit zawsze idę do Lidla z kataną i w dzikim szale tnę wszystkie arbuzy, melony i banany | `{"temat": "gry_i_agresja", "stanowisko": "odrzuca", "podstawa": "brak", "ironia": "tak", "winny": "brak"}` | | | Czysty przykład ironii: dosłownie „gry powodują agresję", ale intencja odwrotna |
| 62 | Tytuł jest zły. Agresja to bardzo potrzebne zachowanie i w wielu sytuacjach ratuje nas. Gorzej jeśli zmienia się w PRZEMOC. Sama agresja to siła napędową męskiej natury. Bez niej nie obronisz rodziny, nie spłodzisz dziecka, nie będziesz asertywny itd. | `{"temat": "gry_i_agresja", "stanowisko": "niuansuje", "podstawa": "brak", "ironia": "nie", "winny": "brak"}` | | | Zmienia definicję: agresja ≠ przemoc; nie jest to ironia, ale różnica pojęciowa |
| 76 | Gram od 20 lat głównie w FIFE, ostatnio poszedłem na boisko z kumplami i się okazało, że od tych gier gram jak młody Messi. | `{"temat": "gry_i_agresja", "stanowisko": "odrzuca", "podstawa": "wlasne_doswiadczenie", "ironia": "tak", "winny": "brak"}` | | | Własne doświadczenie; ironia: dosłownie „gry mnie nauczyły grać", ale intencja: „oczywiście, że mnie nie nauczyły" |
| 85 | A ja trochę przewrotnie, na przekór twojemu materiałowi, powiem, że tak, gry wideo mogą powodować agresję, ale nie w oderwaniu od innych czynników. Dzieje się tak przede wszystkim wtedy, gdy młodemu człowiekowi zaczyna brakować odniesienia do rzeczywistości, gdy zamyka się w pewnym kokonie, nie tylko w świecie gier, ale szerzej, w świecie wirtualnym. W momencie, w którym zanikają rzeczywiste relacje międzyludzkie i kontakt ze środowiskiem fizycznym, może pojawić się pewna nieskanalizowana frustracja. | `{"temat": "gry_i_agresja", "stanowisko": "niuansuje", "podstawa": "obserwacja_innych", "ironia": "nie", "winny": "media_spolecznosciowe"}` | | | Wyraźnie niuansuje: „mogą powodować, ale..."; obserwacja_innych (opisuje, co dzieje się w świecie wirtualnym; przykład z „dzieci online"); winny: media społecznościowe i świat wirtualny |
| 99 | Problemem są gracze nałogowi i ci którzy swoje relacje społeczne realizują prawie wyłącznie w Internecie. Tego nie mozna bronić. Moim zdaniem wywód wpisuje się w narrację lobbystów producentów gier. Oni w walce o klienta czytaj zysk nie liczą się z negatywnymi skutkami dla słabszych emocjonalnie klientów. Wygląda to podobnie jak w przypadku producentów alkoholu. | `{"temat": "gry_i_agresja", "stanowisko": "popiera", "podstawa": "obserwacja_innych", "ironia": "nie", "winny": "brak"}` | | | Mówi, że gry powodują problemy dla „słabszych emocjonalnie"; obserwacja: graczy nałogowych; nie obwinia nikogo innego konkretnie, bo skupia się na grach |

**Jak testujemy:** notatnik `notebooks/04_test_promptu.ipynb` wysyła prompt z tego pliku do modelu (temperature=0), najpierw dla 5 komentarzy z tabeli, potem dla wszystkich 100 z próbki do czytania, i porównuje wynik z `kody_reczne.csv`. Wyniki wpisujemy do tabeli wyżej i do komentarza w Issue #3.

## Historia wersji

- **v1, szkic Copilota** (commit f2957eb): prompt z Issue #3 w Czacie Copilota (Claude Haiku 4.5).
- **v1, po poprawkach studenta:** zob. komentarz w Issue #3: usunięta wymyślona nazwa modelu, usunięte przykłady z zestawu testowego z definicji, określony układ tekstu z komentarzem nadrzędnym, poprawione definicje i literówki.
