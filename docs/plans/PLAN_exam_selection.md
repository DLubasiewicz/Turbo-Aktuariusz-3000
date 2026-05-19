# Wybór egzaminu

## 1. Cel
Umożliwienie użytkownikowi wyboru jednego z dwóch dostępnych egzaminów: "Rachunkowość i sprawozdawczość zakładu ubezpieczeń" lub "Prawo ubezpieczeniowe i podatkowe". Wybrany egzamin determinuje, z jakiej bazy pytań będzie korzystać użytkownik w dalszej części sesji.

## 2. Zakres
### Wchodzi w zakres:
- Wyświetlenie dwóch opcji egzaminów z pełnymi nazwami
- Wizualne oznaczenie aktualnie wybranego egzaminu (podświetlenie/zaznaczenie)
- Przycisk "Dalej" lub przejście automatyczne po wybraniu egzaminu do wyboru trybu
- Możliwość powrotu do ekranu startowego
- Wyświetlenie krótkiego opisu każdego egzaminu (co obejmuje)
- Wizualna hierarchia: najpierw wybór egzaminu, potem tryb
- Stylizacja spójna z ekranem startowym: ciemne tło, jasny tekst, kontrastowe kafelki

### Nie wchodzi w zakres:
- Wybór trybu (Trening/Test) — to osobny plan
- Jakakolwiek interakcja z pytaniami
- Personalizacja lub filtrowanie pytań

## 3. Wymagania funkcjonalne
- **WF-1**: Na ekranie wyświetlane są dwa przyciski/kafelki do wyboru egzaminu:
  - "Rachunkowość i sprawozdawczość zakładu ubezpieczeń" (Egzamin 1 - Rachunkowość)
  - "Prawo ubezpieczeniowe i podatkowe" (Egzamin 2 - Prawo)
- **WF-2**: Po kliknięciu na egzamin, jego nazwa/opcja zostaje wizualnie podświetlona (zaznaczona), aby użytkownik widział aktualny wybór
- **WF-3**: Po wybraniu egzaminu, aplikacja przechodzi do ekranu wyboru trybu (Trening/Test). Przejście następuje po kliknięciu przycisku "Dalej" lub automatycznie po kliknięciu na egzamin
- **WF-4**: Użytkownik może wrócić do ekranu startowego klikając przycisk "Wstecz" lub "Wróć"
- **WF-5**: Wybrany egzamin jest przekazywany dalej jako parametr (`selectedExam`) i używany do filtrowania pytań w kolejnych krokach
- **WF-6**: Wyświetlaj krótkie opisy egzaminów:
  - Rachunkowość: "Zadania z rachunkowości, sprawozdań finansowych i rachunku przepływów pieniężnych"
  - Prawo: "Zadania z prawa ubezpieczeniowego, podatkowego i działalności ubezpieczeniowej"

## 4. Wymagania niefunkcjonalne
- **Wydajność**: Przejście między ekranami < 200ms
- **UX**: Maksymalnie 2 kliknięcia od ekranu startowego do rozpoczęcia rozwiązywania pytań
- **Dostępność**: Przyciski z wyraźnymi etykietami, nawigacja klawiaturowa (Tab, Enter)
- **Bezpieczeństwo**: Brak — wybór egzaminu nie zbiera żadnych danych osobowych

## 5. Kontekst techniczny
### Komponenty:
- **`components/exams/ExamSelection.jsx`** (NOWY) — główny komponent wyboru egzaminu
  - Props: `onExamSelect(examId)`, `onBack()`
  - Stan wewnętrzny: `selectedExam` (null | 'accounting' | 'law')
  - Renderuje: dwa kafelki z opcjami egzaminów + przycisk "Dalej" + przycisk "Wstecz"
  - Stylizacja: kafelki na ciemnym tle z jasnym tekstem, spójna z ekranem startowym

### Dane egzaminów (stałe):
```javascript
const EXAMS = [
  {
    id: 'accounting',
    name: 'Rachunkowość i sprawozdawczość zakładu ubezpieczeń',
    shortName: 'Rachunkowość',
    description: 'Zadania z rachunkowości, sprawozdań finansowych i rachunku przepływów pieniężnych',
    dataFile: 'rachunkowosc_pytania.json',
  },
  {
    id: 'law',
    name: 'Prawo ubezpieczeniowe i podatkowe',
    shortName: 'Prawo',
    description: 'Zadania z prawa ubezpieczeniowego, podatkowego i działalności ubezpieczeniowej',
    dataFile: 'prawo_pytania.json',
  }
];
```

### Stan aplikacji w App.jsx:
```javascript
const [selectedExam, setSelectedExam] = useState(null);
// 'accounting' | 'law' | null
```

### Nawigacja:
`StartScreen` → kliknięcie przycisku "Rozpocznij" → `ExamSelection` → kliknięcie egzaminu → `ModeSelection` (z wybranym egzaminem)

### Struktura plików (nowe):
```
src/components/exams/ExamSelection.jsx
```

