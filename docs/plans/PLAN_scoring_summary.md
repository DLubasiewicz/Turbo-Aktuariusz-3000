# System punktowania i podsumowanie wyników

## 1. Cel
Implementacja systemu punktowania dla trybu Test w aplikacji Turbo Aktuariusz 3000, który nalicza punkty zgodnie z zasadą: +3 za poprawną odpowiedź, -2 za błędną odpowiedź, 0 za brak odpowiedzi. Po zakończeniu testu użytkownik zobaczy ekran podsumowania wyników zawierający punkty za każde zadanie, sumę punktów oraz informację czy zdał test (próg zdania: 60 punktów). Użytkownik ma możliwość cofnięcia się do testu i poprawienia odpowiedzi przed ostatecznym zakończeniem.

Ekran podsumowania jest stylizowany spójnie z resztą aplikacji — ciemne tło, jasny tekst, kontrastowe akcenty.

## 2. Zakres
**Wchodzi w zakres:**
- Obliczanie punktów za każde zadanie podczas trwania testu (na podstawie wybranych odpowiedzi)
- Przechowywanie stanu odpowiedzi użytkownika (w tym niezakończonych zadań)
- Obliczanie sumy punktów po zakończeniu testu
- Wyświetlanie ekranu podsumowania wyników (`ResultsSummary`) z:
  - Listą punktów za każde zadanie (poprawna / błędna / brak odpowiedzi)
  - Sumą punktów
  - Informacją o zdaniu / niezdaniu testu (próg: 60 punktów)
  - Przyciskiem "Powrót do testu" umożliwiającym nawigację z powrotem do ekranu testu w celu modyfikacji odpowiedzi
- Mechanizm cofania się do testu i modyfikowania już udzielonych odpowiedzi (z zachowaniem możliwości wielokrotnych zmian)
- Automatyczne przeliczanie punktów po każdej zmianie odpowiedzi

**Nie wchodzi w zakres:**
- Zapisywanie wyników między sesjami (brak konta użytkownika, localStorage służy tylko podczas bieżącej sesji)
- Wyświetlanie szczegółowych wyjaśnień do odpowiedzi (Tier 2)
- Historia wyników między różnymi sesjami testowymi
- System punktowania dla trybu Trening (natychmiastowy feedback bez sumowania punktów)

## 3. Wymagania funkcjonalne
- **WF-1**: System powinien naliczać +3 punkty za każdą poprawną odpowiedź wybraną przez użytkownika w trybie Test.
- **WF-2**: System powinien naliczać -2 punkty za każdą błędną odpowiedź wybraną przez użytkownika w trybie Test.
- **WF-3**: System powinien naliczać 0 punktów za pytania, na które użytkownik nie udzielił odpowiedzi w trybie Test.
- **WF-4**: System musi przechowywać stan odpowiedzi użytkownika dla każdego pytania (wybrana opcja lub brak odpowiedzi) w stanie komponentu `TestMode.jsx`.
- **WF-5**: Po zakończeniu testu (po odpowiedzi na wszystkie pytania lub upływie czasu w timery) system powinien obliczyć sumę punktów według zasad WF-1–WF-3.
- **WF-6**: Ekran podsumowania wyników (`ResultsSummary`) musi wyświetlać:
  - Dla każdego pytania: liczbę punktów zdobytych (+3, -2 lub 0) oraz informację czy odpowiedź była poprawna, błędna czy brak odpowiedzi
  - Suma punktów zdobytych w teście
  - Informację tekstową czy użytkownik zdał test (suma punktów >= 60) czy nie zdał
  - Przycisk "Powrót do testu" umożliwiający cofnięcie się z zachowaniem wszystkich wcześniej udzielonych odpowiedzi
- **WF-7**: Po powrocie do testu z ekranu podsumowania, użytkownik musi mieć możliwość zmiany swoich odpowiedzi na dowolne pytania, a system punktowania musi ponownie obliczyć sumę punktów na podstawie nowych odpowiedzi.
- **WF-8**: System musi zapewniać, że zmiany odpowiedzi w trakcie testu (przed zakończeniem) są natychmiastowo uwzględniane w stanie.

