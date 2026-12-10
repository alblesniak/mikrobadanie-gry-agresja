# 01. Czytanie próbki: skąd wzięły się kategorie

Etap 2, 10.12.2026. Próbka: 100 losowych komentarzy ze wszystkich 1270 (`random_state=42`), w tym 69 komentarzy głównych i 31 odpowiedzi. Plik: [`data/processed/probka_czytanie.csv`](../data/processed/probka_czytanie.csv). Czytane bez modelu językowego. Komentarze oznaczam numerem `nr` z tego pliku.

Pytanie badawcze z karty projektu: **jak komentujący pod filmem o brutalnych grach uzasadniają swoje stanowisko w sprawie tezy, że gry powodują agresję?**

---

## 1. Dlaczego ta próbka

Pierwsza próbka z etapu 1 to było 100 najnowszych komentarzy głównych, bo tak domyślnie zwraca je API (`komentarze_probka.csv`). Przy czytaniu wyszły dwa problemy:

- **Nie było w niej odpowiedzi,** a odpowiedzi to prawie jedna trzecia wszystkich komentarzy (401 z 1270). Gdyby kategorie powstały tylko z komentarzy głównych, nie wiedzielibyśmy, że odpowiedzi bez wątku często nie da się zrozumieć.
- **Najnowsze komentarze są pisane kilka dni po filmie,** często już po dyskusji w wątkach. Nie są typowe.

Dlatego setka do czytania jest losowana ze wszystkich komentarzy, z odpowiedziami włącznie.

## 2. Pierwsze przejście: zapiski na marginesie

Czytałem po kolei i przy każdym komentarzu zapisywałem jedno zdanie: co autor **robi**. Nie kategorię, tylko czynność. Fragment zapisków (pisownia komentarzy oryginalna, cytaty skrócone):

> **1** (odpowiedź): „to na pewno szkodliwe, ale czuję się świetnie”. Żart, ale do czego? Bez komentarza nadrzędnego nie wiem.
> **3**: „ludzie potrzebują winnego”: książki, muzyka, telewizja, gry. Wylicza dawne panie moralne. Na koniec: rodzice powinni spojrzeć na siebie.
> **5**: prośba o odcinek o marihuanie. Nie na temat.
> **7**: grał w GTA i Mortal Kombat, „a jednak” jest buddystą. Opowiada o sobie. Do tego: gry „pozwalają rozładować stres”.
> **8**: jajka i cholesterol: nauka się zmienia, więc badaniom nie można do końca ufać. O grach ani słowa. Stanowisko wobec nauki, nie wobec gier?
> **12**: po grze strzela z łuku do gołębi, „no cap”. Udaje, że się przyznaje. Znaczy: bzdura.
> **16**: po Wiedźminie marzy o karierze egzorcysty. To samo co 12.
> **29** (odpowiedź): badanie z filmu „bez sensu”, bo za dużo czynników, ludzie biednieją. Podważa badania, ale nie żeby bronić tezy: winna gospodarka.
> **38**: politycy wywołują więcej agresji niż gry. Odbija piłeczkę.
> **48**: Tom i Jerry, Struś Pędziwiatr, kowadła: „nie trzeba nam było tłumaczyć, że to fikcja”. 156 polubień, najwięcej w próbce.
> **55**: po nieudanym combo w Ninja Fruit idzie do Lidla z kataną ciąć arbuzy. Znowu udawane przyznanie.
> **59**: Tusk i „propagandziści”, dzięki za film. Bardziej o polityce niż o grach. Stanowisko? Chyba odrzuca, bo dziękuje za film, który tezę obala.
> **62**: tytuł zły, agresja jest potrzebna, gorzej z przemocą. Nie odpowiada na pytanie, tylko zmienia definicję.
> **63**: ktoś przeczytał badanie z Holandii (796 uczniów) i streszcza je, część chyba z Gemini. Jedyny komentarz, który naprawdę sięga do badań.
> **70** (odpowiedź): szachy wychowują królobójców. Jak 12 i 16, ale z analogią.
> **85**: „przewrotnie”: gry mogą powodować agresję, ale tylko razem z innymi czynnikami (zamknięcie w sobie, multiplayer). Pierwszy komentarz, który nie jest ani za, ani przeciw.
> **99**: problemem są „gracze nałogowi”, „tego nie można bronić”. Najbliżej poparcia tezy w całej próbce.

Przy części komentarzy nie było czego zapisać (podziękowania, „XD”, prośby o odcinki): te dostały tylko słowo „nie na temat”.

## 3. Drugie przejście: grupowanie

Zapiski pogrupowałem według tego, co autor robi. Wyszło osiem obserwacji.

**O czym w ogóle są komentarze.** Tylko **58 na 100** dotyczy gier i agresji. Reszta to: prośby o kolejne odcinki (5, 20, 67, 78, 86), pochwały i krytyka filmu (9, 15, 18, 26, 57), polityka bez gier (6, 49, 61), memy i odpowiedzi niezrozumiałe bez wątku (11, 40, 47, 65, 81, 95). Wniosek: **najpierw trzeba odsiać komentarze nie na temat**, inaczej rozkład stanowisk będzie liczony od złego mianownika. Stąd pole `temat`.

**Stanowisko prawie zawsze jest takie samo.** Wśród 58 komentarzy o grach: 45 odrzuca tezę, 9 niuansuje, 2 popierają (50, 99). Gdyby kodować tylko stanowisko, wynik byłby „prawie wszyscy się nie zgadzają”, co łatwo przewidzieć, bo pod popularnonaukowym filmem, który tę tezę obala, piszą głównie jego widzowie. **Ciekawe jest to, jak uzasadniają.** Stąd pole `podstawa` jako najważniejsze dla pytania badawczego.

