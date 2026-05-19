## 🎯 MVP Scope: Turbo Aktuariusz 3000

### Target Metrics (Co chcesz walidować?)
- [ ] Czy użytkownicy znajdą aplikację pomocną w przygotowaniu do egzaminu? (cel: 80% pozytywnych opinii w ankiecie)
- [ ] Czy średni czas do pierwszej wartości (np. rozwiązanie pierwszych 10 pytań z feedbackiem) wynosi <2 minuty?
- [ ] Czy aplikacja jest intuicyjna w użyciu bez instrukcji? (cel: <5% użytkowników zgłasza trudności z nawigacją)
- [ ] Czy użytkownicy rozumieją, jak korzystać z aplikacji bez potrzeby instrukcji? (cel: >95% użytkowników potrafi rozpocząć naukę od razu)

### Core Loop (User Journey w MVP)
1. Wejście na stronę → widok tytułu "Turbo Aktuariusz 3000" z grafiką sci-fi retro → <5 sekund
2. Wybór egzaminu → wybór trybu (Trening/Test) → <10 sekund
3. Rozwiązywanie pytań z natychmiastową informacją zwrotną (Trening) lub symulacja egzaminu (Test) → <20 sekund na pierwsze pytanie
4. Kontynuowanie nauki lub zakończenie sesji → użytkownik decyduje kiedy zakończyć

### Tier 1 Features (Must-Have)
- [ ] **Zero rejestracji i logowania** - całkowita anonimowość, brak śledzenia użytkownika
- [ ] **Brak śledzenia postępu między sesjami** - każde uruchomienie to świeże rozpoczęcie
- [ ] **Tytuł i grafika**: "Turbo Aktuariusz 3000" z grafiką science fiction w stylu retro (pixelart) w tle
- [ ] Wybór między dwoma egzaminami: 
    - "Rachunkowość i sprawozdawczość zakładu ubezpieczeń"
    - "Prawo ubezpieczeniowe i podatkowe"
- [ ] Tryb "Trening": 
    - Losowe wybieranie pytań z bazy
    - Natychmiastowa informacja zwrotna po każdej odpowiedzi (zielony "ptaszek" za poprawną, czerwony "x" za błędną z podświetleniem poprawnej odpowiedzi)
    - Automatyczne przejście do następnego pytania po udzieleniu odpowiedzi
    - Brak limitu czasu na udzielenie odpowiedzi
    - Możliwość kontynuowania nauki tak długo, jak użytkownik chce
- [ ] Tryb "Test": 
    - Dokładnie 40 losowo wybranych pytań z bazy (jak na prawdziwym egzaminie)
    - Limit czasu 60 minut (zegar odliczający w prawym górnym rogu)
    - Możliwość swobodnego przemieszczania się między pytaniami (w przód i wstecz)
    - Możliwość zaznaczania, zmiany i odznaczania odpowiedzi (można pozostawić pytanie bez odpowiedzi)
    - Brak informacji zwrotnej podczas trwania testu
    - Przycisk "Oddaj egzamin" w prawym dolnym rogu
    - System punktowania: +3 za poprawną odpowiedź, -2 za błędną, 0 za brak odpowiedzi
    - Egzamin zdany przy wyniku >= 60 punktów
    - Po zakończeniu: podsumowanie punktów za każde zadanie i suma punktów
- [ ] Baza pytań (minimum 30 pytań na egzamin na start - wystarczająca do walidacji koncepcji)
- [ ] Prosty interfejs quizowy:
    - Wyświetlanie jednego pytania na raz
    - Trzy opcje odpowiedzi: A, B, C (tylko jedna poprawna)
    - W trybie Trening: natychmiastowa informacja zwrotna po zaznaczeniu odpowiedzi
    - W trybie Test: możliwość swobodnego przemieszczania się między pytaniami
    - Jasne oznaczenie wybranej odpowiedzi
- [ ] Wyraźny przycisk "Wróć do wyboru egzaminu" po zakończeniu sesji w obu trybach
- [ ] Podstawowa walidacja: zapobieganie przejściu dalej bez zaznaczenia odpowiedzi (w trybie Trening)

### Tier 2 Features (First Update - po feedbacku)
- [ ] Wyjaśnienia do odpowiedzi (dlaczego odpowiedź jest poprawna, z odniesieniem do źródeł prawnych jeśli możliwe) - dodaj opcję "Pokaż wyjaśnienie" po udzieleniu odpowiedzi w trybie Trening
- [ ] Licznik rozwiązanych pytań w bieżącej sesji (motywacja do kontynuowania nauki)
- [ ] Dostosowanie liczby pytań w teście trybu Trening (np. 10, 20, 40 pytań)
- [ ] Prosty system informacji o aktualizacji bazy pytań (data ostatniej aktualizacji)
- [ ] Tryb nauki według tematów (jeśli pytania będą wcześniej kategorizowane według działów prawa/użytkowania)

