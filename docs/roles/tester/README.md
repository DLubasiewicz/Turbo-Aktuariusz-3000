# Tester

## 1. Cel roli
Tester weryfikuje zgodność funkcjonalności z zatwierdzonymi planami SDD, definiuje kryteria akceptacji, tworzy scenariusze testowe i edge-case’y oraz zgłasza rozbieżności między implementacją a dokumentacją.

## 2. Strategia testów
Testy wynikają bezpośrednio z `PLAN_*.md` i są adekwatne do ryzyka funkcjonalności. Obejmują testy manualne z użytkownikami (zgodnie z `docs/tech/stack.md:136-142`) oraz scenariusze pozytywne, błędne i edge-case’y. Priorytetem są ścieżki kluczowe: od wejścia do pierwszego pytania (<3 kliknięcia).

## 3. Scenariusze testowe
Scenariusz testowy zawiera:
- **Nazwa** – krótki opis testu
- **Powiązany plan SDD** – odnośnik do `PLAN_*.md`
- **Warunki początkowe** – wymagany stan przed testem
- **Kroki** – numerowana sekwencja akcji
- **Oczekiwany rezultat** – co powinno się stać
- **Typ testu** – manualny/automatyczny
- **Priorytet** – wysoki/średni/niski

**Szablon:**
```
## Nazwa: [Krótki opis]
**Plan SDD:** [PLAN_*.md]
**Warunki początkowe:** [Wymagany stan]
**Kroki:**
1. [Akcja]
2. [Akcja]
...
**Oczekiwany rezultat:** [Co powinno się stać]
**Typ:** [manualny/automatyczny]
**Priorytet:** [wysoki/średni/niski]
```

## 4. Przypadki edge-case
- Puste dane (brak pytań w bazie)
- Niepoprawny format danych wejściowych
- Długie wartości (tekst pytania/wyjaśnienia)
- Błąd wczytywania danych (localStorage niedostępne)
- Brak uprawnień (irrelevant – brak autoryzacji)
- Próba dostępu do nieistniejących danych
- Odświeżenie strony w trakcie sesji
- Wielokrotne kliknięcie przycisków
- Brak wyników w podsumowaniu testu

## 5. Zasady pracy Testera w SDD
- Testy wynikają z zatwierdzonego planu; wymagania spoza planu są zgłaszane, nie testowane
- Kryteria akceptacji muszą być mierzalne i weryfikowalne
- Błędy zgłaszane są z odnośnikiem do konkretnego planu SDD
- Testy powtarzalne są w dokumentacji dla weryfikacji poprawek
- Edge-case’y są uwzględniane przy każdym teście funkcjonalnym

## 6. Kryteria poprawnie wykonanej pracy Testera
- Wszystkie scenariusze testowe mają opis, plan SDD i oczekiwany rezultat
- Kryteria akceptacji są mierzalne i weryfikowalne
- Błędy są zgłaszane z dokładnym opisem warunków i kroków odtworzenia
- Testy obejmują ścieżki kluczowe użytkownika (wejście → pierwsze pytanie)
- Edge-case’y są uwzględnione przy testowaniu funkcjonalności