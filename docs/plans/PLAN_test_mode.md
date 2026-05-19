# Implementacja trybu Test z timerem i nawigacją

## 1. Cel

Umożliwić kandydatom na aktuariuszy przejście egzaminu w warunkach symulujących realny egzamin: 40 losowych pytań z bazy danego egzaminu (nie z dwóch naraz!), 60-minutowy timer odliczający od prawej góry, możliwość nawigacji między pytaniami, brak informacji zwrotnej podczas rozwiązywania, a na koniec podsumowanie z wynikiem i oceną zdania. Ekran testu musi utrzymywać spójność wizualną z resztą aplikacji — ciemne tło, jasny tekst, duża czytelność zegara.

## 2. Zakres

**Wchodzi w zakres:**
- Tryb Test z dokładnie 40 pytaniami z wybranego egzaminu (nie 20+20 z dwóch!)
- Timer 60 minut odliczający w prawym górnym rogu ekranu
- Timer zmieniający kolor na czerwony/pulsacyjny w ostatnich 10 minutach
- Nawigacja między pytaniami: przód/tył + numerowanie pytań
- Zaznaczanie, zmiana i odznaczanie odpowiedzi w dowolnym momencie
- Automatyczny zapis stanu odpowiedzi przy zmianie pytania
- Przycisk "Oddaj egzamin" w prawym dolnym rogu
- Modal z potwierdzeniem przed oddaniem egzaminu
- Blokada opuszczania strony bez potwierdzenia (onbeforeunload)
- Ekran podsumowania wyniku po oddaniu egzaminu lub upływie czasu
- Stylizacja spójna z resztą aplikacji: ciemne tło, jasny tekst, kontrastowe akcenty

**Nie wchodzi w zakres:**
- Pytania z dwóch egzaminów naraz (to osobne egzaminy wybierane na etapie wyboru egzaminu)
- Wyjaśnienia do odpowiedzi
- Zapisywanie wyników między sesjami
- Autoryzacja użytkowników
- Dostosowanie czasu (zawsze 60 minut)
- Animacje zaawansowane

## 3. Wymagania funkcjonalne

- **WF-1**: Po wybraniu trybu Test z ekranu wyboru egzaminu, aplikacja losuje dokładnie 40 pytań z bazy danego egzaminu (accounting LUB law)
- **WF-2**: Timer rozpoczyna odliczanie od 60:00 i wyświetla się w prawym górnym rogu ekranu w formacie MM:SS
- **WF-3**: Timer zmienia kolor na czerwony/pulsacyjny po 50 minucie (ostrzeżenie o kończącym się czasie)
- **WF-4**: Timer wyświetla dodatkowy efekt wizualny (np. subtelną wibrację/pulsowanie) w ostatnich 30 sekundach
- **WF-5**: Użytkownik może nawigować do dowolnego pytania klikając numer w pasku nawigacji
- **WF-6**: Przyciski "Poprzednie"/"Następne" pozwalają na sekwencyjną nawigację
- **WF-7**: Odpowiedzi można zaznaczać, zmieniać i odznaczać w dowolnym momencie testu
- **WF-8**: System automatycznie zapisuje stan odpowiedzi przy zmianie pytania
- **WF-9**: Przycisk "Oddaj egzamin" jest widoczny na stałe w prawym dolnym rogu
- **WF-10**: Po kliknięciu "Oddaj egzamin" wyświetlany jest modal z potwierdzeniem
- **WF-11**: Modal zawiera tekst: "Czy na pewno chcesz oddać egzamin? Ta akcja jest nieodwracalna."
- **WF-12**: Próba zamknięcia/odłączenia strony przed oddaniem egzaminu wyświetla ostrzeżenie (`onbeforeunload`)
- **WF-13**: Po oddaniu egzaminu lub upływie czasu — przejście do ekranu podsumowania
- **WF-14**: Egzamin kończy się automatycznie gdy timer osiągnie 0:00

