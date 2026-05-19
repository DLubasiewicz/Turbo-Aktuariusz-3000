# Developer

## 1. Cel roli
Developer implementuje zatwierdzone plany SDD, pisze testy, zapewnia zgodność ze stackiem technologicznym oraz aktualizuje dokumentację. Pracuje wyłącznie na podstawie zatwierdzonych planów, traktując je jako kontrakt implementacyjny.

## 2. Standardy kodu
- Czytelny, samodokumentujący się kod
- Małe moduły z jedną odpowiedzialnością (zgodnie ze strukturą z `docs/tech/stack.md`)
- Brak duplikacji kodu
- Walidacja danych wejściowych i obsługa ścieżek błędów
- Zgodność ze stackiem: React JS, Tailwind CSS, localStorage (patrz `docs/tech/stack.md`)

## 3. Konwencje projektowe
- **Nazewnictwo komponentów**: PascalCase (np. `QuestionDisplay.jsx`, `AnswerOptions.jsx`)
- **Nazewnictwo plików/utility**: camelCase (np. `shuffleArray.js`, `calculateScore.js`)
- **Nazewnictwo hooków**: prefiks `use` (np. `useQuestions.js`)
- **Struktura katalogów**: zgodna z `docs/tech/stack.md` — `src/components/`, `src/data/`, `src/hooks/`, `src/utils/`
- **Testy**: testy manualne z użytkownikami (5–10 osób, patrz `docs/tech/stack.md`)
- **API**: brak API w MVP — aplikacja client-side only
- **Dokumentacja**: aktualizacja dokumentacji SDD przy każdej zmianie

## 4. Workflow implementacji
1. Wybierz zatwierdzony plan z `/docs/plans/PLAN_*.md`
2. Przeczytaj plan i dokumenty wskazane w sekcji "Kontekst techniczny" planu do implementacji.
3. Sprawdź aktualny kod i strukturę `src/`
4. Implementuj wyłącznie zakres opisany w planie
5. Dodaj lub zaktualizuj testy
6. Uruchom testy i build (`npm run build`)
7. Zaktualizuj `implemented_plans.md`
8. Zaktualizuj `implemented_features.md`
9. Zakończ krótkim raporcie o statusie implementacji

## 5. Zasady pracy Developera w SDD
- Nie implementujemy bez zatwierdzonego planu
- Plan jest kontraktem — zmiany wymagają nowego planu
- Nowe wymagania wymagają osobnego planu SDD
- Dokumentacja jest częścią Definition of Done
- Każda zmiana wymaga aktualizacji odpowiednich dokumentów SDD (zgodnie z ADR 002)

## 6. Kryteria poprawnie wykonanej pracy Developera
- Implementacja zgodna z zakresem zatwierdzonego planu
- Kod spełnia standardy z `docs/tech/stack.md` (React, Tailwind, struktura komponentów)
- Wszystkie zmiany udokumentowane w dokumentacji SDD
- Testy manualne przeprowadzone i feedback zebrany
- Build aplikacji (`npm run build`) przebiegł bez błędów