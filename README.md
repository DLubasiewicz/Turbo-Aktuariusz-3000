# Turbo Aktuariusz 3000

Aplikacja do nauki egzaminów aktuariackich KNF poprzez interaktywne quizy z natychmiastową informacją zwrotną.

## 📋 Opis projektu

**Turbo Aktuariusz 3000** to aplikacja edukacyjna non-profit stworzona dla kandydatów na aktuariuszy przygotowujących się do egzaminów Komisji Nadzoru Finansowego (KNF): "Rachunkowość i sprawozdawczość zakładu ubezpieczeń" oraz "Prawo ubezpieczeniowe i podatkowe".

Aplikacja umożliwia naukę poprzez interaktywne quizy z dwoma trybami:
- **Tryb Trening**: Losowe pytania z natychmiastową informacją zwrotną (zielony ptaszek za poprawną odpowiedź, czerwony x za błędną)
- **Tryb Test**: Symulacja egzaminu z 40 pytaniami, limitem 60 minut, możliwością przemieszczania się między pytaniami i systemem punktowania (+3/-2/0, próg zdania 60 punktów)

## 🎯 Główne cechy

- **Zero rejestracji i logowania** - całkowita anonimowość
- **Zero śledzenia postępu między sesjami** - każde uruchomienie to świeże rozpoczęcie
- **Natychmiastowa informacja zwrotna** w trybie Trening
- **Realistyczna symulacja egzaminu** w trybie Test
- **Prosty, bezpośredni dostęp do nauki** - maksymalnie 3 kliknięcia od wejścia do rozwiązywania pierwszego pytania
- **Grafika science fiction w stylu retro** (pixelart) w tle

## 🛠️ Stos technologiczny

- **Frontend:** React JS + Tailwind CSS + HTML/CSS/JS
- **Baza danych:** localStorage (client-side only)
- **Hosting:** GitHub Pages
- **Stan aplikacji:** React State (useState, useContext)

Wybrany stack jest zoptymalizowany pod kątem szybkości rozwoju i minimalnych wymagań zasobowych, idealny dla projektu edukacyjnego realizowanego przez jedną osobę.

## 📚 Dokumentacja projektu

### Analizy biznesowe
- [`docs/business/`](docs/business/) — MVP scope, JTBD, ICP, ICE, konkurencja, GTM, zasoby

### Architektura i decyzje techniczne
- [`docs/architecture/`](docs/architecture/) — system overview + ADR (Architecture Decision Records)
- [`docs/tech/`](docs/tech/) — stack i wybory technologiczne
- [`docs/ui/`](docs/ui/) — specyfikacja ekranów i interfejsu

### Plany implementacji i rejestry
- [`docs/plans/`](docs/plans/) — 10 planów implementacji (wszystkie zrealizowane)
- [`implemented_plans.md`](implemented_plans.md) — rejestr realizacji planów
- [`implemented_features.md`](implemented_features.md) — opis zaimplementowanych funkcji MVP

### Workflows
- [`docs/workflows/plan.md`](docs/workflows/plan.md) — tworzenie planów implementacji (SDD)
- [`docs/workflows/implement.md`](docs/workflows/implement.md) — implementacja zgodnie z planem + aktualizacja rejestrów

### Role i proces
- [`docs/roles/`](docs/roles/) — definicje ról (Product Owner, Developer, Architect, UX/UI, Tester)

## 🤖 Agent AI

Plik [`AGENTS.md`](AGENTS.md) zawiera szczegółowe reguły pracy i wytyczne dla agenta AI developera. Obejmuje architekturę, zakres MVP, strukturę kodu, reguły jakości i proces pracy.

## 🚀 Jak uruchomić projekt

**Status implementacji:** MVP w pełni zaimplementowany — wszystkie 10 planów z `docs/plans/` zrealizowane (zobacz `implemented_plans.md` i `implemented_features.md`).

1. Sklonuj repozytorium:
   ```bash
   git clone <repository-url>
   cd turbo-aktuariusz-3000
   ```

2. Zainstaluj zależności:
   ```bash
   npm install
   ```

3. Uruchom aplikację w trybie deweloperskim:
   ```bash
   npm run dev
   ```

4. Otwórz http://localhost:5173 w przeglądce

**Zaimplementowane fazy MVP** (wszystkie ukończone):
- Start Screen, Exam Selection, Mode Selection
- Question Display + Answer Options
- Training: feedback, auto-advance, shuffle
- Test Mode: timer, nawigacja, scoring +3/-2/0, ResultsSummary
- LocalStorage + useQuestions hook + offline support

## 📈 Etapy rozwoju

Projekt został przygotowany przy użyciu metodologii SaaS Architect & Business Auditor, obejmującej:
1. Analiza ryzyk (WF_Kill_The_Idea) - werdykt: PROCEED WITH CAUTION
2. Scoping MVP (WF_MVP_Scoping) - zdefiniowanie minimalnej funkcjonalności
3. Mapa ścieżki użytkownika (WF_User_Journey_Map) - szczegółowe doświadczenie użytkownika
4. Analiza stosu technologicznego (WF_Tech_Stack_Audit) - wybór optymalnych technologii
5. Analiza Job To Be Done (WF_Job_To_Be_Done) - zrozumienie rzeczywistych potrzeb użytkowników
6. Analiza zasobów (WF_Resource_Analysis) - oszacowanie czasu i budżetu
7. Definicja ICP (WF_ICP_Persona) - profil idealnego klienta
8. Analiza ICE (WF_ICE_Ranking) - priorytetyzacja pomysłu (wynik: 39.2 → Priority: Medium)
9. Audyt konkurencji (WF_Competitor_Audit) - identyfikacja słabych punktów rywali i szans
10. Strategia Go-To-Market (WF_GTM_Strategy) - plan pozyskania pierwszych użytkowników

**Status:** Wszystkie analizy i implementacja MVP zakończone.

## 🎯 Wyróżnienie konkurencji

**Główna przewaga Turbo Aktuariusz 3000:**
- **Natychmiastowy feedback** - żaden konkurent (Actuario.pl, Perkmylife, SP-7) nie oferuje interaktywnych quizów z natychmiastową informacją zwrotną
- **Zero rejestracji** - pełna anominowość, brak barier wejścia
- **Całkowicie darmowe** - w fazie walidacji (konkurenci: 59-119 zł za moduł)
- **Maksymalnie 3 kliknięcia** do pierwszego pytania (vs. rejestracja → logowanie → zakup → nawigacja u konkurentów)

**Potencjalne zagrożenie:** Actuario.pl ma już platformę, społeczność i materiały - mogą dodać quizy z feedbackiem w każdej chwili.

**Kluczowa różnicowanie:** Niemożliwość lub bardzo trudność w dodaniu natychmiastowego feedbacku do istniejących platform (wymaga rearchitektury) vs. nasze rozwiązanie zbudowane od zera z tym jako core feature.

## 📝 Licencja

Projekt jest udostępniany na licencji MIT - zobacz plik LICENSE dla szczegółów.

## 👥 Autor

Dominika Lubasiewicz

(Projekt stworzony przez jedną osobę zarządzającą agentami AI jako projekt edukacyjny non-profit.)

---

*Ostatnia aktualizacja: 2026-05-19*
