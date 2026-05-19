## 🎯 User Journey Map: Turbo Aktuariusz 3000

### Success Metric (Co to jest "sukces użytkownika"?)
_Użytkownik będzie uważać, że narzędzie warte jest poświęconego czasu, jeśli:_
→ Rozwiąże minimum 20 pytań z natychmiastową informacją zwrotną w trybie Trening i poczuje, że lepiej rozumie materiał egzaminacyjny
→ Lub ukończy próbny test (40 pytań w 60 minut) i uzyska wynik 60+ punktów (zaliczony egzamin symulacyjny)

---

### Stage 1: Landing (0-30s)
**What they see:**
- **Title:** "Turbo Aktuariusz 3000" (duży, wyraźny napis)
- **Background:** Grafika science fiction w stylu retro (pixelart) w stylu lat 80-90
- **Value prop:** "Wybierz egzamin i tryb nauki"

**Friction Points:**
- [ ] Issue: Użytkownik może nie od razu zrozumieć, jak zacząć naukę
  - Solution: Intuicyjny interfejs - po prostu wybierz egzamin, potem tryb, i zacznij rozwiązywać pytania
  
- [ ] Issue: Użytkownik może nie wiedzieć, czym różnią się tryby Trening i Test
  - Solution: Jasne opisy przy każdej opcji trybu

**Aha Moment:** User thinks "_To jest proste i bezpośrednie - wybieram egzamin, wybieram tryb i od razu zaczynam naukę bez zbędnych kroków_"

**CTA:** Nie potrzebny - użytkownik od razu widzi opcje wyboru

---

### Stage 2: Egzamin i wybór trybu (0-60s)
**Flow:**
1. Użytkownik widzi tytuł "Turbo Aktuariusz 3000" z grafiką w tle
2. Poniżej tytuł: dwa przyciski do wyboru egzaminu:
   - "Rachunkowość i sprawozdawczość zakładu ubezpieczeń"
   - "Prawo ubezpieczeniowe i podatkowe"
3. Po wybraniu egzaminu, przyciski zmieniają się na dwie opcje trybu:
   - "Trening"
   - "Test"
4. Po wybraniu trybu, przechodzi się bezpośrednio do wybranego trybu nauki

**Friction Points:**
- [ ] Issue: Użytkownik może pomylić kolejność wyborów
  - Solution: Jasna hierarchia - najpierw egzamin, potem tryb, z wyraźnym oznaczeniem aktualnego wyboru
  
- [ ] Issue: Brak wyjaśnienia, na czym polegają różne tryby
  - Solution: Pod przyciskami trybów krótkie opisywanie:
    - Trening: "Losowe pytania, natychmiastowa informacja zwrotną, bez limitu czasu"
    - Test: "40 pytań, 60 minut limit, możesz cofać się między pytaniami, podsumowanie na końcu"

**Aha Moment:** User thinks "_Rozumiem dokładnie, jak działa aplikacja - wybieram co chcesz ćwiczyć i od razu zaczynam_"

---

### Stage 3: Tryb Trening (natychmiastowa nauka)
**How it works:**
- Aplikacja losowo wybiera pytanie z bazy danych dla wybranego egzaminu
- Wyświetla pytanie oraz trzy opcje odpowiedzi: A, B, C
- Użytkownik zaznacza jedną odpowiedź
- **Po zaznaczeniu odpowiedzi:**
  - Jeśli poprawna: obok odpowiedzi pojawia się zielony "ptaszek" (✓)
  - Jeśli błędna: obok odpowiedzi pojawia się czerwony "x" (✗), a poprawna odpowiedź podświetla się na blado-zielono
- Aplikacja **automatycznie przechodzi do następnego pytania** po udzieleniu odpowiedzi
- **Nie ma limitu czasu** na udzielenie odpowiedzi
- Użytkownik może kontynuować naukę tak długo, jak chce

