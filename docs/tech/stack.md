# Stack technologiczny

> Dokument opracowany w ramach **Spec Driven Development (SDD)**.  
> Wszystkie decyzje technologiczne są zgodne z dokumentacją biznesową (`/docs/business/`) i architektoniczną (`/docs/architecture/`).  
> Przed wprowadzeniem zmian w kodzie wymagana jest aktualizacja niniejszego dokumentu lub odpowiednich dokumentów źródłowych.

---

## 1. Cel dokumentu

Celem tego dokumentu jest formalne udokumentowanie stosu technologicznego projektu **Turbo Aktuariusz 3000** wraz z uzasadnieniem każdej podjętej decyzji. Dokument służy jako:

- **Kontrakt implementacyjny** dla AI Developera (zgodnie z ADR 002 — Repozytorium jako Źródło Prawdy)
- **Punkt odniesienia** dla wszystkich interesariuszy projektu
- **Podstawa do przeglądów technologicznych** przy planowanych aktualizacjach

---

## 2. Kontekst projektu

| Atrybut | Wartość |
|---------|---------|
| Nazwa | Turbo Aktuariusz 3000 |
| Typ | Aplikacja webowa SPA (Single Page Application) |
| Cel biznesowy | Wspomaganie kandydatów na aktuariuszy w przygotowaniu do egzaminów KNF poprzez interaktywne quizy z natychmiastową informacją zwrotną |
| Etap | MVP — faza implementacji (maj 2026) |
| Model biznesowy | Non-profit / edukacyjny (budżet: 0 zł) |
| Użytkownicy docelowi | Kandydaci na egzaminy aktuariackie KNF (Rachunkowość / Prawo) |
| Główny problem użytkownika | Brak natychmiastowej informacji zwrotnej przy samodzielnym sprawdzaniu odpowiedzi (`docs/business/job_to_be_done.md`) |
| Ograniczenia | Solo developer z zarządzaniem agentów AI, ograniczony czas, brak budżetu |

**Źródła:**
- `docs/business/mvp_scope.md` — zakres MVP
- `docs/business/resource_analysis.md` — analiza zasobów (~24 os/d, budżet 0 zł)
- `docs/business/tech_stack_choices.md` — uzasadnienie wyboru technologii
- `docs/architecture/system_overview.md` — architektura systemu
- `docs/architecture/adr_001.md` — decyzja o architekturze SPA
- `docs/architecture/adr_002.md` — repozytorium jako źródło prawdy

---

## 3. Stack technologiczny

### 3.1 Frontend

#### React JS (v18+)

| Atrybut | Wartość |
|---------|---------|
| **Nazwa** | React JS |
| **Wersja** | 18+ (zgodna z aktualnym ekosystemem Create React App / Vite) |
| **Rola w projekcie** | Główna biblioteka do budowy interfejsu użytkownika. Odpowiada za renderowanie komponentów, zarządzanie stanem aplikacji oraz obsługę interakcji użytkownika. |
| **Status decyzji** | **Accepted** |
| **Uzasadnienie wyboru** | Komponentowe podejście idealnie pasuje do struktury quizowej (komponent Pytania, Odpowiedzi, Licznika). Bogaty ekosystem i społeczność. Dobrze integruje się z Tailwind CSS. Umożliwia tworzenie interaktywnego UI bez bezpośredniego manipulowania DOM. Stan aplikacji łatwo zarządzać przez `useState`/`useContext`. Możliwość stopniowego uczenia się — od prostych komponentów funkcyjnych po hooks i context. (`docs/business/tech_stack_choices.md:17-25`) |
| **Alternatywy rozważone** | **Vanilla JS** — odrzucony: zbyt dużo ręcznego manipulowania DOM dla złożonego stanu. **Vue.js** — odrzucony: mniejsza społeczność niż React. **Svelte** — odrzucony: wymaga nauki nowego paradygmatu (kompilacja w czasie budowy). |
| **Wpływ na plany SDD** | AI Developer realizuje komponenty frontendowe zgodnie z kontraktem z `docs/architecture/system_overview.md` (13 modułów). Zmiana frameworka wymaga aktualizacji ADR 001 i SDD. |

