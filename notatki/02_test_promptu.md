# 02. Test promptu: drugie czytanie, tym razem z modelem

Etap 3, 10.12.2026. Model `gpt-6-luna`, te same 100 komentarzy co w [notatce 01](01_czytanie_probki.md). Liczby i kod: [`notebooks/04_test_promptu.ipynb`](../notebooks/04_test_promptu.ipynb), wyniki: `data/processed/test_v1.csv` … `test_v3.csv`.

Procent zgodności niewiele mówi sam w sobie. Ważne jest, **gdzie** model i człowiek się różnią i **kto ma rację**. Dlatego po każdym teście czytałem jeszcze raz wszystkie komentarze z niezgodnością w polu `stanowisko` (w v3: 22) i przy każdym zapisywałem jedno z trzech:

- **M**: model się myli, trzeba zmienić prompt;
- **C**: to ja się pomyliłem w kodach ręcznych;
- **?**: obie odpowiedzi da się obronić, czyli definicja jest nieostra.

---

## 1. v1: dwa wyraźne wzory błędów

**Cytaty.** 14 odpowiedzi ze 100 oznaczonych jako błędne, bo `evidence_quote` nie występował w tekście. Po przeczytaniu: w 7 różnica to tylko spacja albo nowa linia (to błąd sprawdzania, nie modelu), w 7 model skleił cytat z kilku miejsc i wstawił `[...]`. → **M**, reguła w prompcie: jeden ciągły fragment, bez skracania.

**Żartobliwe „przyznanie się”.** Tu przewidywanie z notatki 01 się sprawdziło, tylko w nieoczekiwany sposób. Model **rozpoznawał ironię**, ale potem dawał stanowisko `brak`, a nie `popiera`. Rozumował mniej więcej tak: „to żart, więc autor nic nie twierdzi”. Przykłady: 2 (demoniczne pokemony), 70 (szachy i królobójcy), 76 (FIFA i Messi). → **M**, reguła: żart, który „przyznaje”, że gry robią z ludzi groźnych, wyśmiewa tezę, więc `odrzuca`.

## 2. v2: poprawka, która zepsuła coś innego

W v2 oprócz dwóch reguł z v1 zawęziłem definicję ironii: „sam żart, przesada albo absurd to nie ironia”. Chciałem, żeby model nie dawał `ironia = tak` każdemu „xD”.

Efekt: cytaty prawie bez błędów, 2, 70 i 76 poprawione. Ale model **przestał widzieć ironię** w udawanych przyznaniach (16 Wiedźmin i egzorcysta, 71 warcaby, 53 Nameless King) i dawał im `brak` albo `niuansuje` (dosłowne „wkurzałem się” wziął za opis prawdziwej agresji). Stanowisko spadło z 80 do 73–75 na 100.

Wniosek dla mnie: **reguła o ironii i reguła o stanowisku są ze sobą połączone**. Udawane przyznanie się jest ironią właśnie dlatego, że to przesada. Zawężając ironię, wyłączyłem drugą regułę.

Przy okazji: v2 puściłem dwa razy i stanowisko różniło się w 9 komentarzach na 100. Od tej pory różnicę 2–3 punktów traktuję jako szum.

## 3. v3: drugie czytanie niezgodności

v3 to ironia z v1 i obie reguły z v2. Zgodność w stanowisku 78 na 100. Oto 22 niezgodności, pogrupowane:

**Model widzi stanowisko w żarcie o agresji (ja: `brak`, model: `odrzuca`), 8 przypadków.** 4 („ktoś uzna, że metoda naukowa powoduje agresję”), 19 (agresywne klikanie łapek), 37 (Tibia i krzesło), 44 (cytat z Hellsinga), 58 (ping 890), 65 (ciągnik z przyczepką), 75 („jak bardzo młody?”), 92 (It Takes Two). Sześć z ośmiu to odpowiedzi.
→ Przy 44 i 92 to **?**: żart da się czytać jako kpinę z tezy. Przy 58, 65 i 75 **M**: model dopowiada stanowisko do krótkiej odpowiedzi na podstawie komentarza nadrzędnego, chociaż ma kodować tylko odpowiedź.

**Ja widzę stanowisko, model nie (ja: `odrzuca`, model: `brak`), 7 przypadków.** 59, 64 i 82: podziękowanie za film albo „czy premier widział ten film?”; 46 i 69: krótkie żarty („wina szczepionek 😂”); 54 i 89: odpowiedzi.
→ 59, 64, 82 to **C**: wywnioskowałem stanowisko z tego, że autor popiera film. Ale w tekście nie ma tezy o grach. Ustalone w Issue #3: takie komentarze kodujemy `brak`. Dopisane do karty v3 jako uwaga dla kodujących ręcznie.
→ 46 i 69 to **?**: żart bez udawanego przyznania się, nie wiadomo, czy coś twierdzi.

**Niuansuje zamiast odrzuca, 3 przypadki.** 38 („politycy wywołują więcej agresji niż gry”), 53, 96 („gry powodują agresję, ale u rodziców”). → 38 i 96 **M**: model bierze dosłowne „gry powodują agresję” za częściowe poparcie. 53 to resztka problemu z v2: ironii nie widzi tu żadna wersja poza v1.

**Popiera → niuansuje, 2 przypadki (50, 99).** Model w v3 ani razu nie daje `popiera`. → **?** przy 99 (autor broni zdrowego grania, krytykuje nałogowe), **M** przy 50 (opisuje przypadek ze szkoły i nie dodaje zastrzeżeń).

**Niuansuje → brak, 2 przypadki (51, 91).** Obie wskazują media społecznościowe, a nie gry. → **?**.

**Podsumowanie drugiego czytania:** z 22 niezgodności 3 to moje błędy, 8 obie strony da się obronić, 11 to błędy modelu. Prawdziwa zgodność jest więc nieco wyższa niż 78, ale za to błędy modelu skupiają się w dwóch miejscach: **krótkie odpowiedzi** i **rzadkie kategorie** (`popiera`, `niuansuje`).

## 4. Czego nie zmieniłem w prompcie i dlaczego

- **Nie dopisałem reguły o krótkich odpowiedziach.** Dalsze poprawianie promptu na tych samych 100 komentarzach to dopasowywanie się do próbki: kolejna wersja wypadłaby lepiej tu, a niekoniecznie na reszcie.
- **Nie zmieniłem kodów ręcznych** (także 55, gdzie model ma rację co do podstawy). Wszystkie wersje promptu porównuję do tego samego wzorca. Poprawki zapisuję tutaj.

## 5. Co z tego wynika dla etapu 4

1. Do kodowania całości: **karta v3**.
2. **Walidacja na nowych 50 komentarzach,** kodowanych ręcznie bez patrzenia na wynik modelu, z nową zasadą o poparciu filmu.
3. **Ręczne czytanie wszystkich `niuansuje` i `popiera`** po kodowaniu całości; poprawki w osobnej kolumnie.
4. W analizie podawać zgodność osobno dla komentarzy głównych (56/69) i odpowiedzi (22/31).