**Visual Design:**
- User can instantly see: 
  - Aktualne pytanie oraz trzy opcje odpowiedzi (A/B/C)
  - Natychmiastową informację zwrotną po zaznaczeniu odpowiedzi (zielony ptaszek lub czerwony x)
  - Podświetlenie poprawnej odpowiedzi w przypadku błędu
- User can instantly do: 
  - Zaznaczyć odpowiedź i od razu zobaczyć rezultat
  - Kontynuować do następnego pytania bez dodatkowych kliknięć

**Friction Points:**
- [ ] Issue: Użytkownik może chcieć zobaczyć wyjaśnienie, dlaczego odpowiedź jest poprawna
  - Solution: Dodaj opcję "Pokaż wyjaśnienie" po udzieleniu odpowiedzi (na przyszłość, nie w MVP)
  
- [ ] Issue: Brak możliwości przerwania i powrotu do głównego menu w trakcie sesji
  - Solution: Dodaj wyraźny przycisk "Wróć do wyboru egzaminu" w rogu ekranu

**Aha Moment:** User thinks: "_Natychmiast wiem, czy moja odpowiedź była poprawna - to znacznie przyspiesza naukę w porównaniu do samodzielnego sprawdzania w kluczu. Nie tracę czasu na czytanie wyjaśnień, tylko od razu widzę rezultat i przechodzę dalej._"

---

### Stage 4: Tryb Test (symulacja egzaminu)
**How it works:**
- Aplikacja losowo wybiera **40 pytań** z bazy danych dla wybranego egzaminu
- Ustawia **limit czasu 60 minut** (zegar odlicza w prawym górnym rogu)
- Użytkownik może **swobodnie przemieszczać się między pytaniami** (w przód i wstecz)
- Użytkownik może **zaznaczać, zmieniać lub odznaczać** odpowiedzi (może pozostawić pytanie bez odpowiedzi)
- **Nie ma informacji zwrotnej podczas trwania testu** (żadnych ptaszków ani krzyżyków podczas rozwiązywania)
- W prawym dolnym rogu jest przycisk **"Oddaj egzamin"**
- Egzamin kończy się gdy:
  - Użytkownik naciśnie przycisk "Oddaj egzamin" LUB
  - Upłynie limit czasu 60 minut
- Po zakończeniu aplikacja **podlicza rezultaty** według klucza:
  - Za poprawną odpowiedź: **+3 punkty**
  - Za błędną odpowiedź: **-2 punkty** 
  - Za brak odpowiedzi: **0 punktów**
- Egzamin jest **zdany** jeśli użytkownik uzyskał **co najmniej 60 punktów**
- Po zakończeniu pokazuje się **podsumowanie**:
  - Liczba punktów za każde zadanie (indywidualnie)
  - Suma punktów
  - Informacja czy egzamin został zdany (>=60 pkt) czy nie

**Visual Design:**
- User can instantly see: 
  - Aktualne pytanie oraz trzy opcje odpowiedzi (A/B/C)
  - Zegar odliczający czas w prawym górnym rogu
  - Przycisk "Oddaj egzamin" w prawym dolnym rogu
  - Wskaźnik postępu (np. pytanie 15/40)
- User can instantly do: 
  - Zaznaczyć odpowiedź A, B lub C
  - Odznaczyć już zaznaczoną odpowiedź (kliknięcie ponownie)
  - Przejść do następnego lub poprzedniego pytania
  - Zakończyć test wcześniej poprzez przycisk "Oddaj egzamin"

**Friction Points:**
- [ ] Issue: Użytkownik może chcieć wiedzieć, które odpowiedzi były błędne podczas testu
  - Solution: To jest intencjonalne - brak informacji zwrotnej podczas testu symuluje prawdziwe warunki egzaminacyjne
  
- [ ] Issue: Stres związany z limitem czasu
  - Solution: Wyraźnie pokaż zegar, aby użytkownik miał świadomość pozostałego czasu (to część symulacji prawdziwego egzaminu)

