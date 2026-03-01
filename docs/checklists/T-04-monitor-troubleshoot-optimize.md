## AZ-204 – lista kontrolna nauki: Monitor, troubleshoot, and optimize Azure solutions (5–10%)

Na podstawie oficjalnego study guide ([Study guide for Exam AZ-204](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-204)) oraz powiązanych ścieżek szkoleniowych na Microsoft Learn przygotowano szczegółową listę kontrolną do śledzenia postępów w nauce dla obszaru **Monitor, troubleshoot, and optimize Azure solutions (5–10%)**.

Zaznaczaj pola `[x]` po przerobieniu danego punktu.

---

## 1. Azure Monitor Application Insights

Dokumentacja i kursy do tego rozdziału:

- [Monitor application performance with Application Insights](https://learn.microsoft.com/en-us/training/paths/monitor-app-performance-application-insights/)
- [Application Insights – docs](https://learn.microsoft.com/en-us/azure/azure-monitor/app/app-insights-overview)
- [Azure Monitor – docs](https://learn.microsoft.com/en-us/azure/azure-monitor/)

### 1.1. Monitorowanie i analiza: metryki, logi, traces, dependency telemetry

**Źródła:** [Application Insights overview](https://learn.microsoft.com/en-us/azure/azure-monitor/app/app-insights-overview) | [Metrics in Application Insights](https://learn.microsoft.com/en-us/azure/azure-monitor/app/metrics-explorer) | [Logs in Application Insights](https://learn.microsoft.com/en-us/azure/azure-monitor/app/log-analytics-log-events) | [Distributed tracing](https://learn.microsoft.com/en-us/azure/azure-monitor/app/distributed-tracing) | [Application map](https://learn.microsoft.com/en-us/azure/azure-monitor/app/app-map)

- [ ] Rozumiem rolę Application Insights (telemetria aplikacji w chmurze, integracja z Azure Monitor).
- [ ] Znam typy danych telemetrycznych:
  - [ ] Metryki (metryki, liczniki, wydajność)
  - [ ] Logi (zdarzenia, wyjątki, trace)
  - [ ] Traces (śledzenie rozproszone, correlation)
  - [ ] Dependency telemetry (wywołania zewnętrzne, bazy danych, HTTP)
- [ ] Potrafię przeglądać metryki w Portalu (Metrics, wykresy, filtry czasowe).
- [ ] Potrafię wykonywać zapytania w Logs (Log Analytics / KQL) dla danych Application Insights.
- [ ] Rozumiem Application Map (wizualizacja zależności i przepływu żądań).

### 1.2. Availability tests i alert rules

**Źródła:** [Availability tests](https://learn.microsoft.com/en-us/azure/azure-monitor/app/availability-overview) | [Create an availability test](https://learn.microsoft.com/en-us/azure/azure-monitor/app/availability-alerts) | [Create alert rules](https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-create) | [Alert on metric or log](https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-types)

- [ ] Rozumiem, czym są availability tests (periodiczne żądania HTTP do endpointu, wykrywanie niedostępności).
- [ ] Umiem utworzyć availability test (Portal: Application Insights → Availability → Add test).
- [ ] Potrafię skonfigurować regułę alertu (alert rule):
  - [ ] Na podstawie metryki (np. failure rate, response time)
  - [ ] Na podstawie zapytania logów (KQL)
- [ ] Znam akcje przy alercie (action groups: email, webhook, Logic App, runbook).
- [ ] Wiem, jak powiązać alert z availability test (alert when availability drops below X%).

### 1.3. Instrumentacja aplikacji (SDK, OpenTelemetry, własne zdarzenia)

**Źródła:** [Application Insights for ASP.NET Core](https://learn.microsoft.com/en-us/azure/azure-monitor/app/asp-net-core) | [OpenTelemetry with Application Insights](https://learn.microsoft.com/en-us/azure/azure-monitor/app/opentelemetry-enable) | [Custom events and metrics](https://learn.microsoft.com/en-us/azure/azure-monitor/app/api-custom-events-metrics) | [Auto-instrumentation](https://learn.microsoft.com/en-us/azure/azure-monitor/app/codeless-overview)

- [ ] Potrafię dodać Application Insights do aplikacji (np. ASP.NET Core: `AddApplicationInsightsTelemetry`, connection string / connection string w config).
- [ ] Znam opcje instrumentacji:
  - [ ] SDK (language-specific)
  - [ ] OpenTelemetry (vendor-neutral, eksporter do Application Insights)
  - [ ] Auto-instrumentation (codeless, np. dla Java, Node) – na poziomie koncepcyjnym
- [ ] Umiem rejestrować własne zdarzenia i metryki w kodzie (np. `TrackEvent`, `TrackMetric`, `TrackTrace`).
- [ ] Rozumiem, jak dane z aplikacji trafiają do Application Insights (connection string, endpoint, sampling).
- [ ] Znam podstawy samplingu (redukcja wolumenu telemetrii, head-based vs fixed-rate).

### 1.4. Optymalizacja i rozwiązywanie problemów na podstawie telemetrii (KQL, performance)

**Źródła:** [Log queries in Azure Monitor](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/log-query-overview) | [KQL quick reference](https://learn.microsoft.com/en-us/azure/data-explorer/kql-quick-reference) | [Performance investigation](https://learn.microsoft.com/en-us/azure/azure-monitor/app/tutorial-performance) | [Transaction diagnostics](https://learn.microsoft.com/en-us/azure/azure-monitor/app/transaction-diagnostics)

- [ ] Potrafię pisać proste zapytania KQL:
  - [ ] Filtrowanie tabel (requests, exceptions, dependencies, traces)
  - [ ] `where`, `project`, `summarize`, `top`, `order by`
  - [ ] Agregacje (count, avg, percentiles) w czasie
- [ ] Umiem zidentyfikować wolne żądania (requests table, duration) i powiązane zależności.
- [ ] Rozumiem, jak analizować wyjątki (exceptions table, problem id, stack trace).
- [ ] Znam podstawy analizy wydajności: bottleneck w dependency, długie zapytania, wysokie CPU/memory (metryki).
- [ ] Wiem, gdzie w Portalu szukać Transaction diagnostics i End-to-end transaction (szczegóły pojedynczego żądania).

---

## 2. Podsumowanie nauki dla „Monitor, troubleshoot, and optimize"

**Źródła:** [Study guide for Exam AZ-204](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-204) | [Monitor application performance with Application Insights](https://learn.microsoft.com/en-us/training/paths/monitor-app-performance-application-insights/)

Po ukończeniu tego zestawu zadań powinieneś/powinnaś:

- [ ] Rozumieć typy telemetrii w Application Insights (metryki, logi, traces, dependencies) i je analizować.
- [ ] Konfigurować availability tests i reguły alertów (metryka, log, action groups).
- [ ] Instrumentować aplikację (SDK, OpenTelemetry lub auto-instrumentation) i dodawać własne zdarzenia/metryki.
- [ ] Używać KQL do zapytań i podstawowej analizy wydajności oraz rozwiązywania problemów.

Jeśli wszystkie powyższe pola są zaznaczone, obszar **Monitor, troubleshoot, and optimize Azure solutions (5–10%)** z egzaminu AZ-204 masz solidnie opanowany i możesz przechodzić do kolejnych domen (integracja, API Management, event/message-based).
