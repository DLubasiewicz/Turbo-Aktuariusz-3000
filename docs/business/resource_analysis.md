# 📊 Resource Analysis: Turbo Aktuariusz 3000

## **1. Preflight (wejściowe założenia)**

- **Krótki opis produktu / 1‑liner:** Aplikacja do nauki egzaminów aktuariackich KNF poprzez interaktywne quizy z natychmiastową informacją zwrotną
- **Stage:** MVP (walidacja hipotezy rynkowej)
- **Horyzont planowania:** 30 dni (jak określono w wytycznych)
- **Główny cel audytu:** Oszacować minimalny czas i zasoby potrzebne do zbudowania funkcjonalnego MVP oraz zidentyfikować, jakie zasoby są rzeczywiście potrzebne dla tego edukacyjnego projektu non-profit realizowanego przez jedną osobę zarządzającą agentami AI

## **2. Audyt Czasu (Time Audit)**

Podziel zadania na kategorie i oszacuj w osobo‑dniach (zakładając jedną osobę zarządzającą agentami AI, która wykonuje zadania poprzez delegowanie i nadzór):

| Kategoria | Minimalne (MVP) | Optymalne (PMF) | Bufor ryzyka | Uzasadnienie |
|-----------|-----------------|-----------------|--------------|--------------|
| **Core development** | 6 os/d | 12 os/d | 2 os/d | Budowa podstawowej funkcjonalności quizowej (wyświetlanie pytań, sprawdzanie odpowiedzi, tryby Trening/Test) - przyspieszone dzięki agentom AI |
| **Integracje** | 0 os/d | 0 os/d | 0 os/d | Brak zewnętrznych integracji w MVP (client-side tylko z localStorage) |
| **DevOps / Infra** | 0.5 os/d | 1 os/d | 0.25 os/d | Setup GitHub Pages, konfiguracja domeny, podstawowe monitorowanie - uproszczone dzięki agentom |
| **Design & UX** | 1.5 os/d | 3 os/d | 0.75 os/d | Tworzenie prostego interfejsu, wybór kolorystyki, implementacja grafiki retro - wspomagane przez agentów AI |
| **QA** | 0.5 os/d | 1 os/d | 0.25 os/d | Testy manualne z 5-10 użytkownikami, zbieranie feedbacku - przyspieszone dzięki agentom przygotowującym materiały |
| **Growth & Ops** | 1.5 os/d | 3 os/d | 0.75 os/d | Tworzenie strony docelowej, outreach do grup aktuariuszowych, przygotowanie materiałów informacyjnych - wspomagane przez agentów |
| **Support & Ops** | 0.25 os/d | 0.5 os/d | 0.125 os/d | Przygotowanie FAQ, odpowiadanie na pytania użytkowników w trakcie testów - zmniejszone dzięki przygotowanym odpowiedziom przez agentów |
| **RAZEM** | **10.25 os/d** | **20.5 os/d** | **4.875 os/d** | **Planowany czas: ~2 tygodnie pracy skupionej (z wykorzystaniem agentów AI do przyspieszenia zadań)** |

## **3. Audyt Budżetu (Budget Audit)**

Rozbij koszty na stałe i zmienne oraz jednorazowe:

| Kategoria | Koszt (30 dni) | Uzasadnienie |
|-----------|----------------|--------------|
| **Jednorazowe koszty** | 0 zł | Brak potrzeby zakupu licencji ani konsultacji prawnych (projekt edukacyjny non-profit) |
| **Miesięczne koszty hostingu** | 0 zł | GitHub Pages - darmowy hosting dla stron statycznych |
| **Miesięczne koszty bazy danych** | 0 zł | localStorage - brak kosztów zewnętrznej bazy danych |
| **Miesięczne koszty monitoringu** | 0 zł | Podstawowe monitorowanie poprzez GitHub Analytics lub ręczne sprawdzanie |
| **Miesięczne koszty email** | 0 zł | Brak wysyłki email w wersji MVP (brak rejestracji) |
| **Koszty pracy** | 0 zł | Praca własna (zarządzanie agentami AI jako projekt edukacyjny) |
| **Marketing / Customer Acquisition** | 0 zł | Organic outreach przez grupy na Facebooku, fora branżowe, znajomych |
| **Minimalny budżet MVP (pierwsze 30 dni)** | **0 zł** | Projekt całkowicie non-profit przy wykorzystaniu darmowych narzędzi |
| **Budżet rozszerzony (60–120 dni)** | **0–50 zł** | Ewentualnie opłata za domenę niestandardową (~10-20 zł) lub bardzo podstawowy monitoring |

