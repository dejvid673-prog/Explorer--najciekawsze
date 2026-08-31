# Explorer — najciekawsze

Repozytorium jest radarem technologicznym 7DEJV.

Nie służy do zbierania przypadkowych linków z GitHub Explore. Każdy wpis ma odpowiadać na pytanie: **czy i jak możemy wykorzystać ten projekt, wzorzec albo technologię w naszym systemie?**

## Główne obszary

- e-commerce / PrestaShop / marketplace
- n8n i workflow automation
- lokalne AI / Ollama / self-hosted AI
- ChatGPT / Codex / agenci / Agent Skills
- MCP i warstwa narzędzi
- bazy danych / Supabase / PostgreSQL
- synchronizacja produktów, stanów i zamówień
- logistyka / wysyłki / drukowanie
- monitoring / logi / observability
- bezpieczeństwo / secrets / credential broker
- dashboard / Command Center
- dokumentacja / diagramy / architecture-as-code
- GitHub / CI / testy / GitOps
- SEO i automatyzacja sprzedaży

## Statusy

Każdy temat może mieć jeden z poniższych statusów:

| Status | Znaczenie |
|---|---|
| `DISCOVERED` | znalezione, jeszcze niezweryfikowane |
| `RESEARCH` | trwa analiza dokumentacji i repo |
| `CANDIDATE` | wygląda sensownie dla 7DEJV |
| `LAB` | warto uruchomić w izolowanym środowisku |
| `PILOT` | ograniczony test na naszym realnym przypadku |
| `ADOPT` | rekomendowane do systemu |
| `HOLD` | ciekawe, ale nie teraz |
| `REJECT` | nie wnosi wystarczającej wartości / zbyt duże ryzyko |

## Zasada oceny

Nie oceniamy projektu tylko po liczbie gwiazdek. Sprawdzamy:

1. jaki problem rozwiązuje,
2. czy ten problem rzeczywiście mamy,
3. czy zastępuje coś, co już posiadamy,
4. czy integruje się z naszym stosem,
5. czy można go self-hostować,
6. czy ma API/MCP/CLI,
7. czy daje się automatyzować,
8. jak wygląda bezpieczeństwo,
9. jak duży jest koszt utrzymania,
10. czy lepiej wykorzystać cały projekt, czy tylko jego wzorce.

## Najważniejsze pliki

- [`TOP50.md`](TOP50.md) — 50 kierunków, które potencjalnie pasują do naszego systemu.
- [`PROCESS.md`](PROCESS.md) — procedura badania nowego projektu.

## Docelowy efekt

To repo powinno odpowiadać na trzy pytania:

> **Co nowego warto obserwować?**

> **Co warto przetestować u nas?**

> **Czego możemy użyć zamiast pisać wszystko od zera?**

## Zasada bezpieczeństwa

Do repo nie zapisujemy kluczy API, tokenów, haseł ani innych sekretów. Można zapisywać nazwy zmiennych środowiskowych, referencje do credential store oraz przykładowe wartości.
