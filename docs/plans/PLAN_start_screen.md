# Ekran startowy — "Turbo Aktuariusz 3000"

## 1. Cel
Stworzenie statycznego ekranu powitalnego, na którym **grafika retro pixelart w stylu science fiction stanowi tło całej strony**. Na tym tle wyświetlane są: tytuł "Turbo Aktuariusz 3000", podtytuł opisujący aplikację oraz przycisk nawigacyjny. Grafika tła musi być subtelna — nie przytłaczająca — z dużym kontrastem między ciemną grafiką a jasnym tekstem, aby użytkownik od razu widział, co ma zrobić.

## 2. Zakres
### Wchodzi w zakres:
- Grafika retro pixelart (science fiction) jako **pełnotłowe tło strony** — generowana za pomocą CSS/SVG, bez zewnętrznych obrazów
- Tytuł "Turbo Aktuariusz 3000" wyświetlany **na grafice tła** — duży, wyraźny, jasny kolor
- Podtytuł: "Aplikacja do nauki egzaminów aktuarialnych KNF" — wyświetlany na grafice tła, pod tytułem
- Przycisk "Rozpocznij" — wyświetlany na grafice tła, pod podtytułem
- Stopka z informacją o źródłach pytań — nałożona na grafike tła na dole ekranu
- **Warstwa overlay** (półprzezroczysta zasłona) między grafiką a tekstem dla zapewnienia czytelności
- Responsywność — tło graficzne skaluje się do rozmiaru ekranu (mobile + desktop)

### Nie wchodzi w zakres:
- Jakakolwiek interakcja z pytaniami
- Logowanie lub rejestracja
- Animacje zaawansowane (jedynie subtelne efekty CSS)
- Scrollowanie treści — ekran startowy mieści się w jednej widocznej stronie (viewport height)

## 3. Wymagania funkcjonalne
- **WF-1**: Po otwarciu aplikacji cała strona ma grafikę retro pixelart jako tło — widoczna od krawędzi do krawędzi ekranu
- **WF-2**: Tytuł "Turbo Aktuariusz 3000" jest widoczny centralnie na grafice tła — duży rozmiar (min 48px desktop, 32px mobile), jasny kolor (biały lub jasnoszary)
- **WF-3**: Pod tytułem wyświetlany jest podtytuł: "Aplikacja do nauki egzaminów aktuarialnych KNF poprzez interaktywne quizy" — mniejszy rozmiar (min 18px), jasny kolor
- **WF-4**: Pod podtytułem wyświetlony jest przycisk "Rozpocznij →" — duży, wyraźny, z kontrastującym kolorem tła (np. cyan/biel na ciemnym tle)
- **WF-5**: Stopka z tekstem "Pytania oparte na oryginalnych arkuszach egzaminacyjnych KNF" widoczna na dole strony, na grafice tła
- **WF-6**: Między grafiką a tekstem znajduje się półprzezroczysta warstwa overlay (np. `rgba(0,0,0,0.4)`) zapewniająca czytelność tekstu
- **WF-7**: Ekran jest w pełni responsywny — od 320px do 1920px szerokości, grafika tła przeskalowuje się proporcjonalnie (`background-size: cover`)
- **WF-8**: Ekran mieści się w jednym viewport bez scrollowania (lub z minimalnym, jeśli konieczny)

## 4. Wymagania niefunkcjonalne
- **Wydajność**: Czas renderowania ekranu startowego < 1 sekundy na typowym urządzeniu. Grafika CSS/SVG nie powinna obciążać renderowania
- **UX**: Użytkownik zrozumie co robić w ciągu 3-5 sekund od wejścia na stronę. Duży kontrast (stosunek kontrastu min 4.5:1 dla tekstu zgodnie z WCAG AA)
- **Dostępność**:
  - Tytuł semantyczny `<h1>`
  - Przycisk z etykietą tekstową i `aria-label`
  - Kolory: tekst jasny na ciemnym tle (nie poleganie wyłącznie na kolorze — ikona ✓/✗ + tekst)
  - Nawigacja klawiaturowa (Tab, Enter)
