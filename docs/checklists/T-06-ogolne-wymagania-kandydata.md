## AZ-204 – lista kontrolna nauki: Ogólne wymagania dla kandydata

Na podstawie oficjalnego study guide ([Study guide for Exam AZ-204](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-204)) przygotowano listę kontrolną **profilu kandydata** oraz **narzędzi i doświadczenia** oczekiwanego na egzaminie AZ-204. Punkty nie są osobnym „tematem egzaminacyjnym”, lecz opisują kontekst i poziom, do którego odnoszą się pytania.

Zaznaczaj pola `[x]` po upewnieniu się, że spełniasz dany punkt lub że nad nim pracujesz.

---

## 1. Profil kandydata (z AZ-204 study guide)

**Źródła:** [Study guide for Exam AZ-204](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-204) | [Exam AZ-204: Developing Solutions for Microsoft Azure](https://learn.microsoft.com/en-us/credentials/certifications/exams/az-204/)

- [ ] Uczestniczę (lub mam doświadczenie) w pełnym cyklu życia rozwiązań:
  - [ ] Wymagania i projektowanie
  - [ ] Development (implementacja)
  - [ ] Deployment (wdrażanie)
  - [ ] Bezpieczeństwo
  - [ ] Utrzymanie i tuning wydajności
  - [ ] Monitoring i diagnostyka
- [ ] Czuję się pewnie w zakresie:
  - [ ] Używania Azure SDK w wybranym języku (C#, Java, Python, JavaScript/TypeScript)
  - [ ] Opcji przechowywania danych (Storage, Cosmos DB, bazy) i sposobów łączenia się z nimi z aplikacji
  - [ ] Projektowania i eksponowania API (REST, zabezpieczenia, dokumentacja)
  - [ ] Uwierzytelniania i autoryzacji aplikacji (Entra ID, OAuth 2.0, Managed Identity)
  - [ ] Wdrażania rozwiązań compute i kontenerów (App Service, Functions, ACI, Container Apps, ACR)
  - [ ] Debugowania i monitoringu (Application Insights, logi, metryki)

---

## 2. Narzędzia i doświadczenie

**Źródła:** [Study guide – candidate profile](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-204) | [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/) | [Azure PowerShell](https://learn.microsoft.com/en-us/powershell/azure/)

- [ ] Mam co najmniej około 2 lat doświadczenia programistycznego (zalecenie z study guide).
- [ ] Używam płynnie Azure SDK w co najmniej jednym języku (np. C#, Java, Python, JavaScript/TypeScript).
- [ ] Potrafię posługiwać się:
  - [ ] **Azure CLI** (`az`) – tworzenie zasobów, konfiguracja, deployment (np. `az webapp deployment source config-zip`).
  - [ ] **Azure PowerShell** – podstawowe polecenia (Get-AzResource, New-AzResourceGroup itd.) na poziomie świadomości.
  - [ ] **Azure Portal** – nawigacja, tworzenie i konfiguracja usług, odczyt metryk i logów.
  - [ ] **Narzędzia CI/CD** – GitHub Actions lub Azure DevOps (pipelines, deployment do App Service/Functions) w kontekście wdrażania rozwiązań na Azure.

---

## 3. Podsumowanie

Po zaznaczeniu powyższych punktów masz jasność co do profilu i narzędzi oczekiwanych na AZ-204. Egzamin zakłada, że kandydat nie tylko „wie, że coś istnieje”, ale potrafi wybrać usługę, skonfigurować ją (Portal/CLI) i zaimplementować kod (SDK). W razie luk – uzupełniaj je równolegle z tematami T-01–T-05 (compute, storage, security, monitoring, integracja).

**Źródło:** [az-204-topics.md](az-204-topics.md) – sekcja T-06.
