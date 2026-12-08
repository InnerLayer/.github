# InnerLayer

**Die Wissensschicht für Unternehmen.**

InnerLayer verbindet bestehende KI-Assistenten direkt mit dem eigenen Unternehmenswissen, lokal betrieben und ohne neues Werkzeug im Alltag.

## Was wir anbieten

- **Für Mitarbeitende:** Gezielte Antworten aus dem eigenen Unternehmenswissen mit direktem Quellenbeleg. Direkt in der vorhandenen KI (ChatGPT, Claude, Microsoft Copilot), ohne neues Chatfenster, ohne neues Sprachmodell und ohne Datenabfluss.
- **Für die Geschäftsführung:** Klare Analysen und Kennzahlen direkt aus den eigenen Dokumenten, Tabellen und Geschäftsdaten.

## Belegte Wirkung im Benchmark

Auf dem öffentlichen **EnterpriseRAG-Bench** (511.962 Dokumente aus 9 Unternehmensquellen, 500 Fragen) macht InnerLayer jedes geprüfte Sprachmodell deutlich treffsicherer und gleichzeitig günstiger. Im gepaarten Vergleich gegen dasselbe Modell ohne Suchindex (`grep` und Dateilesen) gewinnt jedes getestete System auf dem unabhängigen Testteil (282 Fragen) **+20,2 bis +32,2 Punkte**:

| Modell | Ohne Suchindex | Mit InnerLayer v3 | Gewinn auf Testteil (95-%-KI) |
|---|---:|---:|---:|
| Claude Fable 5.2 | 68,5 | **90,5** | **+20,2** (14,3 bis 26,1) |
| Claude Opus 5.5 | 64,7 | **89,7** | **+24,5** (18,6 bis 30,6) |
| Claude Sonnet 5.5 | 57,7 | **85,1** | **+24,6** (18,4 bis 30,7) |
| GPT-6.2 Sol | 57,7 | **83,2** | **+28,6** (22,6 bis 34,6) |
| Claude Haiku 5.5 | 49,6 | **80,5** | **+32,2** (25,6 bis 38,9) |

**Kleines Modell mit InnerLayer schlägt großes Modell ohne Suche:** Auf denselben 490 Fragen erreicht Claude Haiku 5.5 mit InnerLayer **80,7 Punkte** für rund 1 Cent je Frage, während Claude Fable 5.2 ohne Suchindex auf **69,9 Punkte** für 1,71 USD kommt (über **134-mal teurer**).

> **Hinweis zum Messstand (08.12.2026):** Die gezeigten EnterpriseRAG-Bench-Läufe sind intern gemessen (Richter: Claude Haiku 5.5 mit Nachprüfung jedes Nein durch Claude Opus 5.5). Die Veröffentlichung der offiziellen Auswertung durch Onyx auf dem HuggingFace-Leaderboard steht noch aus.

Alle Methodikdetails, Konfidenzintervalle, deutsche Retrieval-Benchmarks und Prüfskripte liegen öffentlich in [`InnerLayer/benchmarks`](https://github.com/InnerLayer/benchmarks).

## Kontakt

- Website: [innerlayer.de](https://innerlayer.de)
- Fragen zu Benchmarks: [Issues in `InnerLayer/benchmarks`](https://github.com/InnerLayer/benchmarks/issues)
