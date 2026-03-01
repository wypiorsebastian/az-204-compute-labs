# AZ-204 – Compute: katalog scenariuszy treningowych

Użycie:
- odpal `/az204-start-scenario` i podaj `SCENARIO_ID`.

---

## CONTAINERS (C-xx) – sekcja 1.x checklisty

### C-01 — Docker basics + obraz .NET 8 (multi-stage)
- Mapowanie checklisty: 1.1, 1.2
- Cel:
  - zbudować obraz .NET 8 (multi-stage) dla minimal API,
  - zrozumieć layers, cache, tagowanie.
- Eksperymenty:
  - single-stage vs multi-stage (porównanie rozmiaru i cache),
  - tagowanie: `:latest` vs wersje (`:1.0`, `:1.1`).
- Wątki egzaminowe:
  - definicje image/container/registry,
  - kiedy multi-stage ma znaczenie (rozmiar, security).

### C-02 — ACR: repo/tag + push/pull + listing
- Mapowanie checklisty: 1.3
- Cel:
  - utworzyć ACR (Basic), push/pull obrazów z różnymi tagami.
- Eksperymenty:
  - dwa tagi (v1, v2) tego samego obrazu,
  - listing repozytoriów i tagów w ACR,
  - pull z ACR na innej maszynie/kontekście (jeśli masz opcję).
- Wątki egzaminowe:
  - różnica „registry” vs „repository” vs „tag”,
  - ACR SKU (Basic/Standard/Premium) – co daje Premium (geo-replication, private link itp. na poziomie koncepcyjnym).

### C-03 — ACR security: RBAC vs admin user
- Mapowanie checklisty: 1.3
- Cel:
  - zrozumieć modele autoryzacji do ACR.
- Eksperymenty:
  - włączyć/wyłączyć admin user i zobaczyć konsekwencje (docker login),
  - przypisać rolę `AcrPull`/`AcrPush` dla wybranego principal (np. Web App, Container App).
- Wątki egzaminowe:
  - dlaczego admin user jest ryzykowny i kiedy go unikać,
  - preferowanie managed identity + role ACR.

### C-04 — ACI: env vars + restart policy + logs
- Mapowanie checklisty: 1.4
- Cel:
  - utworzyć ACI z obrazem z ACR, pobawić się restart policy i env vars.
- Eksperymenty:
  - `--restart-policy` = Always / OnFailure / Never,
  - zmienne środowiskowe (zwykłe, bez sekretów),
  - logi: Portal (Events / Logs) vs `az container logs`.
- Wątki egzaminowe:
  - w jakich scenariuszach ACI ma sens (proste, izolowane kontenery),
  - ograniczenia ACI vs Container Apps/AKS.

### C-05 — ACI: Azure File Share mount
- Mapowanie checklisty: 1.4
- Cel:
  - podmontować Azure File Share do ACI i przetestować trwałość danych.
- Eksperymenty:
  - zapis pliku do zamontowanego wolumenu,
  - restart kontenera i sprawdzenie persistencji.
- Wątki egzaminowe:
  - kiedy warto łączyć ACI z Azure Files,
  - ograniczenia tego podejścia.

### C-06 — Container Apps: ingress external/internal + port
- Mapowanie checklisty: 1.5
- Cel:
  - utworzyć Container App z ingress external, potem przełączyć na internal.
- Eksperymenty:
  - `ingress external` vs `internal`,
  - zmiana portu docelowego aplikacji.
- Wątki egzaminowe:
  - kiedy użyć internal ingress (np. za APIM / private endpoint),
  - konsekwencje zmiany ingress na internal (brak publicznego URL).

### C-07 — Container Apps: revisions + traffic splitting
- Mapowanie checklisty: 1.5
- Cel:
  - zrozumieć revisions i traffic splitting (canary).
- Eksperymenty:
  - wersja v1 i v2, split 80/20,
  - sprawdzenie jak często trafiam na starą vs nową wersję.
- Wątki egzaminowe:
  - różnice canary w Container Apps vs deployment slots w App Service,
  - rollback na poziomie revisions.

### C-08 — Container Apps: secrets vs env vars + rotacja
- Mapowanie checklisty: 1.5
- Cel:
  - korzystać z secrets w Container Apps, zrozumieć różnicę vs zwykłe env vars.
- Eksperymenty:
  - secret w Container Apps + referencja w env var,
  - rotacja secretu i rollout nowej revision.
- Wątki egzaminowe:
  - czego NIE wkładać do obrazu,
  - jak bezpiecznie zarządzać sekretami na poziomie usługi.

### C-09 — Container Apps: autoscale (HTTP + min/max)
- Mapowanie checklisty: 1.5
- Cel:
  - skonfigurować autoscale w Container Apps i zaobserwować cold start / koszty.
- Eksperymenty:
  - `minReplicas = 0` vs `minReplicas > 0`,
  - prosta reguła HTTP RPS lub queue length (KEDA).