- **Bezpieczeństwo**: Brak — ekran statyczny, nie zbiera ani nie przetwarza danych użytkownika
- **Kontrast**: Grafika tła w ciemnych kolorach (ciemnoniebieski, ciemnogranatowy, czerń). Tekst, przycisk i elementy interfejsu w jasnych kolorach (biel, jasnoszary, cyan `#00D4FF`)

## 5. Kontekst techniczny
### Komponenty:
- **`App.jsx`** — komponent główny, zarządza stanem ekranu (`currentScreen: 'start'`). Renderuje tylko `StartScreen` na tym etapie
- **`components/layout/StartScreen.jsx`** (NOWY) — **jeden samodzielny komponent** zawierający:
  - Grafikę tła (CSS/SVG inline)
  - Overlay (półprzezroczysta warstwa)
  - Tytuł, podtytuł, przycisk
  - Stopkę

### Architektura komponentu `StartScreen`:
```
StartScreen.jsx
├── <div className="relative h-screen w-full overflow-hidden">  ← kontener pełnoekranowy
│   ├── <div className="absolute inset-0">                      ← SVG/CSS grafika tła
│   │     (gwiazdy, retro grid, planety — generowane CSS/SVG)
│   ├── <div className="absolute inset-0 bg-black/40">         ← overlay
│   ├── <div className="relative z-10 flex flex-col ...">      ← treść (flex centrowana)
│   │     ├── <h1>Turbo Aktuariusz 3000</h1>
│   │     ├── <p>Podtytuł...</p>
│   │     ├── <button>Rozpocznij →</button>
│   │     └── <footer>Pytania oparte na oryginalnych arkuszach egzaminacyjnych KNF</footer>
│   └── ...
```

### Grafika retro pixelart (CSS/SVG):
Grafika generowana jest **wyłącznie za pomocą CSS i/lub inline SVG** — bez zewnętrznych plików graficznych:
- **Tło**: ciemnogranatowy/czarny gradient (`bg-gradient-to-b from-gray-900 to-black`)
- **Gwiazdy**: małe białe kropki via `box-shadow` na pseudo-elementach lub SVG `<circle>` z randomowym `cx/cy`
- **Retro grid**: subtelna siatka perspektywiczna (perspective + transform) w jasnoniebieskim kolorze o niskiej przezroczystości
- **Planeta/obiekt sci-fi**: okrąg z gradientem radialnym (CSS) lub prosty SVG `<circle>` z efektem glow (`box-shadow: 0 0 60px cyan`)
- **Efekt**: retro-futurystyczny, minimalistyczny, nie przytłaczający

### Paleta kolorów:
| Element | Kolor | HEX |
|---------|-------|-----|
| Tło (base) | Bardzo ciemny granat/czarny | `#0a0e1a` |
| Tło (gradient) | Ciemnoniebieski | `#0d1b2a` → `#1a1a2e` |
| Tekst główny | Biały | `#ffffff` |
| Tekst podtytuł | Jasnoszary | `#b0bec5` |
| Akcent (przycisk, grid) | Cyan/jasnoniebieski | `#00D4FF` |
| Overlay | Czarny półprzezroczysty | `rgba(0,0,0,0.4)` |
| Przycisk tło | Cyan z przezroczystością | `rgba(0, 212, 255, 0.2)` |
| Przycisk tekst | Biały | `#ffffff` |

### Stylowanie:
Tailwind CSS z klasami utility. Kluczowe klasy:
- `min-h-screen flex flex-col items-center justify-center` — centrowanie treści na pełnym ekranie
- `bg-[#0d1b2a]` lub `bg-gradient-to-b from-slate-950 via-slate-900 to-slate-950` — tło
- `text-white text-5xl font-bold` — tytuł (desktop)
- `text-white/80 text-lg` — podtytuł
- `relative z-10` — treść ponad grafika i overlay

### Stan aplikacji (w App.jsx):
```javascript
const [currentScreen, setCurrentScreen] = useState('start');
// 'start' | 'examSelection' | 'modeSelection' | 'training' | 'test' | 'results'
```

### Nawigacja:
`StartScreen` → kliknięcie przycisku "Rozpocznij" → `setCurrentScreen('examSelection')`

