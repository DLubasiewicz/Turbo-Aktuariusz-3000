# Losowanie pytań bez powtórzeń w sesji

## 1. Cel
Zapewnienie losowego wyboru pytań z bazy bez powtórzeń w ramach jednej sesji użytkownika, zarówno w trybie Trening jak i Test. Algorytm musi zapewnić równomierny rozkład prawdopodobieństwa i uniemożliwić pojawienie się tego samego pytania dwukrotnie w jednej sesji.

Pytania pochodzą z plików `src/data/rachunkowosc_pytania.json` i `src/data/prawo_pytania.json` załadowanych przez hook `useQuestions`, a nie z jednego pliku `data/questions.json` — każdy egzamin ma osobny plik.

## 2. Zakres
**Wchodzi w zakres:**
- Algorytm losowania Fisher-Yates zaimplementowany w utility `shuffleArray`
- Integracja z hookiem `useQuestions` zapewniająca dostęp do bazy pytań
- Śledzenie indeksów już użytych pytań w sesji za pomocą tablicy Set
- Resetowanie stanu losowania przy zmianie egzaminu lub restarcie sesji
- Dostosowanie zarówno do trybu Trening (nieograniczona liczba pytań, bez powtórzeń aż do wyczerpania bazy) jak i Test (dokładnie 40 unikalnych pytań)

**Nie wchodzi w zakres:**
- Trwałość użytych pytań między sesjami (reset przy odświeżeniu strony — celowa decyzja, aplikacja jest anonimowa)
- Algorytmy losowania inne niż Fisher-Yates
- Obsługa sytuacji gdy baza pytań jest mniejsza niż żądana liczba (w trybie Test zakładamy minimum 40 pytań na egzamin — to warunek danych wejściowych)
- Zapisywanie historii pytań między sesjami

## 3. Wymagania funkcjonalne
- **WF-1**: System musi losować pytania równomiernie z dostępnej puli (każde pytanie ma takie samo prawdopodobieństwo wylosowania)
- **WF-2**: Każde pytanie może pojawić się maksymalnie raz w jednej sesji
- **WF-3**: Przy zmianie egzaminu (z Rachunkowości na Prawo lub odwrotnie) następuje pełny reset listy użytych pytań
- **WF-4**: Przy restarcie sesji (ponowne wejście w tryb Trening/Test) następuje reset — nowa losowa sekwencja
- **WF-5**: W trybie Trening: po wyczerpaniu wszystkich pytań z danego egzaminu, system wyświetla komunikat "Wyczerpano wszystkie pytania" z opcją rozpoczęcia od nowa
- **WF-6**: W trybie Test: system dokładnie wybiera 40 unikalnych pytań (zakładając minimum 40 pytań w bazie dla danego egzaminu)

## 4. Wymagania niefunkcjonalne
- **Wydajność**: Algorytm losowania musi działać w czasie O(n) gdzie n to liczba pytań w bazie dla danego egzaminu (Fisher-Yates)
- **UX**: Brak widocznych opóźnień przy ładowaniu kolejnego pytania (< 50ms)
- **Bezpieczeństwo**: Brak możliwości przewidzenia kolejności pytań przez użytkownika (pseudolosowość z `Math.random` jest wystarczająca dla tej aplikacji)
- **Niezawodność**: System obsługuje pustą bazę pytań (komunikat błędu) oraz sytuację gdy baza jest mniejsza niż żądana liczba

## 5. Kontekst techniczny
### Komponenty i utility:
- **`utils/shuffleArray.js`** (NOWY/UDOSKONALONY) — funkcja losowania Fisher-Yates
- **`components/training/TrainingMode.jsx`** — wykorzystuje `shuffleArray` do przygotowania losowej kolejności pytań
- **`components/test/TestMode.jsx`** — wykorzystuje `shuffleArray` do wybrania 40 losowych pytań
- **`hooks/useQuestions.js`** — dostarcza pytania z bazy (patrz `PLAN_localStorage_questions.md`)

### Struktura danych pytania (z plików JSON):
```javascript
// Format w src/data/rachunkowosc_pytania.json i src/data/prawo_pytania.json
{
  "Egzamin": 81,
  "Numer": 1,
  "Zadanie": "Treść pytania...",
  "A": "Odpowiedź A",
  "B": "Odpowiedź B",
  "C": "Odpowiedź C",
  "Poprawna": "B"
}
```

### Algorytm Fisher-Yates:
```javascript
// src/utils/shuffleArray.js
export const shuffleArray = (array) => {
  const shuffled = [...array]; // nie mutujemy oryginału
  for (let i = shuffled.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [shuffled[i], shuffled[j]] = [shuffled[j], shuffled[i]];
  }
  return shuffled;
};
```

### Implementacja w trybie Trening:
```javascript
// W TrainingMode.jsx
const allQuestions = getQuestionsByExam(selectedExam); // z useQuestions
const [shuffledPool, setShuffledPool] = useState([]);
const [usedIndices, setUsedIndices] = useState(new Set());

// Przy inicjalizacji: przetasuj całą pulę
useEffect(() => {
  setShuffledPool(shuffleArray(allQuestions));
  setUsedIndices(new Set());
  setCurrentQuestionIndex(0);
}, [selectedExam]);

// Kolejne pytanie: weź następny z przetasowanej puli
const nextQuestion = shuffledPool[currentQuestionIndex];

// Gdy wyczerpano pulę:
if (currentQuestionIndex >= shuffledPool.length) {
  // Wyświetl komunikat "Wyczerpano wszystkie pytania"
  // Opcja "Zacznij od nowa" — ponowne tasowanie
}
```

