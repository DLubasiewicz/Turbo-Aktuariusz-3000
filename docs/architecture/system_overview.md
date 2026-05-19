# System Overview - Turbo Aktuariusz 3000

## Cel systemu
System Turbo Aktuariusz 3000 ma na celu wspomaganie kandydatów na aktuariuszy w przygotowaniu do egzaminów KNF poprzez interaktywne quizy z natychmiastową informacją zwrotną, zwiększając efektywność nauki i redukując czas potrzebny na samodzielne sprawdzanie odpowiedzi w kluczu.

## Kontekst biznesowy
Projekt jest inicjatywą edukacyjną non-profit, skierowaną do osób przygotowujących się do egzaminów aktuariackich w Polsce („Rachunkowość i sprawozdawczość zakładu ubezpieczeń” oraz „Prawo ubezpieczeniowe i podatkowe”). Aplikacja jest całkowicie client-side, nie wymaga rejestracji ani płatności, a jej dystrybucja odbywa się przez GitHub Pages. Zakres MVP skupia się wyłącznie na trybie Trening, który będzie walidowany wśród rzeczywistych użytkowników przed rozwinięciem funkcjonalności trybu Test.

## Zakres systemu
System obejmuje:
- Frontend aplikacji SPA zbudowanej w React JS z Tailwind CSS
- Przechowywanie bazy pytań w localStorage (JSON)
- Zarządzanie stanem aplikacji przez React State (useState, useContext)
- Hosting statyczny na GitHub Pages
- Brak backendu, bazy danych serwerowej, uwierzytelniania i analityki poza podstawowym śledzeniem sesji lokalnej

## Główni użytkownicy i role
| Użytkownik | Rola | Cele |
|------------|------|------|
| Kandydat na aktuariusza | Użytkownik końcowy | Skuteczne przygotowanie do egzaminu poprzez rozwiązywanie pytań z natychmiastową informacją zwrotną |
| Solo Developer / Manager AI | Architekt i implementator | Dostarczenie MVP zgodnego ze Scope, zbieranie feedbacku, iteracyjny rozwój |

## Wysokopoziomowa architektura
Aplikacja jest architekturą jednostronicową (SPA) bez podziału na frontend/backend. Wszystka logika działa po stronie klienta, a dane przechowywane są lokalnie w przeglądarce.

### Diagram C4 Level 1 (System Context)
```mermaid
graph LR
    U[Użytkownik] -->|Używa| A[Turbo Aktuariusz 3000]
    A -->|Hosted on| GH[GitHub Pages]
    A -->|Przechowuje dane w| LS[localStorage przeglądarki]
```

### Diagram C4 Level 2 (Container)
```mermaid
graph LR
    subgraph Aplikacja[Turbo Aktuariusz 3000]
        direction TB
        Browser[Przeglądarka WWW]
        JS[React JS Application]
        LS[localStorage]
        Browser --> JS
        JS --> LS
    end
    U[Użytkownik] -->|Interakcja z UI| Browser
```

## Główne moduły systemu
1. **Header** – tytuł aplikacji i grafika retro
2. **ExamSelection** – wybór między dwoma egzaminami KNF
3. **ModeSelection** – wybór trybu (Trening/Test)
4. **TrainingMode** – obsługa trybu Trening: losowe pytania, natychmiastowy feedback, auto-przejście
5. **TestMode** – obsługa trybu Test: 40 pytań, timer 60 min, nawigacja, podsumowanie wyników
6. **QuestionDisplay** – komponent wyświetlania pojedynczego pytania
7. **AnswerOptions** – komponent prezentujący trzy opcje odpowiedzi (A/B/C)
8. **Timer** – zegar odliczający czas w trybie Test
9. **Navigation** – nawigacja między pytaniami (w przód/wstecz) w trybie Test
10. **ResultsSummary** – podsumowanie punktów po zakończeniu testu
11. **Footer** – informacje o źródle pytań i dacie aktualizacji
12. **custom hooks** – np. `useQuestions` do ładowania pytań z localStorage
13. **utils** – funkcje pomocnicze: `shuffleArray`, `calculateScore`

