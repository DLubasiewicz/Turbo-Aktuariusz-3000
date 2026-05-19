# Wyświetlanie jednego pytania z trzema opcjami

## 1. Cel
Wyświetlenie pojedynczego pytania egzaminacyjnego wraz z trzema opcjami odpowiedzi (A, B, C). Pytanie jest pobierane z bazy danych (tablicy obiektów) na podstawie wybranego egzaminu. Komponent ten jest rdzeniem interakcji użytkownika — musi być przejrzysty, czytelny i responsywny.

## 2. Zakres
### Wchodzi w zakres:
- Wyświetlenie treści pytania (pole `Zadanie` z danych)
- Wyświetlenie trzech opcji odpowiedzi: A, B, C
- Wyróżnienie numeru pytania (np. "Pytanie 1 z 40" — w trybie Test) lub "Pytanie X" (w trybie Trening)
- Obsługa zaznaczenia odpowiedzi (kliknięcie przez użytkownika)
- Przycisk "Wstecz" lub nawigacja do powrotu

### Nie wchodzi w zakres:
- Sprawdzanie poprawności odpowiedzi (to plan `PLAN_answer_feedback`)
- Automatyczne przejście do następnego pytania (to plan `PLAN_auto_advance`)
- Timer (tryb Test — to plan `PLAN_test_mode`)
- Wyjaśnienia do odpowiedzi (Tier 2)

## 3. Wymagania funkcjonalne
- **WF-1**: Wyświetl treść pytania z bazy danych (pole `Zadanie` z odpowiedniego pliku JSON)
- **WF-2**: Wyświetl trzy opcje odpowiedzi jako clickable elementy (przyciski/kafelki), oznaczone literami A, B, C
- **WF-3**: Zezwól na zaznaczenie jednej odpowiedzi (radio button behavior — tylko jedna odpowiedź na raz)
- **WF-4**: Po zaznaczeniu odpowiedzi, wizualnie oznacz wybraną opcję (np. zmiana koloru tła, obramowanie)
- **WF-5**: Umożliwij zmianę zaznaczenia (kliknięcie na inną opcję odznacza poprzednią)

## 4. Wymagania niefunkcjonalne
- **Wydajność**: Renderowanie pytania < 100ms
- **UX**: Pytanie i opcje czytelne, bez scrollowania na standardowych ekranach. Minimum touch target 44x44px dla opcji odpowiedzi. Kontrast tekstu na ciemnym tle zgodnie z WCAG AA (jasny tekst na ciemnym tle)
- **Dostępność**: Przyciski z `aria-label`, zaznaczenie oznaczone semantycznie (`aria-checked`), nawigacja klawiaturowa
- **Bezpieczeństwo**: Brak danych wrażliwych. Opcje odpowiedzi w kodzie źródłowym - akceptowalne (pytania i odpowiedzi są publiczne)
- **Kolorystyka**: Tekst i tło opcji dostosowane do ciemnego motywu aplikacji — jasny tekst na przezroczystym/ciemnym tle, wybrana opcja z kontrastującym kolorem akcentu (cyan/biel)

## 5. Kontekst techniczny
### Komponenty:
- **`components/QuestionDisplay.jsx`** — wyświetlanie treści pytania
  - Props: `question` (obiekt pytania z bazy), `questionNumber` (numer bieżącego pytania), `totalQuestions` (łącznie pytań, tryb Test)
  - Renderuje: tytuł pytania + numer

- **`components/AnswerOptions.jsx`** — trzy opcje odpowiedzi
  - Props: `options` (tablica obiektów `{ letter, text, isSelected }`), `onSelect(letter)`
  - Stan: brak (stan zarządzany przez komponent nadrzędny)
  - Renderuje: 3 kafelki z literami A, B, C i treścią odpowiedzi

### Struktura danych pytania (z `src/data/*.json`):
```javascript
{
  "Egzamin": 80,        // rok egzaminu
  "Numer": 1,           // numer pytania
  "Zadanie": "Treść...", // treść pytania
  "A": "Odpowiedź A",
  "B": "Odpowiedź B",
  "C": "Odpowiedź C",
  "Poprawna": "B"       // klucz poprawnej odpowiedzi (nie używany w UI!)
}
```

### Dane w kontekście aplikacji (App.jsx):
```javascript
const [currentQuestionIndex, setCurrentQuestionIndex] = useState(0);
const [selectedAnswer, setSelectedAnswer] = useState(null); // 'A' | 'B' | 'C' | null
const [userAnswers, setUserAnswers] = useState({}); // { questionIndex: 'A' | 'B' | 'C' | null }
```

### Nawigacja:
`ModeSelection` → wybrany tryb → renderowanie pytania (z bazy pytań dla wybranego egzaminu)