### Implementacja w trybie Test:
```javascript
// W TestMode.jsx
const allQuestions = getQuestionsByExam(selectedExam); // z useQuestions

// Przy starcie testu: wylosuj 40 pytań
useEffect(() => {
  const shuffled = shuffleArray(allQuestions);
  const selected = shuffled.slice(0, 40);
  setTestQuestions(selected);
}, [selectedExam]);
```

### Reset stanu losowania:
- Przy zmianie `selectedExam` (z poziomu ExamSelection lub ModeSelection): reset `usedIndices` i ponowne tasowanie
- Przy restarcie sesji: zamknięcie i ponowne otwarcie komponentu trybu (ponowny `useEffect`)

### Nawigacja:
`ModeSelection` → Trening/Test → `TrainingMode`/`TestMode` → losowanie pytań → prezentacja

## 6. Kroki implementacji

1. **Utwórz/uzupełnij `utils/shuffleArray.js`** (NOWY utility):
   - Zaimplementuj algorytm Fisher-Yates
   - Funkcja nie mutuje oryginalnej tablicy (zwraca nową)
   - Dodaj komentarz wyjaśniający DLACZEGO Fisher-Yates (jednolity rozkład, O(n))

2. **Modyfikacja `TrainingMode.jsx`** (z planu `PLAN_auto_advance.md`):
   - Przy montowaniu (i przy zmianie egzaminu): przetasuj całą pulę pytań za pomocą `shuffleArray`
   - Wyświetlaj pytania po kolei z przetasowanej puli (zamiast losować za każdym razem)
   - Śledź indeks bieżącego pytania (`currentQuestionIndex`)
   - Gdy wyczerpano pulę: wyświetl komunikat z opcją restartu (ponowne tasowanie)

3. **Modyfikacja `TestMode.jsx`** (z planu `PLAN_test_mode.md`):
   - Przy starcie testu: przetasuj pytania z `shuffleArray` i wybierz pierwsze 40 za pomocą `slice(0, 40)`
   - Sprawdź, czy baza pytań zawiera min. 40 pozycji — jeśli nie, wyświetl ostrzeżenie
   - Przekaż 40 pytań do komponentów renderujących

4. **Integracja z `useQuestions` hook**:
   - `getQuestionsByExam(examId)` zwraca tablicę pytań
   - Ta tablica jest podawana do `shuffleArray` przed użyciem
   - Przy zmianie `examId` — reset i ponowne tasowanie

5. **Dodaj testy jednostkowe**:
   - `shuffleArray`: sprawdź, że zwraca tablicę tej samej długości, nie mutuje oryginału, zawiera te same elementy
   - Statystyczny test: wielokrotne tasowanie tej samej tablicy powinno dawać różne wyniki

6. **Weryfikacja**:
   - Trening: kolejne pytania się nie powtarzają aż do wyczerpania bazy
   - Test: dokładnie 40 unikalnych pytań
   - Zmiana egzaminu → resetuje pulę pytań
   - Odświeżenie strony → nowa losowa kolejność

## 7. Kryteria akceptacji
- [ ] W trybie Trening pytania nie się powtarzają aż do wyczerpania bazy danego egzaminu
- [ ] Po wyczerpaniu bazy wyświetlany jest komunikat z opcją restartu
- [ ] W trybie Test dokładnie 40 unikalnych pytań z wybranego egzaminu
- [ ] Przy zmianie egzaminu następuje reset historii pytań
- [ ] Przy odświeżeniu strony nowa losowa kolejność
- [ ] Algorytm Fisher-Yates zapewnia równomierny rozkład (test statystyczny)
- [ ] Brak widocznych opóźnień (< 50ms) przy ładowaniu pytania
- [ ] Obsługa pustej bazy pytań (komunikat błędu)
- [ ] Jednostkowy test `shuffleArray` przechodzi (poprawność permutacji)

## 8. Testy
### Testy unitarne:
- **shuffleArray.js:**
  - Test czy zwraca tablicę tej samej długości co wejście
  - Test czy nie modyfikuje tablicy wejściowej
  - Test czy wszystkie elementy wejściowej tablicy znajdują się w wyniku (permutacja)
  - Test dla tablicy pustej i jednoelementowej
  - Test statystyczny: wielokrotne tasowanie tej samej tablicy powinno dawać różne wyniki

- **TrainingMode.jsx:**
  - Test czy kolejne pytania nie się powtarzają
  - Test czy po wyczerpaniu puli wyświetlany jest komunikat
  - Test czy zmiana egzaminu resetuje pulę

- **TestMode.jsx:**
  - Test czy dokładnie 40 unikalnych pytań jest wybieranych z bazy
  - Test czy pytania są z jednego (wybranego) egzaminu

### Testy integracyjne:
1. Wejdź w tryb Trening, odpowiedz na 5+ pytań, sprawdź brak powtórzeń
2. Przejdź na drugi egzamin i wróć — historia pytań powinna być zresetowana
3. Wejdź w tryb Test — sprawdź dokładnie 40 unikalnych pytań
4. Odśwież stronę — kolejność pytań powinna być inna
5. Zmień tryb na Test z egzaminu z mniej niż 40 pytaniami — sprawdź ostrzeżenie

### Testy end-to-end (manualne):
1. Pełny flow Trening: 10+ pytań, sprawdzenie brak powtórzeń
2. Pełny flow Test: 40 pytań, zapis odpowiedzi, zakończenie — unikalne pytania

Status: Gotowe do review