#### Tailwind CSS (v3+)

| Atrybut | Wartość |
|---------|---------|
| **Nazwa** | Tailwind CSS |
| **Wersja** | 3+ (aktualna wersja stabilna) |
| **Rola w projekcie** | Framework CSS utility-first odpowiedzialny za całą warstwę prezentacji. Zapewnia responsywność, tryb ciemny/jasny i szybkie prototypowanie bez osobnych plików CSS. |
| **Status decyzji** | **Accepted** |
| **Uzasadnienie wyboru** | Utility-first podejście pozwala na szybkie stylizowanie bez opuszczania HTML. Purge usuwa nieużywane klasy w produkcji (małe pliki CSS). Idealny dla MVP gdzie szybkość rozwoju jest kluczowa. Dobra dokumentacja i społeczność. (`docs/business/tech_stack_choices.md:32-40`) |
| **Alternatywy rozważone** | **Tradycyjne pliki CSS** — odrzucony: więcej kontekst-switching między HTML a CSS. **Bootstrap / Material UI** — odrzucony: mniej elastyczny, trudniej dostosować do unikalnego designu. **Styled Components** — odrzucony: dodatkowa warstwa abstrakcji, większy bundle size. |
| **Wpływ na plany SDD** | Konfiguracja Tailwind (`tailwind.config.js`) stanowi element setup projektu. Zmiana podejścia do stylowania wymaga aktualizacji SDD i oceny wpływu na istniejące komponenty. |

#### HTML5 / CSS3 / JavaScript (ES6+)

| Atrybut | Wartość |
|---------|---------|
| **Nazwa** | HTML5, CSS3, JavaScript (ES6+) |
| **Rola w projekcie** | Fundamenty webowe — React i Tailwind budują na tych technologiach. HTML definiuje strukturę komponentów, CSS (via Tailwind) definiuje wygląd, ES6+ jest językiem logiki aplikacji i hooków React. |
| **Status decyzji** | **Accepted** |
| **Uzasadnienie wyboru** | Znajomość fundamentów webowych jest kluczowa: HTML dla struktury i dostępności (a11y), CSS do debugowania i dostosowywania Tailwind, ES6+ (strzałki, destrukturyzacja, moduły, async/await) niezbędne do efektywnego używania React hooks. (`docs/business/tech_stack_choices.md:47-53`) |
| **Alternatywy rozważone** | **TypeScript** — technicznie możliwy, ale w MVP ogranicza się do czystego JS zgodnie z profilem użytkownika (poziom umiejętności 3/10). Ewentualne przejście na TS w przyszłości. |
| **Wpływ na plany SDD** | JS/ES6+ jest standardem dla całego kodu źródłowego. Ewentualne przejście na TypeScript wymaga refaktoryzacji istniejących komponentów i aktualizacji SDD. |

### 3.2 Backend

#### Brak backendu (architektura client-side only)

| Atrybut | Wartość |
|---------|---------|
| **Nazwa** | Brak — architektura wyłącznie frontendowa (SPA) |
| **Rola w projekcie** | Cała logika aplikacji działa po stronie klienta. Brak serwera aplikacyjnego, API, ani żadnej warstwy backendowej. |
| **Status decyzji** | **Accepted** |
| **Uzasadnienie wyboru** | Zgodnie z ADR 001: prostota architektury pozwala skupić się na wartości produktu zamiast na infrastrukturze. Zero kosztów infrastruktury (GitHub Pages + localStorage). Wystarczająca funkcjonalność dla MVP — baza pytań (szacunkowo kilkaset KB) mieści się w limitach localStorage. Brak potrzeby uwierzytelniania i personalizacji. (`docs/architecture/adr_001.md:14-22`) |
| **Alternatywy rozważone** | **Node.js/Express + PostgreSQL/MongoDB** — odrzucony: zwiększona złożoność, konieczność utrzymywania serwera i koszty hostingowe. **Firebase/Firestore** — odrzucony: wprowadzenie zależności od usługi zewnętrznej, konfiguracja, potencjalne koszty. **Mikrofrontendy** — odrzucony: nadmiernie skomplikowane dla MVP. |
| **Wpływ na plany SDD** | AI Developer nie musi projektować interfejsów API ani schematów bazy danych. Cała praca koncentruje się na komponentach frontendowych i zarządzaniu stanem lokalnym. Zmiana tej decyzji wymaga aktualizacji ADR 001 i powiązanej dokumentacji SDD. |

