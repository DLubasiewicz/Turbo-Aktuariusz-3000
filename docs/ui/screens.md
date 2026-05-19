# Screens

## 1. Cel dokumentu
Dokument zawiera listę ekranów aplikacji Turbo Aktuariusz 3000 wynikających z MVP i dokumentacji biznesowej. Dla każdego ekranu opisano cel użytkownika, główne elementy UI, możliwe stany oraz powiązania z planami implementacyjnymi SDD.

## 2. Źródła wejściowe
- docs/business/mvp_scope.md
- docs/business/user_journey_map.md
- docs/architecture/system_overview.md
- docs/tech/stack.md
- docs/roles/ux_ui/README.md

## 3. Zasady opisu ekranów
- Każdy ekran wynika bezpośrednio z zakresu MVP (Tier 1) lub jest oznaczony jako Future scope.
- Ekran ma jednozdaniowy cel użytkownika.
- Elementy ekranu są wypunktowane.
- Uwzględnia się stany: podstawowy, pusty, ładowania, błąd, sukces.
- Powiązania z planami SDD wskazywane są poprzez odniesienie do PLAN_*.md lub oznaczane jako "Do utworzenia".
- Status określa, czy ekran należy do MVP, czy jest zaplanowany na później, czy wymaga uzupełnienia.

## 4. Lista ekranów aplikacji

### Ekran startowy (Landing)

**Cel użytkownika:** Zapoznanie się z nazwą aplikacji, jej wartością i szybkie przejście do wyboru egzaminu.

**Elementy ekranu:**
- Duży tytuł "Turbo Aktuariusz 3000"
- Grafika science fiction w stylu retro (pixelart) w tle
- Krótka propozycja wartości: "Wybierz egzamin i tryb nauki"
- Przyciski lub linki prowadzące do wyboru egzaminu (implicitnie uruchamiające kolejny krok)

**Stany i warianty:**
- Stan podstawowy: Widok tytuł + grafika + opis
- Stan pusty: Nie stosuje się (zawartość statyczna)
- Stan ładowania: Nie stosuje się (strona ładuje się natychmiast)
- Stan błędu: Nie stosuje się (brak dynamicznego ładowania)
- Stan sukcesu: Nie stosuje się (ekran informacyjny)

**Status:** MVP

### Ekran wyboru egzaminu i trybu

**Cel użytkownika:** Wybór egzaminu (Rachunkowość lub Prawo) oraz trybu nauki (Trening lub Test).

**Elementy ekranu:**
- Dwa przyciski do wyboru egzaminu:
  - "Rachunkowość i sprawozdawczość zakładu ubezpieczeń"
  - "Prawo ubezpieczeniowe i podatkowe"
- Po wybraniu egzaminu, wyświetlanie dwóch przycisków trybu:
  - "Trening" – losowe pytania, natychmiastowa informacja zwrotna, bez limitu czasu
  - "Test" – 40 pytań, 60 minut limit, możliwość cofania się, podsumowanie na końcu
- Opcjonalnie: krótkie opisy trybów pod przyciskami (jak w User Journey Map)

**Stany i warianty:**
- Stan podstawowy: Wybór egzaminu widoczny, tryby jeszcze nie wybrane
- Stan pusty: Nie stosuje się
- Stan ładowania: Nie stosuje się (wybór jest natychmiastowy)
- Stan błędu: Nie stosuje się (brak walidacji poza wyborem)
- Stan sukcesu: Nie stosuje się (przejście dalej po wyborze)

**Status:** MVP

### Ekran trybu Trening

**Cel użytkownika:** Rozwiązywanie pytań z natychmiastową informacją zwrotną w celu efektywnej nauki.

**Elementy ekranu:**
- Treść pojedynczego pytania
- Trzy opcje odpowiedzi: A, B, C (tylko jedna poprawna)
- Informacja zwrotna po zaznaczeniu odpowiedzi:
  - Zielony "ptaszek" (✓) przy poprawnej odpowiedzi
  - Czerwony "x" (✗) przy błędnej odpowiedzi oraz podświetlenie poprawnej odpowiedzi na blado-zielono
