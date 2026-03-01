Chcę posprzątać zasoby po labach compute, żeby zminimalizować koszt.

Dane wejściowe:
- SCENARIO_ID (jeśli cleanup dotyczy konkretnego scenariusza) lub nazwa resource group (jeśli globalny).

Zrób:

1. Na podstawie `docs/outcomes/<SCENARIO_ID>.md` (lub kilku) znajdź:
   - nazwy resource group,
   - kluczowe zasoby (ACR, ACI, Container Apps, App Service plans, Function Apps).
2. Zaproponuj „dry run”:
   - listing zasobów do potencjalnego usunięcia (komendy `az group show`, `az resource list`).
3. Zaproponuj komendy cleanup:
   - preferuj usunięcie całej RG (`az group delete`) jeśli to testowa RG,
   - lub selektywne usuwanie (ACR/ACI/ContainerApp/WebApp/FunctionApp) jeśli RG jest współdzielona.
4. Dopisz do najnowszego outcome sekcję:
   - `## Cleanup wykonany`
   - z listą zasobów, które zostały usunięte.
