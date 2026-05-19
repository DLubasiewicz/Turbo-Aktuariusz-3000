# Sprawdzanie odpowiedzi i feedback (tryb Trening)

## 1. Cel
W trybie Trening użytkownik po zaznaczeniu odpowiedzi otrzymuje natychmiastową informację zwrotną: zielony ptaszek (✓) przy poprawnej odpowiedzi, czerwony krzyżyk (✗) przy błędnej z jednoczesnym podświetleniem poprawnej odpowiedzi. Celem jest przyspieszenie nauki dzięki błyskawicznemu feedbackowi.

## 2. Zakres
### Wchodzi w zakresie:
- Po zaznaczeniu odpowiedzi — natychmiastowa wizualna informacja zwrotna
- Poprawna odpowiedź oznaczona zielonym ptaszkiem (✓)
- Błędna odpowiedź oznaczona czerwonym krzyżykiem (✗) + podświetlenie poprawnej opcji
- Blokada możliwości zmiany odpowiedzi po zaznaczeniu (tryb Trening)

### Nie wchodzi w zakres:
- Automatyczne przejście do następnego pytania (to plan `PLAN_auto_advance`)
- System punktowania (to plan `PLAN_scoring_summary`)
- Tryb Test (tam feedback jest ukrywany — inny plan)

## 3. Wymagania funkcjonalne
- **WF-1**: Po kliknięciu opcji odpowiedzi, wszystkie trzy opcje zostają wizualnie zablokowane do dalszej edycji
- **WF-2**: Jeśli odpowiedź jest poprawna — wybrana opcja zostaje oznaczona zielonym tłem + ptaszek (✓)
- **WF-3**: Jeśli odpowiedź jest błędna — wybrana opcja oznaczona czerwoną (✗), a poprawna opcja podświetlona na zielono
- **WF-4**: Po udzieleniu odpowiedzi, wyświetlany jest komunikat: "Brawo! Poprawna odpowiedź" lub "Niestety, błędna. Poprawna odpowiedź to: X"
- **WF-5**: Stan `answered` dla bieżącego pytania zapobiega ponownemu kliknięciu opcji
- **WF-6**: Po udzieleniu odpowiedzi, przycisk "Dalej" (lub auto-przejście — patrz plan auto_advance) staje się aktywny

## 4. Wymagania niefunkcjonalne
- **Wydajność**: Informacja zwrotna pojawia się natychmiast (< 100ms od kliknięcia)
- **UX**: Wizualny feedback jest wyraźny i nieodwracalnie widoczny; użytkownik musi zobaczyć wynik zanim przejdzie dalej
- **Dostępność**: Kolory nie są jedynym nośnikiem informacji (ikony ✓/✗ + tekst)
- **Bezpieczeństwo**: Brak danych do zabezpieczania

## 5. Kontekst techniczny
### Komponenty:
- **`components/AnswerOptions.jsx`** — modyfikacja istniejącego komponentu (z planu `PLAN_question_display`):
  - Dodaj prop: `onAnswerSubmit(answerLetter, isCorrect)`, `isAnswered`, `correctAnswer`
  - Po kliknięciu opcji: wywołaj `onAnswerSubmit(letter, letter === correctAnswer)`, ustaw `isAnswered = true`
  - Renderowanie feedbacku: warunkowe klasy CSS w zależności od `isCorrect`/`isAnswered`

### Stan w komponentach:
```javascript
// W komponencie nadrzędnym (np. TrainingMode)
const [isAnswered, setIsAnswered] = useState(false);
const [selectedAnswer, setSelectedAnswer] = useState(null);
const [feedback, setFeedback] = useState(null); // 'correct' | 'incorrect' | null

const handleAnswerSelect = (letter) => {
  if (isAnswered) return;
  const isCorrect = letter === currentQuestion.Poprawna;
  setSelectedAnswer(letter);
  setFeedback(isCorrect ? 'correct' : 'incorrect');
  setIsAnswered(true);
};
```

### Kolorystyka feedbacku:
- Poprawna: `bg-green-500` / `text-white`, ikona ✓
- Błędna: `bg-red-500` / `text-white`, ikona ✗
- Poprawna (podświetlenie gdy użytkownik pomylił): `bg-green-200` / `border-green-500`
- Neutralna (niezaznaczona): `bg-gray-100` / `text-gray-800`

