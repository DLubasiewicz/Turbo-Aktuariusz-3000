## Start Screen
- status: DONE
- plan: PLAN_start_screen.md
- opis: statyczny ekran powitalny z retro pixelart grafiką tła (CSS/SVG), tytułem, podtytułem, przyciskiem Rozpocznij i stopką; pełny viewport, responsywny, wysoki kontrast

## Exam Selection
- status: DONE
- plan: PLAN_exam_selection.md
- opis: ekran wyboru egzaminu (Rachunkowość / Prawo) z kafelkami, opisami, zaznaczeniem wyboru, przyciskami Wstecz/Dalej; stan selectedExam w App; spójna stylizacja ciemny motyw

## Mode Selection
- status: DONE
- plan: PLAN_mode_selection.md
- opis: ekran wyboru trybu (Trening/Test) z opisami różnic, kontekstem wybranego egzaminu, przyciskiem Wstecz; natychmiastowe przejście do trybów; spójny ciemny motyw z cyan akcentami

## Question Display
- status: DONE
- plan: PLAN_question_display.md
- opis: komponenty QuestionDisplay + AnswerOptions do wyświetlania pytania i 3 opcji A/B/C z zaznaczaniem; stany w App; placeholder pytania w trybach training/test; spójna stylizacja

## Answer Feedback (Training)
- status: DONE
- plan: PLAN_answer_feedback.md
- opis: feedback w trybie Trening — zielony ✓ dla poprawnej, czerwony ✗ + podświetlenie poprawnej dla błędnej; blokada zmiany odpowiedzi; komunikat tekstowy; TrainingMode.jsx z nawigacją Dalej; integracja z QuestionDisplay/AnswerOptions

## Auto Advance (Training)
- status: DONE
- plan: PLAN_auto_advance.md
- opis: auto-przejście do następnego pytania po 1.5s w Trening; shuffle pytań bez powtórzeń; licznik "Pytanie X"; ekran końcowy z restartem; useEffect timer; shuffleArray util; integracja z danymi JSON

## Test Mode
- status: DONE
- plan: PLAN_test_mode.md
- opis: pełny tryb Test z 40 pytaniami, timer 60min z ostrzeżeniem, nawigacja, zmiana odpowiedzi bez feedbacku, modal potwierdzenia, onbeforeunload, ResultsSummary z punktacją +3/-2/0, progi zaliczenia

## Scoring & Summary
- status: DONE
- plan: PLAN_scoring_summary.md
- opis: system punktowania +3/-2/0 w ResultsSummary; szczegółowa lista punktów za każde pytanie; próg 60 pkt; calculatePointsForQuestion i calculateTotal; powrót do testu z zachowaniem odpowiedzi; przeliczanie na bieżąco

## LocalStorage Questions
- status: DONE
- plan: PLAN_localStorage_questions.md
- opis: hook useQuestions.js z localStorage cache (schemaVersion, updatedAt); fallback do JSON bundla; loading/error states z LoadingSpinner i ErrorScreen; getQuestionsByExam; refreshQuestions; integracja w App.jsx; offline support

## Shuffle Questions
- status: DONE
- plan: PLAN_shuffle_questions.md
- opis: Fisher-Yates w shuffleArray (z komentarzem); integracja w TrainingMode i TestMode z useQuestions; unikalne pytania bez powtórzeń; 40 pytań w Test; restart puli; testy jednostkowe shuffleArray









