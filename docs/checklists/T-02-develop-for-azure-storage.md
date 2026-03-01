## AZ-204 – lista kontrolna nauki: Develop for Azure storage (15–20%)

Na podstawie oficjalnego study guide ([Study guide for Exam AZ-204](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-204)) oraz powiązanych ścieżek szkoleniowych na Microsoft Learn przygotowano szczegółową listę kontrolną do śledzenia postępów w nauce dla obszaru **Develop for Azure storage (15–20%)**.

Zaznaczaj pola `[x]` po przerobieniu danego punktu.

---

## 1. Rozwiązania z użyciem Azure Cosmos DB

Dokumentacja i kursy do tego rozdziału:

- [Develop solutions that use Azure Cosmos DB – learning path](https://learn.microsoft.com/en-us/training/paths/az-204-develop-solutions-that-use-azure-cosmos-db/)
- [Azure Cosmos DB – docs](https://learn.microsoft.com/en-us/azure/cosmos-db/)
- [Azure Cosmos DB for NoSQL – quickstart](https://learn.microsoft.com/en-us/azure/cosmos-db/nosql/quickstart-dotnet)

### 1.1. Operacje na kontenerach i elementach przy użyciu SDK

**Źródła:** [Azure Cosmos DB .NET SDK v3](https://learn.microsoft.com/en-us/azure/cosmos-db/nosql/sdk-dotnet-v3) | [Create and manage containers](https://learn.microsoft.com/en-us/azure/cosmos-db/nosql/how-to-create-container) | [Create and manage items](https://learn.microsoft.com/en-us/azure/cosmos-db/nosql/how-to-create-item) | [Query items](https://learn.microsoft.com/en-us/azure/cosmos-db/nosql/how-to-query-items) | [Pagination in Azure Cosmos DB](https://learn.microsoft.com/en-us/azure/cosmos-db/nosql/sql-query-pagination)

- [ ] Potrafię wykonać operacje CRUD na kontenerach (create, read, replace, delete) przy użyciu SDK.
- [ ] Potrafię wykonać operacje CRUD na elementach (items) w kontenerze.
- [ ] Umiem pisać zapytania (queries) w Cosmos DB:
  - [ ] Zapytania SQL (np. `SELECT * FROM c WHERE c.id = @id`)
  - [ ] LINQ (w .NET SDK) – gdy dotyczy
- [ ] Rozumiem paginację wyników (continuation token, `HasMoreResults`, `ReadNextAsync`).
- [ ] Znam różnicę między operacjami punktowymi (point read) a zapytaniami (query) pod kątem zużycia RU/s.

### 1.2. Poziomy spójności (consistency levels)

**Źródła:** [Consistency levels in Azure Cosmos DB](https://learn.microsoft.com/en-us/azure/cosmos-db/consistency-levels) | [Choose the right consistency level](https://learn.microsoft.com/en-us/azure/cosmos-db/consistency-levels#configure-the-default-consistency-level) | [Consistency, availability, and performance tradeoffs](https://learn.microsoft.com/en-us/azure/cosmos-db/consistency-levels-tradeoffs)

- [ ] Znam poziomy spójności:
  - [ ] Strong, Bounded staleness, Session, Consistent prefix, Eventual
- [ ] Rozumiem kompromis między spójnością a dostępnością i opóźnieniem.
- [ ] Potrafię skonfigurować domyślny poziom spójności na koncie Cosmos DB (Portal, SDK).
- [ ] Wiem, kiedy użyć poziomu „Session” vs „Eventual” w typowych scenariuszach (np. koszyk vs liczniki).

### 1.3. Change feed

**Źródła:** [Change feed in Azure Cosmos DB](https://learn.microsoft.com/en-us/azure/cosmos-db/nosql/change-feed) | [Process change feed with Azure Functions](https://learn.microsoft.com/en-us/azure/cosmos-db/nosql/change-feed-functions) | [Change feed processor](https://learn.microsoft.com/en-us/azure/cosmos-db/nosql/change-feed-processor)

- [ ] Rozumiem, czym jest change feed (reakcja na wstawienia i aktualizacje w kontenerze).
- [ ] Potrafię zaimplementować przetwarzanie change feed:
  - [ ] Z użyciem Azure Functions (Cosmos DB trigger)
  - [ ] Z użyciem Change Feed Processor (SDK) – na poziomie koncepcyjnym
- [ ] Wiem, do czego służy change feed (replikacja, ETL, powiadomienia, materialized views).

### 1.4. Partycjonowanie, throughput (RU/s), modele danych

**Źródła:** [Partitioning in Azure Cosmos DB](https://learn.microsoft.com/en-us/azure/cosmos-db/nosql/partitioning-overview) | [Choose a partition key](https://learn.microsoft.com/en-us/azure/cosmos-db/nosql/partitioning-design) | [Request units (RU/s) and throughput](https://learn.microsoft.com/en-us/azure/cosmos-db/request-units) | [Provision throughput on container and database](https://learn.microsoft.com/en-us/azure/cosmos-db/set-throughput)

- [ ] Rozumiem koncepcję partition key i dlaczego wybór klucza partycji ma wpływ na wydajność.
- [ ] Potrafię zaprojektować partition key (unikanie hot partitions, równomierne rozłożenie).
- [ ] Znam pojęcie RU/s (request units) i potrafię:
  - [ ] Ustawić throughput na kontenerze lub bazie (manual, autoscale)
  - [ ] Szacować zużycie RU dla operacji (point read vs query)
- [ ] Rozumiem modele danych (NoSQL/document, klucz–wartość, graf) w kontekście Cosmos DB API (NoSQL, MongoDB, itd.).

---

## 2. Rozwiązania z użyciem Azure Blob Storage

Dokumentacja i kursy do tego rozdziału:

- [Develop solutions that use Blob storage – learning path](https://learn.microsoft.com/en-us/training/paths/develop-solutions-that-use-blob-storage/)
- [Azure Blob Storage – docs](https://learn.microsoft.com/en-us/azure/storage/blobs/)
- [Quickstart: Blobs with .NET](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-quickstart-blobs-dotnet)

### 2.1. Właściwości i metadane blobów

**Źródła:** [Set and retrieve properties and metadata for blob resources](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-blob-properties-metadata) | [BlobServiceClient, ContainerClient, BlobClient](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-quickstart-blobs-dotnet#get-the-connection-string)

- [ ] Potrafię ustawiać i odczytywać właściwości blobów (properties), np. Content-Type, Cache-Control.
- [ ] Potrafię ustawiać i odczytywać metadane blobów (metadata – pary klucz–wartość).
- [ ] Rozumiem różnicę między właściwościami systemowymi a metadanymi zdefiniowanymi przez użytkownika.

### 2.2. Operacje na danych (upload, download, list, copy, delete, snapshoty, wersjonowanie)

**Źródła:** [Upload, download, and list blobs with .NET](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-quickstart-blobs-dotnet) | [Copy blobs with .NET](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-blob-copy) | [Blob versioning](https://learn.microsoft.com/en-us/azure/storage/blobs/versioning-enable) | [Create and manage blob snapshots](https://learn.microsoft.com/en-us/azure/storage/blobs/snapshots-overview)

- [ ] Umiem wykonać operacje przy użyciu odpowiedniego SDK:
  - [ ] Upload (UploadAsync, stream, block blobs)
  - [ ] Download (DownloadToAsync, OpenReadAsync)
  - [ ] List (GetBlobsAsync, prefix, flat vs hierarchical)
  - [ ] Copy (np. StartCopyFromUriAsync)
  - [ ] Delete (DeleteBlobAsync, wersje, snapshots)
- [ ] Rozumiem snapshoty blobów (create snapshot, restore, różnice względem wersjonowania).
- [ ] Znam wersjonowanie blobów (enable versioning, wersje nieusuwane przy nadpisaniu, odzyskiwanie).

### 2.3. Zasady przechowywania i data lifecycle management

**Źródła:** [Manage the Azure Blob Storage lifecycle](https://learn.microsoft.com/en-us/azure/storage/blobs/lifecycle-management-overview) | [Access tiers – Hot, Cool, Archive](https://learn.microsoft.com/en-us/azure/storage/blobs/access-tiers-overview) | [Immutable storage for blob storage](https://learn.microsoft.com/en-us/azure/storage/blobs/immutable-storage-overview)

- [ ] Rozumiem warstwy dostępu (access tiers): Hot, Cool, Archive i kiedy ich używać.
- [ ] Potrafię skonfigurować reguły lifecycle management (np. przenoszenie do Cool/Archive po X dniach, usuwanie).
- [ ] Znam koncepcję immutable storage (time-based retention, legal hold) – na poziomie egzaminowym.
- [ ] Wiem, jak ustawić tier na koncie lub na pojedynczym blobie (Portal, SDK).

### 2.4. Bezpieczeństwo dostępu (public/private, SAS, RBAC, private endpoints)

**Źródła:** [Authorize access to blobs](https://learn.microsoft.com/en-us/azure/storage/blobs/authorize-data-access) | [Create a user delegation SAS](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-blob-user-delegation-sas-cli) | [Use Azure AD to authorize access to blobs](https://learn.microsoft.com/en-us/azure/storage/blobs/authorize-access-azure-active-directory) | [Private endpoints for Azure Storage](https://learn.microsoft.com/en-us/azure/storage/common/storage-private-endpoints)

- [ ] Rozumiem opcje autoryzacji:
  - [ ] Klucze konta (connection string) – aplikacje z pełnym zaufaniem
  - [ ] SAS (Shared Access Signature) – service SAS, user delegation SAS, czas ważności, uprawnienia
  - [ ] Azure AD / RBAC (np. Storage Blob Data Contributor) – zalecane dla aplikacji
- [ ] Potrafię utworzyć SAS (Portal, CLI, SDK) z określonymi uprawnieniami i wygaśnięciem.
- [ ] Znam różnicę między kontenerem publicznym a prywatnym (anonymous read).
- [ ] Rozumiem koncepcję private endpoint dla Storage (sieć, brak ekspozycji na internet).

---

## 3. Podsumowanie nauki dla „Develop for Azure storage"

**Źródła:** [Study guide for Exam AZ-204](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-204) | [Develop solutions that use Azure Cosmos DB](https://learn.microsoft.com/en-us/training/paths/az-204-develop-solutions-that-use-azure-cosmos-db/) | [Develop solutions that use Blob storage](https://learn.microsoft.com/en-us/training/paths/develop-solutions-that-use-blob-storage/)

Po ukończeniu tego zestawu zadań powinieneś/powinnaś:

- [ ] Umieć wykonywać operacje na Cosmos DB (CRUD, zapytania, paginacja) i rozumieć poziomy spójności oraz change feed.
- [ ] Zaprojektować partycję i throughput (RU/s) w Cosmos DB.
- [ ] Wykonywać operacje na Blob Storage (upload, download, list, copy, delete, snapshoty, wersjonowanie).
- [ ] Konfigurować lifecycle management i warstwy dostępu dla blobów.
- [ ] Stosować odpowiedni model autoryzacji (SAS, RBAC, private endpoint) w zależności od scenariusza.

Jeśli wszystkie powyższe pola są zaznaczone, obszar **Develop for Azure storage (15–20%)** z egzaminu AZ-204 masz solidnie opanowany i możesz przechodzić do kolejnych domen (security, monitoring, integracja).
