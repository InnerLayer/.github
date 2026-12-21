# InnerLayer

**[InnerLayer | Team & Entwicklung](https://github.com/orgs/InnerLayer/projects/2)**

**Die Wissensschicht für Unternehmen.**

- **Für Mitarbeitende:** Gezielte Antworten aus dem eigenen Unternehmenswissen mit Quellenbeleg. Direkt in ChatGPT, Claude oder Microsoft Copilot, ohne neues Chatfenster, ohne neues Sprachmodell und ohne Datenabfluss.
- **Für die Geschäftsführung:** Klare Analysen und Kennzahlen direkt aus den eigenen Dokumenten, Tabellen und Geschäftsdaten.

## Belegte Wirkung auf EnterpriseRAG-Bench

Auf dem öffentlichen **EnterpriseRAG-Bench** (511.962 Dokumente aus 9 Unternehmensquellen, 500 Fragen) vergleichen wir jedes Sprachmodell gepaart **ohne Suchindex** gegen **mit InnerLayer v3**:

- **+20,2 bis +32,2 Punkte** bessere Antworten auf dem Testteil (bis **90,5 / 100 Punkte**).
- **42 bis 67 % weniger Tool-Aufrufe** (z. B. Claude Sonnet: 3 statt 9 Aufrufe).
- **Bis zu 2,7-mal schnellere Antworten** (z. B. Claude Opus: 20 s statt 54 s; Haiku: 16 s statt 32 s).
- **70 bis 83 % weniger Tokens:** Claude Haiku 5.5 mit InnerLayer (80,7 Punkte, ~1 Cent/Frage) schlägt Claude Fable 5.2 ohne Suche (69,9 Punkte, 1,71 USD/Frage) bei **über 134-mal geringeren Token-Kosten**.

| Modell | Ohne Suche | Mit InnerLayer v3 | Test-Gewinn | Tool-Aufrufe | Antwortzeit |
|---|---:|---:|---:|---:|---:|
| Claude Fable 5.2 | 68,5 | **90,5** | +20,2 | 9,5 -> **5,5** | 26,2 s -> **24,1 s** |
| Claude Opus 5.5 | 64,7 | **89,7** | +24,5 | 10,0 -> **4,0** | 54,1 s -> **20,0 s** |
| Claude Sonnet 5.5 | 57,7 | **85,1** | +24,6 | 9,0 -> **3,0** | 26,1 s -> **18,1 s** |
| GPT-6.2 Sol | 57,7 | **83,2** | +28,6 | 23,0 -> **8,0** | 80,1 s -> **30,1 s** |
| Claude Haiku 5.5 | 49,6 | **80,5** | +32,2 | 14,0 -> **6,5** | 32,1 s -> **16,1 s** |

> **Messstand (08.12.2026):** Intern gemessen (Richter: Claude Haiku 5.5 + Claude Opus 5.5). Die offizielle Veröffentlichung durch Onyx auf dem HuggingFace-Leaderboard steht noch aus.

Alle Tabellen, Konfidenzintervalle und Prüfskripte: **[`InnerLayer/benchmarks`](https://github.com/InnerLayer/benchmarks)** | Website: **[innerlayer.de](https://innerlayer.de)**