### 3.3 Baza danych

#### localStorage (Web Storage API)

| Atrybut | Wartość |
|---------|---------|
| **Nazwa** | localStorage (Web Storage API) |
| **Rola w projekcie** | Jedyne źródło trwałości danych. Przechowuje bazę pytań w formacie JSON. Dane stanów sesji (wybrany egzamin, odpowiedzi, czas) zarządzane przez React State i **nie** są trwale zapisywane między sesjami (zgodnie z wymogiem anonimowości). |
| **Status decyzji** | **Accepted** |
| **Uzasadnienie wyboru** | Zgodnie z `docs/business/tech_stack_choices.md:78` i `docs/architecture/system_overview.md:64`. Pojemność localStorage (5–10 MB) wystarczająca na bazę pytań (kilka setek KB). Działa offline po początkowym załadowaniu. Brak kosztów. Brak danych osobowych przechowywanych po stronie klienta — localStorage używane wyłącznie dla bazy pytań. |
| **Alternatywy rozważone** | **IndexedDB** — możliwy, ale niepotrzebny przy małych objętościach danych (< 1 MB). **SQLite (via sql.js)** — nadmierna złożoność dla prostego przechowywania JSON. **Serwerowa baza danych (PostgreSQL, MongoDB)** — odrzucona (brak backendu). |
| **Wpływ na plany SDD** | Dane pytania przechowywane jako pliki JSON w `src/data/`: `prawo_pytania.json` (egzamin „Prawo ubezpieczeniowe i podatkowe") i `rachunkowosc_pytania.json` (egzamin „Rachunkowość i sprawozdawczość zakładu ubezpieczeń"). Przy pierwszym uruchomieniu baza jest kopiowana z bundle do localStorage. Aktualizacja bazy wymaga commitu i redeploy. |

#### Pliki danych (źródło prawdy dla pytań)

| Atrybut | Wartość |
|---------|---------|
| **Nazwa** | `src/data/prawo_pytania.json`, `src/data/rachunkowosc_pytania.json` |
| **Rola w projekcie** | Pliki JSON zawierające bazy pytań egzaminacyjnych. `prawo_pytania.json` — egzamin „Prawo ubezpieczeniowe i podatkowe". `rachunkowosc_pytania.json` — egzamin „Rachunkowość i sprawozdawczość zakładu ubezpieczeń". Kopiowane do localStorage przy pierwszym uruchomieniu aplikacji. |
| **Status decyzji** | **Accepted** |
| **Uzasadnienie wyboru** | Struktura katalogowa zgodna z `docs/business/tech_stack_choices.md:149-151`. Rozdzielenie na dwa pliki umożliwia łatwe zarządzanie pytaniami do każdego egzaminu niezależnie. Format JSON natywnie kompatybilny z localStorage. |
| **Minimalna liczba pytań** | Minimum 30 pytań na egzamin (wymóg z `docs/business/mvp_scope.md:38`). |
| **Format JSON** | Tablica obiektów z pytaniami, zawierająca: treść pytania, 3 opcje odpowiedzi (A, B, C), indeks poprawnej odpowiedzi. |

### 3.4 Uwierzytelnianie i autoryzacja

#### Brak uwierzytelniania i autoryzacji

| Atrybut | Wartość |
|---------|---------|
| **Nazwa** | Brak |
| **Rola w projekcie** | Aplikacja jest w pełni anonimowa. Nie ma żadnych mechanizmów rejestracji, logowania ani śledzenia użytkowników. |
| **Status decyzji** | **Accepted** |
| **Uzasadnienie wyboru** | Zgodnie z `docs/business/mvp_scope.md:7` i `docs/business/mvp_scope.md:70-71`: brak rejestracji i logowania jest celowo wykluczone w MVP — aplikacja ma być całkowicie anonimowa. Zmniejsza to powierzchnię ataku, eliminuje koszty i złożoność. Zgodne z `docs/architecture/system_overview.md:69-70`. |
| **Alternatywy rozważone** | **OAuth (Google/Facebook)** — odrzucony: dodatkowa złożoność niepotrzebna na start, sprzeczny z zasadą anonimowości. **System kont użytkowników** — odrzucony: celowo wykluczone w MVP. |
| **Wpływ na plany SDD** | AI Developer nie musi implementować żadnych komponentów związanych z uwierzytelnianiem. Zmiana tej decyzji wymaga aktualizacji `docs/business/mvp_scope.md` i konsultacji z Managerem AI. |

