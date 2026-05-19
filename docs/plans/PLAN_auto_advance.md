# Automatyczne przejście do następnego pytania

## 1. Cel
Automatyczne przejście do kolejnego pytania w trybie Trening po udzieleniu odpowiedzi. Eliminuje potrzebę ręcznego klikania przycisku "Dalej" i utrzymuje ciągły przepływ nauki. W trybie Trening nie ma limitu liczby pytań — użytkownik kontynuuje tak długo, jak chce.

## 2. Zakres
### Wchodzi w zakres:
- Automatyczne przejście do następnego pytania po krótkim opóźnieniu (po wyświetleniu feedbacku) w trybie Trening
- Losowanie następnego pytania z pozostałych niewykorzystanych pytań
- Wyświetlanie licznika pytań (np. "Pytanie 5") w trybie Trening
- Obsługa sytuacji, gdy nie ma więcej pytań (koniec sesji)

### Nie wchodzi w zakres:
- Nawigacja wstecz/do przodu (tryb Test) — to plan `PLAN_test_mode`
- Zapis stanu odpowiedzi między pytaniami (to plan `PLAN_scoring_summary`)
- Wybór liczby pytań w Trening (Tier 2)

## 3. Wymagania funkcjonalne
- **WF-1**: Po prawidłowym udzieleniu odpowiedzi (po wyświetleniu feedbacku) aplikacja automatycznie przechodzi do następnego pytania po krótkim opóźnieniu (~1500ms)
- **WF-2**: Następne pytanie jest losowo wybierane z pozostałych niewykorzystanych pytań (bez powtórzeń w ramach sesji)
- **WF-3**: Wyświetlaj licznik pytań w trybie Trening (np. "Pytanie 5" bez całkowitej liczby, ponieważ liczba nie jest z góry określona)
- **WF-4**: Jeśli nie ma więcej pytań w bazie dla danego egzaminu (wszystkie zostały rozwiązane), wyświetl ekran końcowy z komunikatem "Koniec pytań" i przyciskiem "Zacznij od nowa" lub "Wróć do wyboru egzaminu"
- **WF-5**: Użytkownik może anulować automatyczne przejście kliknięciem — np. przycisk "Pokaż następne pytanie" jest zawsze widoczny jako alternatywa

## 4. Wymagania niefunkcjonalne
- **Wydajność**: Przejście do następnego pytania < 100ms (po opóźnieniu)
- **UX**: Opóźnienie musi być wystarczające, aby użytkownik przeczytał feedback, ale nie zbyt długie (1-2 sekundy)
- **Bezpieczeństwo**: Brak danych do zabezpieczania

## 5. Kontekst techniczny
### Komponenty:
- **`components/training/TrainingMode.jsx`** (NOWY) — główny komponent trybu Trening
  - Props: `selectedExam` (wybrany egzamin), `onExit` (powrót do menu)
  - Stan wewnętrzny:
    ```javascript
    const [currentQuestionIndex, setCurrentQuestionIndex] = useState(0);
    const [isAnswered, setIsAnswered] = useState(false);
    const [selectedAnswer, setSelectedAnswer] = useState(null);
    const [shuffledQuestions, setShuffledQuestions] = useState([]);
    ```
  - Zawiera logikę automatycznego przejścia (useEffect z setTimeout)

### Logika automatycznego przejścia:
```javascript
useEffect(() => {
  if (isAnswered) {
    const timer = setTimeout(() => {
      if (currentQuestionIndex < shuffledQuestions.length - 1) {
        setCurrentQuestionIndex(prev => prev + 1);
        setIsAnswered(false);
        setSelectedAnswer(null);
      } else {
        // Koniec pytań — przejdź do ekranu końcowego sesji
      }
    }, 1500); // 1,5 sekundy opóźnienia
    return () => clearTimeout(timer);
  }
}, [isAnswered, currentQuestionIndex, shuffledQuestions]);
```

### Stylowanie (spójne z ciemnym motywem aplikacji):
- Ciemne tło kontenera pytania
- Jasny tekst pytania i opcji
- Licznik pytań w jasnym kolorze akcentowym (cyan)
- Kontrast zgodny z WCAG AA

### Nawigacja:
`ModeSelection` → Trening → `TrainingMode` → auto-przejście między pytaniami → Koniec (powrót do menu)

