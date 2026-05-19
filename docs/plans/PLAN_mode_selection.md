# Wybór trybu (Trening / Test)

## 1. Cel
Wyświetlenie dwóch opcji trybów nauki — **Trening** i **Test** — po wybraniu egzaminu. Użytkownik musi jasno zrozumieć różnice między trybami, aby móc podjąć świadomą decyzję.

## 2. Zakres
### Wchodzi w zakres:
- Wyświetlenie dwóch opcji: Trening i Test
- Krótki opis każdego trybu (rozróżniający)
- Przejście do odpowiedniego trybu po kliknięciu
- Wyświetlenie wybranego egzaminu (kontekst)
- Przycisk "Wstecz" do powrotu do wyboru egzaminu
- Stylizacja spójna z ekranem startowym i wyborem egzaminu: ciemne tło, jasny tekst, kontrastowe kafelki

### Nie wchodzi w zakres:
- Logika treningowa ani testowa — to realizowane w osobnych planach
- Ustawienia liczby pytań (Tier 2)
- Jakiekolwiek parametryzacje zaawansowane

## 3. Wymagania funkcjonalne
- **WF-1**: Na ekranie wyświetlane są dwie opcje trybu:
  - **Trening**: "Losowe pytania, natychmiastowa informacja zwrotna, bez limitu czasu"
  - **Test**: "40 pytań, 60 minut limit, nawigacja między pytaniami, podsumowanie na końcu"
- **WF-2**: Obok nazwy trybu wyświetlany jest krótki opis (1-2 zdania) wyjaśniający, czym się wyróżnia
- **WF-3**: Wybrany egzamin jest wyświetlany jako kontekst (np. "Egzamin: Rachunkowość i sprawozdawczość zakładu ubezpieczeń")
- **WF-4**: Po kliknięciu wybranego trybu — przejście do odpowiedniego widoku:
  - Trening → `TrainingMode` (z `selectedExam`)
  - Test → `TestMode` (z `selectedExam`)
- **WF-5**: Przycisk "Wstecz" wraca do ekranu wyboru egzaminu
- **WF-6**: Przejście do trybu jest natychmiastowe (przycisk aktywny od razu, bez dodatkowego potwierdzenia)

## 4. Wymagania niefunkcjonalne
- **Wydajność**: Przejście < 200ms
- **UX**: Użytkownik rozumie różnicę między trybami bez dodatkowych wyjaśnień
- **Dostępność**: Przyciski z wyraźnymi etykietami, kontrast zgodny z WCAG AA
- **Bezpieczeństwo**: Brak zbierania danych

## 5. Kontekst techniczny
### Komponenty:
- **`components/exams/ModeSelection.jsx`** (NOWY) — główny komponent wyboru trybu
  - Props: `selectedExam` (string: 'accounting' | 'law'), `onModeSelect(mode)`, `onBack()`
  - Stan wewnętrzny: brak (tryb wybrany natychmiast po kliknięciu)
  - Renderuje: opis wybranego egzaminu + dwa kafelki trybów + przycisk "Wstecz"
  - Stylizacja: ciemne tło, jasne teksty, kafelki kontrastowe, spójne z resztą aplikacji

### Definicja trybów (stałe):
```javascript
const MODES = [
  {
    id: 'training',
    name: 'Trening',
    description: 'Losowe pytania z natychmiastową informacją zwrotną, bez limitu czasu',
    icon: '🎯', // opcjonalny emoji/ikona
  },
  {
    id: 'test',
    name: 'Test',
    description: '40 pytań jak na prawdziwym egzaminie, 60 minut, nawigacja i podsumowanie',
    icon: '📝', // opcjonalny emoji/ikona
  }
];
```

### Stan aplikacji w App.jsx:
```javascript
const [selectedMode, setSelectedMode] = useState(null);
// 'training' | 'test' | null
```

### Nawigacja:
`ExamSelection` → kliknięcie trybu → `ModeSelection` → kliknięcie Trening/Test → odpowiedni komponent trybu

