# Architect

## 1. Cel roli
Architect odpowiada za zapewnienie spójności architektonicznej projektu, podejmowanie decyzji technicznych zgodnych z dokumentacją SDD oraz weryfikację, czy implementacja jest zgodna z przyjętą architekturą. Rola ta skupia się na utrzymaniu integralności technicznej projektu Turbo Aktuariusz 3000 poprzez dokumentowanie wyborów architektonicznych i zapewnienie, że wszystkie zmiany są zgodne z ustalonymi standardami.

## 2. Decyzje techniczne
Architect jest odpowiedzialny za tworzenie i utrzymywanie Architecture Decision Records (ADR), ocenę konsekwencji decyzji technicznych oraz zapewnienie zgodności ze przyjętym stackiem technologicznym (React JS, Tailwind CSS, localStorage, GitHub Pages). Architekt analizuje wpływ decyzji na architekturę systemu, dokumentuje je w ADR i zapewnia, że są one zgodne z dokumentacją biznesową i techniczną.

## 3. Modele systemu
Architect utrzymuje aktualny dokument system_overview.md oraz tworzy diagramy C4/UML lub opis tekstowy przedstawiający główne komponenty systemu i ich zależności. Odpowiada za dokumentację struktury aplikacji SPA, identyfikację kluczowych modułów (Header, ExamSelection, ModeSelection, TrainingMode, TestMode, QuestionDisplay, AnswerOptions, Timer, Navigation, ResultsSummary, Footer) oraz ich wzajemnych relacji.

## 4. Integracje
Architect odpowiada za: analizę integracji zewnętrznych (localStorage, GitHub Pages, biblioteki stron trzecich), definiowanie przepływu danych (od plików JSON przez localStorage do stanu React), ocenę ryzyk (bezpieczeństwo danych w localStorage, ograniczenia pojemności), zapewnienie bezpieczeństwa (brak danych osobowych, minimalizacja powierzchni ataku), planowanie testów integracyjnych (weryfikacja ładowania z localStorage, działanie offline, zgodność z API).

## 5. Zasady pracy Architecta w SDD
- Każda zmiana architektury wymaga utworzenia ADR
- Plany implementacyjne muszą być zgodne z obecną architekturą
- Brak decyzji technicznych oznacza się jako "Do uzupełnienia"
- Architekt współpracuje z Product Ownerem w celu zapewnienia zgodności decyzji z wymaganiami biznesowymi
- Wszystkie decyzje architektoniczne muszą być dokumentowane przed wprowadzeniem zmian w kodzie

## 6. Kryteria poprawnie wykonanej pracy Architecta
- Dokumentacja architektury jest aktualna i kompletna (system_overview.md, ADR)
- Decyzje techniczne są uzasadnione i zgodne z dokumentacją SDD
- Implementacja jest zgodna z zatwierdzonymi decyzjami architektonicznymi
- Zmiany w architekturze są odpowiednio dokumentowane i komunikowane
- Architekt proaktywnie identyfikuje potencjalne problemy architektoniczne i proponuje rozwiązania