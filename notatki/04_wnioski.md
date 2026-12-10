# Wnioski do strony z wynikami

Dane: `docs/dane/komentarze.json` (1207 komentarzy, bez autora, który wklejał kopie). Liczby policzone na wypowiedziach o temacie `gry_i_agresja` (713), a tam, gdzie chodzi o stanowisko, tylko na tych, które je zajmują (567: odrzuca, niuansuje albo popiera).

Wstępne przypuszczenie z czytania próbki (#2): film jest o badaniach, ale komentujący prawie się na nie nie powołują, tylko mówią o sobie.

## 1. Czy komentujący zgadzają się z tezą, że gry powodują agresję?

Wykres: stanowisko (odrzuca / niuansuje / popiera), n = 567.

Liczby: odrzuca 421 (74%), niuansuje 119 (21%), popiera 27 (5%).

**Wniosek:** Trzy na cztery wypowiedzi odrzucają tezę, a popiera ją co dwudziesta. Pod tym filmem nie ma sporu „za i przeciw”. Ciekawsze jest więc, czym komentujący uzasadniają swoje zdanie.

## 2. Na czym opierają swoje zdanie?

Wykres: podstawa zdania, n = 567.

Liczby: własne doświadczenie 207 (37%), brak uzasadnienia 177 (31%), obserwacja innych 86 (15%), analogia historyczna 63 (11%), badania 22 (4%), autorytet 12 (2%).

**Wniosek:** Przypuszczenie się sprawdziło. Film jest o badaniach, a na badania powołuje się tylko 4% wypowiedzi. Najczęstszym argumentem jest „gram i nikogo nie zabiłem”, czyli własne doświadczenie. Co trzecia wypowiedź nie ma żadnego uzasadnienia.

## 3. Czy doświadczenie i badania prowadzą do innego stanowiska?

Wykres: słupki 100% (stanowisko w podziale na podstawę), n = 567.

Liczby: własne doświadczenie: odrzuca 82%; analogia historyczna (komiksy, rock, telewizja): odrzuca 97%; badania: niuansuje 64%, odrzuca 32% (ale tylko 22 wypowiedzi).

**Wniosek:** Kto mówi o sobie albo o dawnych „moral panics”, odrzuca tezę stanowczo. Kto przywołuje badania, częściej pisze „to zależy”. Przy 22 wypowiedziach z badaniami to sygnał, a nie pewny wynik.

## 4. Kogo obwiniają za agresję, jeśli nie gry?

Wykres: kogo obwiniają osoby odrzucające tezę, bez kategorii „brak”, n = 128.

Liczby: 128 z 421 odrzucających (30%) wskazuje winnego: inne 46, rodzice 43, politycy 28, media społecznościowe 7, szkoła i państwo 4.

**Wniosek:** Większość odrzucających nikogo nie wskazuje: zdejmują winę z gier i na tym kończą. Kto wskazuje, najczęściej wymienia rodziców, a potem polityków, którzy według komentujących szukają łatwego kozła ofiarnego.

## 5. Co zbiera polubienia?

Wykres: odsetek komentarzy głównych z co najmniej 10 polubieniami, według podstawy zdania, n = 529.

Liczby: z 10 i więcej polubieniami jest 8,5% wszystkich komentarzy; z ironią 10,6%, bez ironii 7,5%; z badaniami 0% (0 z 20). Trzy najbardziej lubiane komentarze (1205–1758 polubień) nie mają żadnego uzasadnienia. Mediana polubień wynosi wszędzie 0.

**Wniosek:** Polubienia zbierają krótkie, często ironiczne riposty, a nie powoływanie się na badania. Większość komentarzy nie ma żadnego polubienia, więc o „popularności” decyduje kilkanaście wpisów. Najwyższy słupek, „autorytet” (18%), to tylko 2 z 11 komentarzy, więc go nie interpretujemy.

## 6. Czy w odpowiedziach dyskusja wygląda inaczej?

Wykres: słupki 100% (stanowisko w komentarzach głównych i w odpowiedziach), n = 713.

Liczby: odrzuca 62% w komentarzach i 51% w odpowiedziach; brak stanowiska 16% w komentarzach i 32% w odpowiedziach; ironia podobnie (32% i 35%).

**Wniosek:** W odpowiedziach ludzie rzadziej deklarują stanowisko, a częściej dopowiadają, żartują albo kłócą się o szczegóły. Uwaga: przy odpowiedziach model koduje stanowisko mniej trafnie (zgodność 74%, kappa 0,48).

## Jak to policzyliśmy

1270 komentarzy z YouTube. Kodowanie modelem `gpt-6-luna` według karty kodowej v3; 218 rzadkich stanowisk przeczytaliśmy i poprawiliśmy ręcznie. Walidacja na 50 komentarzach: zgodność z kodami ręcznymi 80–92%, kappa 0,65–0,77.