## 6. Kroki implementacji
1. **Utwórz komponent `ExamSelection.jsx`** (`src/components/exams/ExamSelection.jsx`):
   - Przyjmij props: `onExamSelect(examId)`, `onBack()`
   - Zdefiniuj stałą `EXAMS` z dwoma egzaminami (jak wyżej)
   - Renderuj dwa kafelki (buttons/cards) z nazwami egzaminów
   - Kafelki: ciemne tło z jasnym tekstem, efekt hover, obramowanie zaznaczenia
   - Podświetlaj wybrany egzamin (zmiana stylu po kliknięciu)
   - Przycisk "Dalej" aktywny tylko gdy wybrano egzamin
   - Przycisk "Wstecz" → wywoływanie `onBack()`

2. **Zaktualizuj `App.jsx`**:
   - Dodaj stan `selectedExam`
   - Dodaj logikę renderowania: gdy `currentScreen === 'examSelection'`, renderuj `ExamSelection`
   - Po wybraniu egzaminu: `setSelectedExam(examId)` i `setCurrentScreen('modeSelection')`
   - Po powrocie: `setCurrentScreen('start')`

3. **Stylizacja**:
   - Kafelki egzaminów: karty z opisem, hover effect, zaznaczenie obramowaniem/kolorem
   - Ciemne tło spójne z ekranem startowym (ciemnoniebieski/czarny gradient)
   - Jasny tekst na ciemnym tle — kontrast zgodny z WCAG AA
   - Responsywność: kafelki ułożone kolumnowo na mobile, równolegle na desktopie

4. **Weryfikacja**:
   - Kliknięcie egzaminu → podświetlenie + przycisk "Dalej" aktywny
   - Kliknięcie "Dalej" → przejście do ekranu wyboru trybu z przekazanym wybranym egzaminem
   - Kliknięcie "Wstecz" → powrót do ekranu startowego
   - Sprawdź kontrast tekstu na tle — zgodny z WCAG AA

## 7. Kryteria akceptacji
- [ ] Na ekranie widoczne są dwa egzaminy z pełnymi nazwami
- [ ] Każdy egzamin ma krótki opis
- [ ] Po kliknięciu egzaminu jest wizualnie zaznaczony (podświetlenie/obramowanie)
- [ ] Po kliknięciu "Dalej" przechodzi do ekranu wyboru trybu
- [ ] Przycisk "Wstecz" wraca do ekranu startowego
- [ ] Wybrany egzamin (`selectedExam`) jest przekazywany dalej w stanie aplikacji
- [ ] Ekran jest responsywny
- [ ] Nawigacja klawiaturowa działa (Tab między przyciskami, Enter aby wybrać)

## 8. Testy
### Testy manualne:
1. Otwórz aplikację → kliknij "Rozpocznij" → zweryfikuj, że widoczne są 2 egzaminy
2. Kliknij egzamin "Rachunkowość" → sprawdź, czy jest wizualnie zaznaczony
3. Kliknij "Dalej" → sprawdź, czy przechodzi do wyboru trybu z wybranym egzaminem
4. Kliknij "Wstecz" → sprawdź powrót do ekranu startowego
5. Powtórz dla egzaminu "Prawo"
6. Sprawdź, czy ekran działa poprawnie na telefonie (portret/landscape)

### Testy automatyczne (unit):
```js
import { render, screen, fireEvent } from '@testing-library/react';
import ExamSelection from './components/exams/ExamSelection';

test('wyświetla oba egzaminy', () => {
  render(<ExamSelection onExamSelect={() => {}} onBack={() => {}} />);
  expect(screen.getByText(/Rachunkowość i sprawozdawczość/i)).toBeInTheDocument();
  expect(screen.getByText(/Prawo ubezpieczeniowe i podatkowe/i)).toBeInTheDocument();
});

test('zaznacza wybrany egzamin', () => {
  render(<ExamSelection onExamSelect={() => {}} onBack={() => {}} />);
  const rachunkowosc = screen.getByText(/Rachunkowość/i);
  fireEvent.click(rachunkowosc);
  // Sprawdź zmianę klasy/stylu oznaczającego zaznaczenie
  expect(rachunkowosc.closest('button')).toHaveClass(/selected|active/);
});

test('wywołuje onExamSelect po kliknięciu egzaminu i przycisku Dalej', () => {
  const handleSelect = jest.fn();
  render(<ExamSelection onExamSelect={handleSelect} onBack={() => {}} />);
  fireEvent.click(screen.getByText(/Rachunkowość/i));
  fireEvent.click(screen.getByText(/Dalej/i));
  expect(handleSelect).toHaveBeenCalledWith('accounting');
});

test('wywołuje onBack po kliknięciu Wstecz', () => {
  const handleBack = jest.fn();
  render(<ExamSelection onExamSelect={() => {}} onBack={handleBack} />);
  fireEvent.click(screen.getByText(/Wstecz/i));
  expect(handleBack).toHaveBeenCalledTimes(1);
});
```

### Testy integracyjne:
1. Sprawdź pełny flow: Start → ExamSelection → ModeSelection (z poprawnym wybranym egzaminem)
2. Sprawdź, czy wracając i wybierając inny egzamin, stan się poprawnie aktualizuje
3. Sprawdź, czy po wybraniu egzaminu i przejściu do trybu, dane pytań odpowiadają wybranemu egzaminowi