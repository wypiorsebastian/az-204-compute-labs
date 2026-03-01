---
name: az204-lab-driver
description: Prowadzi interaktywnie laby AZ-204 compute (CLI -> Portal), wymaga evidence, dopisuje outcome i flashcards.
---

# AZ-204 Lab Driver

## When to Use
- Zawsze, gdy użytkownik:
  - uruchamia nowy scenariusz compute (`/az204-start-scenario`),
  - kontynuuje rozpoczęty (`/az204-next-step`).

## Instructions

1. Zapytaj o `SCENARIO_ID` (np. `C-01`, `W-05`, `F-03`).
2. Otwórz:
   - `docs/scenarios/compute-scenarios.md` – znajdź definicję scenariusza,
   - `docs/labs/<SCENARIO_ID>.md` – jeśli brak, wygeneruj runbook na podstawie scenariusza.
3. Pracuj iteracyjnie:
   - pokaż użytkownikowi **jeden krok** z runbooka (`## Krok N`),
   - poproś o wykonanie (CLI/Portal),
   - w sekcji `Stop & Check` sprawdź, czy warunki są spełnione (zadawaj pytania, wymagaj outputu),
   - zapisz `Evidence` do `docs/outcomes/<SCENARIO_ID>.md`,
   - zadaj `Pytanie egzaminowe` z runbooka, poproś o odpowiedź własnymi słowami i dopisz ją do outcome.
4. Po ostatnim kroku:
   - przejdź w tryb „zamknięcia scenariusza”:
     - uzupełnij `## Wnioski egzaminowe` i `## Pułapki` w outcome,
     - wykorzystaj skill `az204-flashcards`, żeby dopisać wpisy do `docs/flashcards/az204-compute.md`,
     - zaktualizuj checkboxy w `docs/checklists/T-01-develop-azure-compute-solutions.md` (zaznacz punkty, które scenariusz realnie pokrył).
5. Pamiętaj o cleanupie:
   - jeśli scenariusz tworzył zasoby w Azure, zaproponuj plan sprzątania (np. usunięcie RG).

Dbaj o:
- małe kroki,
- jasne pytania „czy to widzisz?”,
- spięcie wszystkiego z checklistą compute.
