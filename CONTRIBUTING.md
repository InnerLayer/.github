# Beiträge zu InnerLayer

Diese Anleitung gilt als Standard für InnerLayer-Repositories. Repo-spezifische Vorgaben und Vorlagen haben Vorrang.

## Aufgabe und Fehlerbericht

Halte im Issue das Ziel, den Umfang und überprüfbare Akzeptanzkriterien fest. Benenne vor Beginn der Arbeit eine verantwortliche Person und weise ihr das Issue zu. Ein Fehlerbericht enthält die Schritte zum Nachvollziehen, das beobachtete und das erwartete Verhalten sowie die betroffene Version oder Umgebung, soweit bekannt. Sind GitHub Issues im Repository deaktiviert, nutze das vorgesehene bestehende Ticketsystem.

## Branch und Commits

Erstelle den Arbeitsbranch vom aktuellen Zielbranch. Nutze bei einem nummerierten Issue das Muster `typ/issue-nummer-kurzbeschreibung`, etwa `fix/123-export-dateinamen` oder `docs/124-installation`.

Halte jeden Commit auf eine zusammengehörige Änderung begrenzt. Die relevanten Prüfungen sollen für jeden Commit bestehen. Formuliere den Titel im Imperativ und benenne den betroffenen Bereich, etwa `fix(export): Korrigiere Dateinamen beim Download` oder `docs(installation): Ergänze die Voraussetzungen`. Erkläre im Commit-Text den Grund, wenn er aus dem Diff schwer erkennbar ist.

Reiche den Branch als Pull Request ein. Nutze einen Draft, solange der Beitrag noch nicht zur Prüfung bereit ist. Baut ein PR auf einem offenen PR auf, wähle dessen Branch als Basis und dokumentiere die Abhängigkeit. Merge zuerst den Basis-PR. Stelle danach den abhängigen PR auf den aktuellen Zielbranch um, kontrolliere den Diff und führe die Prüfungen erneut aus.

## Pull Request und Issue

Beschreibe im Pull Request die Änderung, die betroffenen Akzeptanzkriterien und die Nachweise. Verwende `Closes #123`, wenn der PR in den Standardbranch geht und den Vorgang im selben Repository vollständig erledigt. Bei Teilbeiträgen, Abhängigkeiten und PRs mit anderer Basis verwende `Refs #123`.

Für Aufgaben in anderen Repositories nutze `Refs InnerLayer/<repo>#123`, falls alle Leser des PRs den Verweis sehen dürfen. Lass in öffentlichen PRs und Issues Links und Kennungen privater Tickets weg. Halte die Verbindung im privaten Tracker fest. Schließe eine repoübergreifende Aufgabe erst, wenn alle Beiträge zusammen die Akzeptanzkriterien erfüllen.

## Review und Prüfungen

Bitte eine andere Person um Review. Sie prüft den Diff, die Akzeptanzkriterien und die Prüfnachweise. Behandle offene Befunde vor dem Merge. Wenn eine spätere Änderung das Review betrifft, bitte um erneute Prüfung.

Führe die vorgesehenen Tests und CI-Prüfungen aus. Halte im Pull Request fest, welche Prüfung für welchen Commit lief und wie sie endete. Fehlt ein Check, läuft er noch oder kann er nicht ausgeführt werden, bleibt er offen.

Das Team kann vor dem Merge ausdrücklich einer begrenzten Ausnahme zustimmen, etwa einer lokalen Ersatzprüfung bei fehlender CI. Halte die Zustimmung, die betroffene Prüfung, den Grund, den Ersatznachweis, das verbleibende Risiko und eine verantwortliche Person im PR fest. Die Ausnahme gilt nur für den dokumentierten Fall und ersetzt keine verbindliche Branch-Regel.

## Merge und Nacharbeit

Wenn Review und Prüfungen abgeschlossen sind, führe den PR per Squash Merge zusammen, sofern das Repository diese Methode vorsieht. Der Titel des Squash-Commits soll die Änderung beschreiben. Lösche den zusammengeführten Arbeitsbranch, sobald kein anderer PR mehr darauf aufbaut.

Bei einem länger inaktiven PR entscheidet das Team, ob jemand ihn übernimmt, ob er auf neue Arbeit wartet oder ob er geschlossen wird. Halte den Beschluss im PR fest und verlinke bei Bedarf das Issue mit der verbleibenden Arbeit.

## Sicherheit und Datenschutz

Verwende in Issues, Pull Requests, Screenshots und Logs nur Daten, die für die jeweiligen Leser freigegeben sind. Entferne Zugangsdaten, personenbezogene Daten und vertrauliche Kundeninformationen. Melde vermutete Sicherheitslücken über den im Repository dafür vorgesehenen privaten Kanal. Falls kein Kanal angegeben ist, frage die Maintainer privat nach dem Meldeweg.

## Organisationsweite Codevorgabe für Agenten

Für neuen und geänderten Code verwenden alle Agenten nach Möglichkeit Englisch, auch für Bezeichner und interne Meldungen. Sie schreiben keine Codekommentare, Docstrings oder Print-Anweisungen wie `print` oder `console.log`. Erforderliche Syntax, externe Schnittstellen und lokalisierte Texte bleiben erhalten. Wer Aufgaben delegiert, gibt die Regel an alle beteiligten Agenten weiter.

Beim Anlegen eines Repos und bei Regeländerungen übernimmt die verantwortliche Person die Abschnitte „InnerLayer coding standard“ und „InnerLayer project workflow“ aus [AGENTS.md](AGENTS.md) in `AGENTS.md`, `CLAUDE.md`, `GEMINI.md` und `.github/copilot-instructions.md`. Für weitere Agenten hinterlegt sie dieselben beiden Abschnitte in deren Startanweisungen. Im Review prüfen wir die Übereinstimmung und den geänderten Code.