### Tier 3 Features (Nice-to-Have / Post-Launch)
- [ ] Konkursy lub wyzwania tygodniowe
- [ ] Możliwość tworzenia własnych zestawów pytań przez użytkowników (z moderacją)
- [ ] Integracja z notatnikiem lub możliwość eksportowania notatek
- [ ] Aplikacja mobilna (PWA lub natywna)
- [ ] Zaawansowane statystyki: śledzenie postępu w czasie, porównanie ze średnią grupą
- [ ] System rekomendacji: które obszary wymagają więcej pracy na podstawie błędnych odpowiedzi
- [ ] Eksport wyników testu (PDF lub wydruk)
- [ ] Tryb nauki z powiadomieniami (np. przypomnienie o codziennej nauce)

### What's Intentionally Cut (Nie w MVP)
- [ ] System płatności (projekt non-profit/edukacyjny)
- [ ] Zaawansowana analityka i tracking zachowań (poza podstawowym śledzeniem postępu)
- [ ] Personalizacja ścieżki nauki przez AI/ML (zbyt skomplikowane na start)
- [ ] Społecznościowe funkcje (forum, czat, tabele liderów) - może rozpraszać od głównego celu
- [ ] Śledzenie postępu między sesjami (celowo wykluczone - aplikacja ma być anonimowa)
- [ ] Rejestracja i logowanie (celowo wykluczone - całkowita anonimowość)
- [ ] OAuth logowanie (Google/Facebook) - dodatkowa złożoność niepotrzebna na start
- [ ] Zaawansowane administrację dla nauczycieli lub prowadzących kursy
- [ ] Wielojęzyczność (skupienie na polskim rynku aktuariackim)
- [ ] Tryb offline (wymaga service workerów - dodatkowa złożoność)
- [ ] System powiadomień push lub email (aby zachować anonimowość)

### Tech Stack (Solo-Dev Optimized)
- **Frontend:** React JS + Tailwind CSS + HTML/CSS/JS
- **Backend:** Brak (aplikacja całkowicie client-side)
- **Baza danych:** localStorage (do przechowywania bazy pytań i tymczasowego stanu sesji)
- **Hosting:** GitHub Pages (dla client-side aplikacji) - darmowy, prosty, idealny dla projektu edukacyjnego
- **Autoryzacja:** Brak (aplikacja całkowicie anonimowa)
- **Nie potrzebujemy:** 
    - Skomplikowanego systemu płatności (Stripe itp.)
    - Zaawansowanego systemu CI/CD
    - Mikrousług czy konteneryzacji (Docker/Kubernetes)
    - Backendu ani bazy danych poza localStorage
    - Systemu śledzenia użytkowników lub analityki

### Szacunkowy czas budowy absolutnego minimum (Tier 1):
- **Client-side tylko (HTML/CSS/Vanilla JS + localStorage):** 15-25 godzin

### Kluczowe zasady dla tego MVP:
1. **Zacznij od najprostszej możliwej wersji** - skup się na wyświetlaniu jednego pytania i sprawdzaniu odpowiedzi
2. **Użyj rzeczywistych pytań** - nawet jeśli baza będzie mała na start, musi być autentyczna z poprzednich egzaminów KNF
3. **Skup się na płynności działania i natychmiastowej informacji zwrotnej** - to jest główna wartość aplikacji
4. **Waliduj z rzeczywistymi użytkownikami jak najszybciej** - nawet 5-10 osób da cenny feedback
5. **Mierz użyteczność poprzez ankiety** - pytaj czy pomogło w przygotowaniu, nie tylko ile czasu spędzono
6. **Utrzymuj aplikację całkowicie anonimową** - żadnej rejestracji, logowania ani śledzenia postępu między sesjami

### Następne kroki po zatwierdzeniu tego scope:
1. Zbierz rzeczywiste pytania z poprzednich egzaminów KNF (minimum 30 na egzamin)
2. Zbuduj najprostszą możliwą wersję client-side (HTML/CSS/Vanilla JS)
3. Przetestuj z 5-10 kandydatami na aktuariuszy
4. Zbierz feedback i zdecyduj co dalej: rozwijać, zmieniać kierunek czy zatrzymać projekt

> Pamiętaj: Celem tego MVP nie jest zbudowanie perfekcyjnej aplikacji, ale odpowiedź na pytanie: "Czy ta forma nauki poprzez quizy z natychmiastową informacją zwrotną jest wartościowa dla kandydatów na aktuariuszy?"