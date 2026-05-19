# Ładowanie pytań z localStorage

## 1. Cel
Zapewnienie, że pytania egzaminacyjne są dostępne offline za pomocą localStorage. Przy pierwszym uruchomieniu pytania są ładowane z plików JSON zawartych w bundlu aplikacji (stałe dane w `src/data/`) i zapisywane do localStorage. Przy kolejnych uruchomieniach pytania są odczytywane z localStorage, co zapewnia szybszy start i dostępność offline. Ten mechanizm stanowi fundament bazy danych aplikacji.

Wszystkie dane w localStorage stosują ciemny motyw aplikacji (nie dotyczy bezpośrednio pytania, ale komponenty renderujące pytania korzystają z ciemnego tła).

## 2. Zakres
### Wchodzi w zakresie:
- Hook `useQuestions` do zarządzania pytaniami
- Przy pierwszym uruchomieniu: kopiowanie pytań z plików JSON zawartych w bundlu do localStorage
- Przy kolejnych uruchomieniach: odczyt pytań z localStorage
- Filtrowanie pytań na podstawie wybranego egzaminu (`accounting` | `law`)
- Obsługa błędów: puste localStorage, brak miejsca, uszkodzone dane
- Resetacja bazy pytań (przywracanie do stanu z bundla)
- Wersjonowanie schematu danych w localStorage

### Nie wchodzi w zakresie:
- Losowanie pytań (to plan `PLAN_shuffle_questions`)
- System punktowania (to plan `PLAN_scoring_summary`)
- Wyświetlanie pytań w UI (to plan `PLAN_question_display`)
- Synchronizacja z serwerem (nie ma backendu)

## 3. Wymagania funkcjonalne
- **WF-1**: Przy pierwszym uruchomieniu aplikacji pytania z plików JSON (`rachunkowosc_pytania.json`, `prawo_pytania.json`) zostają zapisane do localStorage pod kluczem `turbo-aktuariusz-questions`
- **WF-2**: Przy kolejnych uruchomieniach pytania są odczytywane z localStorage (nie z plików JSON w bundlu)
- **WF-3**: Jeśli localStorage jest niedostępne: aplikacja wyświetla komunikat błędu na ciemnym tle: "Błąd: nie można wczytać pytań. Upewnij się, że przeglądarka obsługuje localStorage." (blokuje dalsze użycie)
- **WF-4**: Jeśli dane w localStorage są uszkodzone (nie parsowalne JSON, brak wymaganego schematu): automatyczne przywrócenie danych z bundla i nadpisanie localStorage
- **WF-5**: Hook `useQuestions` udostępnia:
  - `questions` — obiekt z pytaniami `{ accounting: [...], law: [...] }`
  - `loading` — stan ładowania (boolean)
  - `error` — obiekt błędu (null lub string)
  - `refreshQuestions()` — funkcja wymuszająca ponowne załadowanie z bundla
  - `getQuestionsByExam(examId)` — filtrowanie pytań po egzaminie
- **WF-6**: Klucz localStorage zawiera wersjonowane dane:
  ```json
  {
    "schemaVersion": 1,
    "updatedAt": "2026-05-11T00:00:00Z",
    "questions": {
      "accounting": [...],
      "law": [...]
    }
  }
  ```
- **WF-7**: Schemat danych w localStorage musi zawierać wystarczające informacje do migracji w przyszłości (pole `schemaVersion`)

## 4. Wymagania niefunkcjonalne
- **Wydajność**: Odczyt z localStorage < 10ms nawet przy 120+ pytaniach. Serializacja/deserializacja JSON nie może powodować zauważalnych opóźnień
- **Bezpieczeństwo**: Pytania zawierają tylko dane publiczne (pytania egzaminacyjne KNF) — brak danych wrażliwych. Nie wymaga szyfrowania
- **UX**: Jeśli ładowanie trwa > 1s, wyświetl loader na ciemnym tle
- **Kompatybilność**: localStorage musi być dostępny (wszystkie nowoczesne przeglądarki). Jeśli niedostępny — fallback z JSON bundlowanymi
- **Odporność na błędy**: Aplikacja nie crashuje gdy localStorage jest puste, pełne lub uszkodzone
- **Plik JSON**: Pytania przechowywane w `src/data/rachunkowosc_pytania.json` i `src/data/prawo_pytania.json` — format zgodny z oryginalnymi danymi KNF