### Nawigacja:
W trybie Trening po udzieleniu odpowiedzi:
1. Wyświetl feedback (natychmiast)
2. Użytkownik widzi wynik
3. Po krótkim opóźnieniu (lub kliknięciu "Dalej") → przejście do następnego pytania (patrz `PLAN_auto_advance`)

## 6. Kroki implementacji
1. **Modyfikacja `AnswerOptions.jsx`**:
   - Dodaj prop `correctAnswer` (litera poprawnej odpowiedzi)
   - Dodaj prop `isAnswered` (blokada interakcji po udzieleniu odpowiedzi)
   - Po kliknięciu opcji: nie pozwól wybierać ponownie; wywołaj callback z informacją o poprawności

2. **Modyfikacja `QuestionDisplay.jsx`**:
   - Dodaj wyświetlanie komunikatu feedbacku pod opcjami odpowiedzi
   - Komunikat: "✅ Poprawna odpowiedź!" lub "❌ Niestety, błędna. Poprawna odpowiedź to: B"

3. **Modyfikacja komponentu trybu Trening** (`TrainingMode.jsx`):
   - Przechowuj stan `isAnswered`, `selectedAnswer`, `feedback`
   - Przekazuj odpowiednie propsy do `AnswerOptions` i `QuestionDisplay`
   - Zarządzaj przejściem do następnego pytania (po feedback + opóźnienie lub kliknięcie)

4. **Stylizacja feedbacku**:
   - Poprawna odpowiedź: zielone tło + biała czcionka + ✓
   - Błędna odpowiedź: czerwone tło + biała czcionka + ✗
   - Poprawna opcja podświetlona (gdy użytkownik pomylił): jasnozielone tło + zielona ramka

5. **Weryfikacja**:
   - Kliknięcie poprawnej odpowiedzi → zielony feedback
   - Kliknięcie błędnej odpowiedzi → czerwony feedback + podświetlenie poprawnej
   - Po zaznaczeniu nie można zmienić odpowiedzi
   - Feedback pojawia się natychmiast

## 7. Kryteria akceptacji
- [ ] Po zaznaczeniu poprawnej odpowiedzi wyświetlony jest zielony ptaszek ✓
- [ ] Po zaznaczeniu błędnej odpowiedzi wyświetlony jest czerwony krzyżyk ✗
- [ ] Przy błędnym wyborze poprawna odpowiedź jest podświetlona na zielono
- [ ] Po udzieleniu odpowiedzi nie można zmienić zaznaczenia
- [ ] Komunikat tekstowy informuje o poprawności odpowiedzi
- [ ] Feedback pojawia się natychmiast (< 100ms)
- [ ] Wyróżnienie kolorowe + ikona (dostępność — nie tylko kolor)

## 8. Testy
### Testy manualne:
1. Wybierz poprawną odpowiedź → zielony ✓
2. Wybierz błędną odpowiedź → czerwony ✗ + podświetlenie poprawnej
3. Po zaznaczeniu odpowiedzi, spróbuj zmienić → brak możliwości
4. Feedback pojawia się natychmiast po kliknięciu

### Testy automatyczne (unit):
```js
import { render, screen, fireEvent } from '@testing-library/react';

test('poprawna odpowiedź pokazuje zielony feedback', () => {
  // Ustaw AnswerOptions z correctAnswer='B'
  // Kliknij B
  // Sprawdź: B ma klasę 'correct', A i C nie mają 'correct'
});

test('błędna odpowiedź pokazuje czerwony feedback', () => {
  // Ustaw AnswerOptions z correctAnswer='B'
  // Kliknij A
  // Sprawdź: A ma klasę 'incorrect', B ma klasę 'correct-highlight'
});

test('po zaznaczeniu odpowiedzi nie można zmienić', () => {
  // Kliknij A, potem B
  // Sprawdź, że zaznaczona pozostaje A (lub ostatnie kliknięcie nie zmienia stanu)
});
```

### Testy integracyjne:
1. Pełny flow Trening: pytanie → odpowiedź → feedback → następne pytanie
2. Weryfikacja, czy stan feedbacku resetuje się przy zmianie pytania
3. Weryfikacja, czy w trybie Test feedback NIE jest wyświetlany (różnica między trybami)