## 4. Wymagania niefunkcjonalne

- **Wydajność**: Timer musi być precyzyjny do 1 sekundy. UI nie może się zacinać. Renderowanie pytań i nawigacji < 100ms
- **Bezpieczeństwo**: Nie przechowujemy danych osobowych, wszystko w pamięci przeglądarki (React State)
- **UX**:
  - Przycisk "Oddaj egzamin" widoczny na stałe (sticky) w prawym dolnym rogu
  - Timer duży i czytelny (min 24px), widoczny od razu
  - Aktualne pytanie oznaczone na ciemnym tle w nawigacji
  - Odpowiedzi BEZ feedbacku wizualnego (brak zielonych/czerwonych znaczników) w trakcie testu
  - Ciemne tło, jasny tekst — kontrast zgodny z WCAG AA (min 4.5:1)

## 5. Kontekst techniczny

**Komponenty:**
- `components/test/TestMode.jsx` — główny komponent trybu Test
  - Props: `selectedExam` (wybrany egzamin), `onExit` (powrót do menu), `onFinish(results)`
  - Stan wewnętrzny: `questions[]`, `currentQuestionIndex`, `answers{}`, `timeRemaining`, `showResults`
  - Zawiera timer, nawigację, logikę zapisu odpowiedzi

- `components/test/QuestionDisplay.jsx` — wyświetla treść pytania i numerację
  - Props: `question`, `questionNumber`, `totalQuestions` (stałe 40)
  - Zwraca: numer pytania + treść + `AnswerOptions`

- `components/AnswerOptions.jsx` (wspólny z trybem Trening) — lista odpowiedzi
  - Props: `options`, `selectedOption`, `onSelect`, `disabled` (false w Test)
  - W trybie Test: brak feedbacku kolorowego, zaznaczenie widoczne ale bez poprawnej odpowiedzi

- `components/test/Timer.jsx` — odliczanie 60 minut
  - Props: `initialSeconds` (3600), `onTimeUp`
  - Zwraca: format MM:SS, zmiana koloru po 50 min, pulsowanie po 59:30

- `components/test/Navigation.jsx` — nawigacja między pytaniami
  - Props: `currentIndex`, `totalQuestions`, `onNavigate`
  - Zawiera: przycisk "Poprzednie", numery pytań (klikalne), przycisk "Następne"

- `components/results/ResultsSummary.jsx` — ekran podsumowania (patrz `PLAN_scoring_summary.md`)
  - Props: `questions`, `answers`, `onReturnToTest`, `onExit`