## 5. Kontekst techniczny
### Struktura danych w localStorage:
```javascript
// localStorage key: "turbo-aktuariusz-questions"
{
  schemaVersion: 1,
  updatedAt: "2026-05-11T00:00:00Z",
  questions: {
    accounting: [
      { Egzamin: 80, Numer: 1, Zadanie: "...", A: "...", B: "...", C: "...", Poprawna: "B" },
      // ... 40+ pytań
    ],
    law: [
      { Egzamin: 81, Numer: 1, Zadanie: "...", A: "...", B: "...", C: "...", Poprawna: "A" },
      // ... 40+ pytań
    ]
  }
}
```

### Hook `useQuestions`:
```jsx
// src/hooks/useQuestions.js
const STORAGE_KEY = 'turbo-aktuariusz-questions';
const SCHEMA_VERSION = 1;

export const useQuestions = () => {
  const [questionsByExam, setQuestionsByExam] = useState({});
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  const loadQuestions = useCallback(async () => {
    try {
      setLoading(true);
      setError(null);

      const stored = localStorage.getItem(STORAGE_KEY);

      if (stored) {
        try {
          const parsed = JSON.parse(stored);
          if (parsed.schemaVersion === SCHEMA_VERSION && parsed.questions) {
            setQuestionsByExam(parsed.questions);
            setLoading(false);
            return;
          }
        } catch (parseError) {
          // Dane uszkodzone — przeładuj z bundla
        }
      }

      // Fallback: import z plików JSON w bundlu
      const [accountingData, lawData] = await Promise.all([
        import('../data/rachunkowosc_pytania.json'),
        import('../data/prawo_pytania.json'),
      ]);

      const newQuestions = {
        accounting: accountingData.default || accountingData,
        law: lawData.default || lawData,
      };

      const newData = {
        schemaVersion: SCHEMA_VERSION,
        updatedAt: new Date().toISOString(),
        questions: newQuestions,
      };

      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(newData));
      } catch (storageError) {
        // localStorage niedostępny lub pełny — kontynuuj z danymi z bundla
        setError('Przestrzeń localStorage jest niedostępna. Pytania będą dostępne tylko w tej sesji.');
      }

      setQuestionsByExam(newQuestions);
    } catch (err) {
      setError('Błąd ładowania pytań: ' + err.message);
    } finally {
      setLoading(false);
    }
  }, []);

  const refreshQuestions = useCallback(() => {
    localStorage.removeItem(STORAGE_KEY);
    loadQuestions();
  }, [loadQuestions]);

  const getQuestionsByExam = useCallback((examId) => {
    return questionsByExam[examId] || [];
  }, [questionsByExam]);

  useEffect(() => {
    loadQuestions();
  }, [loadQuestions]);

  return { questions: questionsByExam, loading, error, refreshQuestions, getQuestionsByExam };
};
```

### Integracja z `App.jsx`:
```jsx
// App.jsx
const { questions, loading, error, getQuestionsByExam } = useQuestions();

if (loading) return <LoadingSpinner />;
if (error) return <ErrorScreen message={error} onRetry={() => window.location.reload()} />;

// Przekaż pytania do odpowiednich komponentów
```

### Fallback bez localStorage:
Jeśli localStorage nie jest dostępne (tryb incognito, quota exceeded, wyłączony):
- Przechwycenie wyjątku w `try/catch`
- Pytania ładowane z bundla (pliki JSON) — działają normalnie w sesji
- Wyświetl komunikat informacyjny (banner na górze ekranu)
- Użytkownik może korzystać z aplikacji, ale pytania NIE będą przechowywane między sesjami

## 6. Kroki implementacji

1. **Utwórz hook `useQuestions.js`** (`src/hooks/useQuestions.js`):
   - Zdefiniuj stałe: `STORAGE_KEY`, `SCHEMA_VERSION`
   - Zaimplementuj `loadQuestions()`:
     - Najpierw sprawdź localStorage
     - Jeśli dane istnieją i wersja schematu jest aktualna → użyj z cache
     - Jeśli brak danych, uszkodzone lub nieaktualna wersja → zaimportuj z JSON, zapisz do localStorage
     - Obsłuż `try/catch` dla parsowania JSON i zapisu do localStorage
   - Zaimplementuj `refreshQuestions()` — wymuszone przeładowanie z bundla
   - Zaimplementuj `getQuestionsByExam(examId)` — filtrowanie po kluczu `accounting` lub `law`
   - Użyj `useCallback` dla stabilnych referencji
   - `useEffect(() => { loadQuestions(); }, [])` — ładowanie przy montowaniu