## 4. Wymagania niefunkcjonalne
- **Wydajność**: Obliczanie punktów i aktualizacja stanu odpowiedzi musi odbywać się bez zauważalnych opóźnień (< 100ms po zmianie odpowiedzi).
- **UX**: Ekran podsumowania musi być czytelny i dostępny (kontrast kolorów zgodny z WCAG AA, duże czcionki). Stylizacja na ciemnym tle, jasny tekst.
- **Wydajność renderowania**: Komponent `ResultsSummary` powinien być zoptymalizowany pod kątem ponownego renderowania — aktualizacja tylko przy zmianie odpowiedzi lub punktów.
- **Bezpieczeństwo**: Brak danych wrażliwych — stan odpowiedzi istnieje tylko w pamięci komponentu React.
- **Kod**: Zgodny z konwencjami z `AGENTS.md` (małe komponenty, jasne nazewnictwo, komentarze wyjaśniające DLACZEGO).

## 5. Kontekst techniczny
### Komponenty zaangażowane:
- **`components/test/TestMode.jsx`** — główny komponent trybu Test, zarządza stanem odpowiedzi i nawigacją między pytaniami
- **`components/QuestionDisplay.jsx`** — wyświetla pojedyncze pytanie i opcje odpowiedzi
- **`components/AnswerOptions.jsx`** — obsługuje wybór odpowiedzi przez użytkownika (wywołuje funkcję aktualizującą stan odpowiedzi)
- **`components/test/Timer.jsx`** — zarządza limitem czasu testu (60 minut)
- **`components/test/Navigation.jsx`** — przyciski nawigacji (następne, poprzednie, zakończ test)
- **`components/results/ResultsSummary.jsx`** (NOWY) — ekran podsumowania wyników

### Struktura danych pytania (z plików JSON):
```javascript
{
  "Egzamin": 81,        // rok egzaminu
  "Numer": 1,           // numer pytania
  "Zadanie": "Treść...", // treść pytania
  "A": "Odpowiedź A",
  "B": "Odpowiedź B",
  "C": "Odpowiedź C",
  "Poprawna": "B"       // klucz poprawnej odpowiedzi
}
```

### Stan zarządzania odpowiedziami (w `TestMode.jsx`):
```javascript
// Mapa: numer pytania (indeks) → wybrana opcja ('A' | 'B' | 'C' | null)
const [answers, setAnswers] = useState({});
// Przykład: { 0: 'A', 1: null, 2: 'C', ... }
```

### Logika obliczania punktów:
```javascript
function calculatePoints(question, selectedOption) {
  if (selectedOption === null) return 0;
  if (selectedOption === question.Poprawna) return 3;
  return -2;
}

function calculateTotal(questions, answers) {
  return questions.reduce((sum, q, index) => {
    return sum + calculatePoints(q, answers[index] || null);
  }, 0);
}

// Próg zdania: 60 punktów (z maksymalnych 120 przy 40 pytaniach po +3)
const isPassed = totalPoints >= 60;
```

### Przepływ danych:
1. Użytkownik wybiera odpowiedź w `AnswerOptions.jsx` → wywołuje `handleAnswerChange(index, option)` z `TestMode.jsx`
2. `TestMode.jsx` aktualizuje stan `answers` dla danego indeksu pytania
3. Po zakończeniu testu (przycisk "Oddaj" lub upływ czasu) → ustawia `showResults = true`
4. `ResultsSummary.jsx` otrzymuje:
   - `questions` — tablica 40 pytań
   - `answers` — mapa odpowiedzi
   - `onReturnToTest` — callback powrotu do testu
5. `ResultsSummary.jsx` oblicza punkty za każde pytanie i sumę, renderuje wynik
6. Po powrocie do testu stan `answers` jest zachowany — użytkownik może poprawić odpowiedzi

## 6. Kroki implementacji
1. **Analiza istniejącego stanu odpowiedzi w `TestMode.jsx`**:
   - Przejrzeć kod `TestMode.jsx` i związanych komponentów
   - Zidentyfikować, jak aktualnie przechowywane są odpowiedzi użytkownika

2. **Implementacja/logiki przechowywania odpowiedzi**:
   - Dodać `useState` lub `useReducer` w `TestMode.jsx` do przechowywania odpowiedzi
   - Struktura stanu: `{ [questionIndex]: 'A' | 'B' | 'C' | null }`
   - Stworzyć funkcję `handleAnswerChange(index, option)` aktualizującą stan

3. **Modyfikacja `AnswerOptions.jsx`**:
   - Upewnić się, że komponent wywołuje `onSelect` z odpowiednimi parametrami
   - W trybie Test: pozwalać na zmianę odpowiedzi i odznaczanie (bez blokady jak w Trening)
   - W trybie Test: brak komunikatu feedbacku (brak kolorów poprawności)

