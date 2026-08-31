# PROCESS — jak badamy projekt z GitHub Explore

Każdy ciekawy projekt powinien przejść tę samą procedurę. Celem jest uniknięcie dwóch błędów: instalowania modnego narzędzia bez potrzeby oraz odrzucania dobrego rozwiązania po pobieżnym spojrzeniu.

## 1. Identyfikacja

Zapisujemy:

- nazwa repozytorium,
- link,
- właściciel/organizacja,
- licencja,
- język/stack,
- data ostatniej aktywności,
- główny problem, który projekt rozwiązuje.

## 2. Dopasowanie do 7DEJV

Odpowiadamy:

- jaki nasz istniejący problem rozwiązuje,
- którego elementu obecnej architektury dotyczy,
- czy zastępuje istniejące narzędzie czy je rozszerza,
- czy cały projekt jest potrzebny, czy tylko jego wzorzec/fragment.

## 3. Integracja

Sprawdzamy:

- REST API,
- webhooki,
- MCP,
- CLI,
- Docker,
- PostgreSQL,
- możliwość pracy lokalnej,
- eksport/import konfiguracji,
- GitOps,
- możliwość użycia przez ChatGPT/Codex/n8n.

## 4. Bezpieczeństwo

Sprawdzamy:

- model uwierzytelniania,
- przechowywanie sekretów,
- zakresy uprawnień,
- możliwość read-only,
- audit log,
- RBAC,
- dostęp sieciowy,
- czy projekt wysyła dane do zewnętrznej chmury.

## 5. Dojrzałość

Nie oceniamy tylko po stars.

Sprawdzamy:

- ostatnie commity,
- tempo release'ów,
- liczbę aktywnych maintainerów,
- issue tracker,
- dokumentację,
- testy/CI,
- migracje danych,
- stabilność API,
- licencję,
- zależności.

## 6. Koszt utrzymania

Oceniamy:

- RAM/CPU/dysk,
- liczbę kontenerów,
- backup,
- aktualizacje,
- ryzyko porzucenia,
- trudność debugowania,
- zależność od jednego maintenera.

## 7. Test laboratoryjny

Jeżeli projekt przejdzie analizę:

1. nie wdrażamy go od razu produkcyjnie,
2. uruchamiamy w izolowanym środowisku,
3. używamy danych testowych,
4. sprawdzamy jeden konkretny use-case,
5. mierzymy czas, błędy i zużycie zasobów,
6. dokumentujemy wynik.

## 8. Pilot

Dopiero po LAB można przejść do pilota z prawdziwym systemem.

Pilot powinien mieć:

- ograniczony scope,
- read-only jeśli to możliwe,
- backup/rollback,
- audit log,
- kryteria sukcesu,
- kryteria natychmiastowego wycofania.

## 9. Decyzja

Po badaniu nadajemy:

- `ADOPT` — wykorzystujemy,
- `PILOT` — test na realnym procesie,
- `LAB` — pozostaje w laboratorium,
- `HOLD` — wrócić później,
- `REJECT` — nie warto.

Do decyzji dopisujemy **dlaczego**.

## Szablon pojedynczego wpisu

```md
# Nazwa projektu

Repo: owner/repo
Status: RESEARCH
Ocena dla 7DEJV: 8.5/10

## Co robi
...

## Problem u nas
...

## Możliwe zastosowanie
...

## Co możemy wykorzystać
- cały projekt / biblioteka / wzorzec / kod / UI

## Integracje
- API:
- MCP:
- Docker:
- DB:
- n8n:

## Bezpieczeństwo
...

## Ryzyka
...

## Koszt wdrożenia
...

## Test, który warto wykonać
...

## Decyzja
...
```

## Ważna zasada dla agentów

Agent badający repo nie może oznaczyć projektu jako `ADOPT` wyłącznie na podstawie README. Wymagana jest przynajmniej analiza dokumentacji, kodu/struktury repo, licencji, aktywności oraz realnego use-case 7DEJV.