**Dane (z `useQuestions` hook — patrz `PLAN_localStorage_questions.md`):**
```javascript
// Pytania z bazy dla wybranego egzaminu
// Format z pliku JSON:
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

**Stan (React State w `TestMode.jsx`):**
```javascript
const [questions, setQuestions] = useState([]); // 40 wylosowanych pytań
const [currentQuestionIndex, setCurrentQuestionIndex] = useState(0);
const [answers, setAnswers] = useState({}); // { 0: 'A', 1: null, 2: 'C', ... }
const [timeRemaining, setTimeRemaining] = useState(60 * 60); // w sekundach
const [isSubmitted, setIsSubmitted] = useState(false);
const [showResults, setShowResults] = useState(false);
```

**Stylowanie (ciemny motyw, spójny z resztą aplikacji):**
- Tło: ciemnoniebieski/czarny gradient
- Tekst pytania: biały, min 18px
- Timer: duży rozmiar (min 32px), jasnoczerwony w ostatnich 10 min
- Nawigacja: kolor akcentowy cyan na ciemnym tle
- Odpowiedzi: jasne kafelki na ciemnym tle, podświetlenie zaznaczenia kolorem cyan/biel

**Nawigacja:**
`ModeSelection` → Test → `TestMode` → (odpowiedzi + nawigacja) → `ResultsSummary` lub powrót

## 6. Kroki implementacji

1. **Utwórz `components/test/TestMode.jsx`** — główny komponent trybu Test:
   - Przyjmij props: `selectedExam`, `onExit`
   - Załaduj pytania z `useQuestions` hook (lub z API `getQuestionsByExam`)
   - Wylosuj 40 pytań za pomocą `shuffleArray` i `slice(0, 40)`
   - Zaimplementuj timer 60 minut za pomocą `setInterval`
   - Podczas upływu czasu → przejście do `ResultsSummary`
   - Podczas "Oddaj egzamin" → przejście do `ResultsSummary`
   - Przekaż pytania, timer, nawigację do komponentów podrzędnych

2. **Utwórz `components/test/Timer.jsx`** (NOWY):
   - Przyjmij props: `initialSeconds` (3600), `onTimeUp`
   - Użyj `useEffect` + `setInterval` do odliczania co sekundę
   - Wyświetl czas w formacie `MM:SS`
   - Po 50 minucie (`timeRemaining <= 600`): zmień kolor na czerwony
   - Po 59:30 (`timeRemaining <= 30`): dodaj animację pulsowania (CSS keyframe)

3. **Utwórz `components/test/Navigation.jsx`** (NOWY):
   - Przyjmij props: `currentIndex`, `totalQuestions` (40), `onNavigate(index)`
   - Wyświetl numery pytań w jednym rzędzie (np. 1-40 w dwóch rzędach po 20)
   - Oznacz aktualne pytanie (podświetlenie)
   - Oznacz odpowiedź na pytanie (kolorowy znacznik)
   - Przyciski "Poprzednie" i "Następne"

4. **Modyfikacja `components/AnswerOptions.jsx`**:
   - Działa tak samo jak w trybie Trening
   - KLUCZOWA RÓŻNICA: brak blokady po wyborze — użytkownik może zmieniać odpowiedź
   - Brak komunikatu feedbacku (poprawna/błędna)
   - Opcja odznaczenia (kliknięcie na już zaznaczoną opcję odznacza ją)

5. **Utwórz `components/results/ResultsSummary.jsx`** (NOWY):
   - Props: `questions`, `answers`, `onReturnToTest`, `onExit`
   - Oblicz punkty za każde pytanie: +3, -2, lub 0
   - Wyświetl listę pytań z wynikami
   - Wyświetl sumę punktów i informację o zdaniu/niezdaniu (próg: 60 pkt)
   - Przycisk "Powrót do testu" (wraca bez resetowania odpowiedzi)
   - Przycisk "Zakończ" (wraca do ekranu startowego)

6. **Dodaj modal potwierdzenia**:
   - Przycisk "Oddaj egzamin" otwiera modal: "Czy na pewno chcesz oddać egzamin?"
   - Przyciski "Tak, oddaj" i "Cofnij"
   - Po potwierdzeniu → oblicz wyniki → pokaż `ResultsSummary`

7. **Dodaj `onbeforeunload` handler**:
   - Gdy `isSubmitted === false`, blokuj przypadkowe zamknięcie strony

8. **Zaktualizuj `App.jsx`**:
   - Dodaj renderowanie: `currentScreen === 'test'` → `TestMode`
   - Przekaż `selectedExam` jako prop

9. **Stylizacja**:
   - Ciemne tło spójne z resztą aplikacji
   - Jasny tekst na ciemnym tle
   - Timer duży i czytelny
   - Responsywność — na mobile nawigacja pytań rozwijana w pionie

## 7. Kryteria akceptacji

- [ ] Egzamin zawiera dokładnie 40 pytań z WYBRANEGO egzaminu (nie 20+20 z dwóch!)
- [ ] Timer 60 minut odlicza od prawej górnego rogu
- [ ] Timer zmienia kolor po 50 minucie
- [ ] Animacja zegara w ostatnich 30 sekundach
- [ ] Nawigacja między pytaniami (przód/tył + numery pytań) działa poprawnie
- [ ] Odpowiedzi można zaznaczać, zmieniać i odznaczać
- [ ] Stan odpowiedzi jest zapisywany automatycznie
- [ ] Brak informacji zwrotnej (✓/✗) podczas testu
- [ ] Przycisk "Oddaj egzamin" widoczny na stałe w prawym dolnym rogu
- [ ] Modal potwierdzenia przed oddaniem egzaminu
- [ ] Ostrzeżenie przy próbie zamknięcia strony bez oddania egzaminu
- [ ] Po oddaniu egzaminu / upływie czasu → podsumowanie wyników
- [ ] Stylizacja spójna z resztą aplikacji (ciemne tło, jasny tekst, kontrast)
- [ ] Ekran responsywny

## 8. Testy

### Testy manualne:
1. Wybierz egzamin i tryb Test → sprawdź, czy to 40 pytań z WYBRANEGO egzaminu
2. Sprawdź, czy timer odlicza od 60:00
2. Sprawdź, czy timer na 50 minucie zmienia kolor
3. Sprawdź, czy można nawigować między pytaniami (przód/tył, numery pytań)
4. Sprawdź, czy można zmieniać odpowiedzi
5. Sprawdź, czy brak feedbacku (żadnych ✓/✗) podczas testu
6. Kliknij "Oddaj egzamin" → sprawdź modal potwierdzenia
7. Potwierdź → sprawdź podsumowanie wyników
8. Sprawdź przycisk "Powrót do testu" → czy wraca z zachowanymi odpowiedziami
9. Sprawdź, czy próba zamknięcia strony bez oddania egzaminu wyświetla ostrzeżenie
10. Poczekaj na upływ 60 minut → sprawdź, czy test kończy się automatycznie

### Testy automatyczne (unit):
```js
import { render, screen, fireEvent, act } from '@testing-library/react';
import { useQuestions } from './hooks/useQuestions';