**Rodzaje uzasadnień.** Z zapisków wyszło pięć:
- *własne doświadczenie*: „grałem i nic mi nie jest” (7, 42, 43, 98). Najczęstsze: 21 z 56 komentarzy ze stanowiskiem;
- *analogia historyczna*: kiedyś obwiniano komiksy, rap, kreskówki (3, 41, 100), w żartach szachy (70) i bilard Stalina (94). To jest [panika moralna](https://pl.wikipedia.org/wiki/Panika_moralna) w rozumieniu Cohena, tylko bez nazwy. 7 komentarzy;
- *obserwacja innych*: rodzice sami grali (14), przypadek ze szkoły (50);
- *badania*: rzadko, 4 razy; częściej podważane (29, 80) niż przywoływane (63);
- *autorytet*: film albo jego autor jako dowód (59, 64, 82). Pojawił się dopiero w 59. komentarzu.

**Ironia.** 32 komentarze na 100, w tym 24 z 58 o grach. Najczęstszy wzór to **udawane przyznanie się**: „po grze w X robię Y” (12, 16, 55, 74, 76). Dosłownie autor twierdzi, że gry wpływają na zachowanie; naprawdę wyśmiewa tę tezę. To uznałem za **największą pułapkę dla modelu**: jeśli przeczyta dosłownie, zakoduje poparcie tezy.

**Kogo obwiniają zamiast gier.** Rodziców i wychowanie (3, 7, 54, 96), polityków (38, 59), media społecznościowe (30, 51, 91, 98), szkołę i państwo (66). To odpowiada na pytanie pomocnicze 2 z karty projektu, stąd pole `winny`.

**Polityka.** Film odpowiada na wypowiedzi polityków, więc część komentarzy to spór polityczny (6, 49, 61). Czasem gry są tylko pretekstem (59).

**Odpowiedzi bez wątku.** 13 z 31 odpowiedzi nie da się zrozumieć bez komentarza, na który odpowiadają (np. 2: „diabolo i pewnie jeszcze demoniczne pokemony”).

**„Niuansuje” to osobna postawa.** 85 i 91: gry mogą coś wzmacniać, ale nie są przyczyną. Nie da się tego wcisnąć ani w „odrzuca”, ani w „popiera”.

## 4. Czego nie zrobiłem kategorią

Trzy grupy z zapisków odrzuciłem, choć były wyraźne:

- **„Gry rozładowują stres”** (7, 34, 42, 87). Ciekawa, bo to odwrócenie tezy: gry nie powodują agresji, tylko ją zmniejszają. Ale to raczej *treść* argumentu niż jego *podstawa*. Kodowanie treści argumentów to osobne pytanie badawcze. Zapisuję jako temat na później.
- **„Odróżniam fikcję od rzeczywistości”** (42, 48). Też treść, nie podstawa. W obu przypadkach podstawą jest własne doświadczenie.
- **Emocje autora** (frustracja w 31, złość w 53). Za mało przypadków i za trudne do odróżnienia od żartu.

Zasada, którą przyjąłem: **kategoria musi odpowiadać na pytanie z karty projektu**, a nie tylko dobrze opisywać materiał.

## 5. Ile czytać

Ostatnia nowa wartość kategorii pojawiła się w komentarzu 66 (`winny = szkola_panstwo`). W ostatnich 34 komentarzach nie było już nic nowego, tylko kolejne przykłady. Uznałem, że setka wystarczy do zbudowania kategorii.

Gdyby nowe rodzaje uzasadnień pojawiały się do samego końca setki, trzeba by dobrać kolejne 50 komentarzy.

## 6. Od obserwacji do reguł promptu

Każda reguła w [karcie kodowej v1](../prompts/karta_kodowa_v1.md) ma swoje źródło w czytaniu:

| Obserwacja | Reguła w prompcie |
|---|---|
| 42 na 100 komentarzy nie dotyczy gier | pierwsza decyzja to `temat`; `film_i_autor` i `polityka` tylko „bez stanowiska wobec gier” |
| udawane przyznanie się (12, 16, 55, 76) | najpierw oceń `ironia`, potem stanowisko **według intencji**, nie dosłownego sensu |
| 13 z 31 odpowiedzi niezrozumiałych bez wątku | do odpowiedzi dołącz komentarz nadrzędny jako kontekst, ale koduj tylko odpowiedź |
| uzasadnienie istnieje tylko przy stanowisku | gdy `stanowisko = brak`, `podstawa = brak` |
| komentarz 98 łączy doświadczenie, media i historię | `podstawa`: jedna, główna, nie lista |
| 85 i 91 nie są ani za, ani przeciw | osobna wartość `niuansuje` z definicją: gry mogą wzmacniać problemy, ale nie są przyczyną |

## 7. Trudne przypadki na test

Wybrałem pięć komentarzy, na których model najłatwiej się pomyli, i na nich zacznę test w etapie 3:

- **55**: udawane przyznanie się, czy podstawa to własne doświadczenie, czy brak?
- **62**: zmienia definicję agresji. Niuansuje czy brak?
- **76**: ironia z najwięcej polubieniami (57).
- **85**: niuansuje, opiera się na obserwacji innych, ale brzmi jak streszczenie badań.
- **99**: granica między popiera a niuansuje.

Kody ręczne wszystkich 100 komentarzy: [kody_reczne_100.md](kody_reczne_100.md).
