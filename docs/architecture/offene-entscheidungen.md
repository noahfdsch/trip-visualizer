# Offene Entscheidungen vor der Backend-Implementierung

Stand: 2026-11-23. Grundlage sind die [Backend-PoC-Spezifikation 0.3](backend-poc-spezifikation-0.3-entwurf.md), das [SPIKE-000-Arbeitspaket](SPIKE-000-arbeitspaket.md) und die ausdrücklich bestätigten Projektvorgaben. Die [Entscheidungsvorlage](entscheidungsvorlage-spike-000.md) bündelt Empfehlungen und Alternativen. Die Entwürfe sind Arbeitsmaterial, keine Freigabe ihrer einzelnen technischen Vorschläge.

## Bereits entschieden

- Zwei getrennte PoCs vergleichen Java/Spring Boot und TypeScript/NestJS; die endgültige Backend-Technologie bleibt offen.
- PostgreSQL ist die gemeinsame Testdatenbank **nur für den lokalen PoC**. Die Produktdatenbank bleibt offen.
- Der lokale PoC simuliert `user-a` und `user-b` über `X-PoC-User`. Dieser Header ist **keine produktive Authentifizierung** und darf nicht als solche übernommen werden.
- Docker und GitHub Actions gehören zu **beiden PoCs**. Im PoC findet **kein Cloud-Deployment** statt.
- `GET /trips` wird in beiden PoCs implementiert und gibt ausschließlich Reisen der simulierten Testidentität zurück; die Antwort ist ein JSON-Array (leer: `[]`). Es gibt im PoC keine garantierte Sortierung und keine Paginierung; Tests vergleichen die enthaltenen Reisen unabhängig von ihrer Reihenfolge.
- Beide POST-Endpunkte lehnen unbekannte JSON-Schlüssel (einschließlich `ownerId` im Body) sowie syntaktisch ungültiges JSON mit `400 VALIDATION_ERROR` ab, ohne Daten zu verändern. Nur die festgelegten Request-Felder sind erlaubt.
- Auf allen geschützten PoC-Routen wird die simulierte Identität **vor dem JSON-Parsing und vor der Body-Validierung** geprüft: Ein fehlender oder ungültiger `X-PoC-User` hat stets `401 UNAUTHENTICATED` zur Folge, auch bei gleichzeitig ungültigem JSON; keine Mutation. `/health` benötigt keine Identität.
- Beide POST-Endpunkte akzeptieren `application/json` und `application/json; charset=utf-8`. Bei fehlendem bzw. anderem Medientyp folgt `415 UNSUPPORTED_MEDIA_TYPE`; bei leerem Body mit erlaubtem Content-Type `400 VALIDATION_ERROR`. Reihenfolge: zuerst Testidentität (`401`), danach Content-Type (`415`), danach JSON-/Body-Validierung (`400`). Bei Fehlern keine Datenänderung. Weitere Parameter-/Header-Randfälle sind offen.
- Gleichzeitig eingehende gültige Stopp-Erstellungen derselben Reise müssen sämtliche Stopps erfolgreich speichern und fortlaufende, eindeutige, lückenlose Positionen vergeben. Bei Ausgangspositionen `0,1,2` erhalten zwei parallele Anfragen Positionen `3` und `4`; keine garantierte Zuordnung zu Anfragereihenfolge. Implementierungsmechanismus bleibt frei.

## Vor Implementierungsbeginn zu klären und freizugeben

| Thema | Offene Entscheidung |
| --- | --- |
| Vertragsumfang | Endpunkte, JSON-Schemas, Pflichtfelder, Statuscodes und Fehlercodes für beide Varianten verbindlich festlegen; `GET /trips` ist hinsichtlich Benutzerfilter, vollständiger Ergebnisliste, fehlender Sortiergarantie und fehlender Paginierung entschieden; übrige API-Schemas und Fehlerfälle finalisieren. |
| Randfälle | Beide erlaubten POST-Content-Types, fehlender/anderer Medientyp (`415`), leerer Body (`400`), Fehlerpriorität (`401` vor `415` vor `400`) und eindeutige lückenlose Positionen bei parallelen Stopp-Erstellungen sind entschieden. Offen sind Parameter-/Header-Normalisierung, Pfad-vor-Body-Priorität, weitere Fehlerfälle und die technische Strategie für Parallelität. |
| Datenbank | Gemeinsame PostgreSQL-Hauptversion und Image, logisches Schema, Initialisierung, Migrationen, Test-Reset und Datenbank-Isolation bestimmen. |
| Testidentität | Lokale technische Abschottung von `X-PoC-User`, gemeinsame Einspeisung in beide PoCs und Verhalten bei fehlender oder unbekannter Identität präzisieren. |
| Tests | Frameworkunabhängiges HTTP-Testwerkzeug, verbindliche Vertragstestfälle mit Setup und Zustandsprüfung sowie lokale Ausführung bestimmen. |
| Betrieb | Konkrete Docker- und GitHub-Actions-Konfiguration, Ressourcenbedingungen und Prüfintervalle für beide PoCs festlegen. |
| Vergleich | Messbedingungen, Wiederholungen, Protokoll und Bewertungsrubrik für einen fairen Vergleich freigeben. |

SPIKE-000 soll diese Punkte als überprüfbaren Vertragsentwurf vorlegen. Erst eine ausdrückliche Freigabe dieses Vertrags eröffnet die getrennten Implementierungsarbeiten. Die spätere Produktarchitektur, produktive Authentifizierung, Hosting und endgültige Stack-Wahl bleiben darüber hinaus offen.

Die **priorisierten Einzelentscheidungen P0-1 bis P1-4** stehen in der [Entscheidungsvorlage](entscheidungsvorlage-spike-000.md). Insbesondere sind die im Vertragsentwurf konkret formulierten Trip-/Stop-Schemas, Health-Details, DB-Version, Testwerkzeuge, Docker-/CI-Abläufe und Bewertungsgewichte weiterhin **nicht bestätigt**.

## Abgleich mit vorhandenen Entscheidungen

- Die bisherige [Entscheidungsliste](../entscheidungen.md) ließ Datenhaltung und Infrastruktur offen. PostgreSQL ist nun durch die neue Projektvorgabe auf den PoC begrenzt bestätigt; Produktdatenhaltung und weitere Infrastruktur bleiben offen.
- Docker und GitHub Actions waren im Entwurf zunächst als Vorschläge eingeordnet. Die neue Projektvorgabe bestätigt beide für jeden PoC und schließt Cloud-Deployment im PoC aus; nur die konkrete Konfiguration bleibt offen.
- Der Entwurf behandelte `X-PoC-User` noch als Freigabevorschlag. Die neue Projektvorgabe bestätigt den lokalen Header; seine sichere Abschottung und genaue Fehlersemantik bleiben Teil von SPIKE-000.