### 3.5 Testy

#### Testy manualne

| Atrybut | Wartość |
|---------|---------|
| **Nazwa** | Testy manualne z użytkownikami |
| **Rola w projekcie** | Główna metoda zapewnienia jakości na etapie MVP. Planowane testy z 5–10 rzeczywistymi użytkownikami (kandydatami na aktuariuszy). |
| **Status decyzji** | **Accepted** |
| **Uzasadnienie wyboru** | Zgodnie z `docs/business/resource_analysis.md:20` i `docs/business/mvp_scope.md:96-98`: testy manualne z 5-10 użytkownikami, zbieranie feedbacku. Planowane na tygodniu 5–6. |
| **Alternatywy rozważone** | **Testy automatyczne (unit, integration)** — odrzucony na etapie MVP: brak udokumentowanej infrastruktury testowej, mały zespół, priorytet na szybki feedback od użytkowników. Ewentualne wdrożenie w przyszłych iteracjach. **Zdalne testy użyteczności (np. Maze, UserTesting)** — odrzucony: dodatkowy koszt i złożoność. |
| **Wpływ na plany SDD** | AI Developer powinien pisać prosty, czytelny kod umożliwiający łatwe testowanie manualne. Brak wymogu implementacji frameworka testowego na etapie MVP. Jeśli testy automatyczne zostaną dodane w przyszłości, wymaga to aktualizacji SDD. |

### 3.6 Narzędzia developerskie

#### React DevTools

| Atrybut | Wartość |
|---------|---------|
| **Nazwa** | React Developer Tools (rozszerzenie przeglądarki) |
| **Rola w projekcie** | Narzędzie do inspekcji stanu React, drzewa komponentów i propsów. |
| **Status decyzji** | **Accepted** (standardowe narzędzie) |
| **Uzasadnienie** | Jawnie wymienione w `docs/business/tech_stack_choices.md:98` jako doskonałe narzędzie do debugowania. |

#### Tailwind IntelliSense (VS Code)

| Atrybut | Wartość |
|---------|---------|
| **Nazwa** | Tailwind CSS IntelliSense (rozszerzenie VS Code) |
| **Rola w projekcie** | Autouzupełnianie klas Tailwind w edytorze kodu, podgląd wartości na podglądzie. |
| **Status decyzji** | **Accepted** (standardowe narzędzie) |
| **Uzasadnienie** | Wymienione w `docs/business/tech_stack_choices.md:195` jako excellent. |

#### npm audit

| Atrybut | Wartość |
|---------|---------|
| **Nazwa** | `npm audit` |
| **Rola w projekcie** | Regularny audyt zależności w celu wykrywania znanych luk bezpieczeństwa. |
| **Status decyzji** | **Accepted** |
| **Uzasadnienie** | Wymienione w `docs/architecture/system_overview.md:72` jako zalecenie. |

### 3.7 Deployment i środowiska

#### GitHub Pages

| Atrybut | Wartość |
|---------|---------|
| **Nazwa** | GitHub Pages |
| **Rola w projekcie** | Hosting statyczny dla SPA. Deploy odbywa się przez push do gałęzi `main` w repozytorium Git. |
| **Status decyzji** | **Accepted** |
| **Uzasadnienie wyboru** | Darmowy hosting dla stron statycznych. Prosty proces deployu. Idealny dla projektu edukacyjnego bez budżetu. Zgodny z `docs/business/tech_stack_choices.md:13`, `docs/business/resource_analysis.md:31`, `docs/architecture/adr_001.md:15`. |
| **Alternatywy rozważone** | **Netlify / Vercel** — równie darmowe i proste, ale GitHub Pages jest preferowany ze względu na brak dodatkowych kont zewnętrznych i spójność z repozytorium. **Własny serwer VPS** — odrzucony: niepotrzebny koszt i złożoność. |
| **Wpływ na plany SDD** | Deploy następuje przez push do `main`. Brak konfiguracji CI/CD (zgodnie z ograniczeniami MVP). Wymagany `npm run build` przed deployem (lub odpowiedni skrypt dla Vitą). |