- Wątki egzaminowe:
  - serverless KEDA-driven scaling,
  - trade-off między min=0 (tani, ale cold start) vs min>0.

### C-10 — „Wybór usługi” drill: ACI vs ACA vs App Service (containers) vs Functions
- Mapowanie checklisty: 1.1, 1.5, 2.x, 3.x (przekrojowo)
- Cel:
  - przećwiczyć 10–15 krótkich case’ów projektowych.
- Eksperymenty:
  - scenariusz -> decyzja -> krótkie uzasadnienie (bez tworzenia zasobów).
- Wątki egzaminowe:
  - szybkie rozpoznawanie: kiedy użyć której usługi compute.

---

## APP SERVICE (W-xx) – sekcja 2.x checklisty

### W-01 — App Service Plan: Linux vs Windows + SKU drill
- Mapowanie checklisty: 2.1
- Cel:
  - utworzyć 2 plany (Linux, Windows), przeanalizować SKU i konsekwencje.
- Eksperymenty:
  - plany B1/S1 na Linux/Windows,
  - sprawdzić dostępne runtime stacki,
  - zrozumieć granicę skalowania (plan jako „scale unit”).
- Wątki egzaminowe:
  - wpływ wyboru planu na koszt i skalowanie,
  - różnice Linux vs Windows.

### W-02 — Web App (.NET 8): App Settings + Connection Strings
- Mapowanie checklisty: 2.1, 2.4
- Cel:
  - skonfigurować App Settings i Connection Strings, wstrzyknąć do kodu.
- Eksperymenty:
  - odczyt ustawień w minimal API,
  - zmiana App Settings w Portalu i potwierdzenie w logach.
- Wątki egzaminowe:
  - gdzie trzymać sekrety (App Settings + Key Vault integration na poziomie koncepcyjnym),
  - różnice App Settings vs Connection Strings (np. connection stringi mają dodatkowe magiczne zachowania w niektórych klienckich bibliotekach).

### W-03 — Diagnostics: log stream, HTTP logs, failed request tracing, Kudu
- Mapowanie checklisty: 2.2
- Cel:
  - przećwiczyć pełną diagnostykę App Service.
- Eksperymenty:
  - włączenie Application Logging (filesystem / blob),
  - włączenie HTTP request logging,
  - wymuszenie błędu 500 i znalezienie go w logach,
  - wejście do Kudu, obejrzenie deployment logs, environment.
- Wątki egzaminowe:
  - wpływ filesystem logs na koszt i wydajność,
  - róż nice metod dostępu do logów.

### W-04 — Deploy: ZIP deploy vs Deployment Center (GitHub Actions)
- Mapowanie checklisty: 2.3
- Cel:
  - wdrożyć aplikację .NET 8 przez ZIP deploy i przez Deployment Center.
- Eksperymenty:
  - `az webapp deployment source config-zip`,
  - skonfigurowanie GitHub Actions w Deployment Center,
  - prosty rollback (slots lub redeploy poprzedniego artefaktu).
- Wątki egzaminowe:
  - różnica manual deploy vs CI/CD,
  - kiedy ZIP deploy, kiedy pipeline.

### W-05 — Web App for Containers: ACR image swap
- Mapowanie checklisty: 2.1, 2.3, 1.3
- Cel:
  - uruchomić Web App for Containers z obrazem w ACR i przerobić scenariusz image swapu.
- Eksperymenty:
  - wskazanie obrazu z ACR,
  - zmiana tagu (v1 -> v2) i obserwacja zachowania,
  - celowe błędy typu „image not found / auth issue”.
- Wątki egzaminowe:
  - jak Web App autoryzuje się do ACR (admin user vs managed identity),
  - typowe problemy z image pull.

### W-06 — Custom domain + TLS binding + HTTPS only
- Mapowanie checklisty: 2.4
- Cel:
  - podpiąć custom domain, dodać cert, wymusić HTTPS only.
- Eksperymenty:
  - manualne dodanie certyfikatu (+ PFX),
  - App Service Managed Certificate (na poziomie koncepcyjnym, jeśli nie robisz praktycznie),
  - test HTTPS redirect.
- Wątki egzaminowe:
  - kiedy używać managed cert vs własny,
  - różnice SNI/bez SNI (koncepcyjnie).

### W-07 — CORS: allow 1 origin + negatywny test
- Mapowanie checklisty: 2.4
- Cel:
  - skonfigurować CORS w App Service i zweryfikować zachowanie.
- Eksperymenty:
  - włączenie CORS tylko dla 1 origin,
  - próba wywołania API z innego origin i potwierdzenie blokady.
- Wątki egzaminowe:
  - gdzie można konfigurować CORS (kod vs App Service),
  - konsekwencje konfiguracji na poziomie App Service.

