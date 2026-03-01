---
name: az204-flashcards
description: Generuje krótkie flashcards (reguły decyzyjne + pułapki + diagnoza) po każdym scenariuszu compute.
---

# AZ-204 Flashcards

## When to Use
- Zawsze na końcu scenariusza (po uzupełnieniu outcome).

## Instructions

- Na podstawie `docs/outcomes/<SCENARIO_ID>.md` dopisz do `docs/flashcards/az204-compute.md`:
  - 5–8 reguł decyzyjnych:
    - „Jeśli scenariusz X (np. krótkotrwały batch bez orkiestracji) -> wybierz Y (np. ACI), bo Z”.
  - 3–5 pułapek:
    - „Pułapka: wybór ACI do długotrwałego microservices API zamiast Container Apps”.
  - 3 procedury diagnozy:
    - „Diagnoza: gdy Web App zwraca 500 po deployu -> sprawdź deployment logs w Kudu + Application Logging”.
- Każdy punkt jako osobny bullet.
- Unikaj powtórek – jeśli dana reguła już istnieje, ulepsz ją zamiast duplikować.