## 6. Kroki implementacji
1. **Utwórz komponent `ModeSelection.jsx`** (`src/components/exams/ModeSelection.jsx`):
   - Przyjmij props: `selectedExam`, `onModeSelect(mode)`, `onBack()`
   - Wyświetlaj nazwę wybranego egzaminu (z `selectedExam`)
   - Renderuj dwa kafelki z opisami trybów — kontrastowe na ciemnym tle
   - Przycisk "Wstecz" → `onBack()`

2. **Zaktualizuj `App.jsx`**:
   - Dodaj stan `selectedMode`
   - Dodaj logikę renderowania: gdy `currentScreen === 'modeSelection'`, renderuj `ModeSelection`
   - Po wybraniu trybu: `setSelectedMode(mode)` i przejście do `'training'` lub `'test'`
   - Po powrocie: `setCurrentScreen('examSelection')`

3. **Stylizacja**:
   - Spójność z designem ekranu wyboru egzaminu (kafelki, hover effects, ciemne tło)
   - Jasny tekst i ikony na ciemnym tle — kontrast zgodny z WCAG AA
   - Opisy trybów w formacie bullet-point lub krótkie akapity pod kafelkami

4. **Weryfikacja**:
   - Kliknięcie Trening → przechodzi do trybu Trening z wybranym egzaminem
   - Kliknięcie Test → przechodzi do trybu Test z wybranym egzaminem
   - Kliknięcie Wstecz → wraca do wyboru egzaminu
   - Sprawdź responsywność i kontrast na urządzeniach mobilnych

## 7. Kryteria akceptacji
- [ ] Na ekranie wyświetlane są dwa tryby z opisami
- [ ] Wybrany egzamin jest widoczny jako kontekst
- [ ] Po kliknięciu Trening przechodzi do trybu Trening
- [ ] Po kliknięciu Test przechodzi do trybu Test
- [ ] Przycisk "Wstecz" wraca do wyboru egzaminu
- [ ] Opisy trybów są zrozumiałe i wyróżniają różnice między trybami
- [ ] Ekran jest responsywny

## 8. Testy
### Testy manualne:
1. Po wybraniu egzaminu → kliknij tryb Trening → sprawdź przejście
2. Po wybraniu egzaminu → kliknij tryb Test → sprawdź przejście
3. Kliknij "Wstecz" → sprawdź powrót do wyboru egzaminu
4. Sprawdź, czy wybrany egzamin jest poprawnie wyświetlany jako kontekst

### Testy automatyczne (unit):
```js
import { render, screen, fireEvent } from '@testing-library/react';
import ModeSelection from './components/exams/ModeSelection';

test('wyświetla oba tryby z opisami', () => {
  render(<ModeSelection selectedExam="accounting" onModeSelect={() => {}} onBack={() => {}} />);
  expect(screen.getByText(/Trening/i)).toBeInTheDocument();
  expect(screen.getByText(/Test/i)).toBeInTheDocument();
});

test('wywołuje onModeSelect z "training" po kliknięciu Trening', () => {
  const handleSelect = jest.fn();
  render(<ModeSelection selectedExam="accounting" onModeSelect={handleSelect} onBack={() => {}} />);
  fireEvent.click(screen.getByText(/Trening/i));
  expect(handleSelect).toHaveBeenCalledWith('training');
});

test('wywołuje onModeSelect z "test" po kliknięciu Test', () => {
  const handleSelect = jest.fn();
  render(<ModeSelection selectedExam="accounting" onModeSelect={handleSelect} onBack={() => {}} />);
  fireEvent.click(screen.getByText(/Test/i));
  expect(handleSelect).toHaveBeenCalledWith('test');
});

test('wywołuje onBack po kliknięciu Wstecz', () => {
  const handleBack = jest.fn();
  render(<ModeSelection selectedExam="accounting" onModeSelect={() => {}} onBack={handleBack} />);
  fireEvent.click(screen.getByText(/Wstecz/i));
  expect(handleBack).toHaveBeenCalledTimes(1);
});
```

### Testy integracyjne:
1. Sprawdź pełny flow: ExamSelection → ModeSelection → odpowiedni tryb (z poprawnym wybranym egzaminem)
2. Sprawdź, czy przejście z powrotem i zmiana egzaminu skutkuje poprawnym stanem