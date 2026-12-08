# InnerLayer

InnerLayer ist eine lokale Wissens- und Suchschicht für Unternehmen. Bestehende KI-Assistenten greifen darüber per Model Context Protocol (MCP) auf interne Dokumente zu, ohne dass ein eigenes Sprachmodell betrieben oder der gesamte Datenbestand in eine externe Cloud verschoben werden muss.

## Schwerpunkte

- **Hybride Suche ohne eigenes Sprachmodell:** Kombination aus semantischer Suche, Stichwortsuche (BM25) und exakter Code- und Belegnummern-Erkennung.
- **Lokaler Betrieb:** Indexierung und Suche laufen auf eigener Hardware beim Unternehmen.
- **Nachprüfbare Qualität:** Messprotokolle, statistische Auswertungen und Reproduktionsanleitungen liegen öffentlich vor.

## Öffentliche Repositories

| Repository | Inhalt |
|---|---|
| [`benchmarks`](https://github.com/innerlayer/benchmarks) | Messprotokoll, gepaarte Benchmark-Ergebnisse (EnterpriseRAG-Bench, deutsche MTEB-Retrieval-Datensätze), Auswertungsskripte und Reproduktionsanleitung |

## Benchmarks im Überblick

Auf dem öffentlichen **EnterpriseRAG-Bench** (511.962 Dokumente aus 9 Quellen, 500 Fragen) verbessert InnerLayer im gepaarten Vergleich jedes geprüfte Modell gegenüber demselben Agenten ohne Suchindex (`grep` und Dateilesen) um **+20,2 bis +32,2 Punkte** auf dem unabhängigen Testteil (282 Fragen, alle 95-%-Bootstrap-Intervalle klar über Null).

> **Transparenzhinweis (Stand 08.12.2026):** Die hier dokumentierten EnterpriseRAG-Bench-Läufe sind intern gemessen (Richter: Claude Haiku 5.5 mit Nachprüfung jedes Nein durch Claude Opus 5.5). Die Veröffentlichung der offiziellen Bewertung durch Onyx auf dem [HuggingFace-Leaderboard](https://huggingface.co/spaces/onyx-dot-app/EnterpriseRAG-Bench-Leaderboard) steht noch aus.

Alle Tabellen, Konfidenzintervalle, Grenzen der Messung und Skripte stehen im Repository [`innerlayer/benchmarks`](https://github.com/innerlayer/benchmarks).

## Kontakt

- Website: [innerlayer.de](https://innerlayer.de)
- Fragen zu Benchmarks und Reproduzierbarkeit: über ein Issue in [`innerlayer/benchmarks`](https://github.com/innerlayer/benchmarks/issues)
