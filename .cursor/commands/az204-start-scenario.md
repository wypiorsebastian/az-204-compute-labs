Chcę rozpocząć scenariusz treningowy AZ-204 compute.

Dane wejściowe:
- SCENARIO_ID: <np. C-01, W-05, F-03>

Zrób:

1. Otwórz `docs/scenarios/compute-scenarios.md` i znajdź definicję dla SCENARIO_ID.
2. Jeśli nie istnieje `docs/labs/<SCENARIO_ID>.md`:
   - wygeneruj runbook w standardzie z rule `02-lab-runbook-format` na podstawie opisu scenariusza.
3. Utwórz `docs/outcomes/<SCENARIO_ID>.md` z pustym szablonem sekcji (Cel, Mapowanie na checklistę, Kroki, Evidence, Incydenty, Wnioski, Pułapki).
4. Przełącz się w tryb skill `az204-lab-driver` i zacznij od `## Krok 1`:
   - pokaż krok,
   - poproś o wykonanie,
   - zbierz evidence,
   - zadaj pytanie egzaminowe,
   - dopisz do outcome.