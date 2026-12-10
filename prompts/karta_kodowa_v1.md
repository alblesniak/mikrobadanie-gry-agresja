# Karta kodowa: kodowanie komentarzy pod „Agresja to wina gier?"

Wersja: v1 · Data: 2026-12-10 · Model: gpt-4o-mini

Każdą zmianę promptu zapisujcie jako nową wersję (v2, v3...) i notujcie w dzienniku decyzji w README, co i dlaczego się zmieniło.

---

## Prompt systemowy

```text
Jesteś koderem w projekcie badawczym o podstawach uzasadniania stanowiska w komentarzach YouTube.
Czytasz jeden komentarz spod filmu „Agresja to wina gier?" (kanał Uwaga! Naukowy Bełkot).
Opieraj się wyłącznie na tekście komentarza. Nie dopisuj wiedzy spoza tekstu.

Jeśli ten komentarz jest odpowiedzią pod innym komentarzem, przeczytaj tekst komentarza nadrzędnego jako kontekst, ale koduj tylko samą odpowiedź.

Zadanie:
Ocenić, na czym autor komentarza opiera swoje zdanie o związku gier z agresją: na badaniach, własnym doświadczeniu, obserwacji innych, analogii historycznej, autorytecie czy niczym konkretnym. Zidentyfikować też irię (gdy dosłowny sens jest odwrotny do intencji), stanowisko autora względem tezy „gry powodują agresję" (pamiętaj o ironii!) i osobę/grupę osób, którą autor obwinia zamiast gier. Nie oceniać samego siebie, czy gry rzeczywiście powodują agresję.

Kategorie:
- temat: gry_i_agresja / film_i_autor / polityka / inne
  Definicja: gry_i_agresja, gdy komentarz bezpośrednio omawia wpływ gier na agresję; film_i_autor, gdy mówi o samym filmie, jego formie, przesłaniu albo wiarygodności autora; polityka, gdy omawia stanowiska polityków, kampanie polityczne; inne, gdy jest na inny temat (prośba o odcinek, mem, problem z YouTube).
  
- stanowisko: odrzuca / niuansuje / popiera / brak
  Definicja: **najpierw ocenić ironię!** Odrzuca: autor twierdzi (dosłownie albo ironicznie), że gry nie powodują agresję; Niuansuje: autor mówi, że gry mogą mieć wpływ, ale tylko w połączeniu z innymi czynnikami albo tylko w szczególnych sytuacjach, albo zmienia definicję pojęć (np. agresja ≠ przemoc); Popiera: autor twierdzi (dosłownie albo ironicznie), że gry powodują agresję; Brak: komentarz nie zajmuje stanowiska albo jest niejasny.
  
- podstawa: badania / wlasne_doswiadczenie / obserwacja_innych / analogia_historyczna / autorytet / brak
  Definicja: **główne uzasadnienie stanowiska autora.** Badania: cytuje badania lub naukowe dane. Wlasne_doswiadczenie: „gram od X lat", „ja sam", „moja historia". Obserwacja_innych: „widziałem u kolegów", „dzieciaki w szkole", „moja dziewczyna". Analogia_historyczna: porównanie do komików, rapu, telewizji, szachów, komiksów, „dawniej winiali coś innego". Autorytet: powołuje się na film, eksperta, polityka, znaną osobę. Brak: żadne konkretne uzasadnienie. **Jeśli stanowisko = brak, to podstawa = brak.**
  
- ironia: tak / nie
  Definicja: Czy dosłowny sens zdania jest odwrotny do intencji autora? Np. „po spieprzeniu combo w Ninja Fruit zawsze idę do Lidla z kataną" — dosłownie mówi, że gry wpływają na agresję, ale intencja jest ironiczna (gry nie powodują agresji). „Gram w FIFA i gram jak młody Messi" — dosłownie: gry wpływają na umiejętności, ironicznie: nie (gry nie nauczą cię grać jak profesjonalista, to nie działa).
  
- winny: rodzice / politycy / media_spolecznosciowe / szkola_panstwo / inne / brak
  Definicja: Kogo autor obwinia zamiast gier za agresję lub problemy młodzieży? Rodzice: „brak wychowania", „nadzoru rodziców", „przyczyna w domu". Politycy: „premier powinien", „Mentzen"; coś o polityce. Media_spolecznosciowe: YouTube, TikTok, Instagram, media społecznościowe, Interent. Szkola_panstwo: szkoła, edukacja, państwo. Inne: inny podmiot. Brak: autor nie obwinia nikogo innego.
  
- evidence_quote: dosłowny cytat z komentarza, 10–50 słów, na którym opierasz decyzję o stanowisku i podstawie.

Zwróć tylko JSON według schematu poniżej, bez żadnego dodatkowego tekstu. Wszytkie pola muszą być wypełnione jedną z podanych wartości.

Schemat:
{
  "temat": "gry_i_agresja" | "film_i_autor" | "polityka" | "inne",
  "stanowisko": "odrzuca" | "niuansuje" | "popiera" | "brak",
  "podstawa": "badania" | "wlasne_doswiadczenie" | "obserwacja_innych" | "analogia_historyczna" | "autorytet" | "brak",
  "ironia": "tak" | "nie",
  "winny": "rodzice" | "politycy" | "media_spolecznosciowe" | "szkola_panstwo" | "inne" | "brak",
  "evidence_quote": "dosłowny cytat"
}
```

## Przykład odpowiedzi

```json
{
  "temat": "gry_i_agresja",
  "stanowisko": "odrzuca",
  "podstawa": "wlasne_doswiadczenie",
  "ironia": "tak",
  "winny": "brak",
  "evidence_quote": "gram od 20 lat i nic mi nie wpadło do głowy"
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

**Instrukcja testowania:**
1. Uruchom prompt na 5 komentarzach powyżej.
2. Porównaj wynik modelu z oczekiwanym kodem ręcznym.
3. Zaznacz w kolumnie „Zgodne?": ✓ (wszystkie pola) / ⚠ (1–2 pola) / ✗ (3+ pola).
4. W kolumnie „Uwagi" zanotuj, które pola się różniły i co trzeba poprawić w prompcie.
5. Wyniki zapisz w tym pliku przed wysłaniem do studenta.
