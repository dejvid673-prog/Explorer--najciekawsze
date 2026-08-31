# TOP 50 — radar technologiczny 7DEJV

To jest lista **kierunków i projektów do dalszego badania**, a nie lista rzeczy zatwierdzonych do instalacji.

Ocena 10/10 oznacza wysoki potencjał dla naszego systemu. Status początkowy `DISCOVERED` oznacza, że przed wdrożeniem należy zweryfikować dokumentację, aktywność projektu, licencję, bezpieczeństwo i realną kompatybilność.

| # | Temat / projekt | Ocena | Potencjalne zastosowanie u nas | Status |
|---:|---|:---:|---|---|
| 1 | Agent Skills | 10 | Modułowe kompetencje dla Codex/agentów: PrestaShop, DPD, ERLI, audyty | CANDIDATE |
| 2 | Własne repo skills | 10 | Jedno źródło kompetencji agentów 7DEJV | CANDIDATE |
| 3 | Generator / Skill Forge | 9.5 | Tworzenie nowych skills po analizie brakującej kompetencji | DISCOVERED |
| 4 | Walidacja skills | 9.5 | Kontrola jakości instrukcji zanim agent ich użyje | DISCOVERED |
| 5 | AGENTS.md jako kontrakt | 10 | Stałe reguły pracy agentów w każdym repo | CANDIDATE |
| 6 | PRD → implementacja → review | 9.5 | Rozdzielenie projektowania, wykonania i audytu | CANDIDATE |
| 7 | Archify | 9.5 | Mapy architektury, workflow, sequence i data flow | CANDIDATE |
| 8 | Architecture-as-code | 9 | Diagramy generowane ze źródeł zamiast ręcznego Miro | DISCOVERED |
| 9 | Architecture Delta | 9 | Pokazywanie zmian architektury przed/po wdrożeniu | DISCOVERED |
| 10 | Multi-agent acceptance | 9 | Kryteria odbioru pracy między agentami | DISCOVERED |
| 11 | MCP jako magistrala narzędzi | 10 | Standardowy interfejs między AI a naszymi usługami | CANDIDATE |
| 12 | MCP do workflow / n8n | 10 | Agent uruchamia i sprawdza workflow bez ręcznego klikania | CANDIDATE |
| 13 | Browser MCP | 8.5 | Obsługa paneli bez API jako fallback | DISCOVERED |
| 14 | Database MCP | 9 | Bezpieczne narzędzia do PostgreSQL/Supabase | DISCOVERED |
| 15 | Commerce MCP | 10 | Narzędzia typu get_orders, audit_shipment, update_product | CANDIDATE |
| 16 | Credential Broker | 10 | Agent używa nazwy credentiala, ale nie zna sekretu | CANDIDATE |
| 17 | Tool Registry | 9.5 | Centralny katalog wszystkich dostępnych integracji | CANDIDATE |
| 18 | Capability Discovery | 9 | Agent sprawdza, co faktycznie jest dostępne przed zadaniem | CANDIDATE |
| 19 | Least-privilege tools | 10 | Osobne READ/WRITE i ograniczone operacje | CANDIDATE |
| 20 | Tool Audit Log | 10 | Historia każdej akcji wykonanej przez AI | CANDIDATE |
| 21 | n8n | 10 | Główny orchestrator automatyzacji i integracji | CANDIDATE |
| 22 | m9m | 8.5 | Alternatywny lekki silnik workflow/MCP do laboratoryjnego porównania z n8n | RESEARCH |
| 23 | z8run | 7.5 | Alternatywny workflow engine / inspiracja architektoniczna | DISCOVERED |
| 24 | Flowra | 7 | Proste workflow jako kod/YAML | DISCOVERED |
| 25 | Workflow GitOps | 9.5 | Wersjonowanie eksportów workflow w GitHub | CANDIDATE |
| 26 | Workflow testing | 10 | Testy automatyzacji przed produkcją | CANDIDATE |
| 27 | Idempotency | 10 | Brak duplikowania przesyłek, ofert i operacji po retry | CANDIDATE |
| 28 | Event-driven architecture | 9 | order.created, product.changed, shipment.updated | CANDIDATE |
| 29 | Job Queue | 9.5 | Kolejkowanie, retry, throttling i stan zadań | CANDIDATE |
| 30 | Dead-letter queue | 9 | Osobna kolejka operacji wymagających naprawy | CANDIDATE |
| 31 | Wspólny Commerce Model | 10 | ORDER / PRODUCT / OFFER / STOCK / SHIPMENT / CHANNEL | CANDIDATE |
| 32 | Supabase/PostgreSQL Hub | 10 | Centralna baza operacyjna i produktowa | CANDIDATE |
| 33 | PIM | 10 | Jedno źródło prawdy dla danych produktów | CANDIDATE |
| 34 | Inventory Ledger | 9.5 | Magazyn jako historia ruchów zamiast samego stanu liczbowego | DISCOVERED |
| 35 | Multi-store Registry | 10 | Wiele sklepów i środowisk pod symbolicznymi nazwami | CANDIDATE |
| 36 | E-commerce Admin Dashboard | 9.5 | Wspólny panel operacyjny zamiast wielu paneli dostawców | CANDIDATE |
| 37 | API-first inventory | 8.5 | Magazyn i stany jako usługa dostępna przez API | DISCOVERED |
| 38 | Action Center | 10 | Jeden ekran rzeczy wymagających działania człowieka | CANDIDATE |
| 39 | Sync Reconciliation | 10 | Wykrywanie różnic między PS, ERLI, Allegro, magazynem | CANDIDATE |
| 40 | Data Provenance | 9.5 | Informacja skąd pochodzi każda wartość i kto ją zmienił | DISCOVERED |
| 41 | Uptime Kuma | 9.5 | Monitoring dostępności usług i endpointów | CANDIDATE |
| 42 | Beszel-style monitoring | 9 | Lekki monitoring hosta i Dockera | DISCOVERED |
| 43 | Dock Sight / container dashboards | 8 | Kontenery, logi, sieci i wolumeny w jednym miejscu | DISCOVERED |
| 44 | Docker Dash / infra dashboards | 8.5 | Monitoring, audit, RBAC, bezpieczeństwo infrastruktury | DISCOVERED |
| 45 | Single Pane of Glass | 9 | Jeden ekran statusu całego homelabu/firmy | CANDIDATE |
| 46 | Centralized Logs | 10 | Szukanie problemu w jednym miejscu | CANDIDATE |
| 47 | Incident Timeline | 9 | Powiązanie błędów API, restartów i awarii workflow w czasie | DISCOVERED |
| 48 | Secrets outside Git | 10 | .env / Docker Secrets / Vault / credential references | ADOPT |
| 49 | Automated Documentation Sync | 9.5 | Kod i workflow aktualizują SYSTEM_MAP/README/CHANGELOG | CANDIDATE |
| 50 | System Self-Audit / Control Plane | 10 | Automatyczna odpowiedź: co działa, co jest zepsute, co wymaga decyzji | CANDIDATE |

## Pierwsza kolejność badań

### P0 — architektura bazowa

1. Agent Skills
2. MCP / Commerce MCP
3. Credential Broker
4. Tool Registry + Capability Discovery
5. Common Commerce Model
6. PostgreSQL/Supabase Hub
7. n8n + workflow testing + GitOps
8. Action Center
9. Centralized Logs
10. Archify

### P1 — operacyjna niezawodność

- Job Queue
- Dead-letter queue
- idempotency
- reconciliation
- audit log
- inventory ledger
- event-driven architecture

### P2 — laboratorium / inspiracje

- m9m
- z8run
- Flowra
- Browser MCP
- alternatywne dashboardy infrastruktury

## Zasada

Najpierw badamy **czy potrzebujemy rozwiązania**, dopiero potem wybieramy projekt.

Nie instalujemy narzędzia tylko dlatego, że wygląda ciekawie na GitHub Explore.