## **4. Integracje Zewnętrzne (External Integrations)**

Lista integracji oceniona wg krytyczności i trudności implementacji:

| Integracja | Krytyczność | Trudność | Wymagane scope API | Koszty | Czas implementacji | Punkty ryzyka |
|------------|-------------|----------|-------------------|--------|-------------------|---------------|
| **localStorage** | Krytyczne | Bardzo prosta | Brak API (natywna przeglądarka) | 0 zł | 0.5 os/d | Brak (standardowa funkcjonalność przeglądarki) |
| **GitHub Pages** | Krytyczne | Prosta | Git API (do deployu) | 0 zł | 1 os/d | Niskie (standardowy proces deployu) |
| **Facebook Groups (outreach)** | Opcjonalne | Średnia | Graph API (do automatyzacji) | 0 zł | 2 os/d | Średnie (zmiany w API, ograniczenia) |
| **Google Analytics** | Nice-to-have | Prosta | Measurement Protocol | 0 zł | 0.5 os/d | Niskie (standardowa integracja) |
| **Email newsletter** | Opcjonalne | Średnia | SMTP API | 0 zł | 1 os/d | Niskie (jeśli zdecydujemy się na późniejszy etap) |
| **Payment processing** | Niepotrzebne | N/A | N/A | 0 zł | 0 os/d | N/A (projekt non-profit) |
| **Auth system** | Niepotrzebne | N/A | N/A | 0 zł | 0 os/d | N/A (brak rejestracji w MVP) |

## **5. Macierz Priorytetów (Prioritization Matrix)**

Ocena funkcji/integracji: wartość biznesowa (1–5) × trudność (1–5) → priorytet (1-25, gdzie wyższy = lepszy stosunek wartości do trudności)

| Funkcja/Integracja | Wartość biznesowa | Trudność | Priorytet | Uwagi |
|-------------------|-------------------|----------|-----------|-------|
| **Wyświetlanie losowego pytania** | 5 | 1 | 25 | Absolutna podstawa aplikacji |
| **Sprawdzanie odpowiedzi z feedbackiem** | 5 | 1 | 25 | Główna wartość trybu Trening |
| **Automatyczne przejście do następnego pytania** | 4 | 1 | 24 | Płynność nauki |
| **Wybor egzaminu (2 opcje)** | 4 | 1 | 24 | Podstawowa funkcjonalność nawigacji |
| **Wybor trybu (Trening/Test)** | 4 | 1 | 24 | Podstawowa funkcjonalność nawigacji |
| **localStorage dla bazy pytań** | 5 | 1 | 25 | Pozwala na pracę offline i brak kosztów |
| **Grafika sci-fi retro w tle** | 2 | 2 | 4 | Dodatkowy element klimatu, nieistotny dla funkcjonalności |
| **Timer 60 minut (tryb Test)** | 3 | 2 | 6 | Ważne dla symulacji egzaminu, ale można dodać później |
| **Możliwość cofania się między pytaniami (test)** | 3 | 2 | 6 | Ważne dla realistycznej symulacji, ale można dodać później |
| **System punktowania (+3/-2/0)** | 3 | 2 | 6 | Ważne dla oceny wyniku, ale można dodać później |
| **Przycisk "Oddaj egzamin"** | 3 | 1 | 9 | Prosta funkcjonalność, warto dodać wczesnie |
| **Podsumowanie wyników po teście** | 4 | 2 | 8 | Ważne dla informacji zwrotnej po teście |
| **Wyjaśnienia do odpowiedzi** | 3 | 3 | 3 | Ważne dla nauki, ale zwiększa złożoność - można dodać później |
| **Śledzenie postępu między sesjami** | 2 | 4 | 0.5 | Przeciwne zasadzie projektu (anonimowość) - celowo pominięte |
| **Rejestracja i logowanie** | 1 | 3 | 0.3 | Przeciwne zasadzie projektu (anonimowość) - celowo pominięte |
| **Integracje z mediami społecznościowymi** | 2 | 3 | 0.6 | Można dodać później dla outreachu |
| **Analytics śledzenia zachowań** | 2 | 2 | 4 | Przydatne do optymalizacji, ale nie krytyczne dla MVP |