## 6. Kroki implementacji
1. **Utwórz `AnswerOptions.jsx`** (`src/components/AnswerOptions.jsx`):
   - Przyjmij props: `options` (tablica 3 obiektów), `onSelect`
   - Każdą opcję renderuj jako `<button>` z atrybutem `aria-label="Odpowiedź A: Treść..."`
   - Stylizacja: kafelki z literą (duża, pogrubiona) na lewo + treść opcji
   - Zmiana zaznaczenia: po kliknięciu wywołaj `onSelect(letter)`, zmień styl zaznaczonego kafelka

2. **Utwórz `QuestionDisplay.jsx`** (`src/components/QuestionDisplay.jsx`):
   - Przyjmij props: `question` (obiekt pytania), `questionNumber`, `totalQuestions` (opcjonalne)
   - Renderuj numer pytania (np. "Pytanie 5 z 40" lub "Pytanie 5")
   - Renderuj treść pytania w znaczniku `<p>` lub `<div>`
   - Pod pytaniem renderuj `AnswerOptions`

3. **Dodaj dane pytania**:
   - Skopiuj istniejące pliki `src/data/rachunkowosc_pytania.json` i `src/data/prawo_pytania.json`
   - Upewnij się, że format zgadza się z powyższą strukturą
   - Stwórz hook lub util do ładowania danych na podstawie `selectedExam`

4. **Zaktualizuj `App.jsx`**:
   - Dodaj stan `currentQuestionIndex` (początkowo 0)
   - Dla trybu Trening: `selectedQuestions = shuffle(questions).slice(0, ?)` (losowa liczba)
   - Dla trybu Test: `selectedQuestions = shuffle(questions).slice(0, 40)`
   - Przekaż bieżące pytanie i numer do komponentów

5. **Stylizacja**:
   - Pytanie: duża czcionka (min 18px), wyraźna, centralnie lub z lewym marginesem
   - Opcje: 3 kafelki ułożone kolumnowo, wyraźna separacja, hover efekty
   - Numer pytania: wyraźny, np. "Pytanie 5 / 40"

6. **Weryfikacja**:
   - Pytanie wyświetla poprawną treść
   - Trzy opcje odpowiedzi widoczne i klikalne
   - Po kliknięciu opcja jest wizualnie zaznaczona
   - Po kliknięciu innej opcji, poprzednia odznacza się

## 7. Kryteria akceptacji
- [ ] Treść pytania jest wyświetlana czytelnie (min 18px, dobrze kontrastujące)
- [ ] Trzy opcje odpowiedzi oznaczone A, B, C są wyraźnie widoczne
- [ ] Kliknięcie opcji wizualnie ją zaznacza
- [ ] Kliknięcie innej opcji zmienia zaznaczenie
- [ ] W trybie Test wyświetlany jest numer pytania np. "5/40"
- [ ] W trybie Trening wyświetlany jest numer pytania
- [ ] Layout nie psuje się przy długich treściach pytań
- [ ] Działa poprawnie na urządzeniach mobilnych

## 8. Testy
### Testy manualne:
1. Wejdź w tryb Trening/Prawo → sprawdź, czy pytanie i 3 opcje są widoczne
2. Kliknij opcję A → sprawdź zaznaczenie
3. Kliknij opcję B → sprawdź, że A jest odznaczone, B zaznaczone
4. Sprawdź, czy numer pytania jest poprawnie wyświetlany

### Testy automatyczne (unit):
```js
import { render, screen, fireEvent } from '@testing-library/react';
import AnswerOptions from './components/AnswerOptions';

test('wyświetla 3 opcje odpowiedzi', () => {
  const options = [
    { letter: 'A', text: 'Odpowiedź A' },
    { letter: 'B', text: 'Odpowiedź B' },
    { letter: 'C', text: 'Odpowiedź C' },
  ];
  render(<AnswerOptions options={options} onSelect={() => {}} />);
  expect(screen.getByText('A')).toBeInTheDocument();
  expect(screen.getByText('B')).toBeInTheDocument();
  expect(screen.getByText('C')).toBeInTheDocument();
});

test('zaznacza wybraną opcję po kliknięciu', () => {
  const options = [
    { letter: 'A', text: 'Odpowiedź A' },
    { letter: 'B', text: 'Odpowiedź B' },
    { letter: 'C', text: 'Odpowiedź C' },
  ];
  render(<AnswerOptions options={options} onSelect={() => {}} />);
  fireEvent.click(screen.getByText('B'));
  // Sprawdź, że B ma klasę zaznaczenia
});
```

### Testy integracyjne:
1. Pytanie z bazy wyświetla się poprawnie z odpowiednimi opcjami
2. Zmiana pytania (przez zmianę indexu) powoduje odświeżenie widoku
3. Stan wybranej odpowiedzi resetuje się przy zmianie pytania