**Aha Moment:** User thinks: "_Ukończyłem symulację egzaminu w warunkach zbliżonych do prawdziwego - znam swój wynik i wiem, na jakim poziomie jest moja przygotowanie. Punkty za poprawne odpowiedzi i kary za błędne dają mi realistyczny obraz moich szans na zdanie rzeczywistego egzaminu._"

---

### Stage 5: Powrót do głównego menu
**How it works:**
- Po zakończeniu sesji w trybie Trening lub Test, użytkownik widzi wyraźny przycisk "Wróć do wyboru egzaminu"
- Po kliknięciu wraca do ekranu początkowego z tytułem "Turbo Aktuariusz 3000" i wyborem egzaminu
- **Nie jest wymagane żadne logowanie ani rejestracja**
- **Nie jest śledzony żaden postęp między sesjami** (celowo - aplikacja ma być całkowicie anonimowa i ogólnodostępna)
- Każde uruchomienie aplikacji to całkowicie świeże rozpoczęcie

**Friction Points:**
- [ ] Issue: Użytkownik może chcieć kontynuować naukę od miejsca, w którym skończył
  - Solution: To jest intencjonalne - aplikacja jest zaprojektowana jako narzędzie do szybkiego dostępu do quizów, nie jako system śledzenia długoterminowego postępu. Użytkownik może zawsze wybrać ten sam egzamin i tryb i kontynuować naukę od nowa.

**Aha Moment:** User thinks: "_To jest naprawdę proste - włączam, wybieram egzamin i tryb, uczę się, wychodzę. Nie muszę pamiętać haseł, nie muszę się logować, nie martwię się o moje dane. Czysta nauka._"

---

### Summary Metrics
- [ ] Landing → Wybór egzaminu: ___% (target: >90% - powinno być oczywiste co zrobić)
- [ ] Wybór egzaminu → Wybór trybu: ___% (target: >85%)
- [ ] Wybór trybu → Rozwiązanie pierwszego pytania: ___% (target: >95%)
- [ ] Średnia liczba rozwiązanych pytań w jednej sesji Trening: ___ (target: >10)
- [ ] Procent użytkowników, którzy ukończą pełny test Test: ___% (target: >60%)
- [ ] Procent zdanych testów Test (>=60 pkt): ___% (target: zależy od przygotowania użytkowników)

### Biggest Friction Point (The ONE thing killing conversions)
→ Brak informacji o źródle i aktualności bazy pytań - użytkownicy mogą wątpić, czy nauka z naszych pytań jest odpowiednia do przygotowania się do aktualnych egzaminów

### Quick Wins (Changes that'll improve conversion in <4h)
1. Dodaj widoczną informację na stronie głównej: "Baza zawiera autentyczne pytania z poprzednich egzaminów KNF - najlepszy dostępny materiał do przygotowania"
2. Dodaj datę ostatniej aktualizacji bazy pytań (np. "Baza aktualna na: [data]")
3. W trybie Trening dodaj licznik rozwiązanych pytań w bieżącej sesji (motywacja do kontynuowania)
4. W trybie Test dodaj wyraźne wyjaśnienie systemu punktowania (+3 za poprawną, -2 za błędną, 0 za brak odpowiedzi, 60+ pkt to zdany egzamin)

### Kluczowe założenia projektu:
- **Zero rejestracji, zero logowania** - całkowita anonimowość
- **Zero śledzenia postępu między sesjami** - każde uruchomienie to świeże rozpoczęcie
- **Prosty, bezpośredni dostęp do nauki** - maksymalnie 3 kliknięcia od wejścia do rozwiązywania pierwszego pytania
- **Tryb Trening skupiony na natychmiastowej informacji zwrotnej** - szybka nauka poprzez błędne odpowiedzi i natychmiastową korektę
- **Tryb Test jako wierna symulacja egzaminu** - limit czasu, możliwość przemieszczania się między pytaniami, brak informacji zwrotnej podczas trwania, realistyczny system punktowania