### W-08 — Autoscale rules + schedule
- Mapowanie checklisty: 2.5
- Cel:
  - skonfigurować autoscale (CPU/HTTP queue length) i schedule.
- Eksperymenty:
  - skala w górę przy wysokim CPU, skala w dół przy niskim,
  - reguła harmonogramowa (np. więcej instancji w godzinach szczytu).
- Wątki egzaminowe:
  - różnica scale up vs scale out,
  - wpływ autoscale na koszt i dostępność.

### W-09 — Deployment slots: slot settings + swap
- Mapowanie checklisty: 2.6
- Cel:
  - utworzyć slot staging, wdrożyć do niego, wykonać swap.
- Eksperymenty:
  - ustawienia slot-specific vs shared,
  - swap w przód i w tył,
  - test, które settingi „jadą” ze slotem.
- Wątki egzaminowe:
  - blue/green deployment, canary,
  - rollback przez swap, a nie rollback kodu.

---

## FUNCTIONS (F-xx) – sekcja 3.x checklisty

### F-01 — Function App: Consumption vs Premium vs App Service Plan
- Mapowanie checklisty: 3.1, 3.4
- Cel:
  - stworzyć Function App na różnych planach (przynajmniej koncepcyjnie; praktycznie możesz zrobić 2).
- Eksperymenty:
  - porównać właściwości (scale, cold start, koszt),
  - włączyć Always On (Premium / App Service Plan).
- Wątki egzaminowe:
  - kiedy wybrać Premium (durable, VNET, cold start),
  - kiedy starczy Consumption.

### F-02 — HTTP trigger: request/response, status codes, headers
- Mapowanie checklisty: 3.2, 3.3
- Cel:
  - stworzyć HTTP trigger, obsłużyć status codes i proste walidacje.
- Eksperymenty:
  - różne statusy (200/400/500),
  - logowanie request id i correlation id.
- Wątki egzaminowe:
  - różnica webhook vs klasyczny HTTP API,
  - typowe użycia HTTP trigger w integracjach.

### F-03 — Timer trigger: CRON + time zones
- Mapowanie checklisty: 3.3
- Cel:
  - stworzyć Timer trigger i zrozumieć CRON + strefy czasowe.
- Eksperymenty:
  - CRON „co 5 minut”,
  - CRON „raz dziennie o konkretnej godzinie”.
- Wątki egzaminowe:
  - typowe błędy w CRON,
  - gdzie jest stosowany czas (UTC).

### F-04 — Storage Queue trigger + output binding do Blob
- Mapowanie checklisty: 3.2, 3.3
- Cel:
  - przepływ: wiadomość w kolejce -> funkcja -> plik w blob storage.
- Eksperymenty:
  - wyzwolenie funkcji przez wiadomość,
  - zapis do blob przy użyciu output bindingu.
- Wątki egzaminowe:
  - idempotencja funkcji,
  - poison queue / obsługa błędów.

### F-05 — Service Bus trigger + retry/idempotency drill
- Mapowanie checklisty: 3.2, 3.3, 3.4
- Cel:
  - zrozumieć zachowanie Service Bus trigger przy błędach.
- Eksperymenty:
  - wymuszenie błędu przetwarzania (rzucenie wyjątku),
  - obserwacja retry i DLQ (koncept + jeśli możliwe praktycznie).
- Wątki egzaminowe:
  - jak projektować idempotentny handler,
  - jaka jest różnica między Queue Storage a Service Bus.

### F-06 — host.json: timeouts + concurrency
- Mapowanie checklisty: 3.1, 3.4
- Cel:
  - skonfigurować timeout i concurrency w `host.json` i zobaczyć skutki.
- Eksperymenty:
  - zmiana max concurrent calls / max function invocations (w bezpiecznym zakresie),
  - krótkie timeouts dla testu.
- Wątki egzaminowe:
  - co konfigurujesz w `host.json` vs App Settings,
  - wpływ na skalowanie i stabilność.

### F-07 — Durable Functions: orchestrator + retry policy (awareness)
- Mapowanie checklisty: 3.4 (na poziomie świadomości)
- Cel:
  - stworzyć prosty orchestrator (np. fan-out/fan-in) z retry policy.
- Eksperymenty:
  - wywołanie activity z retry,
  - obserwacja historii orchestracji.
- Wątki egzaminowe:
  - kiedy Durable ma sens vs zwykły queue trigger,
  - podstawy retry i error handlingu w Durable Functions.

### F-08 — Observability: App Insights (requests/traces/dependencies)
- Mapowanie checklisty: 3.x + monitoring
- Cel:
  - podpiąć Application Insights do Function App, zrozumieć telemetry.
- Eksperymenty:
  - sprawdzenie requests, traces, exceptions,
  - correlation (operation id).
- Wątki egzaminowe:
  - jak diagnozować „działa lokalnie, nie działa w Azure”,
  - gdzie szukać błędów przy triggerach HTTP/Queue/Timer.

