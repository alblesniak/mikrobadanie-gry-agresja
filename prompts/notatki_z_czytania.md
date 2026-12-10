# Notatki z czytania próbki (etap 2)

Próbka: 100 losowych komentarzy ze wszystkich 1270 (`random_state=42`): 69 komentarzy głównych i 31 odpowiedzi. Plik: [`data/processed/probka_czytanie.csv`](../data/processed/probka_czytanie.csv). Czytane 10.12.2026, bez modelu językowego. Issue: #2.

## Co zobaczyłem

1. **Tylko 58 na 100 komentarzy dotyczy gier i agresji.** Reszta to: prośby o kolejne odcinki (5, 20, 67, 78, 86), pochwały i krytyka filmu (9, 15, 18, 26, 57), polityka bez odniesienia do gier (6, 49, 61), memy i odpowiedzi, których nie da się zrozumieć bez wątku (11, 40, 47, 65, 81, 95).
2. **Prawie wszyscy odrzucają tezę, że gry powodują agresję:** 45 odrzuca, 9 niuansuje, 2 popiera, 44 nie zajmuje stanowiska. Samo stanowisko niewiele powie: ciekawsze jest to, **jak** je uzasadniają.
3. **Najczęstsze uzasadnienie to własne doświadczenie** (21 z 56 komentarzy ze stanowiskiem): „grałem w GTA, a jak wleci mi mucha, to wypuszczam ją przez okno” (43), długi komentarz 98 z biografią gracza od Commodore 64. **Badania** pojawiają się rzadko (4): w 63 ktoś cytuje badanie z Holandii i streszczenie z Gemini, w 29 i 80 badania są podważane.
4. **Analogia historyczna, czyli panika moralna z perspektywy komentujących** (7): komiksy, rap, kreskówki, „ciekawe, na co zwalali winę, kiedy nie było gier” (100), szachy (70), Stalin i bilard (94). Pojęcie Cohena pojawia się w komentarzach bez nazwy.
5. **Ironia jest wszędzie:** 32 na 100 komentarzy, w tym 24 z 58 o grach. Bardzo często stanowisko wyraża się przez udawane „przyznanie się”: „po spieprzeniu combo w Ninja Fruit idę do Lidla z kataną” (55), „gram w FIFĘ i gram jak młody Messi” (76). Dosłownie to „gry wpływają na zachowanie”, a znaczy „nie wpływają”. **To będzie największa pułapka dla modelu.**
6. **Kogo obwiniają zamiast gier:** rodziców i wychowanie (3, 7, 54, 84, 96), polityków (38, 59, 68), media społecznościowe (30, 51, 85, 91, 98), szkołę i państwo (3, 27, 66).
7. **Kontekst polityczny:** film odpowiada na wypowiedzi polityków (premier, Mentzen). Część komentarzy to spór polityczny, a nie o gry.
8. **Odpowiedzi bez komentarza nadrzędnego są często nieczytelne:** 13 z 31 odpowiedzi nie da się zakodować bez wątku (2, 11, 40, 47…).

## Kategorie: szkic (do pola 5)

| Pole | Wartości | Definicja | Przykład |
|---|---|---|---|
| `temat` | gry_i_agresja / film_i_autor / polityka / inne | o czym jest komentarz | 42 / 57 / 49 / 5 |
| `stanowisko` | odrzuca / niuansuje / popiera / brak | stosunek do tezy „brutalne gry powodują agresję”; *niuansuje*: gry mogą wzmacniać problemy, ale nie są przyczyną | 100 / 85 / 50 / 9 |
| `podstawa` | badania / wlasne_doswiadczenie / obserwacja_innych / analogia_historyczna / autorytet / brak | na czym autor opiera stanowisko; jedna, główna | 63 / 42 / 14 / 41 / 59 / 38 |
| `ironia` | tak / nie | czy dosłowny sens jest odwrotny do intencji | 76 / 7 |
| `winny` | rodzice / politycy / media_spolecznosciowe / szkola_panstwo / inne / brak | kogo komentarz obwinia zamiast gier (pytanie pomocnicze 2) | 96 / 38 / 30 / 66 / 29 / 42 |

## Pytania i decyzje na etap 3

- **Odpowiedzi:** do promptu dołączyć tekst komentarza nadrzędnego jako kontekst („odpowiada na: …”), ale kodować tylko odpowiedź.
- **Ironia przed stanowiskiem:** w prompcie najpierw ocena ironii, potem stanowisko według intencji, nie dosłownego sensu.
- **„Niuansuje” jest najtrudniejsze:** granica z „popiera” (99) i z „brak” (62: zmienia definicję agresji). Potrzebna lepsza definicja.
- **`podstawa` tylko przy stanowisku:** gdy `stanowisko = brak`, `podstawa = brak`.
- Trudne przypadki do testu modelu: 1, 8, 29, 55, 62, 76, 85, 99.

## Kodowanie ręczne wszystkich 100

Kodował: student (symulacja), 10.12.2026, przed napisaniem promptu. Te kody posłużą do porównania z modelem w etapie 3.

