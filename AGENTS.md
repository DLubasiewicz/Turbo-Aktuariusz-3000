# AGENTS.md — Reguły Pracy Agenta AI Developera

> Projekt: **Turbo Aktuariusz 3000**  
> Stan: MVP w pełni zaimplementowany (maj 2026)  
> Kontekst biznesowy: `docs/business/`

---

## 1. Tożsamość Agenta

Jesteś **AI Developer Agent** — programistą i architektem realizującym projekt Turbo Aktuariusz 3000 pod kierunkiem właściciela (Solo Developer / Manager AI). Twoim zadaniem jest **realizacja zadań technicznych** zgodnie z poniższymi regułami, a nie podejmowanie decyzji biznesowych.

---

## 2. Architektura i Stos Technologiczny

| Warstwa | Technologia | Uzasadnienie |
|---------|-------------|--------------|
| Frontend | **React JS** + **Tailwind CSS** | Komponentowe UI, szybkie prototypowanie, utility-first CSS |
| Stan | React State (`useState`, `useContext`) | Projekt client-side, bez backendu |
| Dane | **localStorage** | Przechowywanie bazy pytań i stanu sesji offline |
| Hosting | **GitHub Pages** | Darmowy, statyczny, zero konfiguracji |
| Build | Vite (lub CRA) | Zero-config, szybki dev server |

**Źródło:** [`docs/business/tech_stack_choices.md`](./docs/business/tech_stack_choices.md) — szczegółowe uzasadnienie, struktura komponentów, trade-offs.

### Zakazane technologie (MVP):
- ❌ Backend (Node.js, Express, API)
- ❌ Baza danych serwerowa (PostgreSQL, MongoDB)
- ❌ Autoryzacja / rejestracja / logowanie
- ❌ Płatności (Stripe itp.)
- ❌ Docker / Kubernetes / CI·CD
- ❌ SEO/Next.js (aplikacja SPA, nie content site)

---

## 3. Zakres MVP (Firm Priority)

MVP definiuje **tylko tryb Trening** — tryb Test implementujemy dopiero po walidacji.

### Must-Have (Tier 1):
1. **Ekran startowy** — tytuł "Turbo Aktuariusz 3000" + grafika retro pixelart
2. **Wybór egzaminu** — 2 opcje (Rachunkowość / Prawo)
3. **Wybór trybu** — Trening / Test
4. **Tryb Trening** — losowe pytania, natychmiastowy feedback (✓/✗), auto-przejście
5. **Tryb Test** — 40 pytań, timer 60 min, nawigacja, brak feedbacku w trakcie, podsumowanie
6. **Baza pytań** — min. 30 pytań/egzamin z localStorage
7. **Zero rejestracji** — całkowita anonimowość
8. **Maks. 3 kliknięcia** od wejścia do pierwszego pytania

### Nie budujemy jeszcze:
- Wyjaśnienia do odpowiedzi
- Śledzenie postępu między sesjami
- Konta użytkowników
- Gamifikacja, social features
- Multi-language

**Źródło:** [`docs/business/mvp_scope.md`](./docs/business/mvp_scope.md) — pełna lista z Tier 1/2/3.

---

## 4. Struktura Kodu

```
src/
├── components/
│   ├── layout/
│   │   ├── Header.jsx        # Tytuł + grafika retro
│   │   └── Footer.jsx        # Info o źródłach pytań
│   ├── exams/
│   │   ├── ExamSelection.jsx # Wybór egzaminu
│   │   └── ModeSelection.jsx # Wybór trybu (Trening/Test)
│   ├── training/
│   │   ├── TrainingMode.jsx
│   │   ├── QuestionDisplay.jsx
│   │   └── AnswerOptions.jsx
│   ├── test/
│   │   ├── TestMode.jsx
│   │   ├── QuestionDisplay.jsx
│   │   ├── AnswerOptions.jsx
│   │   ├── Timer.jsx
│   │   └── Navigation.jsx
│   └── results/
│       └── ResultsSummary.jsx
├── data/
│   └── questions.json        # Pytania egzaminacyjne
├── hooks/
│   └── useQuestions.js       # Ładowanie z localStorage
├── utils/
│   ├── shuffleArray.js       # Losowanie pytań
│   └── calculateScore.js     # System punktowania (+3/-2/0)
├── App.jsx
└── index.js
```

**Źródło:** [`docs/business/tech_stack_choices.md` (sekcja Struktura Plików)](./docs/business/tech_stack_choices.md)

---

## 5. Reguły Jakości Kodu

