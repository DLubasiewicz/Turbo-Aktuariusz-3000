# Workflow: implement

**Cel:** Zaimplementować funkcjonalność dokładnie zgodnie z zatwierdzonym planem SDD.

## Wejście

Jeden zatwierdzony plik:

```text
docs/plans/PLAN_*.md
```

## Wyjście

- Kod zgodny z planem
- Testy adekwatne do ryzyka zmiany
- Aktualizacja implemented_plans.md
- Aktualizacja implemented_features.md

## Zasady

1. Implementacja zgodna z planem
2. Nie implementuj bez planu
3. Plan jest kontraktem. Nie rozszerzaj zakresu bez decyzji właściciela.
4. Jeśli podczas implementacji pojawia się nowy wymóg, zapisz go jako osobny plan albo poproś o decyzję właściciela.
5. Po implementacji oznacz plan jako wykonany w implemented_plans.md
6. Po implementacji opisz funkcjonalność w implemented_features.md

## Proces

1. Przeczytaj cały plik docs/plans/PLAN_*.md
2. Przeczytaj dokumenty wejściowe wskazane w sekcji "Kontekst techniczny"
3. Sprawdź aktualny kod przed edycją.
4. Zaimplementuj tylko kroki z sekcji "Kroki implementacji"
5. Dodaj lub zaktualizuj testy opisane w sekcji "Testy"
6. Uruchom wymagane komendy z planu, minimum: npm test i npm run build
7. Zaktualizuj rejestry:
   - w implemented_plans.md ustaw plan jako [x]
   - dodaj plan do implemented_features.md i dodaj lub zaktualizuj opis funkcjonalności

Ma to wyglądać przykładowo tak:

```markdown
## User Registration
- status: DONE
- plan: PLAN_user_registration.md
- opis: użytkownik może założyć konto
```

8. Zakończ raportem
