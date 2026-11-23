# Entscheidungen und offene Fragen

## Festgelegt

| Datum | Entscheidung | Grundlage |
| --- | --- | --- |
| 2026-11-18 | Das Projekt startet mit Dokumentation und Repository-Struktur in der Planungsphase. | Projektauftrag |
| 2026-11-18 | Java/Spring Boot und TypeScript/NestJS werden später in getrennten Backend-PoCs verglichen. | Projektauftrag |
| 2026-11-18 | PostgreSQL wird als gemeinsame Testdatenbank ausschließlich für den lokalen Backend-PoC verwendet; die Produktdatenbank bleibt offen. | Neue Projektvorgabe zum PoC |
| 2026-11-18 | `user-a` und `user-b` werden im lokalen PoC über `X-PoC-User` simuliert; dies ist keine produktive Authentifizierung. | Neue Projektvorgabe zum PoC |
| 2026-11-18 | Docker und GitHub Actions sind Bestandteil beider Backend-PoCs; im PoC gibt es kein Cloud-Deployment. | Neue Projektvorgabe zum PoC |
| 2026-11-18 | `GET /trips` gehört zum gemeinsamen PoC-API-Umfang, gibt nur Reisen der simulierten Identität zurück und liefert alle eigenen Reisen als Array ohne garantierte Reihenfolge und ohne Paginierung. | Projektentscheidung in SPIKE-000 (Issue #1) |
| 2026-11-18 | Bei beiden POST-Endpunkten werden unbekannte JSON-Felder (einschließlich `ownerId` im Body) mit HTTP `400` und `VALIDATION_ERROR` abgelehnt; syntaktisch ungültiges JSON erhält dieselbe Fehlerantwort. In beiden Fällen werden keine Daten verändert. | Projektentscheidung in SPIKE-000 (Issue #1) |
| 2026-11-18 | Auf geschützten PoC-Routen hat die Prüfung von `X-PoC-User` Vorrang vor der JSON-Parsing- und Body-Validierungsprüfung. Ohne gültige Testidentität gilt `401 UNAUTHENTICATED` auch bei gleichzeitig fehlerhaftem JSON oder unbekannten Body-Feldern; keine Datenänderung. `/health` bleibt ausgenommen. | Projektentscheidung in SPIKE-000 (Issue #1) |
| 2026-11-18 | Für beide POST-Endpunkte ist `Content-Type: application/json` erforderlich; ein fehlender oder nicht unterstützter Medientyp liefert `415 UNSUPPORTED_MEDIA_TYPE`, ein leerer Body bei korrektem Medientyp `400 VALIDATION_ERROR`. Die Identitätsprüfung (`401`) hat Vorrang, anschließend Medientypprüfung vor JSON-Parsing. Keine Datenänderungen bei Fehlern. | Projektentscheidung in SPIKE-000 (Issue #1) |
| 2026-11-18 | Gleichzeitige gültige Stopp-Erstellungen derselben Reise müssen alle erfolgreich sein und jeweils eine eindeutige, lückenlose `position` ab 0 erhalten; nach Positionen 0,1,2 erhalten zwei parallele erfolgreiche Aufrufe die Positionen 3 und 4 (ohne zugesicherte Zuordnung zur Anfragereihenfolge). Umsetzungsmittel bleiben offen. | Projektentscheidung in SPIKE-000 (Issue #1) |
| 2026-11-23 | Beide POST-Routen akzeptieren `Content-Type: application/json` und `Content-Type: application/json; charset=utf-8`. Andere Medientypen werden abgelehnt; die bestehende Fehlerpriorität und Mutationsfreiheit bleiben gültig. Header-/Parameter-Randfälle sind noch offen. | Ausdrückliche Projektvorgabe zum SPIKE-000-Vertrag |

## Offen

- Endgültiger Tech-Stack
- Produktdatenhaltung, Hosting und weitere Infrastruktur; PoC-spezifische Details siehe [offene Architekturentscheidungen](architecture/offene-entscheidungen.md)
- Verbindlicher API-Vertrag, Test- und Vergleichskriterien der Backend-PoCs
- Konkrete Docker- und CI-Konfiguration sowie Testwerkzeuge und Testausführung
- Fachliche Anforderungen und Prioritäten
- Visuelle Gestaltung in Abstimmung mit der Gestalterin

Neue Entscheidungen hier mit Datum, Begründung und betroffenen Dokumenten ergänzen.