#### Brak osobnych środowisk (single environment)

| Atrybut | Wartość |
|---------|---------|
| **Nazwa** | Single environment (produkcja = development) |
| **Rola w projekcie** | Na etapie MVP nie ma oddzielnych środowisk dev/staging/prod. Jedno środowisko produkcyjne na GitHub Pages. |
| **Status decyzji** | **Accepted** (decyzja wynikająca z ograniczeń MVP) |
| **Uzasadnienie** | Projekt MVP nie wymaga oddzielnych środowisk. Wszystkie zmiany są deployowane bezpośrednio na GitHub Pages. Brak śledzenia postępu między sesjami oznacza, że konfiguracja środowiskowa nie jest potrzebna. |
| **Alternatywy rozważone** | **Osobne środowisko staging** — możliwe do wdrożenia w przyszłości po wdrożeniu CI/CD. |
| **Wpływ na plany SDD** | AI Developer deployuje zmiany bezpośrednio na GitHub Pages po zakończeniu każdej funkcjonalności i zatwierdzeniu jej w dokumentacji SDD. |

---

## 4. Uzasadnienie wyborów technologicznych

### 4.1 Filozofia doboru technologii

Wybór stosu technologicznego opiera się na następujących zasadach, wynikających z dokumentacji biznesowej:

1. **Lean First** (`docs/business/mvp_scope.md`) — najprostsza możliwa wersja, potem iteracja. Każda technologia musi być uzasadniona prostotą wdrożenia i wartością dla użytkownika.

2. **Distribution First** (`docs/business/ice_ranking.md`) — zanim zbudujesz, pomyśl „jak to sprzedam?". Hosting na GitHub Pages zapewnia natychmiastowy dostęp bez barier.

3. **Solo-Dev Empathy** (`docs/business/ice_ranking.md`) — nie projektuj czego nie utrzymasz sam. Stack jest dostosowany do poziomu umiejętności autora (3/10 w programowaniu) z możliwością stopniowego uczenia się.

4. **Zero budget** (`docs/business/resource_analysis.md`) — budżet projektu wynosi 0 zł. Wszystkie technologie są darmowe i open-source.

### 4.2 Podsumowanie wyborów

| Wybór | Główne uzasadnienie |
|-------|-------------------|
| React JS | Komponentowe podejście, ogromna społeczność, niska bariera wejścia |
| Tailwind CSS | Szybkie prototypowanie, utility-first, zero osobnych plików CSS |
| localStorage | Zero kosztów, działa offline, wystarczająca pojemność dla bazy pytań |
| GitHub Pages | Darmowy hosting, prosty deploy, spójność z repozytorium |
| Brak backendu | Prostoć, zero kosztów, pełna anonimowość użytkowników |
| Brak uwierzytelniania | Anonimowość jest jawnym wymogiem biznesowym MVP |

### 4.3 Spójność z dokumentacją SDD

Wszystkie decyzje technologiczne są zgodne z następującymi dokumentami:

- `docs/business/tech_stack_choices.md` — wybór React + Tailwind + localStorage + GitHub Pages
- `docs/business/mvp_scope.md` — zakres MVP, brak backendu, brak uwierzytelniania
- `docs/business/resource_analysis.md` — budżet 0 zł, zasoby
- `docs/architecture/system_overview.md` — architektura SPA, diagramy C4
- `docs/architecture/adr_001.md` — formalna decyzja o architekturze SPA
- `docs/architecture/adr_002.md` — repozytorium jako źródło prawdy, SDD jako kontrakt

---

## 5. Ograniczenia technologiczne

