# Offene Entscheidungen vor der Backend-Implementierung

Stand: 2026-11-18. Grundlage sind die [Backend-PoC-Spezifikation 0.2](backend-poc-spezifikation-0.2-entwurf.md), das [SPIKE-000-Arbeitspaket](SPIKE-000-arbeitspaket.md) und die ausdrücklich bestätigten Projektvorgaben. Die Entwürfe sind Arbeitsmaterial, keine Freigabe ihrer einzelnen technischen Vorschläge.

## Bereits entschieden

- Zwei getrennte PoCs vergleichen Java/Spring Boot und TypeScript/NestJS; die endgültige Backend-Technologie bleibt offen.
- PostgreSQL ist die gemeinsame Testdatenbank **nur für den lokalen PoC**. Die Produktdatenbank bleibt offen.
- Der lokale PoC simuliert `user-a` und `user-b` über `X-PoC-User`. Dieser Header ist **keine produktive Authentifizierung** und darf nicht als solche übernommen werden.

## Vor Implementierungsbeginn zu klären und freizugeben

| Thema | Offene Entscheidung |
| --- | --- |
| Vertragsumfang | Endpunkte, JSON-Schemas, Pflichtfelder, Statuscodes und Fehlercodes für beide Varianten verbindlich festlegen; insbesondere einen möglichen `GET /trips`-Endpunkt entscheiden. |
| Randfälle | Umgang mit unbekannten JSON-Feldern, syntaktisch fehlerhaftem JSON, ungültigen Headerwerten und gleichzeitigem Schreiben bzw. Stopp-Positionen festlegen. |
| Datenbank | Gemeinsame PostgreSQL-Hauptversion und Image, logisches Schema, Initialisierung, Migrationen, Test-Reset und Datenbank-Isolation bestimmen. |
| Testidentität | Lokale technische Abschottung von `X-PoC-User`, gemeinsame Einspeisung in beide PoCs und Verhalten bei fehlender oder unbekannter Identität präzisieren. |
| Tests | Frameworkunabhängiges HTTP-Testwerkzeug, verbindliche Vertragstestfälle mit Setup und Zustandsprüfung sowie lokale Ausführung bestimmen. |
| Betrieb | Einsatz und konkrete Konfiguration von Docker und GitHub Actions sowie notwendige Ressourcenbedingungen und Prüfintervalle entscheiden. Noch kein Cloud-Dienst ist festgelegt. |
| Vergleich | Messbedingungen, Wiederholungen, Protokoll und Bewertungsrubrik für einen fairen Vergleich freigeben. |

SPIKE-000 soll diese Punkte als überprüfbaren Vertragsentwurf vorlegen. Erst eine ausdrückliche Freigabe dieses Vertrags eröffnet die getrennten Implementierungsarbeiten. Die spätere Produktarchitektur, produktive Authentifizierung, Hosting und endgültige Stack-Wahl bleiben darüber hinaus offen.

## Abgleich mit vorhandenen Entscheidungen

- Die bisherige [Entscheidungsliste](../entscheidungen.md) ließ Datenhaltung und Infrastruktur offen. PostgreSQL ist nun durch die neue Projektvorgabe auf den PoC begrenzt bestätigt; Produktdatenhaltung und weitere Infrastruktur bleiben offen.
- Der eingereichte Spezifikationsentwurf nannte Docker und GitHub Actions unter „bestätigten Projektentscheidungen“. Dafür liegt keine eigenständige Projektfreigabe vor; in der übernommenen Fassung sind sie als Vorschläge gekennzeichnet.
- Der Entwurf behandelte `X-PoC-User` noch als Freigabevorschlag. Die neue Projektvorgabe bestätigt den lokalen Header; seine sichere Abschottung und genaue Fehlersemantik bleiben Teil von SPIKE-000.