- Automatyczne przejście do następnego pytania po udzieleniu odpowiedzi
- Brak limitu czasu na udzielenie odpowiedzi
- Możliwość kontynuowania nauki tak długo, jak użytkownik chce
- Wyraźny przycisk "Wróć do wyboru egzaminu" (np. w rogu ekranu) pozwalający zakończyć sesję i wrócić do ekranu wyboru

**Stany i warianty:**
- Stan podstawowy: Wyświetlanie pytania i oczekiwanie na odpowiedź
- Stan pusty: Nie stosuje się (bazа pytań zawsze zawiera pytania)
- Stan ładowania: Nie stosuje się (pytania ładowane z localStorage przy starcie sesji)
- Stan błędu: Komunikat o błędzie ładowania pytań (np. "Nie udało się załadować bazy pytań")
- Stan sukcesu: Nie stosuje się (tryb Trening nie ma końca sukcesu; sukces definiowany jest przez kontynuację nauki)

**Status:** MVP

### Ekran trybu Test

**Cel użytkownika:** Symulacja egzaminu aktualnego – rozwiązanie 40 pytań w ograniczonym czasie i uzyskanie wyniku punktowego.

**Elementy ekranu:**
- Treść pojedynczego pytania
- Trzy opcje odpowiedzi: A, B, C
- Zegar odliczający czas (limit 60 minut) w prawym górnym rogu
- Wskaźnik postępu (np. pytanie 15/40)
- Możliwość swobodnego przemieszczania się między pytaniami (w przód i wstecz)
- Możliwość zaznaczania, zmiany i odznaczania odpowiedzi (kliknięcie ponownie odznacza)
- Brak informacji zwrotnej podczas trwania testu (żadnych ptaszków ani krzyżyków)
- Przycisk "Oddaj egzamin" w prawym dolnym rogu
- Po zakończeniu (przez przycisk lub upływ czasu) przejście do ekranu podsumowania wyników

**Stany i warianty:**
- Stan podstawowy: Wyświetlanie pytania, aktywny zegar, możliwość odpowiadania i nawigacji
- Stan pusty: Nie stosuje się
- Stan ładowania: Nie stosuje się (pytania ładowane przy starcie testu)
- Stan błędu: Komunikat o błędzie ładowania pytań lub zegara
- Stan sukcesu: Przejście do ekranu podsumowania wyników po zakończeniu testu

**Status:** MVP

### Ekran podsumowania wyników (Results)

**Cel użytkownika:** Poznanie wyniku testu, liczby punktów za każde pytanie oraz informacji czy egzamin został zdany.

**Elementy ekranu:**
- Lista pytań z liczbą punktów za każde (+3, -2, 0)
- Suma punktów
- Informacja czy egzamin został zdany (wynik >= 60 punktów) oraz komunikat zdany/niezdany
- Przycisk "Wróć do wyboru egzaminu" umożliwiający rozpoczęcie nowej sesji

**Stany i warianty:**
- Stan podstawowy: Wyświetlanie podsumowania po zakończeniu testu
- Stan pusty: Nie stosuje się (zawsze wyniki po teście)
- Stan ładowania: Nie stosuje się (podsumowanie generowane natychmiast po teście)
- Stan błędu: Nie stosuje się (brak błędów w podsumowaniu)
- Stan sukcesu: Wynik zdany lub niezdany (różne komunikaty, ale ten sam ekran)

**Status:** MVP

## Dodatkowe uwagi
Wszystkie ekrany wykorzystują wspólne elementy layoutu: Header z tytułem aplikacji (opcjonalnie) oraz Footer z informacją o źródle pytań i dacie aktualizacji, zgodnie z opisem w system_overview.md.