| # | Ograniczenie | Źródło | Wpływ | Mitigacja |
|---|-------------|--------|-------|-----------|
| 1 | **Brak backendu** — wszystkie operacje muszą być wykonywane po stronie klienta | ADR 001, system_overview.md | Ogranicza złożoność operacji na danych (np. brak zapytań serwerowych, brak agregacji danych) | Accept — MVP nie wymaga operacji serwerowych |
| 2 | **Pojemność localStorage (5–10 MB)** | system_overview.md:76 | Uniemożliwia przechowywanie dużych ilości danych (np. zaawansowana analityka, historia sesji) | Baza pytań (kilka setek KB) mieści się w limicie; dane sesji zarządzane przez React State (nie trwałe) |
| 3 | **Brak trybu offline poza localStorage** | system_overview.md:77 | Aplikacja wymaga początkowego załadowania; aktualizacja bazy pytań wymaga redeploy | Przy pierwszym uruchomieniu baza jest ładowana do localStorage i działa offline |
| 4 | **Jednoplatformowa architektura webowa** | system_overview.md:78 | Aplikacja działa wyłącznie w przeglądarkach zgodnych z ES6+ i React 18 | Docelowa grupa użytkowników korzysta z nowoczesnych przeglądarek |
| 5 | **Brak śledzenia postępu między sesjami** | mvp_scope.md:70-71 | Użytkownik zaczyna od nowa przy każdym uruchomieniu | Celowe — wymóg anonimowości; możliwe rozszerzenie w przyszłości |
| 6 | **Brak CI/CD** | resource_analysis.md | Deploy ręczny (push do `main`) | Akceptowalne na etapie MVP |
| 7 | **Ręczna aktualizacja bazy pytań** | ADR 001:36 | Zmiana pytań wymaga commitu i redeploy | Zaakceptowane — baza pytań zmienia się rzadko (3×/rok wg terminów egzaminów KNF) |
| 8 | **Brak testów automatycznych** | resource_analysis.md | Jakość zależy od testów manualnych | Planowane testy z 5–10 użytkownikami; automatyzacja opcjonalna w przyszłości |

---

## 6. Konwencje projektowe

### 6.1 Struktura katalogów

Struktura zgodna z `docs/business/tech_stack_choices.md:149-179`:

```
src/
├── components/
│   ├── layout/
│   │   ├── Header.jsx              # Tytuł aplikacji i grafika retro pixelart
│   │   └── Footer.jsx              # Info o źródłach pytań, data aktualizacji
│   ├── exams/
│   │   ├── ExamSelection.jsx       # Wybór egzaminu (Prawo / Rachunkowość)
│   │   └── ModeSelection.jsx       # Wybór trybu (Trening / Test)
│   ├── training/
│   │   ├── TrainingMode.jsx        # Obsługa trybu Trening
│   │   ├── QuestionDisplay.jsx     # Wyświetlanie pytania
│   │   └── AnswerOptions.jsx       # Opcje odpowiedzi A/B/C z feedbackiem
│   ├── test/
│   │   ├── TestMode.jsx            # Obsługa trybu Test
│   │   ├── QuestionDisplay.jsx     # Wyświetlanie pytania (wersja testowa)
│   │   ├── AnswerOptions.jsx       # Opcje odpowiedzi A/B/C (bez feedbacku)
│   │   ├── Timer.jsx               # Zegar odliczający 60 minut
│   │   └── Navigation.jsx          # Nawigacja między pytaniami
│   └── results/
│       └── ResultsSummary.jsx      # Podsumowanie punktów po teście
├── data/
│   ├── prawo_pytania.json          # Baza pytań egzaminu "Prawo ubezpieczeniowe i podatkowe"
│   └── rachunkowosc_pytania.json   # Baza pytań egzaminu "Rachunkowość i sprawozdawczość zakładu ubezpieczeń"
├── hooks/
│   └── useQuestions.js             # Hook do ładowania pytań z localStorage
├── utils/
│   ├── shuffleArray.js             # Funkcja losowania tablicy
│   └── calculateScore.js           # Funkcja obliczania wyniku (+3/-2/0)
├── App.jsx                         # Komponent główny
└── index.js                        # Punkt wejścia aplikacji
```

### 6.2 Nazewnictwo

