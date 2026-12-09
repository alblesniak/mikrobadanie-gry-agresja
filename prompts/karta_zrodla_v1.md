# Karta źródła: komentarze pod filmem „Agresja to wina gier?”

Wersja: v1 · Data rozpoznania: 2026-12-09 · Zespół: Albert Leśniak

| Pole | Co wpisać | Wasza odpowiedź |
|---|---|---|
| Co pobieramy | rodzaj tekstów i jednostka analizy (komentarz, recenzja, rozdział…) | wszystkie komentarze główne i odpowiedzi pod jednym filmem; jednostka: komentarz |
| Skąd | serwis i dokładny adres (film, wątek, książka) | YouTube, [„Agresja to wina gier?”](https://www.youtube.com/watch?v=qgzB7Pkx0kg), kanał Uwaga! Naukowy Bełkot, publikacja 19.10.2026 |
| Droga | gotowy plik / API / scraping / ręcznie, jedno zdanie: dlaczego ta | oficjalne API z kluczem (YouTube Data API v3): serwis przewiduje tę drogę, scraping stron YouTube odpada |
| Dokumentacja ✋ | link do oficjalnej dokumentacji API albo opisu eksportu | [commentThreads.list](https://developers.google.com/youtube/v3/docs/commentThreads/list) (komentarze główne), [comments.list](https://developers.google.com/youtube/v3/docs/comments/list) z `parentId` (odpowiedzi), [videos.list](https://developers.google.com/youtube/v3/docs/videos/list) (metadane filmu) |
| Klucz lub konto | czy potrzebne, gdzie je założyć, nazwa sekretu w Codespaces | klucz API z Google Cloud ograniczony do YouTube Data API v3; sekret `YOUTUBE_API_KEY` w Codespaces ([przepis 2](../docs/przepisy/02_youtube.md), części A i B) |
| Limity ✋ | ile zapytań lub rekordów dziennie, ile kosztuje jedno zapytanie | 10 000 jednostek dziennie na projekt; każde zapytanie o komentarze to 1 jednostka i do 100 rekordów; całość to ok. 13 zapytań o komentarze główne i po jednym na każdy komentarz z odpowiedziami, razem kilkaset jednostek |
| Regulamin ✋ | link i jedno zdanie o automatycznym pobieraniu (cytat) | [Zasady dla deweloperów YouTube API](https://developers.google.com/youtube/terms/developer-policies): API to droga przewidziana przez serwis; obowiązują zasady przechowywania danych |
| robots.txt ✋ | czy ścieżki, które pobieramy, są dozwolone (tylko przy scrapingu) | nie dotyczy: korzystamy z API, nie pobieramy stron |
| Dane osobowe | jakie (nicki, nazwiska, zdjęcia) i jak je pseudonimizujemy | nicki i kanały autorów; nicków nie zapisujemy w tabeli, zostaje `user_id` (identyfikator kanału); surowe odpowiedzi API tylko w `data/raw/` |
| Prawa autorskie | czy teksty są chronione; co publikujemy (krótkie cytaty, dane zbiorcze) | komentarze są tekstami ich autorów; pełne teksty tylko w prywatnym repozytorium, na zewnątrz dane zbiorcze i krótkie cytaty |
| Przechowywanie ✋ | gdzie i jak długo trzymamy surowe dane (np. YouTube: usunąć lub odświeżyć po 30 dniach) | według zasad dla deweloperów dane z API usuwamy albo pobieramy od nowa po 30 dniach; data pobrania w dzienniku decyzji i w kolumnie `data_pobrania` |
| Próbka na start | ile rekordów (5–20) i jak wybrane | 100 komentarzy głównych (1 zapytanie), potem całość |
| Czego czat nie był pewien | co Copilot podał bez pewności i jak to sprawdziliście | karta przygotowana bez czatu; liczby komentarzy sprawdzone zapytaniem `videos.list` 9.12.2026 |

## Wniosek

Materiał da się pobrać w całości przez oficjalne API w kilka minut. Ograniczenie: widzimy tylko komentarze, których YouTube nie usunął ani nie ukrył.

Zmiany w karcie notujcie w dzienniku decyzji w `README.md`.