4. **Implementacja funkcji obliczających punkty**:
   - Utworzyć funkcję `calculatePointsForQuestion(question, selectedOption)`:
     - +3 jeśli `selectedOption !== null && selectedOption === question.Poprawna`
     - -2 jeśli `selectedOption !== null && selectedOption !== question.Poprawna`
     - 0 jeśli `selectedOption === null`
   - Utworzyć funkcję `calculateTotal(questions, answers)` — suma punktów

5. **Utworzenie komponentu `ResultsSummary.jsx`** (`src/components/results/ResultsSummary.jsx`):
   - Props: `questions`, `answers`, `onReturnToTest`, `onExit`
   - Obliczyć punkty za każde pytanie za pomocą `calculatePointsForQuestion`
   - Obliczyć sumę punktów
   - Określić wynik: zdał (suma >= 60) / nie zdał
   - Wyświetlić listę wyników dla każdego pytania
   - Wyświetlić sumę punktów i informację o zdaniu/niezdaniu
   - Przycisk "Powrót do testu" wywołujący `onReturnToTest`
   - Przycisk "Zakończ" wywołujący `onExit`

6. **Integracja `ResultsSummary` z `TestMode.jsx`**:
   - Dodać stan `showResults` w `TestMode.jsx`
   - Przycisk "Oddaj egzamin" i upływ czasu → ustawiać `showResults = true`
   - Warunkowo renderować: interfejs testu (`showResults === false`) lub `ResultsSummary` (`showResults === true`)
   - Przekazać niezbędne propsy do `ResultsSummary`

7. **Implementacja funkcji powrotu do testu**:
   - `handleReturnToTest` w `TestMode.jsx`: ustawić `showResults = false`
   - Stan odpowiedzi musi być zachowany
   - Użytkownik może poprawić dowolną odpowiedź, a punkty przeliczą się ponownie

8. **Dodanie blokady wyjścia**:
   - Użyć `window.onbeforeunload` gdy `isSubmitted === false`
   - Wyświetlić komunikat ostrzegawczy przy próbie zamknięcia/nawigacji

9. **Stylizacja**:
   - Ciemne tło, jasny tekst — spójne z resztą aplikacji
   - Kontrast zgodny z WCAG AA
   - Wyraźne oznaczenie zdań/niezdań
   - Responsive design

## 7. Kryteria akceptacji
- [ ] Po udzieleniu poprawnej odpowiedzi system nalicza dokładnie +3 punkty
- [ ] Po udzieleniu błędnej odpowiedzi system nalicza dokładnie -2 punkty
- [ ] Brak odpowiedzi = 0 punktów
- [ ] Ekran podsumowania wyświetla listę wszystkich pytań z punktami (+3/-2/0)
- [ ] Ekran podsumowania wyświetla sumę punktów
- [ ] Ekran podsumowania jasno informuje o zdaniu/niezdaniu (suma >= 60)
- [ ] Przycisk "Powrót do testu" wraca do testu z zachowanymi odpowiedziami
- [ ] Po powrocie użytkownik może zmieniać odpowiedzi, a punkty przeliczają się
- [ ] Zmiany odpowiedzi natychmiast aktualizują stan (bez konieczności ponownego zakończenia)
- [ ] Kod jest zgodny z konwencjami AGENTS.md
- [ ] Stylizacja spójna z resztą aplikacji (ciemne tło, jasny tekst)

## 8. Testy
### Testy jednostkowe
- **calculatePointsForQuestion()**:
  - Poprawna odpowiedź → +3
  - Błędna odpowiedź → -2
  - Brak odpowiedzi → 0
  - Zmiana odpowiedzi z błędna na poprawną → +3 (weryfikacja stanowości)

- **calculateTotal()**:
  - Wszystkie poprawne → 40 × 3 = 120 punktów
  - Wszystkie błędne → 40 × (-2) = -80 punktów
  - Wszystkie puste → 0 punktów
  - Mieszane → prawidłowa suma

- **ResultsSummary.jsx**:
  - Renderuje listę pytań z punktami
  - Wyświetla poprawną sumę
  - Wyświetla poprawną informację o zdaniu/niezdaniu
  - Przycisk powrotu wywołuje callback

### Testy integracyjne
- Symulacja pełnego testu: odpowiedzi → zakończenie → podsumowanie → powrót → zmiana odpowiedzi → ponowne podsumowanie
- Weryfikacja, czy wyniki się aktualizują po poprawkach
- Test z różnymi scenariuszami: wszystkie poprawne, wszystkie błędne, mieszane

> Ze względu na charakter client-side, testy przeprowadzane z React Testing Library / Vitest.