## Dane i odpowiedzialność za dane
- **Baza pytań**: przechowywana w plikach `src/data/prawo_pytania.json` i `src/data/rachunkowosc_pytania.json` oraz kopiowana do `localStorage` przy pierwszym uruchomieniu. Odpowiedzialność za aktualizację bazy leży przy deweloperze (manualna aktualizacja zgodnie z zmianami w egzaminach KNF).
- **Stan sesji**: bieżące pytanie, wybrane odpowiedzi, czas rozpoczęcia sesji, wybrany egzamin i tryb – przechowywane w React State (useState/useContext) i nie są trwale zapisywane między sesjami (zgodnie z wymogiem anonimowości).
- **Ustawienia użytkownika**: brak (aplikacja całkowicie anonimowa).

## Bezpieczeństwo
- Brak uwierzytelniania i autoryzacji – aplikacja jest dostępna publicznie bez ograniczeń.
- Dane użytkownika nie są zbierane ani przechowywane poza sesją przeglądarki (localStorage jest używane wyłącznie dla bazy pytań, nie dla danych osobowych).
- Aplikacja jest statyczna i hostowana na GitHub Pages, co eliminuje ryzyka związane z serwerem aplikacyjnym.
- Zaleca się regularne audyty zależności (npm audit) oraz aktualizacje pakietów w celu uniknięcia znanych luk.

## Ograniczenia architektoniczne
- **Brak backendu**: wszystkie operacje muszą być wykonywane po stronie klienta, co ogranicza złożoność operacji na danych (np. nie można wykonywać zapytań serwerowych).
- **localStorage jako jedyne źródło trwałości**: pojemność ograniczona (zazwyczaj 5-10 MB), wystarczająca na bazę pytań (kilkaset KB), ale nie nadaje się do przechowywania dużych ilości danych użytkownika.
- **Brak wsparcia dla trybu offline poza localStorage**: aplikacja wymaga początkowego załadowania, po czym działa całkowicie offline (ze względu na localStorage), ale aktualizacja bazy pytań wymaga ponownego wdrożenia.
- **Jednoplatformowa architektura webowa**: aplikacja działa w przeglądarkach zgodnych z standardami ES6+ oraz React 18.

## Założenia architektoniczne
1. Użytkownik korzysta z nowoczesnej przeglądarki (Chrome, Firefox, Safari, Edge) obsługującej moduły ES6 i React.
2. Baza pytań nie przekroczy 1 MB w formacie JSON, co zapewnia bezproblemowe działanie localStorage.
3. Ruch użytkownika jest ograniczony (projekt edukacyjny bez celów komercyjnych), więc nie są wymagane mechanizmy skalowania ani load balancing.
4. Aplikacja będzie rozwijana iteracyjnie, zaczynając od MVP (tryb Trening) i rozbudowywana na podstawie feedbacku.
5. Decyzje architektoniczne są dokumentowane w ADR (Architecture Decision Records) i są zgodne z zapisami w dokumencie SDD (Spec Driven Development).

## Powiązanie z SDD
Dokument ten jest pochodną dokumentacji biznesowej zawartej w katalogu `/docs/business` i stanowi część Spec Driven Development (SDD). Wszystkie decyzje architektoniczne powinny być zgodne z:
- `docs/business/tech_stack_choices.md` – wybór React + Tailwind + localStorage
- `docs/business/mvp_scope.md` – zakres MVP (tryb Trening jako pierwszy)
- `docs/business/job_to_be_done.md` – core job-to-be-done: natychmiastowa informacja zwrotna
- Plany w katalogu `/docs/plans/` traktowane są jako kontrakt implementacyjny.

Niezgodność z powyższymi dokumentami wymaga aktualizacji SDD przed wprowadzeniem zmian w kodzie.