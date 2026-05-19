# Workflow: plan

**Cel:** Utworzyć kompletny plan funkcjonalności SDD przed implementacją.

## Wejście

- opis funkcjonalności
- istniejące źródła prawdy repozytorium

## Wyjście

Kompletny plik:

```text
/docs/plans/PLAN_*.md
```

## Format

```text
PLAN_<nazwa_funkcjonalnosci>.md
```

np.:

```text
PLAN_user_registration.md
```

## Zasady

1. Jedna funkcjonalność = jeden plan.
2. Plan musi być mały i możliwy do wdrożenia jako samodzielny zakres.
3. Plan jest kontraktem implementacji.
4. Plan ma być jasny i jednoznaczny (brak nieprecyzyjnych zapisów)
5. Nie wolno wpisywać funkcji, których nie da się potwierdzić w dokumentacji lub kodzie

## Obowiązkowa struktura planu

```markdown
# Nazwa funkcjonalności

## 1. Cel
Opis biznesowy funkcjonalności.

## 2. Zakres
Co wchodzi / nie wchodzi w zakres.

## 3. Wymagania funkcjonalne
- ...
- ...

## 4. Wymagania niefunkcjonalne
- wydajność
- bezpieczeństwo
- UX

## 5. Kontekst techniczny
- komponenty
- API
- dane

## 6. Kroki implementacji
1. ...
2. ...
3. ...

## 7. Kryteria akceptacji
- ...
- ...

## 8. Testy
- unit
- integracyjne
```

## Proces

1. Przeczytaj wymaganie właściciela.
2. Sprawdź właściwe dokumenty: README.md, AGENTS.md, docs/business, docs/architecture, docs/tech, docs/ui
3. Zweryfikuj, czy zakres jest jedną małą funkcjonalnością.
4. Utwórz plik w docs/plans/PLAN_<nazwa>.md.
5. Wypełnij wszystkie sekcje struktury planu
6. W sekcji testów wskaż konkretne testy automatyczne i ręczne
7. Zakończ statusem: gotowe do review

## Rejestry

Po zatwierdzeniu planu można dodać go do:

```text
implemented_plans.md
```

jako:

```markdown
- [ ] docs/plans/PLAN_<nazwa>.md
```
