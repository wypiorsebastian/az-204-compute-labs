## AZ-204 – lista kontrolna nauki: Connect to and consume Azure services and third-party services (20–25%)

Na podstawie oficjalnego study guide ([Study guide for Exam AZ-204](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-204)) oraz powiązanych ścieżek szkoleniowych na Microsoft Learn przygotowano szczegółową listę kontrolną do śledzenia postępów w nauce dla obszaru **Connect to and consume Azure services and third-party services (20–25%)**.

Zaznaczaj pola `[x]` po przerobieniu danego punktu.

---

## 1. Azure API Management (APIM)

Dokumentacja i kursy do tego rozdziału:

- [Manage APIs with Azure API Management – learning path](https://learn.microsoft.com/en-us/training/paths/manage-apis-with-azure-api-management/)
- [API Management – docs](https://learn.microsoft.com/en-us/azure/api-management/)
- [API Management overview](https://learn.microsoft.com/en-us/azure/api-management/api-management-key-concepts)

### 1.1. Tworzenie instancji i interfejsów API

**Źródła:** [Create an API Management instance](https://learn.microsoft.com/en-us/azure/api-management/get-started-create-service-instance) | [Import and publish an API](https://learn.microsoft.com/en-us/azure/api-management/import-and-publish) | [OpenAPI specification](https://learn.microsoft.com/en-us/azure/api-management/edit-api-oas) | [API versioning](https://learn.microsoft.com/en-us/azure/api-management/api-management-get-started-publish-versioned-api)

- [ ] Umiem utworzyć instancję API Management (Portal, CLI: `az apim create`) – wybór tier (Consumption, Developer, Basic, Standard, Premium).
- [ ] Potrafię zaimportować API z definicji OpenAPI (Swagger) – URL lub plik.
- [ ] Znam pojęcia: API, operations, products, groups w APIM.
- [ ] Umiem skonfigurować wersjonowanie API (np. URL path `v1`, `v2` lub query parameter).
- [ ] Potrafię udokumentować API (descriptions, examples) w Portalu.

### 1.2. Konfiguracja dostępu do API (subskrypcje, klucze, JWT, Entra ID)

**Źródła:** [Subscriptions in API Management](https://learn.microsoft.com/en-us/azure/api-management/api-management-subscriptions) | [Protect APIs with JWT validation](https://learn.microsoft.com/en-us/azure/api-management/api-management-howto-protect-backend-with-aad) | [Authenticate with Entra ID](https://learn.microsoft.com/en-us/azure/api-management/api-management-howto-protect-backend-with-aad) | [Subscription keys](https://learn.microsoft.com/en-us/azure/api-management/api-management-subscriptions#subscription-keys)

- [ ] Rozumiem model subskrypcji APIM (subscription key w nagłówku lub query, scope: all APIs lub product).
- [ ] Potrafię utworzyć produkt i przypisać do niego API; wygenerować subscription keys.
- [ ] Umiem skonfigurować walidację JWT (validate-jwt policy: issuer, audience, signing keys).
- [ ] Znam integrację z Entra ID (OAuth 2.0 w Developer portal, backend zabezpieczony przez Entra ID).
- [ ] Wiem, jak zezwolić na dostęp do API (subscription key vs OAuth/JWT) w zależności od scenariusza.

### 1.3. Polityki (policies): throttling, caching, transformacje, retry, circuit breaker

**Źródła:** [API Management policies](https://learn.microsoft.com/en-us/azure/api-management/api-management-policies) | [Throttling and rate limiting](https://learn.microsoft.com/en-us/azure/api-management/rate-limit-by-key-policy) | [Caching policies](https://learn.microsoft.com/en-us/azure/api-management/api-management-caching-policies) | [Transformation policies](https://learn.microsoft.com/en-us/azure/api-management/transform-api) | [Retry and circuit breaker](https://learn.microsoft.com/en-us/azure/api-management/retry-policy)

- [ ] Rozumiem, gdzie stosować polityki (global, product, API, operation) i kolejność wykonania (inbound, backend, outbound).
- [ ] Potrafię skonfigurować throttling / rate limiting:
  - [ ] `rate-limit` (np. X calls per second per subscription)
  - [ ] `rate-limit-by-key` (np. po kluczu z żądania – user id, IP)
- [ ] Umiem włączyć cache (cache-store-value, cache-lookup, cache-response) i ustawić duration.
- [ ] Znam polityki transformacji:
  - [ ] Zmiana żądania/odpowiedzi (set-header, set-body, find-and-replace)
  - [ ] Konwersja formatu (np. XML ↔ JSON)
- [ ] Rozumiem retry policy (liczba ponownych prób, warunki) i circuit breaker (izolacja przy awariach backendu).
- [ ] Wiem, jak logować i inspektować ruch (log-to-eventhub, trace, inspect) – na poziomie koncepcyjnym.

---

## 2. Rozwiązania event-based (Event Grid, Event Hubs)

Dokumentacja i kursy do tego rozdziału:

- [Choose a messaging service in Azure](https://learn.microsoft.com/en-us/azure/event-grid/compare-messaging-services)
- [Event Grid – docs](https://learn.microsoft.com/en-us/azure/event-grid/)
- [Event Hubs – docs](https://learn.microsoft.com/en-us/azure/event-hubs/)

### 2.1. Azure Event Grid

**Źródła:** [Event Grid overview](https://learn.microsoft.com/en-us/azure/event-grid/overview) | [Event sources and handlers](https://learn.microsoft.com/en-us/azure/event-grid/event-sources) | [Custom topics](https://learn.microsoft.com/en-us/azure/event-grid/custom-topics) | [Event filtering](https://learn.microsoft.com/en-us/azure/event-grid/event-filtering) | [Event Grid with Functions](https://learn.microsoft.com/en-us/azure/event-grid/handler-functions)

- [ ] Rozumiem model Event Grid (publish/subscribe, event sources → topics → event handlers, event-driven).
- [ ] Znam źródła zdarzeń (event sources): Storage (blob, container), Resource Group, Custom topic, inne usługi Azure.
- [ ] Znam handlery (handlers): Azure Functions, Webhooks, Event Hubs, Logic Apps, Queue Storage itd.
- [ ] Potrafię utworzyć custom topic i subskrypcję (Portal, CLI); opublikować zdarzenie (schemat, data).
- [ ] Umiem konfigurować filtry zdarzeń (subject prefix/suffix, event types, advanced filters).
- [ ] Wiem, jak podłączyć Function z triggerem Event Grid (binding, walidacja subscription validation).

### 2.2. Azure Event Hubs

**Źródła:** [Event Hubs overview](https://learn.microsoft.com/en-us/azure/event-hubs/event-hubs-about) | [Producers and consumers](https://learn.microsoft.com/en-us/azure/event-hubs/event-hubs-features#producers) | [Partitions and consumer groups](https://learn.microsoft.com/en-us/azure/event-hubs/event-hubs-features#partitions) | [Checkpointing](https://learn.microsoft.com/en-us/azure/event-hubs/event-processor-balance-partition-load#checkpointing) | [Event Hubs with SDK](https://learn.microsoft.com/en-us/azure/event-hubs/event-hubs-dotnet-standard-getstarted-send)

- [ ] Rozumiem rolę Event Hubs (ingestion zdarzeń/telemetrii, streaming, duża przepustowość).
- [ ] Znam pojęcia: producer, consumer, partition, consumer group.
- [ ] Potrafię zaprojektować partycjonowanie (partition key, kolejność w obrębie partycji).
- [ ] Rozumiem consumer groups (niezależny odczyt tego samego strumienia przez różnych konsumentów).
- [ ] Znam checkpointing (zapisywanie pozycji odczytu, odzyskiwanie po awarii).
- [ ] Wiem, kiedy użyć Event Grid (discrete events, routing) vs Event Hubs (streaming, high throughput, telemetry).

---

## 3. Rozwiązania message-based (Service Bus, Queue Storage)

Dokumentacja i kursy do tego rozdziału:

- [Azure Service Bus – docs](https://learn.microsoft.com/en-us/azure/service-bus-messaging/)
- [Queue Storage – docs](https://learn.microsoft.com/en-us/azure/storage/queues/)
- [Choose between Service Bus and Storage queues](https://learn.microsoft.com/en-us/azure/service-bus-messaging/compare-azure-service-bus-azure-storage-queues)

### 3.1. Azure Service Bus

**Źródła:** [Service Bus queues](https://learn.microsoft.com/en-us/azure/service-bus-messaging/service-bus-queues-topics-subscriptions) | [Topics and subscriptions](https://learn.microsoft.com/en-us/azure/service-bus-messaging/service-bus-queues-topics-subscriptions#topics-and-subscriptions) | [Dead-letter queue](https://learn.microsoft.com/en-us/azure/service-bus-messaging/service-bus-dead-letter-queues) | [Sessions and message deferral](https://learn.microsoft.com/en-us/azure/service-bus-messaging/message-sessions) | [Message scheduling](https://learn.microsoft.com/en-us/azure/service-bus-messaging/message-sequencing#scheduled-messages)

- [ ] Rozumiem modele: Queue (1:1) vs Topic + Subscriptions (1:N, publish/subscribe).
- [ ] Potrafię utworzyć kolejkę i topic z subskrypcjami (Portal, CLI); wysłać i odebrać wiadomość (SDK).
- [ ] Znam Dead-letter queue (DLQ): kiedy wiadomość trafia do DLQ (max delivery count, TTL, błędna obsługa) i jak ją przetwarzać.
- [ ] Rozumiem sesje (sessions): FIFO w obrębie session id, użycie w scenariuszach zamówień.
- [ ] Znam message deferral (odłożenie odbioru) i scheduled messages (dostarczenie o określonej godzinie).
- [ ] Wiem, jak zaimplementować wzorce: publish/subscribe (topic), request/response (reply queue, correlation id) – na poziomie koncepcyjnym.

### 3.2. Azure Queue Storage

**Źródła:** [Queue Storage overview](https://learn.microsoft.com/en-us/azure/storage/queues/storage-queues-introduction) | [Quickstart: Queue Storage with .NET](https://learn.microsoft.com/en-us/azure/storage/queues/storage-quickstart-queues-dotnet) | [Visibility timeout](https://learn.microsoft.com/en-us/azure/storage/queues/message-visibility-timeout) | [Poison messages](https://learn.microsoft.com/en-us/azure/storage/queues/storage-dotnet-how-to-use-queues#dequeue-the-next-message)

- [ ] Umiem utworzyć kolejkę w Storage account (Portal, SDK: QueueClient).
- [ ] Potrafię wysyłać wiadomości (SendMessageAsync), odbierać (ReceiveMessagesAsync), usuwać (DeleteMessageAsync).
- [ ] Rozumiem visibility timeout (wiadomość niewidoczna dla innych po odbiorze do czasu usunięcia lub timeout; ponowne pojawienie się przy braku usunięcia = retry).
- [ ] Znam obsługę „poison messages” (wiadomości nieudanie przetwarzane wielokrotnie): licznik dequeue, przeniesienie do innej kolejki lub DLQ po N niepowodzeniach.
- [ ] Wiem, kiedy wybrać Queue Storage (prostsze, tanie, integracja ze Storage) vs Service Bus (zaawansowane funkcje, topic/subscriptions, sesje, DLQ).

---

## 4. Podsumowanie nauki dla „Connect to and consume Azure services"

**Źródła:** [Study guide for Exam AZ-204](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-204) | [Manage APIs with Azure API Management](https://learn.microsoft.com/en-us/training/paths/manage-apis-with-azure-api-management/)

Po ukończeniu tego zestawu zadań powinieneś/powinnaś:

- [ ] Tworzyć instancję APIM, importować i wersjonować API, konfigurować subskrypcje i JWT/Entra ID.
- [ ] Stosować polityki APIM: throttling, caching, transformacje, retry, circuit breaker.
- [ ] Implementować rozwiązania z Event Grid (sources, handlers, filtry) i Event Hubs (producers, consumers, partycje, consumer groups, checkpointing).
- [ ] Implementować rozwiązania z Service Bus (kolejki, topic/subscriptions, DLQ, sesje, scheduled) i Queue Storage (send, receive, delete, visibility, poison messages).

Jeśli wszystkie powyższe pola są zaznaczone, obszar **Connect to and consume Azure services and third-party services (20–25%)** z egzaminu AZ-204 masz solidnie opanowany.
