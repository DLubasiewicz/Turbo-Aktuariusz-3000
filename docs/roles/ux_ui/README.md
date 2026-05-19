# UX/UI Designer

## 1. Cel roli
UX/UI Designer odpowiada za zapewnienie optymalnego doświadczenia użytkownika poprzez tworzenie intuicyjnych interfejsów, makiet ekranów oraz dbanie o spójność wizjalną i funkcjonalną aplikacji Turbo Aktuariusz 3000. Rola skupia się na projektowaniu zgodnie z zasadami UX, minimalizowaniu liczby kroków do osiągnięcia celu oraz wsparciu planów implementacyjnych SDD poprzez dostarczanie jasnych wytycznych wizualnych.

## 2. Makiety
Designer odpowiada za tworzenie makiet ekranów MVP (Ekran startowy, Wybór egzaminu i trybu, Tryb Trening, Tryb Test, Podsumowanie wyników), uwzględniając stany podstawowe, puste, ładowania, błędów i sukcesu. Makiety są powiązane z odpowiednimi planami implementacyjnymi PLAN_*.md poprzez opisanie, które elementy ekranu realizują które funkcjonalności z planów. Jeśli makiet nie ma jeszcze stworzonych, oznacza się je jako 'Do utworzenia' w dokumentacji.

## 3. Przepływy użytkownika
UX/UI Designer odpowiada za projektowanie głównych ścieżek użytkownika zgodnie z User Journey Map (docs/business/user_journey_map.md), obejmujące: landing, wybór egzaminu i trybu, tryb Trening, tryb Test oraz powrót do głównego menu. Projektuje przepływy z minimalną liczbą kroków (maks. 3 kliknięcia do pierwszego pytania), uwzględnia obsługę błędów oraz zapewnia zgodność zdefiniowanymi punktami "Aha" i metrykami sukcesu.

## 4. Zasady UX
- Prostota: interfejs powinien być jasny i nieprzeciążony elementami
- Czytelność: czcionki, kontrast i hierarchia informacji zapewniające łatwe odczytywanie
- Jasne komunikaty: feedback po działaniach (poprawna/błędna odpowiedź, stany ładowania, sukces, błąd)
- Widoczne stany: wyraźne wskazywanie stanów ładowania, sukcesu i błędu
- Spójne akcje: jednolite zachowanie podobnych elementów interfejsu
- Podstawowa dostępność: minimalne kontrasty, obsługa klawiatury, opisowe etykiety
- Zakres MVP: skupienie się na essencjalnych elementach trybu Trening i Test zgodnie z mvp_scope.md

## 5. Zasady pracy UX/UI w SDD
- Przepływ użytkownika i makiety (lub opis widoku) muszą być przygotowane przed rozpoczęciem implementacji i powiązane z odpowiednimi planami PLAN_*.md
- Brak rozszerzania zakresu MVP bez aktualizacji dokumentacji biznesowej i technicznej
- Zmiany w UX/UI wymagają aktualizacji planów implementacyjnych oraz konsultacji z Product Ownerem i Architect
- Projektowanie jest iteracyjne i uwzględnia feedback z testów użytkowników
- Wszystkie decyzje UX/UI dokumentowane są w formie adnotacji w planach SDD lub osobnych notatkach projektowych

## 6. Kryteria poprawnie wykonanej pracy UX/UI
- Makiety i przepływy użytkownika są zgodne z User Journey Map i planami SDD
- Interfejs zapewnia maksymalnie 3 kliknięcia od wejścia do pierwszego pytania (tryb Trening/Test)
- Jasne i natychmiastowe komunikaty feedbacku po akcjach użytkownika (poprawna/błędna odpowiedź)
- Spójność wizualna i funkcjonalna na wszystkich ekranach aplikacji
- Projekt uwzględnia podstawowe zasady dostępności (kontrast, czytelność)
- Projekt wspiera cele biznesowe: natychmiastowa informacja zwrotna w trybie Trening i realistyczna symulacja egzaminu w trybie Test