| Element | Konwencja | Przykład |
|---------|-----------|---------|
| **Komponenty React** | PascalCase | `QuestionDisplay.jsx`, `AnswerOptions.jsx` |
| **Pliki utilitарные** | camelCase | `shuffleArray.js`, `calculateScore.js` |
| **Custom hooks** | camelCase z prefiksem `use` | `useQuestions.js` |
| **Pliki danych** | camelCase z sufiksem `_pytania` | `prawo_pytania.json`, `rachunkowosc_pytania.json` |
| **Stały** | UPPER_SNAKE_CASE | `MAX_TEST_QUESTIONS = 40`, `TEST_DURATION_MINUTES = 60` |
| **Zmienne stanu** | camelCase | `selectedExam`, `userAnswers`, `currentQuestionIndex` |
| **Pliki CSS/klasy** | Brak dedykowanego CSS — klasy Tailwind inline | `className="bg-blue-500 text-white p-4"` |

### 6.3 Standard kodu

- **Formatowanie**: Konsekwentne wcięcia (2 spacje), średniki na końcu instrukcji
- **Komponenty**: Małe, o jednej odpowiedzialności (każdy komponent = jedna funkcja)
- **Komentarze**: Wyjaśniają DLACZEGO, nie CO. Komentarz wymagany przy każdej nieoczywistej decyzji technicznej
- **Prop drilling**: Dopuszczalny przy prostych przypadkach; Context API gdy stan współdzielony przez >3 komponenty
- **Optymalizacja**: React.memo / useCallback wyłącznie przy udowodnionej potrzebie (profilowanie)
- **Obsługa błędów**: Fallback UI gdy baza pytań nie załaduje się; walidacja wejścia użytkownika (np. wymagane zaznaczenie odpowiedzi przed przejściem dalej w trybie Trening)
- **Brak logowania** konsolowego w kodzie produkcyjnym
- **Klucze w listach**: Każdy element listowany (`map`) musi mieć unikalny `key`

### 6.4 Konwencje API

Na etapie MVP **brak API** — aplikacja jest w pełni client-side. Konwencje dotyczą wewnętrznej struktury danych:

#### Format bazy pytań (JSON)

```json
[
  {
    "id": 1,
    "question": "Treść pytania?",
    "options": {
      "A": "Odpowiedź A",
      "B": "Odpowiedź B",
      "C": "Odpowiedź C"
    },
    "correctAnswer": "B",
    "category": "kategoria_tematyczna"
  }
]
```

#### Klucze plików danych

| Plik | Katalog | Opis |
|------|---------|------|
| `prawo_pytania.json` | `src/data/` | Pytania egzaminu „Prawo ubezpieczeniowe i podatkowe" |
| `rachunkowosc_pytania.json` | `src/data/` | Pytania egzaminu „Rachunkowość i sprawozdawczość zakładu ubezpieczeń" |

#### Klucze stanu aplikacji (React State / Context)

| Klucz | Typ | Opis |
|-------|-----|------|
| `selectedExam` | string | Wybrany egzamin (`"prawo"` lub `"rachunkowosc"`) |
| `selectedMode` | string | Wybrany tryb (`"training"` lub `"test"`) |
| `currentQuestionIndex` | number | Indeks bieżącego pytania w sesji |
| `userAnswers` | object | Mapa indeks_pytania → wybrana_opcja |
| `isCorrect` | boolean | Feedback poprawności odpowiedzi (tryb Trening) |
| `showFeedback` | boolean | Czy wyświetlić feedback po udzieleniu odpowiedzi |
| `timerRemaining` | number | Pozostały czas w sekundach (tryb Test) |
| `isTestSubmitted` | boolean | Czy egzamin został oddany |
| `testStartTime` | Date | Czas rozpoczęcia testu |

### 6.5 Konwencje bazy danych

