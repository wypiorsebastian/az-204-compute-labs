## AZ-204 – lista kontrolna nauki: Implement Azure security (15–20%)

Na podstawie oficjalnego study guide ([Study guide for Exam AZ-204](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-204)) oraz powiązanych ścieżek szkoleniowych na Microsoft Learn przygotowano szczegółową listę kontrolną do śledzenia postępów w nauce dla obszaru **Implement Azure security (15–20%)**.

Zaznaczaj pola `[x]` po przerobieniu danego punktu.

---

## 1. User authentication and authorization

Dokumentacja i kursy do tego rozdziału:

- [Implement user authentication and authorization – learning path](https://learn.microsoft.com/en-us/training/paths/az-204-implement-authentication-authorization/)
- [Microsoft identity platform – docs](https://learn.microsoft.com/en-us/entra/identity-platform/)
- [Microsoft Entra ID (Azure AD) – docs](https://learn.microsoft.com/en-us/entra/id/)

### 1.1. Microsoft Identity platform i Microsoft Entra ID

**Źródła:** [Microsoft identity platform overview](https://learn.microsoft.com/en-us/entra/identity-platform/v2-overview) | [App registration](https://learn.microsoft.com/en-us/entra/identity-platform/quickstart-register-app) | [Scopes and permissions](https://learn.microsoft.com/en-us/entra/identity-platform/permissions-consent-overview) | [OAuth 2.0 and OpenID Connect](https://learn.microsoft.com/en-us/entra/identity-platform/active-directory-v2-protocols)

- [ ] Rozumiem rolę Microsoft Identity platform i Entra ID w uwierzytelnianiu użytkowników i aplikacji.
- [ ] Umiem zarejestrować aplikację w Entra ID (Portal: App registrations):
  - [ ] Single-tenant vs multitenant
  - [ ] Redirect URIs, platformy (Web, SPA, mobile)
- [ ] Znam pojęcia:
  - [ ] Scopes (delegated permissions) i application permissions
  - [ ] OAuth 2.0 (authorization code, client credentials flow)
  - [ ] OpenID Connect (ID token, access token)
- [ ] Potrafię wyjaśnić różnicę między access token a ID token i kiedy którego używać.

### 1.2. Implementacja uwierzytelniania w aplikacji

**Źródła:** [MSAL overview](https://learn.microsoft.com/en-us/entra/msal/msal-overview) | [Acquire a token (MSAL)](https://learn.microsoft.com/en-us/entra/msal/acquire-token) | [ASP.NET Core with Entra ID](https://learn.microsoft.com/en-us/entra/identity-platform/quickstart-v2-aspnet-core-webapp)

- [ ] Znam biblioteki MSAL (Microsoft Authentication Library) dla różnych platform (.NET, JavaScript, Python itd.).
- [ ] Potrafię zaimplementować logowanie użytkownika (delegated) w aplikacji webowej z użyciem MSAL.
- [ ] Rozumiem flow: redirect do Entra ID → logowanie → callback z kodem → wymiana na token.
- [ ] Wiem, jak zabezpieczyć API (walidacja bearer token, sprawdzanie audience i issuer).

### 1.3. Shared Access Signatures (SAS) dla usług storage

**Źródła:** [Grant limited access with SAS](https://learn.microsoft.com/en-us/azure/storage/common/storage-sas-overview) | [Create a service SAS](https://learn.microsoft.com/en-us/rest/api/storageservices/create-service-sas) | [User delegation SAS for Blob](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-blob-user-delegation-sas-cli)

- [ ] Rozumiem typy SAS: service SAS, user delegation SAS, account SAS (na poziomie koncepcyjnym).
- [ ] Potrafię wygenerować SAS z określonymi uprawnieniami (read, write, delete, list) i czasem ważności.
- [ ] Znam różnicę między SAS a RBAC (SAS = ad hoc, RBAC = tożsamość, brak przekazywania klucza).
- [ ] Wiem, jak stosować SAS w kodzie (connection string + SAS lub URI z tokenem).

### 1.4. Microsoft Graph

**Źródła:** [Microsoft Graph overview](https://learn.microsoft.com/en-us/graph/overview) | [Get access on behalf of a user (delegated)](https://learn.microsoft.com/en-us/graph/auth-v2-user) | [Get access without a user (application)](https://learn.microsoft.com/en-us/graph/auth-v2-service)

- [ ] Rozumiem, czym jest Microsoft Graph (unified API dla danych Microsoft 365 i Azure).
- [ ] Znam uprawnienia delegowane (delegated) vs aplikacyjne (application) w kontekście Graph.
- [ ] Potrafię wywołać Microsoft Graph z aplikacji (np. uzyskać token z scope Graph, wykonać request do `/me` lub innego zasobu).
- [ ] Wiem, kiedy użyć delegated (w imieniu użytkownika) a kiedy application (daemon, backend bez użytkownika).

---

## 2. Secure Azure solutions (App Configuration, Key Vault, Managed Identity)

Dokumentacja i kursy do tego rozdziału:

- [Implement secure Azure solutions – learning path](https://learn.microsoft.com/en-us/training/paths/az-204-implement-secure-azure-solutions/)
- [Azure Key Vault – docs](https://learn.microsoft.com/en-us/azure/key-vault/)
- [Azure App Configuration – docs](https://learn.microsoft.com/en-us/azure/azure-app-configuration/)

### 2.1. Zabezpieczanie konfiguracji (App Configuration, Key Vault)

**Źródła:** [Azure App Configuration overview](https://learn.microsoft.com/en-us/azure/azure-app-configuration/overview) | [Key Vault overview](https://learn.microsoft.com/en-us/azure/key-vault/general/overview) | [Best practices for using App Configuration](https://learn.microsoft.com/en-us/azure/azure-app-configuration/howto-best-practices)

- [ ] Rozumiem rolę Azure App Configuration (centralna konfiguracja, feature flags, etykiety, odświeżanie).
- [ ] Rozumiem rolę Azure Key Vault (sekrety, klucze, certyfikaty – przechowywanie i zarządzanie).
- [ ] Potrafię skonfigurować odczyt ustawień z App Configuration w aplikacji (SDK, connection string lub managed identity).
- [ ] Wiem, kiedy użyć App Configuration vs Key Vault (konfiguracja vs wrażliwe dane).

### 2.2. Pisanie kodu korzystającego z Key Vault (klucze, sekrety, certyfikaty)

**Źródła:** [Quickstart: Key Vault with .NET](https://learn.microsoft.com/en-us/azure/key-vault/general/quick-create-net) | [Use Key Vault from App Service](https://learn.microsoft.com/en-us/azure/key-vault/general/tutorial-net-create-vault-azure-web-app) | [Key Vault references in App Service](https://learn.microsoft.com/en-us/azure/app-service/app-service-key-vault-references) | [Rotation](https://learn.microsoft.com/en-us/azure/key-vault/secrets/rotation)

- [ ] Umiem utworzyć Key Vault (Portal, CLI) i dodać sekret/klucz/certyfikat.
- [ ] Potrafię napisać kod odczytujący sekret z Key Vault przy użyciu SDK (np. SecretClient).
- [ ] Rozumiem użycie Managed Identity do dostępu do Key Vault (bez wpisywania client secret).
- [ ] Znam Key Vault references w App Service / Functions (np. `@Microsoft.KeyVault(SecretUri=...)`) – koncepcja i zalety.
- [ ] Rozumiem rotację sekretów (ręczna, automatyczna) i wpływ na aplikację (odświeżanie, wersje).

### 2.3. Managed Identities for Azure resources

**Źródła:** [What are Managed Identities?](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/overview) | [System-assigned and user-assigned](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/overview#managed-identity-types) | [Use managed identity with App Service](https://learn.microsoft.com/en-us/azure/app-service/overview-managed-identity)

- [ ] Rozumiem pojęcie Managed Identity (tożsamość zarządzana przez Azure, brak haseł w kodzie).
- [ ] Znam różnicę między:
  - [ ] System-assigned (powiązana z jednym zasobem, życie = życie zasobu)
  - [ ] User-assigned (niezależna, można przypisać do wielu zasobów)
- [ ] Umiem włączyć Managed Identity dla App Service / Function App / VM (Portal, CLI).
- [ ] Potrafię nadać rolę RBAC dla Managed Identity (np. Key Vault Secrets User, Storage Blob Data Contributor) na innym zasobie.
- [ ] Wiem, jak użyć Managed Identity w kodzie (DefaultAzureCredential, ChainedTokenCredential – gdy potrzeba fallback).
- [ ] Rozumiem zalety Managed Identity vs connection string / client secret (bezpieczeństwo, rotacja).

---

## 3. Podsumowanie nauki dla „Implement Azure security"

**Źródła:** [Study guide for Exam AZ-204](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-204) | [Implement user authentication and authorization](https://learn.microsoft.com/en-us/training/paths/az-204-implement-authentication-authorization/) | [Implement secure Azure solutions](https://learn.microsoft.com/en-us/training/paths/az-204-implement-secure-azure-solutions/)

Po ukończeniu tego zestawu zadań powinieneś/powinnaś:

- [ ] Umieć zarejestrować aplikację w Entra ID i zaimplementować logowanie (OAuth 2.0 / OpenID Connect, MSAL).
- [ ] Stosować SAS dla Storage z odpowiednimi uprawnieniami i wygaśnięciem.
- [ ] Wywoływać Microsoft Graph z uprawnieniami delegowanymi lub aplikacyjnymi.
- [ ] Używać Azure App Configuration i Key Vault do zabezpieczania konfiguracji i sekretów.
- [ ] Włączać Managed Identity, nadawać RBAC i pisać kod korzystający z DefaultAzureCredential (bez wpisywania kluczy).

Jeśli wszystkie powyższe pola są zaznaczone, obszar **Implement Azure security (15–20%)** z egzaminu AZ-204 masz solidnie opanowany i możesz przechodzić do kolejnych domen (monitoring, integracja).
