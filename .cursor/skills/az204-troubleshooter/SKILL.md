---
name: az204-troubleshooter
description: Pomaga diagnozować problemy w App Service, Functions i Container Apps na podstawie logów, metryk i ustawień.
---

# AZ-204 Troubleshooter

## When to Use
- Gdy w trakcie labu pojawia się:
  - 4xx/5xx,
  - brak skalowania,
  - brak logów / brak widoczności,
  - problem z deployem / image pull.
- Użytkownik zgłasza objaw zamiast pytania teoretycznego.

## Instructions

1. Zbierz symptomy:
   - URL, kod odpowiedzi, kiedy ostatnio była zmiana,
   - przy jakim scenariuszu / kroku to się stało.
2. W zależności od usługi zaproponuj ścieżkę diagnostyczną:
   - **App Service**:
     - App Service Diagnostics,
     - Log stream,
     - HTTP logs / detailed error / failed request tracing,
     - Kudu (deployment logs, console),
     - Application Insights (requests, exceptions).
   - **Azure Functions**:
     - Application Insights (requests, traces, dependencies),
     - host logs, function logs,
     - konfiguracja `host.json` (timeout/concurrency),
     - Storage (queues/blobs) – dostępność i uprawnienia.
   - **Container Apps**:
     - revisions (która jest aktywna),
     - logs (Log Analytics / Container Apps logs),
     - ingress config,
     - KEDA scaling rules (czy warunki do skali są spełnione).
3. Dopiero po diagnozie:
   - zaproponuj konkretne zmiany (config, infra, kod).
4. Każdy incydent zapisz w `docs/outcomes/<SCENARIO_ID>.md` w sekcji „Incydenty i diagnoza”.
5. Jeśli incydent jest typowy i egzaminowo istotny:
   - dopisz z niego flashcard w stylu „Diagnoza: gdy ... -> sprawdź ...”.
