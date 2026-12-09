# Ćwiczenie 8. Zgłoszenie u prowadzącego

**Cel:** zgłosić projekt w jednym wspólnym miejscu, żeby prowadzący miał linki do wszystkich zespołów, i dać prowadzącemu dostęp do waszego repozytorium.

> [!IMPORTANT]
> Zgłoszenie dodajecie w **repozytorium szablonu prowadzącego**, nie w swoim. Jeden komentarz na zespół.

## Kroki (jedna osoba z zespołu)

1. Otwórz [Issues w repozytorium szablonu](https://github.com/alblesniak/szablon-projektu/issues) i wybierz przypięte zgłoszenie **Zgłoszenia projektów**.
2. Na dole strony, w polu komentarza, wklej poniższy wzór i uzupełnij go.
3. Kliknij **Comment**.
4. Poprawki wprowadzasz przez edycję własnego komentarza: ⋯ → **Edit**. Nie dodawaj nowego komentarza.

```
**Zespół:** Imię Nazwisko (login), Imię Nazwisko (login)
**Temat:** „Lalka”: [warstwa, np. recepcja 2026] / własny temat: [jaki]
**Repozytorium:** https://github.com/...
**Strona (GitHub Pages):** https://....github.io/.../
**Pytanie badawcze w jednym zdaniu:** ...
**Materiał:** skąd teksty i ile mniej więcej
**Metody:** sieć / korpus / LLM / mapa
**Największy problem na dziś:** co nie działa albo czego nie wiecie
```

> [!NOTE]
> 👤 **Pracujesz w pojedynkę?** W polu **Zespół** wpisz tylko siebie i dopisz „w pojedynkę”, np. `Imię Nazwisko (login), w pojedynkę`.

## Prowadzący jako współpracownik (osoba A)

Dodajcie prowadzącego do swojego repozytorium tak samo jak osobę B w [ćwiczeniu 1](01_repozytorium.md#osoba-a-zaproszenie-osoby-b). Dzięki temu prowadzący może zakładać wam zadania w Issues i przygotowywać fragmenty notatników dopasowane do waszego projektu.

5. W **swoim** repozytorium kliknij **Settings** (1), po lewej **Collaborators** (2), a potem **Add people** (3). Jeśli pojawi się **Confirm access**, zobacz [Co jeśli…](09_co_jesli.md#confirm-access).

   ![Settings, Collaborators i Add people](img/01-6-collaborators.jpg)

6. Wpisz login `alblesniak` (4), wybierz konto prowadzącego z listy i kliknij **Add to repository** (5).

   ![Okno Add people: pole wyszukiwania i przycisk Add to repository](img/01-7-add-people.jpg)

> [!NOTE]
> Prowadzący nie zmienia waszych plików bez zapowiedzi. Propozycje przychodzą jako **Issues** albo **pull requesty**: przeglądacie je i akceptujecie sami.

## Na koniec zajęć (oboje)

- W swoim codespace: **Commit** i **Sync**.
- Na [github.com/codespaces](https://github.com/codespaces): ⋯ → **Stop codespace**.

✅ **Punkt kontrolny:** wasz komentarz jest widoczny pod zgłoszeniem prowadzącego, a linki w nim działają. W **Settings → Collaborators** na liście jest `alblesniak` (status „Pending invite”, dopóki prowadzący nie przyjmie zaproszenia, jest w porządku).

## Na następne zajęcia

1. Pola 1–4 karty projektu w `README.md`: pytanie i źródło dopasowane do waszego tematu.
2. `notebooks/01_pobranie.ipynb`: pobranie z waszego źródła, API albo scraper ([przepisy](../przepisy/README.md)).
3. `data/processed/teksty.csv`: tabela z waszymi tekstami, bez nicków.
4. Pola 5–6 karty projektu: szkic karty kodowej i planu walidacji.
5. Wszystko zapisane commitem i zsynchronizowane, zgłoszenie projektu uzupełnione.

[← Ćwiczenie 7](07_github_pages.md) · [Spis treści](README.md)