2. **Przetestuj import JSON**:
   - Sprawdź, czy `import('../data/rachunkowosc_pytania.json')` działa w Vite
   - W Vite: dynamiczny `import()` działa natywnie
   - Upewnij się, że dane z JSON mają oczekiwaną strukturę (Egzamin, Numer, Zadanie, A, B, C, Poprawna)

3. **Zintegruj z `App.jsx`**:
   - Dodaj `const { questions, loading, error, getQuestionsByExam } = useQuestions()`
   - Obsłuż stan `loading` — wyświetl spinner/loader na ciemnym tle
   - Obsłuż stan `error` — wyświetl komunikat błędu z przyciskiem "Spróbuj ponownie"
   - Przekaż odpowiednie pytania (z `getQuestionsByExam`) do komponentów trybów

4. **Utwórz komponent `LoadingSpinner.jsx`** (NOWY):
   - Prosty spinner/loader animowany
   - Wyświetlany podczas ładowania pytań
   - Spójny z ciemnym motywem (jasny spinner na ciemnym tle)

5. **Utwórz komponent `ErrorScreen.jsx`** (NOWY):
   - Wyświetla komunikat błędu
   - Przycisk "Spróbuj ponownie"
   - Spójny z ciemnym motywem

6. **Weryfikacja**:
   - Po pierwszym uruchomieniu: pytania zapisane w localStorage (sprawdź Application → Local Storage w DevTools)
   - Po odświeżeniu strony: pytania odczytywane z localStorage (brak opóźnień z importu JSON)
   - Po usunięciu localStorage (`localStorage.removeItem('turbo-aktuariusz-questions')`) i odświeżeniu: pytania przeładowane z bundla i zapisane ponownie
   - W trybie incognito z wyłączonym localStorage: aplikacja działa z komunikat ostrzegawczym
   - Sprawdź, czy `schemaVersion` pozwala na przyszłe migracje (zmiana wartości wymusi przeładowanie danych)

## 7. Kryteria akceptacji
- [ ] Przy pierwszym uruchomieniu pytania zapisane w localStorage pod kluczem `turbo-aktuariusz-questions`
- [ ] Dane w localStorage zawierają `schemaVersion`, `updatedAt`, `questions` z podziałem na `accounting` i `law`
- [ ] Przy kolejnych uruchomieniach pytania odczytywane z localStorage (nie z plików JSON)
- [ ] Po usunięciu localStorage pytania przeładowane z bundla i zapisane ponownie
- [ ] Filtrowanie pytań po egzaminie (`getQuestionsByExam`) zwraca poprawną tablicę
- [ ] Jeśli localStorage niedostępne: aplikacja działa z komunikat ostrzegawczym
- [ ] Jeśli dane uszkodzone: automatyczne przywrócenie z bundla
- [ ] Hook `useQuestions` zwraca `loading = true` podczas ładowania początkowego
- [ ] Hook `useQuestions` zwraca `error` gdy wystąpi błąd nieobsługiwany
- [ ] Funkcja `refreshQuestions()` wymusza ponowne załadowanie z bundla
- [ ] Ładowanie danych z plików `src/data/rachunkowosc_pytania.json` i `src/data/prawo_pytania.json` (nie z jednego `questions.json`)

## 8. Testy

### Testy manualne:
1. Otwórz aplikację po raz pierwszy → sprawdź localStorage w DevTools (klucz `turbo-aktuariusz-questions`)
2. Sprawdź strukturę zapisanych danych (schemaVersion, updatedAt, questions z podziałem)
3. Odśwież stronę → pytania odczytywane z localStorage (nie z importu JSON)
4. Usuń localStorage → odśwież → pytania ponownie załadowane z bundla i zapisane
5. Wyłącz localStorage w ustawieniach przeglądarki → sprawdź komunikat błędu
6. Kliknij "Spróbuj ponownie" → sprawdź, czy próbuje ponownie załadować
7. Sprawdź, czy `getQuestionsByExam('accounting')` zwraca tylko pytania rachunkowości
8. Sprawdź, czy `getQuestionsByExam('law')` zwraca tylko pytania prawa

