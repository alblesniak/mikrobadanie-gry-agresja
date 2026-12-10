# Notatki badawcze

Tu jest to, czego nie widać w kodzie: jak czytaliśmy komentarze, co z tego czytania wynikło i dlaczego prompt wygląda tak, a nie inaczej. Kod i liczby są w notatnikach, a decyzje w skrócie w dzienniku w [README](../README.md#dziennik-decyzji).

| Plik | Co zawiera | Kiedy |
|---|---|---|
| [01_czytanie_probki.md](01_czytanie_probki.md) | wywód z czytania 100 komentarzy: obserwacje, kategorie, decyzje do promptu | etap 2 (Issue #2) |
| [02_test_promptu.md](02_test_promptu.md) | drugie czytanie: niezgodności model–człowiek i zmiany v1 → v2 → v3 | etap 3 (Issue #3) |
| [kody_reczne_100.md](kody_reczne_100.md) | tabela kodów ręcznych 100 komentarzy z uwagami (to samo co `data/processed/kody_reczne.csv`) | etap 2 |

## Jak robiliśmy notatki

Czytanie było podzielone na trzy przejścia. Każde dało inny rodzaj notatki.

1. **Swobodne czytanie (planujcie ok. 1,5 godziny na 100 komentarzy).** Czytamy po kolei, bez kategorii. Przy każdym komentarzu, który coś mówi, zapisujemy numer i jedno zdanie: co autor robi (żartuje, opowiada o sobie, przywołuje badanie, atakuje polityka). Bez oceniania, kto ma rację.
2. **Grupowanie (ok. 1 godzina).** Przeglądamy zapiski i łączymy podobne w grupy. Każda grupa dostaje nazwę roboczą i 2–3 numery komentarzy jako przykłady. Tu powstają kandydaci na kategorie, a część z nich odpada (zob. „Czego nie zrobiliśmy kategorią” w notatce 01).
3. **Kodowanie ręczne całej setki (ok. 2 godzin).** Każdy komentarz dostaje wartości ze szkicu kategorii i uwagę, jeśli coś było trudne. Trudne przypadki trafiają do osobnej listy: na nich potem testujemy model.

**Zasady zapisu:**
- komentarze oznaczamy numerem z `probka_czytanie.csv`, nigdy nickiem;
- cytujemy krótko (kilka–kilkanaście słów), tylko tyle, ile potrzeba, żeby było widać, o co chodzi;
- oddzielamy to, co jest w tekście („autor pisze, że grał w GTA”), od naszej interpretacji („to argument z własnego doświadczenia”);
- liczby podajemy zawsze z mianownikiem („24 z 58”, nie „dużo”).

## Ile czytać

- **Do zbudowania kategorii: 100 komentarzy wystarczyło.** Ostatnia nowa wartość kategorii pojawiła się w 66. komentarzu, potem były już tylko kolejne przykłady. Jeśli w waszym materiale nowe rodzaje pojawiają się do końca setki, dobierzcie kolejne 50.
- **Losowo, ze wszystkich komentarzy,** nie najnowsze i nie najpopularniejsze. Pierwsza próbka z etapu 1 miała tylko najnowsze komentarze główne i nie było w niej odpowiedzi.
- **Do testu promptu: ta sama setka,** bo mamy już kody ręczne. Ale wynik na niej jest zawyżony: na tych tekstach budowaliśmy kategorie i poprawialiśmy prompt.
- **Do walidacji: nowa próba 50 komentarzy,** kodowana ręcznie zanim zobaczymy wynik modelu (pole 6 karty projektu).
- **Po kodowaniu całości:** ręcznie czytamy wszystkie komentarze z rzadkich kategorii (`niuansuje`, `popiera`), bo w nich model myli się najczęściej, a dla pytania badawczego są najważniejsze.