## 6. Kroki implementacji
1. **Utwórz komponent `StartScreen.jsx`** (`src/components/layout/StartScreen.jsx`):
   - Przyjmij prop: `onStart` (callback po kliknięciu przycisku)
   - Zastosuj layout pełnoekranowy: `min-h-screen flex items-center justify-center`
   - **Warstwa tła (najniższa):**
     - Kolor bazowy: `bg-gradient-to-b from-[#0a0e1a] via-[#0d1b2a] to-[#1a1a2e]`
     - Grafika gwiazd: pseudo-element `::before` z `box-shadow` na wielu pozycjach (losowych białych kropek) LUB inline SVG z `<circle>` elements
     - Retro grid: subtelna perspektywiczna siatka SVG z `opacity-10` w kolorze cyan
     - Obiekt sci-fi (opcjonalnie): SVG `<circle>` z gradientem radialnym i efektem `box-shadow: 0 0 80px rgba(0, 212, 255, 0.15)`
   - **Warstwa overlay:**
     - `<div className="absolute inset-0 bg-black/40">` — półprzezroczysta zasłona
   - **Warstwa treści (najwyższa):**
     - `<div className="relative z-10 text-center px-4">`
     - `<h1 className="text-5xl md:text-7xl font-bold text-white mb-4">Turbo Aktuariusz 3000</h1>`
     - `<p className="text-lg md:text-xl text-white/80 mb-8">Aplikacja do nauki egzaminów aktuarialnych KNF</p>`
     - `<button className="bg-cyan-500/20 border border-cyan-400 text-white px-8 py-3 rounded-lg hover:bg-cyan-500/30 transition">Rozpocznij →</button>`
     - `<footer className="absolute bottom-6 text-white/50 text-sm">Pytania oparte na oryginalnych arkuszach egzaminacyjnych KNF</footer>`

2. **Zaktualizuj `App.jsx`**:
   - Usuń osobny `Header.jsx` — tytuł jest teraz wewnątrz `StartScreen` jako element grafiki tła
   - Zostaw `Footer.jsx` — stopka jest elementem `StartScreen` (lub zdecyduj, czy stopka ma być wspólna dla wszystkich ekranów)
   - Renderowanie: gdy `currentScreen === 'start'` → `<StartScreen onStart={() => setCurrentScreen('examSelection')} />`

3. **Dodaj stylowanie w pliku CSS** (np. `src/index.css` lub `src/App.css`):
   - Globalny reset: czyste tło, brak marginesów
   - Definicje gradientów tła
   - Keyframes dla subtelnych animacji (opcjonalnie: delikatne pulsowanie gwiazd)
   - Media queries responsywne: rozmiar czcionek, padding

4. **Wygeneruj grafikę CSS/SVG**:
   - Gwiazdy: 80-150 małych białych kropek rozmieszczonych losowo (CSS `box-shadow` lub SVG)
   - Retro grid: 5-7 linii z perspektywą w kolorze cyan o `opacity-10-15%`
   - Główny obiekt (opcjonalnie): 1-2 okręgi/kształty sci-fi jako akcent wizualny

5. **Weryfikacja**:
   - Otwórz aplikację → grafika tła jest widoczna na pełnym ekranie
   - Tekst (tytuł, podtytuł, przycisk) jest doskonale czytelny na tle grafiki
   - Grafika nie jest przytłaczająca — subtelna, w ciemnych kolorach
   - Kliknięcie "Rozpocznij" → przejście do następnego ekranu
   - Sprawdź na telefonie: layout skaluje się poprawnie
   - Sprawdź kontrast: tekst biały na ciemnym tle — stosunek min 4.5:1