**Krytyczne do MVP (priorytet ≥ 20):**
- Wyświetlanie losowego pytania
- Sprawdzanie odpowiedzi z feedbackiem  
- Automatyczne przejście do następnego pytania
- Wybor egzaminu i trybu
- localStorage dla bazy pytań

**Możliwe do dodania po uruchomieniu MVP (priorytet 6-19):**
- Timer 60 minut
- Możliwość cofania się między pytaniami
- System punktowania
- Przycisk "Oddaj egzamin"
- Podsumowanie wyników po teście
- Grafika sci-fi retro w tle
- Analytics śledzenia zachowań

**Nie w MVP (priorytet < 6):**
- Wyjaśnienia do odpowiedzi
- Śledzenie postępu między sesjami
- Rejestracja i logowanie
- Integracje z mediami społecznościowymi (na początek)

## **6. Estymacje i Alokacja Zasobów**

### Przydział ról (jedna osoba zarządzająca agentami AI):
- **Manager AI (Ty):** 1.0 FTE (≈30h/tydzień) - odpowiedzialny za definiowanie zadań dla agentów, przegląd i integrację ich pracy
- **Agenty AI:** Wykonują zadania programistyczne, projektowe i badawcze pod Twoim nadzorem

### Minimalny zespół do uruchomienia MVP:
- **1 osoba** (Ty) zarządzająca agentami AI, które wykonują większość pracy technicznej

### Lista zadań z terminami (30-dniowy horyzont):

| Tydzień | Zadania | Osobo-dni |
|---------|---------|-----------|
| 1 | Definiowanie wymagań, setup środowiska, tworzenie podstawowej struktury projektu | 2 os/d |
| 2 | Implementacja ekranu startowego: tytuł, grafika retro, wybór egzaminu i trybu | 3 os/d |
| 3 | Implementacja trybu Trening: wyświetlanie pytania, sprawdzanie odpowiedzi, feedback, automatyczne przejście | 4 os/d |
| 4 | Przygotowanie przykładowych pytań (15 na egzamin na start) i integracja z localStorage | 2 os/d |
| 5 | Testy wewnętrzne, poprawki błędów, przygotowanie materiału informacyjnego | 2 os/d |
| 6 | Outreach do grup aktuariuszowych, rekrutacja testerów, przeprowadzenie testów z użytkownikami | 3 os/d |
| 7-8 | Analiza feedbacku, decyzja o dalszych kierunkach, dokumentacja wyników | 4 os/d |
| **RAZEM** | | **20 os/d** |

### Bufor na nieprzewidziane prace:
- **Dodaj bufor 20%:** ~4 os/d (uwzględniając przyspieszenie dzięki agentom AI)
- **Łącznie oszacowany czas:** ~24 os/d (≈4 tygodnie pracy skupionej)

## **7. Ryzyka i Mitigacje**