### Testy automatyczne (unit):
```js
import { renderHook, act, waitFor } from '@testing-library/react';
import { useQuestions } from './hooks/useQuestions';

// Mock localStorage
const mockLocalStorage = (() => {
  let store = {};
  return {
    getItem: (key) => store[key] || null,
    setItem: (key, value) => { store[key] = value; },
    removeItem: (key) => { delete store[key]; },
    clear: () => { store = {}; },
    get length() { return Object.keys(store).length; },
    key: (index) => Object.keys(store)[index] || null,
  };
})();

Object.defineProperty(window, 'localStorage', { value: mockLocalStorage });

test('ładuje pytania z localStorage przy kolejnym uruchomieniu', async () => {
  const cachedData = JSON.stringify({
    schemaVersion: 1,
    questions: {
      accounting: [{ Egzamin: 80, Numer: 1, Zadanie: 'Test', A: 'A', B: 'B', C: 'C', Poprawna: 'B' }],
      law: [{ Egzamin: 81, Numer: 1, Zadanie: 'Test prawne', A: 'A', B: 'B', C: 'C', Poprawna: 'A' }],
    },
  });
  localStorage.setItem('turbo-aktuariusz-questions', cachedData);

  const { result } = renderHook(() => useQuestions());
  await waitFor(() => expect(result.current.loading).toBe(false));

  expect(result.current.questions.accounting).toHaveLength(1);
  expect(result.current.questions.law).toHaveLength(1);
});

test('łaaduje pytania z bundla gdy localStorage puste', async () => {
  localStorage.clear();

  const { result } = renderHook(() => useQuestions());
  await waitFor(() => expect(result.current.loading).toBe(false));

  expect(result.current.questions.accounting).toBeDefined();
  expect(result.current.questions.accounting.length).toBeGreaterThan(0);
  expect(result.current.questions.law).toBeDefined();
  expect(result.current.questions.law.length).toBeGreaterThan(0);
});

test('getQuestionsByExam zwraca pytania wybranego egzaminu', async () => {
  const { result } = renderHook(() => useQuestions());
  await waitFor(() => expect(result.current.loading).toBe(false));

  const accounting = result.current.getQuestionsByExam('accounting');
  const law = result.current.getQuestionsByExam('law');

  expect(Array.isArray(accounting)).toBe(true);
  expect(accounting.length).toBeGreaterThan(0);
  expect(Array.isArray(law)).toBe(true);
  expect(law.length).toBeGreaterThan(0);
});

test('getQuestionsByExam zwraca pustą tablicę dla nieistniejącego egzaminu', async () => {
  const { result } = renderHook(() => useQuestions());
  await waitFor(() => expect(result.current.loading).toBe(false));

  const unknown = result.current.getQuestionsByExam('unknown');
  expect(unknown).toEqual([]);
});

test('nie przepisuje danych gdy schemaVersion jest aktualny', async () => {
  const cachedData = JSON.stringify({
    schemaVersion: 1,
    questions: { accounting: [{ /* pytanie */ }] },
  });
  localStorage.setItem('turbo-aktuariusz-questions', cachedData);

  const { result } = renderHook(() => useQuestions());
  await waitFor(() => expect(result.current.loading).toBe(false));

  // Dane z localStorage powinny być użyte (nie nadpisane z bundla)
  expect(result.current.questions.accounting).toHaveLength(1);
});
```

### Testy integracyjne:
1. Sprawdź, czy pełny flow działa: App → useQuestions (loading) → ExamSelection z pytaniami
2. Sprawdź, czy wybór egzaminu powoduje załadowanie odpowiednich pytań (accounting vs law)
3. Sprawdź, czy po usunięciu localStorage i odświeżeniu dane są ponownie załadowane z bundla i zapisane
4. Sprawdź, czy uszkodzony JSON w localStorage powoduje przeładowanie z bundla
5. Sprawdź, czy wyłączone localStorage wyświetla komunikat błędu