## 6. Kroki implementacji
1. **Utwórz `TrainingMode.jsx`** (`src/components/training/TrainingMode.jsx`):
   - Przyjmij props: `selectedExam`, `onExit`
   - Przy inicjalizacji załaduj pytania dla wybranego egzaminu i przetasuj
   - Zainicjalizuj `currentQuestionIndex = 0`
   - Renderuj: numer pytania + `QuestionDisplay` + `AnswerOptions`
   - Po odpowiedzi: wyświetl feedback (przez `AnswerOptions`) + przejdź automatycznie po opóźnieniu

2. **Utwórz `utils/shuffleArray.js`** (nowy utility):
   ```javascript
   export const shuffleArray = (array) => {
     const shuffled = [...array];
     for (let i = shuffled.length - 1; i > 0; i--) {
       const j = Math.floor(Math.random() * (i + 1));
       [shuffled[i], shuffled[j]] = [shuffled[j], shuffled[i]];
     }
     return shuffled;
   };
   ```

3. **Zaimplementuj logikę automatycznego przejścia**:
   - Użyj `useEffect` z `setTimeout`
   - Po udzieleniu odpowiedzi (`isAnswered === true`) uruchom timer
   - Po upływie ~1500ms zresetuj stan i przejdź do następnego pytania
   - Po ostatnim pytaniu → przejdź do ekranu końcowego sesji

4. **Dodaj licznik pytań**:
   - Wyświetl "Pytanie {currentQuestionIndex + 1}" pod pytaniem
   - Brak informacji o całkowitej liczbie pytań (bo tryb Trening nie ma ustalonej liczby)

5. **Dodaj przycisk "Zacznij od nowa"** na końcu sesji:
   - Resetuje stan i tasuje pytania ponownie
   - Powrót do pierwszego pytania

6. **Zaktualizuj `App.jsx`**:
   - Dodaj warunek renderowania: `currentScreen === 'training'` → renderuj `TrainingMode`
   - Przekaż `selectedExam` jako prop

7. **Przetestuj ręcznie**:
   - Kliknij odpowiedź → po ~1.5s przejście do następnego pytania
   - Odpowiedzi się nie powtarzają
   - Po wyczerpaniu pytań pojawia się ekran końcowy

## 7. Kryteria akceptacji
- [ ] Po udzieleniu odpowiedzi automatyczne przejście następuje po ~1.5s
- [ ] Feedback jest widoczny przez cały czas opóźnienia
- [ ] Następne pytanie jest losowe i się nie powtarza
- [ ] Licznik pytań działa poprawnie
- [ ] Po wyczerpaniu pytań wyświetlany jest ekran końcowy
- [ ] Przejście jest płynne (bez migotania)
- [ ] Brak przycisku "Dalej" — przejście jest w pełni automatyczne

## 8. Testy
### Testy manualne:
1. Rozpocznij trening → odpowiedz na pytanie → sprawdź auto-przejście
2. Sprawdź, czy pytania nie się nie powtarzają
3. Sprawdź licznik pytań
4. Odpowiedz na wszystkie pytania → sprawdź ekran końcowy

### Testy automatyczne:
```js
import { render, screen, fireEvent, act, waitFor } from '@testing-library/react';
import TrainingMode from './components/training/TrainingMode';

jest.useFakeTimers();

test('automatycznie przechodzi do następnego pytania po opóźnieniu', async () => {
  render(<TrainingMode selectedExam="accounting" onExit={() => {}} />);
  
  // Kliknij pierwszą odpowiedź
  fireEvent.click(screen.getByLabelText(/Odpowiedź A/));
  
  // Poczekaj na auto-przejście
  act(() => {
    jest.advanceTimersByTime(1500);
  });
  
  // Sprawdź, że numer pytania się zmienił
  expect(screen.getByText(/Pytanie 2/i)).toBeInTheDocument();
});

test('losuje pytania bez powtórzeń', async () => {
  render(<TrainingMode selectedExam="accounting" onExit={() => {}} />);
  const seenQuestions = new Set();
  // Iteruj przez kilka pytań i zbierz ID
  // Sprawdź brak duplikatów
});

test('wyświetla ekran końcowy po wyczerpaniu pytań', async () => {
  render(<TrainingMode selectedExam="accounting" onExit={() => {}} />);
  // Klikaj odpowiedzi aż do końca
  // Sprawdź ekran końcowy
});
```

### Testy integracyjne:
1. Pełny flow Trening od pierwszego do ostatniego pytania
2. Sprawdzenie, czy licznik pytań odpowiada rzeczywistej kolejności
3. Sprawdzenie, czy powrót do menu działa po zakończeniu sesji