| nr | typ | temat | stanowisko | podstawa | winny | ironia | uwagi |
|---|---|---|---|---|---|---|---|
| 1 | odpo. | gry i agresja | odrzuca | własne doświadczenie |  | tak | odpowiedź; bez kontekstu niejasne |
| 2 | odpo. | gry i agresja | odrzuca | analogia historyczna |  | tak | odpowiedź; „demoniczne pokemony” zrozumiałe tylko w wątku |
| 3 | kome. | gry i agresja | odrzuca | analogia historyczna | R, P, S |  |  |
| 4 | odpo. | film, autor, nauka | brak | brak |  | tak |  |
| 5 | kome. | inne | brak | brak |  |  | prośba o odcinek |
| 6 | kome. | polityka | brak | brak |  | tak | Mentzen |
| 7 | kome. | gry i agresja | odrzuca | własne doświadczenie | R |  |  |
| 8 | kome. | film, autor, nauka | brak | badania |  |  | nauka się zmienia: sceptycyzm wobec badań w ogóle |
| 9 | kome. | film, autor, nauka | brak | brak |  |  | krytyka formy filmu |
| 10 | kome. | gry i agresja | brak | obserwacja innych |  |  | pyta, czy brutalne gry jeszcze powstają |
| 11 | odpo. | inne | brak | brak |  | tak | odpowiedź bez kontekstu |
| 12 | kome. | gry i agresja | odrzuca | własne doświadczenie |  | tak | udawane „przyznanie się” |
| 13 | odpo. | inne | brak | brak |  |  |  |
| 14 | kome. | gry i agresja | odrzuca | obserwacja innych |  |  | rodzice sami grali |
| 15 | kome. | film, autor, nauka | brak | brak |  |  |  |
| 16 | kome. | gry i agresja | odrzuca | własne doświadczenie |  | tak |  |
| 17 | kome. | polityka | odrzuca | brak |  |  | krytyka polityków, nie przyczyna agresji |
| 18 | kome. | film, autor, nauka | brak | brak |  |  |  |
| 19 | odpo. | film, autor, nauka | brak | brak |  | tak |  |
| 20 | kome. | inne | brak | brak |  |  | prośba o odcinek |
| 21 | kome. | inne | brak | brak |  |  | problem z YouTube |
| 22 | kome. | film, autor, nauka | brak | brak |  |  | czy badacze sami grają: wątpi w bezstronność |
| 23 | kome. | inne | brak | brak |  |  |  |
| 24 | odpo. | inne | brak | brak |  |  |  |
| 25 | kome. | film, autor, nauka | brak | brak |  | tak | niejasne, do czego się odnosi |
| 26 | kome. | film, autor, nauka | brak | brak |  |  |  |
| 27 | kome. | gry i agresja | odrzuca | badania | R, S |  | korelacja „odwrotna” |
| 28 | odpo. | inne | brak | brak |  |  |  |
| 29 | odpo. | gry i agresja | niuansuje | badania | P |  | odrzuca badania (za dużo czynników), winna gospodarka |
| 30 | odpo. | gry i agresja | niuansuje | brak | M |  | nie brutalność, tylko gry jako media społecznościowe dzieci |
| 31 | odpo. | gry i agresja | niuansuje | własne doświadczenie |  |  | frustracja, nie agresja |
| 32 | kome. | film, autor, nauka | brak | brak |  |  |  |
| 33 | odpo. | gry i agresja | odrzuca | własne doświadczenie |  |  | odpowiedź |
| 34 | kome. | gry i agresja | odrzuca | własne doświadczenie |  | tak |  |
| 35 | kome. | inne | brak | brak |  |  |  |
| 36 | kome. | film, autor, nauka | brak | brak |  | tak | cytat z filmu |
| 37 | kome. | inne | brak | brak |  | tak | mem (Tibia) |
| 38 | kome. | gry i agresja | odrzuca | brak | P |  |  |
| 39 | kome. | gry i agresja | odrzuca | brak |  | tak |  |
| 40 | odpo. | inne | brak | brak |  |  | odpowiedź bez kontekstu |
| 41 | kome. | gry i agresja | odrzuca | analogia historyczna |  |  |  |
| 42 | kome. | gry i agresja | odrzuca | własne doświadczenie |  |  |  |
| 43 | kome. | gry i agresja | odrzuca | własne doświadczenie |  |  |  |
| 44 | kome. | gry i agresja | brak | brak |  | tak | cytat z kreskówki |
| 45 | kome. | gry i agresja | odrzuca | analogia historyczna |  | tak |  |
| 46 | kome. | gry i agresja | odrzuca | brak |  | tak |  |
| 47 | odpo. | inne | brak | brak |  |  | odpowiedź bez kontekstu |
| 48 | kome. | gry i agresja | odrzuca | własne doświadczenie |  |  | kreskówki z dzieciństwa |
| 49 | odpo. | polityka | brak | brak |  |  | Tusk |
| 50 | odpo. | gry i agresja | popiera | obserwacja innych |  |  | przypadek ze szkoły |
| 51 | odpo. | gry i agresja | niuansuje | brak | M |  | odpowiedź |
| 52 | kome. | gry i agresja | odrzuca | brak |  |  | hipoteza o tych, którzy obwiniają gry |
| 53 | kome. | gry i agresja | odrzuca | własne doświadczenie |  | tak |  |
| 54 | odpo. | gry i agresja | odrzuca | brak | R |  | odpowiedź |
| 55 | kome. | gry i agresja | odrzuca | brak |  | tak |  |
| 56 | odpo. | gry i agresja | odrzuca | brak |  | tak | odpowiedź |
| 57 | kome. | film, autor, nauka | brak | brak |  |  |  |
| 58 | odpo. | inne | brak | brak |  |  | odpowiedź |
| 59 | kome. | gry i agresja | odrzuca | autorytet | P |  | film jako dowód; Tusk |
| 60 | kome. | gry i agresja | odrzuca | własne doświadczenie |  | tak | „Pokolenie Mortal Kombat”: stanowisko domyślne |
| 61 | kome. | polityka | brak | brak |  | tak |  |
| 62 | kome. | gry i agresja | niuansuje | brak |  |  | agresja potrzebna, przemoc nie: zmienia definicję |
| 63 | kome. | gry i agresja | odrzuca | badania |  |  | cytuje badanie (streszczenie z Gemini) |
| 64 | kome. | gry i agresja | odrzuca | autorytet | P |  | premier powinien obejrzeć |
| 65 | odpo. | inne | brak | brak |  |  | odpowiedź bez kontekstu |
| 66 | kome. | gry i agresja | odrzuca | brak | S | tak |  |
| 67 | kome. | inne | brak | brak |  |  | prośba o odcinek |
| 68 | kome. | gry i agresja | odrzuca | własne doświadczenie | P |  | też: „głos rozsądku” (autorytet filmu) |
| 69 | kome. | gry i agresja | odrzuca | brak |  | tak |  |
| 70 | odpo. | gry i agresja | odrzuca | analogia historyczna |  | tak | szachy |
| 71 | kome. | gry i agresja | odrzuca | własne doświadczenie |  | tak |  |
| 72 | kome. | gry i agresja | odrzuca | brak |  |  | odwrotna przyczynowość |
| 73 | kome. | gry i agresja | odrzuca | własne doświadczenie |  | tak |  |
| 74 | kome. | gry i agresja | odrzuca | własne doświadczenie |  | tak |  |
| 75 | odpo. | inne | brak | brak |  |  |  |
| 76 | kome. | gry i agresja | odrzuca | własne doświadczenie |  | tak |  |
| 77 | odpo. | inne | brak | brak |  |  |  |
| 78 | kome. | inne | brak | brak |  |  | prośba o odcinek |
| 79 | kome. | inne | brak | brak |  |  |  |
| 80 | kome. | gry i agresja | niuansuje | badania |  |  | pytania o metodologię, zasada ostrożności |
| 81 | odpo. | inne | brak | brak |  |  | odpowiedź bez kontekstu |
| 82 | kome. | film, autor, nauka | odrzuca | autorytet |  |  | film pomoże przekonać starszych |
| 83 | kome. | gry i agresja | odrzuca | własne doświadczenie |  | tak |  |
| 84 | kome. | gry i agresja | niuansuje | brak | R |  | uzależnienie, rynek gier |
| 85 | kome. | gry i agresja | niuansuje | obserwacja innych | M |  | gry wzmacniają istniejącą frustrację (multiplayer) |
| 86 | kome. | inne | brak | brak |  |  |  |
| 87 | odpo. | gry i agresja | odrzuca | własne doświadczenie |  |  | odpowiedź |
| 88 | odpo. | gry i agresja | brak | obserwacja innych |  |  | PEGI |
| 89 | odpo. | gry i agresja | odrzuca | własne doświadczenie |  |  | odpowiedź |
| 90 | odpo. | inne | brak | brak |  |  |  |
| 91 | kome. | gry i agresja | niuansuje | brak | M |  | premier za szybko; media społecznościowe |
| 92 | kome. | gry i agresja | brak | brak |  | tak |  |
| 93 | kome. | inne | brak | brak |  |  |  |
| 94 | odpo. | gry i agresja | odrzuca | analogia historyczna |  | tak | Stalin i bilard |
| 95 | odpo. | inne | brak | brak |  |  |  |
| 96 | kome. | gry i agresja | odrzuca | brak | R | tak |  |
| 97 | kome. | inne | brak | brak |  |  |  |
| 98 | kome. | gry i agresja | odrzuca | własne doświadczenie | M |  |  |
| 99 | kome. | gry i agresja | popiera | obserwacja innych |  |  | film jako narracja lobby; nałogowi gracze |
| 100 | kome. | gry i agresja | odrzuca | analogia historyczna |  |  |  |

Skróty w kolumnie „winny”: R rodzice i wychowanie, P politycy, M media społecznościowe, S szkoła i państwo.