## 7. Kryteria akceptacji
- [ ] Grafika retro pixelart stanowi pełnotłowe tło strony (widoczna od krawędzi do krawędzi)
- [ ] Grafika jest w ciemnych kolorach i nie jest przytłaczająca (subtelna, minimalistyczna)
- [ ] Duży kontrast między grafiką tła a tekstem — tekst w jasnym kolorze (biały/cyan), grafika w ciemnych kolorach
- [ ] Tytuł "Turbo Aktuariusz 3000" jest wyświetlany centralnie na grafice tła (min 48px na desktopie)
- [ ] Podtytuł z opisem aplikacji jest widoczny pod tytułem
- [ ] Przycisk "Rozpocznij" jest wyświetlany na grafice tła i jest wyraźnie widoczny
- [ ] Stopka z informacją o źródłach pytań jest widoczna na dole
- [ ] Warstwa overlay zapewnia czytelność tekstu niezależnie od złożoności grafiki tła
- [ ] Po kliknięciu przycisku aplikacja przechodzi do ekranu wyboru egzaminu
- [ ] Ekran jest responsywny (320px-1920px) i mieści się w jednym viewport
- [ ] Kontrast tekstu na tle zgodny z WCAG AA (min 4.5:1)

## 8. Testy
### Testy manualne:
1. Otwórz aplikację w przeglądarce — grafika tła wypełnia cały ekran
2. Sprawdź, czy tytuł jest czytelny i wyraźnie widoczny na tle grafiki
3. Sprawdź, czy grafika jest subtelna i nie przytłacza treści
4. Sprawdź kontrast: tekst na tle — użyj narzędzia DevTools do weryfikacji stosunku kontrastu
5. Kliknij przycisk "Wybierz egzamin" → przejście do ekranu wyboru egzaminu
6. Zmień rozmiar okna przeglądarki — grafika i tekst skalują się poprawnie
7. Obejrzyj na telefonie — layout jest czytelny i responsywny
8. Przetestuj tryb jasny/przyciemniony (jeśli dotyczy)

### Testy automatyczne (unit — przy użyciu Vitest/RTL):
```js
import { render, screen, fireEvent } from '@testing-library/react';
import StartScreen from './components/layout/StartScreen';

test('wyświetla tytuł Turbo Aktuariusz 3000 na grafice tła', () => {
  render(<StartScreen onStart={() => {}} />);
  const title = screen.getByRole('heading', { level: 1 });
  expect(title).toHaveTextContent(/Turbo Aktuariusz 3000/i);
});

test('wyświetla grafikę tła jako pełnotłową', () => {
  render(<StartScreen onStart={() => {}} />);
  const backgroundContainer = document.querySelector('.bg-gradient-to-b');
  expect(backgroundContainer).toBeInTheDocument();
  // Sprawdź, że kontener zajmuje pełną wysokość widocznego ekranu
});

test('wyświetla podtytuł opisujący aplikację', () => {
  render(<StartScreen onStart={() => {}} />);
  expect(screen.getByText(/Aplikacja do nauki egzaminów aktuarialnych KNF/i)).toBeInTheDocument();
});

test('wyświetla przycisk "Rozpocznij"', () => {
  render(<StartScreen onStart={() => {}} />);
  const button = screen.getByRole('button', { name: /Rozpocznij/i });
  expect(button).toBeInTheDocument();
});

test('wywołuje onStart po kliknięciu przycisku', () => {
  const handleStart = jest.fn();
  render(<StartScreen onStart={handleStart} />);
  fireEvent.click(screen.getByRole('button', { name: /Rozpocznij/i }));
  expect(handleStart).toHaveBeenCalledTimes(1);
});

test('overlay jest obecny między grafiką a treścią', () => {
  render(<StartScreen onStart={() => {}} />);
  const overlay = document.querySelector('.bg-black\\/40');
  expect(overlay).toBeInTheDocument();
});

test('stopka z informacją o źródłach pytań jest widoczna', () => {
  render(<StartScreen onStart={() => {}} />);
  expect(screen.getByText(/arkuszach egzaminacyjnych/i)).toBeInTheDocument();
});
```

### Testy integracyjne:
1. Sprawdź pełny flow: Start → kliknięcie "Rozpocznij" → ekran ExamSelection
2. Sprawdź, że grafika tła jest widoczna na pełnym ekranie bez przewijania
3. Sprawdź kontrast tekstu na tle za pomocą narzędzi deweloperskich (axe-core / Lighthouse)
4. Sprawdź, czy po zmianie rozmiaru okna layout responsywnie się dostosowuje
5. Sprawdź nawigację klawiaturową: Tab → fokus na przycisku → Enter → przejście do ExamSelection