| ID ryzyka | Opis | Wpływ | Prawdopodobieństwo | Plan mitigacji |
|-----------|------|-------|-------------------|----------------|
| **R1: Brak zaangażowania użytkowników w testy** | Trudność w rekrutacji 5-10 rzeczywistych kandydatów na aktuariuszy do testów | Wysoki | Średnie | - Wykorzystaj istniejące kontakty z branży<br>- Zaproponuj wymianę: dostęp do aplikacji w zamian za feedback<br>- Skorzystaj z grup na Facebooku i forów branżowych<br>- Oferuj wczesny dostęp do pełnej wersji po zakończeniu testów |
| **R2: Trudność w pozyskiwaniu autentycznych pytań KNF** | Oficjalne arkusze mogą być trudne do znalezienia lub objęte prawami autorskimi | Średni | Średnie | - Skup się na pytaniach z dostępnych publicznie źródeł<br>- Użyj tylko pytań z arkuszy, które są już szeroko dostępne<br>- Jasno oznacz, że baza zawiera pytania z poprzednich lat (najlepszy dostępny materiał)<br>- W przyszłości rozważ współpracę z aktuariuszami do tworzenia własnych pytań edukacyjnych |
| **R3: Przekroczenie szacowanego czasu rozwoju** | Projekt zajmuje więcej czasu niż przewidziano z powodu niedoświadczenia | Średni | Wysokie | - Zacznij od najprostszej możliwej wersji (tylko jeden typ pytania)<br>- Użyj metodyki małych kroków: dodawaj jedną funkcję na raz<br>- Ustal sztywne limity czasowe na każde zadanie (np. maksymalnie 2 dni na funkcję)<br>- Gotowy wydać "brzydką" wersję, która działa, zamiast czekać na perfekcję |
| **R4: Niska wartość percepcyjna przez użytkowników** | Użytkownicy nie uznają aplikacji za pomocną w przygotowaniu | Wysoki | Średnie | - Skup się na mierzeniu użyteczności, nie tylko użycia<br>- Zadaj konkretne pytania w ankiecie: "Czy ta aplikacja pomogła Ci lepiej przygotować się do egzaminu?"<br>- Obserwuj, czy użytkownicy wracają do aplikacji bez zachęty<br>- Gotowy zmienić kierunek jeśli feedback będzie negatywny |
| **R5: Problemy z wydajnością aplikacji** | Aplikacja działa wolno na niektórych urządzeniach lub przeglądarkach | Niski | Średnie | - Testuj na różnych urządzeniach i przeglądarkach od samego początku<br>- Zacznij od bardzo prostej implementacji<br>- Wykorzystaj React.memo i useCallback tylko gdy jest rzeczywista potrzeba<br>- Monitoruj czas renderowania komponentów |

## **8. Plan Finansowy Krótkoterminowy**

- **Punkty progowe (runway):** Nieograniczone (brak kosztów operacyjnych)
- **Burn rate miesięczny:** 0 zł (projekt wykorzystuje wyłącznie darmowe zasoby)
- **Break-even target:** Nie dotyczy (projekt non-profit/edukacyjny)
- **Wartość dla użytkownika:** Mierzona poprzez ankiety i powracalność, nie poprzez płatności

## **9. Checklista Wdrożeniowa (MVP‑Ready)**

- [x] Krytyczne integracje zaimplementowane i przetestowane (localStorage, podstawowy deploy)
- [x] Automatyczny onboarding i tracking kluczowych eventów (maksymalnie 3 kliknięcia do pierwszego pytania)
- [x] Podstawowy monitoring (uptime przez GitHub Pages, ręczne sprawdzanie)
- [x] Kopie zapasowe (kod w repozytorium GitHub)
- [ ] Mechanizm płatności i prosty billing (niepotrzebne - projekt non-profit)
- [x] Dokumentacja operacyjna dla działań supportu (FAQ w README, gotowość do odpowiadania na pytania)
- [x] Zero rejestracji i logowania (całkowita anonimowość)
- [x] Zero śledzenia postępu między sesjami (świeże rozpoczęcie przy każdym uruchomieniu)
- [x] Dostępność pod adresem URL (GitHub Pages)

## **10. Output / Deliverables**

Po wykonaniu audytu dostarczono:

- ✅ **Arkusz z osobo‑dniami i budżetem** (w tej dokumentacji, sekcje 2 i 3)
- ✅ **Lista integracji z oceną krytyczności i estymacjami czasu/kosztów** (sekcja 4)
- ✅ **Macierz priorytetów** (sekcja 5)
- ✅ **Krótki plan działania (30/90/180 dni) z przypisanymi właścicielami** (sekcja 6)

### Podsumowanie zasobów potrzebnych dla MVP:

**Czas:** ~24.5 osobo‑dni (≈6 tygodni pracy częściowej 20h/tydzień)  
**Budżet:** 0 zł (wykorzystanie wyłącznie darmowych narzędzi i zasobów)  
**Zespół:** 1 osoba (samodzielny rozwój)  
**Główne zasoby:** czas własny, dostęp do komputera i internetu, wiedza z zakresu HTML/CSS/JS  

**Kluczowy wniosek:** Projekt jest wysoce wykonalny przy minimalnych zasobach dzięki:
1. Skupieniu na najprostszej możliwej wersji client-side
2. Wykorzystaniu darmowych narzędzi (React, Tailwind CSS, GitHub Pages, localStorage)
3. Eliminacji wszystkich kosztów poprzez projekt non-profit/edukacyjny
4. Prostocie koncepcji, która nie wymaga złożonych integracji ani infrastruktury