| Aspekt | Konwencja |
|--------|-----------|
| **Format** | JSON |
| **Lokalizacja** | `src/data/` w repozytorium; `localStorage` w przeglądarce |
| **Ładowanie** | Przy pierwszym uruchomieniu (`useQuestions` hook) plik JSON z bundle jest kopiowany do localStorage |
| **Aktualizacja** | Ręczna — zmiana pliku JSON, commit i redeploy. Brak panelu administracyjnego. |
| **Identyfikacja egzaminów** | Dwa osobne pliki: `prawo_pytania.json` i `rachunkowosc_pytania.json` |
| **Minimalna liczba pytań** | 30 pytań na egzamin (wymóg MVP) |
| **Klucz główny** | `id` (numer porządkowy w tablicy) — unikalny w obrębie pliku JSON |
| **Kopia bezpieczeństwa** | Baza źródłowa zawsze w repozytorium Git; localStorage jest efemeryczne |

### 6.6 Konwencje testów

| Aspekt | Konwencja |
|--------|-----------|
| **Metoda** | Testy manualne z użytkownikami (MVP) |
| **Grupa testowa** | 5–10 kandydatów na aktuariuszy |
| **Kryteria sukcesu** | >80% użytkowników rozwiązuje ≥5 pytań/sesja; >75% pozytywnych opinii w ankiecie |
| **Środowisko** | Rzeczywiste przeglądarki na urządzeniach docelowych |
| **Scenariusze testowe** | (1) Przepływ od strony startowej do pierwszego pytania (max 3 kliknięcia); (2) Rozwiązanie 10+ pytań w trybie Trening z feedbackiem; (3) Przepływ pełnego testu (40 pytań, timer, podsumowanie); (4) Powrót do wyboru egzaminu po zakończeniu |
| **Zbieranie feedbacku** | Ankieta po sesji testowej (metryki JTBD) |
| **Automatyzacja** | Nie planowana na etapie MVP; ewentualna implementacja w przyszłości (np. Playwright, Jest) |

### 6.7 Konwencje dokumentacji

| Aspekt | Konwencja |
|--------|-----------|
| **Język** | Polski (dokumentacja biznesowa i techniczna) |
| **Format** | Markdown |
| **Struktura katalogów** | `docs/business/` — analizy biznesowe, JTBD, ICP, MVP scope; `docs/architecture/` — system overview, ADR; `docs/tech/` — stack technologiczny (niniejszy dokument); `docs/plans/` — plany implementacyjne |
| **Styl** | Nagłówki H1–H3, tabele porównawcze, jasne statusy (Accepted/Proposed/Do uzupełnienia) |
| **Status decyzji** | Każda technologia musi mieć oznaczony status: **Accepted**, **Proposed** lub **Do uzupełnienia** |
| **Powiązania** | Każdy dokument musi wskazywać powiązane dokumenty (cross-references) zgodnie z SDD |
| **Wersjonowanie** | Dokumentacja wersjonowana razem z kodem w repozytorium Git |
| **Aktualność** | Każda zmiana w kodzie wymaga aktualizacji odpowiednich dokumentów SDD (zgodnie z ADR 002) |

---

## 7. Podsumowanie statusu decyzji

| # | Technologia | Kategoria | Status |
|---|-------------|-----------|--------|
| 1 | React JS | Frontend | **Accepted** |
| 2 | Tailwind CSS | Frontend | **Accepted** |
| 3 | HTML5 / CSS3 / ES6+ | Frontend | **Accepted** |
| 4 | Brak backendu | Backend | **Accepted** |
| 5 | localStorage | Baza danych | **Accepted** |
| 6 | `prawo_pytania.json` | Dane egzaminu Prawa | **Accepted** |
| 7 | `rachunkowosc_pytania.json` | Dane egzaminu Rachunkowości | **Accepted** |
| 8 | Brak uwierzytelniania | Auth | **Accepted** |
| 9 | Testy manualne | Testy | **Accepted** |
| 10 | GitHub Pages | Deployment | **Accepted** |
| 11 | Single environment | Środowiska | **Accepted** |
| 12 | npm audit | Bezpieczeństwo | **Accepted** |
| 13 | React DevTools | Narzędzie deweloperskie | **Accepted** |
| 14 | Tailwind IntelliSense | Narzędzie deweloperskie | **Accepted** |

---

*Dokument utworzony: 2026-05-11 | Wersja: 1.0 | Metodologia: Spec Driven Development (SDD)*  
*Następny przegląd: po zakończeniu Fazy 1 (MVP Tryb Trening)*