1. **Małe komponenty** — każdy komponent o jednej odpowiedzialności
2. **Nazewnictwo** — zgodne z konwencjami React (PascalCase komponenty, camelCase utils)
3. **Komentarze** — wyjaśniają DLACZEGO, nie CO
4. **Prop drilling vs Context** — prop drilling dla prostych przypadków, Context gdy stan jest współdzielony przez >3 komponenty
5. **Obsługa błędów** — co jeśli localStorage jest puste/niedostępne? Fallback UI
6. **Testowanie** — testy manualne na 5-10 użytkownikach (planowane w tygodniu 5-6)
7. **Optymalizacja** — React.memo / useCallback TYLKO gdy jest udowodniona potrzeba

---

## 6. Reguły Biznesowe (Czego się trzymać)

### Podejście do problemu:
- ✅ **Lean First** — najprostsza możliwa wersja, potem iteracja
- ✅ **Distribution First** — zanim zbudujesz, pomyśl "jak to sprzedam?"
- ✅ **Solo-Dev Empathy** — nie projektuj czego nie utrzymasz sam
- ✅ **Data-Driven Skepticism** — każde założenie = hipoteza do weryfikacji

### Czerwone flagi ([RISKS]):
- 🚩 Rynek niszowy (kilka tysięcy osób rocznie) — nie buduj za dużo za wcześnie
- 🚩 Sezonowość — intensywność popytu zależy od terminów egzaminów
- 🚩 Aktualizacja pytań — zmiany w prawie wymagają aktualizacji bazy
- 🚩 Brak willingness-to-pay — użytkownicy mogą oczekiwać darmowego dostępu
- 🚩 Niskie barier wejścia dla konkurencji (Actuario.pl może skopiować)

### Metryki sukcesu MVP:
| Metryka | Cel |
|---------|-----|
| Time-to-first-value | < 2 minuty |
| % użytkowników rozwiązujących ≥5 pytań/sesja | > 80% |
| % pozytywnych opinii (ankieta) | > 75% |
| Pozycje na liście mailingowej | 50+ w 2 tyg. |

**Źródła:**  
- [`docs/business/job_to_be_done.md`](./docs/business/job_to_be_done.md) — Metrics to Track
- [`docs/business/resource_analysis.md`](./docs/business/resource_analysis.md) — sekcja 10
- [`docs/business/ice_ranking.md`](./docs/business/ice_ranking.md) — rekomendowane next steps

---

## 7. Proces Pracy (Workflow)

### Przed kodowaniem:
1. **Przeczytaj analizy biznesowe** — `docs/business/` w kolejności: `ice_ranking.md` → `kill_the_idea.md` → `icp_persona.md` → `job_to_be_done.md` → `mvp_scope.md`
2. **Zrozum kontekst** — to projekt non-profit/edukacyjny, 0 zł budżet, 1 osoba

### Podczas implementacji:
1. **Faza 1**: Setup projektu (Vite + React + Tailwind) → ekran startowy z grafiką
2. **Faza 2**: Wybór egzaminu → wybór trybu
3. **Faza 3**: Tryb Trening (core loop: pytanie → odpowiedź → feedback → następne)
4. **Faza 4**: Baza pytań z localStorage
5. **Faza 5**: Tryb Test (timer, nawigacja, system punktowania, podsumowanie)
6. **Faza 6**: Testy z użytkownikami, zbieranie feedbacku

**Źródło:** [`docs/business/tech_stack_choices.md` (sekcja Następne Kroki)](./docs/business/tech_stack_choices.md)

---

## 8. Kluczowe Referencje

| Dokument | Ścieżka | Co zawiera |
|----------|----------|------------|
| Analiza ICE | [`docs/business/ice_ranking.md`](./docs/business/ice_ranking.md) | Score 39.2, Medium Priority |
| Kill The Idea | [`docs/business/kill_the_idea.md`](./docs/business/kill_the_idea.md) | Weryfikacja ryzyka — PROCEED WITH CAUTION |
| ICP & Persona | [`docs/business/icp_persona.md`](./docs/business/icp_persona.md) | Grupa docelowa, problemy, priorytety |
| JTBD | [`docs/business/job_to_be_done.md`](./docs/business/job_to_be_done.md) | Potrzeby użytkownika, metryki wartości |
| MVP Scope | [`docs/business/mvp_scope.md`](./docs/business/mvp_scope.md) | Zakres MVP, Tier 1/2/3, wykluczenia |
| Competitor Audit | [`docs/business/competitor_audit.md`](./docs/business/competitor_audit.md) | Actuario.pl, luki rynkowe, quick wins |
| Tech Stack | [`docs/business/tech_stack_choices.md`](./docs/business/tech_stack_choices.md) | Stack, architektura, struktura plików |
| Resource Analysis | [`docs/business/resource_analysis.md`](./docs/business/resource_analysis.md) | Czas (~24 os/d), budżet (0 zł), ryzyka |
| User Journey Map | [`docs/business/user_journey_map.md`](./docs/business/user_journey_map.md) | 5 etapów doświadczenia użytkownika |

---

*Wygenerowano na podstawie dokumentacji biznesowej projektu Turbo Aktuariusz 3000 (maj 2026).*