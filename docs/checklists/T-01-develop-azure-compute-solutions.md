## AZ-204 – lista kontrolna nauki: Develop Azure compute solutions (25–30%)

Na podstawie oficjalnego study guide ([Study guide for Exam AZ-204](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-204)) oraz powiązanych ścieżek szkoleniowych na Microsoft Learn przygotowano szczegółową listę kontrolną do śledzenia postępów w nauce dla obszaru **Develop Azure compute solutions (25–30%)**.

Zaznaczaj pola `[x]` po przerobieniu danego punktu.

---

## 1. Implement containerized solutions

Dokumentacja i kursy do tego rozdziału:

- [Implement containerized solutions – learning path](https://learn.microsoft.com/en-us/training/paths/az-204-implement-iaas-solutions/)
- [Azure Container Registry – docs](https://learn.microsoft.com/en-us/azure/container-registry/)
- [Azure Container Instances – docs](https://learn.microsoft.com/en-us/azure/container-instances/)
- [Azure Container Apps – docs](https://learn.microsoft.com/en-us/azure/container-apps/)

### 1.1. Podstawy kontenerów i scenariuszy w Azure

**Źródła:** [Docker terminology](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/container-docker-introduction/docker-terminology) | [Docker containers, images, and registries](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/container-docker-introduction/docker-containers-images-registries) | [What is Docker?](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/container-docker-introduction/docker-defined#a-simple-analogy) | [About registries, repositories, and artifacts](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-concepts#artifact) | [Comparing Container Apps with other Azure container options](https://learn.microsoft.com/en-us/azure/container-apps/compare-options) | [Best practices and considerations for Azure Container Instances](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-best-practices-and-considerations#other-azure-container-options)

- [ ] Rozumiem podstawowe pojęcia konteneryzacji (obraz, kontener, rejestr, Dockerfile, warstwy obrazu).
- [ ] Potrafię wyjaśnić różnicę między:
  - [ ] Azure Container Registry (ACR)
  - [ ] Azure Container Instances (ACI)
  - [ ] Azure Container Apps
  - [ ] Azure App Service (deployment za pomocą kontenerów)
- [ ] Wiem, w jakich scenariuszach egzaminowych zaleca się:
  - [ ] ACI – szybkie, prostsze uruchamianie pojedynczych kontenerów
  - [ ] Container Apps – mikroserwisy, HTTP/event-driven, autoskalowanie, scenariusze serverless
  - [ ] App Service – klasyczne web API / web apps z możliwością wdrożenia kontenerów

### 1.2. Create and manage container images for solutions

**Źródła:** [Tutorial: Containerize a .NET app](https://learn.microsoft.com/en-us/dotnet/core/docker/build-container#create-the-dockerfile) | [Dockerfile on Windows](https://learn.microsoft.com/en-us/virtualization/windowscontainers/manage-docker/manage-windows-dockerfile) | [Optimize Windows Dockerfiles](https://learn.microsoft.com/en-us/virtualization/windowscontainers/manage-docker/optimize-windows-dockerfile) | [Development workflow for Docker apps (multi-stage builds)](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/docker-application-development-process/docker-app-development-workflow#step-2-create-a-dockerfile-related-to-an-existing-net-base-image) | [Docker multi-stage builds](https://docs.docker.com/build/building/multi-stage/)

- [ ] Potrafię napisać prosty `Dockerfile` dla aplikacji web/API (np. .NET, Node.js, Python).
- [ ] Umiem zbudować obraz lokalnie:
  - [ ] `docker build` z odpowiednimi tagami (`:latest`, wersje, środowiska).
- [ ] Rozumiem best practices:
  - [ ] Obrazy wieloetapowe (multi-stage builds)
  - [ ] Minimalizacja rozmiaru obrazów
  - [ ] Zarządzanie sekretami (nie umieszczam kluczy w obrazie)
- [ ] Potrafię zaktualizować istniejący obraz po zmianie kodu i ponownie go zbudować.

### 1.3. Publish an image to Azure Container Registry (ACR)

**Źródła:** [Quickstart: Create an Azure container registry (Portal)](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-get-started-portal) | [Quickstart: Create a private container registry (CLI)](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-get-started-azure-cli#create-a-container-registry) | [Push your first image to ACR using Docker CLI](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-get-started-docker-cli) | [ACR SKU features and limits](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-skus) | [ACR authentication](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-authentication) | [Introduction to Azure Container Registry](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-intro)

- [ ] Umiem utworzyć ACR:
  - [ ] Z poziomu Azure Portal
  - [ ] Z użyciem Azure CLI (`az acr create`)
- [ ] Potrafię zalogować się do ACR:
  - [ ] `az acr login`
  - [ ] `docker login` z danymi z ACR (w razie potrzeby)
- [ ] Umiem wypchnąć obraz do ACR:
  - [ ] Tagowanie obrazu z użyciem `ACR_LOGIN_SERVER/name:tag`
  - [ ] `docker push`
- [ ] Rozumiem:
  - [ ] SKU ACR (Basic/Standard/Premium) i różnice funkcjonalne
  - [ ] Koncepcję „repository” i „tag” w ACR
  - [ ] Podstawowe ustawienia bezpieczeństwa (RBAC, admin user, private endpoints – na poziomie koncepcyjnym)

### 1.4. Run containers by using Azure Container Instances (ACI)

**Źródła:** [Run container images in Azure Container Instances (module)](https://learn.microsoft.com/en-us/training/modules/create-run-container-images-azure-container-instances/) | [az container create](https://learn.microsoft.com/en-us/cli/azure/container#az-container-create) | [Set environment variables in container instances](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-environment-variables) | [Run containerized tasks with restart policies](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-restart-policy) | [Mount Azure File Share in ACI](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-volume-azure-files) | [Troubleshoot common issues in ACI](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-troubleshooting)

- [ ] Umiem utworzyć instancję kontenera z obrazu w ACR lub publicznego:
  - [ ] Z użyciem Azure Portal
  - [ ] Z użyciem Azure CLI (`az container create`)
- [ ] Rozumiem najważniejsze parametry przy tworzeniu kontenera:
  - [ ] Obraz (z rejestru publicznego / prywatnego)
  - [ ] CPU / pamięć
  - [ ] Nazwa grupy kontenerów (container group)
  - [ ] Porty i sposób ekspozycji (public IP, private)
- [ ] Potrafię:
  - [ ] Ustawić zmienne środowiskowe (Environment variables)
  - [ ] Wskazać wolumen / Azure File Share (jeśli potrzebne)
  - [ ] Skonfigurować politykę restartu (Always, OnFailure, Never)
- [ ] Wiem, jak:
  - [ ] Sprawdzić logi kontenera (Portal, `az container logs`)
  - [ ] Wyświetlić stan kontenera (running/stopped/failed)
- [ ] Rozumiem ograniczenia ACI w porównaniu do Container Apps / AKS (brak wbudowanego load balancingu, manualne skalowanie).

### 1.5. Create solutions by using Azure Container Apps

**Źródła:** [Implement Azure Container Apps (module)](https://learn.microsoft.com/en-us/training/modules/implement-azure-container-apps/) | [Azure Container Apps overview](https://learn.microsoft.com/en-us/azure/container-apps/overview) | [Set scaling rules in Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/scale-app) | [Configure ingress for Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/ingress) | [Manage revisions and secrets in Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/manage-secrets) | [Log monitoring in Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/log-monitoring)

- [ ] Znam główne cechy Azure Container Apps:
  - [ ] Serverless kontenery na bazie AKS
  - [ ] KEDA (event-driven autoscale)
  - [ ] Revisions, traffic splitting
  - [ ] Integracja z Dapr (opcjonalnie – na poziomie podstawowym)
- [ ] Umiem utworzyć środowisko Azure Container Apps (Container Apps Environment).
- [ ] Potrafię wdrożyć aplikację kontenerową:
  - [ ] Z użyciem obrazu w ACR
  - [ ] Przez Azure Portal
  - [ ] Przez Azure CLI (`az containerapp create`)
- [ ] Rozumiem konfigurację:
  - [ ] Replik (min/max, autoscaling rules – np. na podstawie HTTP RPS lub kolejki)
  - [ ] Ingress (internal/external, port, traefik)
  - [ ] Sekretów i zmiennych środowiskowych
- [ ] Wiem, jak monitorować Container Apps (logi, metryki, integracja z Application Insights / Log Analytics).

---

## 2. Implement Azure App Service Web Apps

Dokumentacja i kursy:

- [App Service – docs](https://learn.microsoft.com/en-us/azure/app-service/)
- [App Service – overview](https://learn.microsoft.com/en-us/azure/app-service/overview)

### 2.1. Create an Azure App Service Web App

**Źródła:** [App Service overview](https://learn.microsoft.com/en-us/azure/app-service/overview) | [Migrate custom software to App Service using custom container](https://learn.microsoft.com/en-us/azure/app-service/tutorial-custom-container#create-the-web-app) | [az webapp create](https://learn.microsoft.com/en-us/cli/azure/webapp#az-webapp-create) | [az appservice plan create](https://learn.microsoft.com/en-us/cli/azure/appservice/plan#az-appservice-plan-create)

- [ ] Rozumiem różnice między:
  - [ ] App Service Plan (Free/Shared/Basic/Standard/Premium)
  - [ ] Container Web App vs code-based Web App
  - [ ] Linux vs Windows plan
- [ ] Umiem utworzyć Web App:
  - [ ] Przez Azure Portal
  - [ ] Przy użyciu Azure CLI (`az webapp create`)
- [ ] Potrafię wskazać:
  - [ ] Resource group, region
  - [ ] App Service Plan (rozmiar, SKU)
  - [ ] Runtime stack (np. .NET, Node, Python) lub obraz kontenera

### 2.2. Configure and implement diagnostics and logging

**Źródła:** [Enable diagnostic logging for apps in Azure App Service](https://learn.microsoft.com/en-us/azure/app-service/troubleshoot-diagnostic-logs) | [Access log files](https://learn.microsoft.com/en-us/azure/app-service/troubleshoot-diagnostic-logs#access-log-files) | [Azure App Service diagnostics overview](https://learn.microsoft.com/en-us/azure/app-service/overview-diagnostics)

- [ ] Znam opcje logowania i diagnostyki w App Service:
  - [ ] Application Logging (filesystem / blob storage)
  - [ ] HTTP request logging
  - [ ] Detailed error messages, Failed request tracing
  - [ ] Integracja z Azure Monitor / Application Insights
- [ ] Potrafię włączyć logi i je odczytać:
  - [ ] W Portalu (Log stream, Diagnostyka, Kudu)
  - [ ] Za pomocą CLI/PowerShell (w ramach wiedzy ogólnej)
- [ ] Rozumiem wpływ logów filesystem na koszt i wydajność (retencja, rozmiar).

### 2.3. Deploy code and containerized solutions

**Źródła:** [Quickstart: Deploy an ASP.NET web app (ZIP deploy)](https://learn.microsoft.com/en-us/azure/app-service/quickstart-dotnetcore#publish-your-web-app) | [Quickstart: Deploy a Python web app](https://learn.microsoft.com/en-us/azure/app-service/quickstart-python#create-a-web-app-in-azure) | [Deploy from GitHub to App Service](https://learn.microsoft.com/en-us/azure/app-service/deploy-github-actions) | [az webapp deployment source config-zip](https://learn.microsoft.com/en-us/cli/azure/webapp/deployment/source#az-webapp-deployment-source-config-zip) | [Deployment best practices](https://learn.microsoft.com/en-us/azure/app-service/deploy-best-practices)

- [ ] Znam różne metody wdrożenia do App Service:
  - [ ] GitHub Actions
  - [ ] Azure DevOps (build & release pipelines)
  - [ ] ZIP deploy (`az webapp deployment source config-zip`)
  - [ ] Lokalny Git / FTP (do podstawowej orientacji)
  - [ ] Wdrożenie kontenera z ACR / Docker Hub
- [ ] Potrafię:
  - [ ] Skonfigurować źródło wdrożenia (Deployment Center w Portalu)
  - [ ] Zmienić obraz kontenera używany przez Web App (Docker Container settings)
- [ ] Rozumiem:
  - [ ] Różnicę między continuous deployment (CI/CD) a manualnym wdrożeniem
  - [ ] Jak rollbackować wdrożenie (np. wykorzystując slots).

### 2.4. Configure settings including TLS, API settings, and service connections

**Źródła:** [Map a custom domain to your app](https://learn.microsoft.com/en-us/azure/app-service/app-service-web-tutorial-custom-domain) | [Add and manage TLS/SSL certificates](https://learn.microsoft.com/en-us/azure/app-service/configure-ssl-certificate) | [Enable HTTPS for a custom domain](https://learn.microsoft.com/en-us/azure/app-service/configure-ssl-bindings) | [Configure CORS in Azure App Service](https://learn.microsoft.com/en-us/azure/app-service/app-service-web-tutorial-rest-api#add-cors-functionality)

- [ ] Potrafię:
  - [ ] Skonfigurować niestandardową domenę (custom domain) dla Web App
  - [ ] Skonfigurować certyfikat TLS/SSL:
    - [ ] Upload własnego certyfikatu
    - [ ] Free App Service Managed Certificate (na poziomie koncepcyjnym)
  - [ ] Wymusić HTTPS (redirect HTTP → HTTPS)
- [ ] Rozumiem rolę:
  - [ ] `App Settings` i `Connection strings` w konfiguracji aplikacji
  - [ ] Sekretów i ich przechowywania poza kodem (np. integracja z Key Vault, choć to część security)
- [ ] Wiem, jak:
  - [ ] Skonfigurować CORS dla API
  - [ ] Dodać połączenia do innych usług (np. SQL Database, Storage) przy użyciu connection strings / managed identities

### 2.5. Implement autoscaling

**Źródła:** [Scale up an app in Azure App Service](https://learn.microsoft.com/en-us/azure/app-service/manage-scale-up) | [Scale instance count manually or automatically](https://learn.microsoft.com/en-us/azure/azure-monitor/autoscale/autoscale-get-started) | [Manage automatic scaling](https://learn.microsoft.com/en-us/azure/app-service/manage-automatic-scaling) | [Scale apps in Azure App Service (module)](https://learn.microsoft.com/en-us/training/modules/scale-apps-app-service/)

- [ ] Rozumiem różnicę między:
  - [ ] Scale up (zmiana planu / SKU)
  - [ ] Scale out (zmiana liczby instancji)
- [ ] Umiem:
  - [ ] Skonfigurować autoscale rules (CPU, memory, HTTP queue length, schedule)
  - [ ] Określić minimalną i maksymalną liczbę instancji
- [ ] Znam wpływ autoskalowania na koszt i dostępność.

### 2.6. Configure deployment slots

**Źródła:** [Set up staging environments in Azure App Service](https://learn.microsoft.com/en-us/azure/app-service/deploy-staging-slots) | [Swap deployment slots](https://learn.microsoft.com/en-us/azure/app-service/deploy-staging-slots#swap-deployment-slots) | [Understand what happens during a swap (slot-specific vs shared settings)](https://learn.microsoft.com/en-us/azure/app-service/deploy-staging-slots#understand-what-happens-during-a-swap) | [Deployment best practices – deployment slots](https://learn.microsoft.com/en-us/azure/app-service/deploy-best-practices#use-deployment-slots)

- [ ] Rozumiem pojęcie deployment slots (np. `production`, `staging`).
- [ ] Umiem:
  - [ ] Utworzyć dodatkowy slot (Portal, CLI)
  - [ ] Wdrażać nową wersję do slotu nieprodukcyjnego
  - [ ] Wykonać swap między slotami (staging ↔ production)
- [ ] Znam:
  - [ ] Różnicę między configuration settings „slot-specific” vs „shared”
  - [ ] Scenariusze blue/green deployment i canary z użyciem slots.

---

## 3. Implement Azure Functions

Dokumentacja i kursy:

- [Azure Functions – docs](https://learn.microsoft.com/en-us/azure/azure-functions/)
- [Functions scale and hosting](https://learn.microsoft.com/en-us/azure/azure-functions/functions-scale)

### 3.1. Create and configure an Azure Functions app

**Źródła:** [Functions scale and hosting](https://learn.microsoft.com/en-us/azure/azure-functions/functions-scale) | [Create your first function in Azure portal](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-first-azure-function) | [az functionapp create](https://learn.microsoft.com/en-us/cli/azure/functionapp#az-functionapp-create) | [host.json reference](https://learn.microsoft.com/en-us/azure/azure-functions/functions-host-json) | [Azure Functions on Container Apps overview](https://learn.microsoft.com/en-us/azure/container-apps/functions-overview)

- [ ] Rozumiem modele hostingu Functions:
  - [ ] Consumption plan
  - [ ] Premium plan
  - [ ] App Service plan
  - [ ] (Świadomość) Functions on Azure Container Apps – kiedy ma sens
- [ ] Umiem utworzyć Function App:
  - [ ] Przez Azure Portal (wybór runtime, wersji, regionu, storage account)
  - [ ] Z użyciem Azure CLI (`az functionapp create`)
- [ ] Znam strukturę projektu Functions:
  - [ ] Function (folder) + pliki funkcji
  - [ ] `host.json`, `local.settings.json` (lokalnie)
  - [ ] Atrybuty / bindings w kodzie (dla C# / innych języków)

### 3.2. Implement input and output bindings

**Źródła:** [Azure Functions triggers and bindings](https://learn.microsoft.com/en-us/azure/azure-functions/functions-triggers-bindings) | [Blob Storage bindings](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-blob) | [Queue Storage bindings](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-queue) | [Service Bus bindings](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-service-bus) | [Cosmos DB bindings](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cosmosdb) | [HTTP trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-http-webhook-trigger)

- [ ] Rozumiem koncepcję bindings (triggers, input, output) i ich zalety (mniej kodu „plumbing”).
- [ ] Znam podstawowe bindings:
  - [ ] Blob Storage (input/output)
  - [ ] Queue Storage
  - [ ] Service Bus (queue/topic)
  - [ ] Cosmos DB (input/document, change feed – choć to też storage)
  - [ ] HTTP (request/response)
- [ ] Potrafię:
  - [ ] Skonfigurować binding w kodzie (np. atrybuty w C#) lub w `function.json`
  - [ ] Wykorzystać dane wejściowe i zapisać wynik do output binding
- [ ] Wiem, jak mapować connection strings i konfigurację do App Settings Function App.

### 3.3. Implement function triggers by using data operations, timers, and webhooks

**Źródła:** [Timer trigger (CRON)](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-timer) | [Blob trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-blob-trigger) | [Queue trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-queue-trigger) | [Service Bus trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-service-bus-trigger) | [HTTP trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-http-webhook-trigger) | [Run functions locally (Core Tools)](https://learn.microsoft.com/en-us/azure/azure-functions/functions-run-local)

- [ ] Rozumiem, jak działają różne typy triggerów:
  - [ ] HTTP trigger (REST API, webhooks)
  - [ ] Timer trigger (CRON, harmonogram zadań)
  - [ ] Blob trigger (reakcja na nowe/zmienione blob-y)
  - [ ] Queue trigger (wiadomości w Azure Queue Storage)
  - [ ] Service Bus trigger
- [ ] Potrafię:
  - [ ] Skonfigurować CRON w Timer trigger (np. co 5 min / raz dziennie)
  - [ ] Obsłużyć request/response w HTTP trigger (status codes, headers)
- [ ] Wiem, jak:
  - [ ] Testować Functions lokalnie (np. `func start`, narzędzia Core Tools)
  - [ ] Wdrażać Functions do Azure (CLI, VS Code, GitHub Actions, ZIP deploy)

### 3.4. Skalowanie, niezawodność i dobre praktyki Functions

**Źródła:** [Functions scale and hosting](https://learn.microsoft.com/en-us/azure/azure-functions/functions-scale) | [Manage cold start (Premium plan)](https://learn.microsoft.com/en-us/azure/azure-functions/functions-premium-plan) | [Azure Functions best practices](https://learn.microsoft.com/en-us/azure/azure-functions/functions-best-practices) | [Retry policies for durable functions](https://learn.microsoft.com/en-us/azure/azure-functions/durable/durable-functions-error-handling)

- [ ] Rozumiem:
  - [ ] Jak Functions skaluje się w Consumption plan (na podstawie liczby eventów)
  - [ ] Cold start i sposoby jego ograniczania (Premium, Always On, pre-warmed instances)
- [ ] Znam dobre praktyki:
  - [ ] Idempotencja funkcji wyzwalanych przez kolejki / eventy
  - [ ] Obsługa błędów i retry (np. retry policies, dead-letter queues)
  - [ ] Konfiguracja timeouts i max execution time

---

## 4. Podsumowanie nauki dla „Develop Azure compute solutions"

**Źródła:** [Study guide for Exam AZ-204](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-204) | [Implement containerized solutions – learning path](https://learn.microsoft.com/en-us/training/paths/az-204-implement-iaas-solutions/)

Po ukończeniu tego zestawu zadań powinieneś/powinnaś:

- [ ] Umieć zdecydować, kiedy użyć:
  - [ ] App Service
  - [ ] Functions
  - [ ] Azure Container Instances
  - [ ] Azure Container Apps
- [ ] Być w stanie:
  - [ ] Zbudować i opublikować obraz kontenera do ACR
  - [ ] Uruchomić kontener w ACI i Container Apps
  - [ ] Utworzyć i skonfigurować Web App w App Service
  - [ ] Skonfigurować autoskalowanie i deployment slots
  - [ ] Utworzyć Function App z różnymi triggerami i bindings

Jeśli wszystkie powyższe pola są zaznaczone, obszar **Develop Azure compute solutions (25–30%)** z egzaminu AZ-204 ([study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-204)) masz solidnie opanowany i możesz przechodzić do kolejnych domen (storage, security, monitoring, integracja).