jest.useFakeTimers();

test('TestMode wyświetla dokładnie 40 pytań z wybranego egzaminu', () => {
  // Mock useQuestions z danymi dla jednego egzaminu
  // Sprawdź, że wyświetlone jest 40 pytań, nie 80
});

test('Timer odlicza od 60 minut', () => {
  const { getByText } = render(<Timer initialSeconds={3600} />);
  expect(getByText('60:00')).toBeInTheDocument();
  act(() => { jest.advanceTimersByTime(60000); });
  expect(getByText('59:00')).toBeInTheDocument();
});

test('Timer zmienia kolor po 50 minucie', () => {
  const { getByText, rerender } = render(<Timer initialSeconds={3600} />);
  act(() => { jest.advanceTimersByTime(600000); }); // 10 minut
  // Sprawdź, że timer ma klasę/czerwoną klasę
});

test('Nawigacja między pytaniami działa poprawnie', () => {
  // Renderuj TestMode z 40 pytaniami
  // Kliknij "Następne" → sprawdź numer pytania
  // Kliknij numer pytania w nawigacji → sprawdź przejście
});

test('Odpowiedzi można zmieniać', () => {
  // Kliknij A, potem B → sprawdź, że B jest zaznaczona
});

test('Modal potwierdzenia przed oddaniem egzaminu', () => {
  fireEvent.click(screen.getByText(/Oddaj egzamin/i));
  expect(screen.getByText(/Czy na pewno chcesz oddać egzamin/i)).toBeInTheDocument();
});
```

### Testy integracyjne:
1. Pełny flow Test: start → 40 pytań → oddanie egzaminu → podsumowanie
2. Sprawdź, czy wyniki są poprawne (losowe pytania, ale wyniki zgodne z odpowiedziami)
3. Sprawdź, czy powrót z podsumowania pozwala poprawić odpowiedzi
4. Sprawdź, czy upływ czasu kończy test automatycznie
5. Sprawdź, czy dane z dwóch różnych egzaminów nie mieszają się
