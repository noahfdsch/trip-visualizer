# SPIKE-000 – Gemeinsamen Backend-PoC-Vertrag finalisieren

**Typ:** Research / Architecture Spike

**Status:** [GitHub-Issue #1](https://github.com/noahfdsch/trip-visualizer/issues/1) angelegt; die Spezifikation ist noch nicht freigegeben

**Voraussetzung:** Projektinitialisierung abgeschlossen

## Ziel

Spring Boot und NestJS sollen später unabhängig, aber anhand **desselben fachlichen und technischen Prüfkatalogs** implementiert werden. Dieser Spike liefert den gemeinsamen, freigegebenen Vertrag, **ohne Backend-Anwendungscode zu erzeugen**.

## Kontext

- Backend-Kandidaten: Java/Spring Boot und TypeScript/NestJS, noch keine Auswahl.
- Gemeinsam verwendete PoC-Datenbank: PostgreSQL; spätere Produktdatenbank bleibt offen.
- Lokaler PoC mit Docker und GitHub Actions in beiden Varianten; kein Cloud-Deployment im PoC. Die konkrete Docker- und CI-Konfiguration ist noch offen.
- Zwei feste simulierte Identitäten `user-a` und `user-b` über `X-PoC-User` für Zugriffs-/Besitzertrennung; **keine echte Authentifizierung**.
- Vertragsentwurf: [Backend-PoC-Spezifikation 0.3](backend-poc-spezifikation-0.3-entwurf.md); [priorisierte Entscheidungsvorlage](entscheidungsvorlage-spike-000.md). Vorschläge sind nicht freigegeben.

## Aufgaben

- [ ] Repository-Dokumentation und `AGENTS.md` auf Widersprüche prüfen.
- [ ] Logisches Datenmodell (`Trip`, `Stop`), Feldregeln, Relation und Löschverhalten finalisieren. Bereits beschlossen: Bei gleichzeitigen gültigen Stopp-Erstellungen sind alle Erstellungen erfolgreich, mit eindeutigen, lückenlosen Positionen pro Reise; Reihenfolge konkurrierender Requests ist nicht garantiert.
- [ ] HTTP-Endpunkte, JSON-Schemas, Status- und Fehlercodes präzisieren; `GET /trips` liefert die eigenen Reisen ohne Sortiergarantie/Paginierung. POST akzeptiert `Content-Type: application/json` und `application/json; charset=utf-8`; ohne/bei anderem Medientyp `415 UNSUPPORTED_MEDIA_TYPE`, bei leerem Body `400 VALIDATION_ERROR`, bei unbekannten JSON-Feldern oder fehlerhafter JSON-Syntax `400 VALIDATION_ERROR`. Testidentität hat stets Vorrang (`401`), keine Datenänderung bei Fehlern. Zusätzliche Parameter/Header-Randfälle bleiben offen.
- [ ] Nur lokal aktiven Testidentitätsadapter für den beschlossenen Header `X-PoC-User` definieren; Abschottung und Sicherheitsrisiko ausdrücklich prüfen. **Beschlossen:** Fehlende/ungültige Identität hat vor JSON-Parsing und Body-Validierung Vorrang (`401 UNAUTHENTICATED`), selbst bei defektem JSON; `/health` ausgenommen.
- [ ] Besitzertrennung bei Lesen, Hinzufügen und Löschen mit A/B-Testfällen absichern.
- [ ] API-01 bis API-54 inklusive Setup, Ausführung, Antwort- und Zustandsprüfung spezifizieren; API-27 bis API-31: `GET /trips`, API-32 bis API-36: JSON-Validierung, API-37 bis API-39: Identitätspriorität, API-40 bis API-44: Content-Type/leer, API-45 bis API-49: Parallelität und lückenlose Positionsvergabe, API-50 bis API-54: zwei erlaubte POST-Content-Types und Fehlerpriorität. Weitere Randfälle erst nach Freigabe ergänzen.
- [ ] PostgreSQL-Version, Datenbank-Reset und Isolation festlegen.
- [ ] Frameworkunabhängiges HTTP-Testwerkzeug wählen; Ausführungsstrategie lokal und über GitHub Actions planen.
- [ ] Konkrete Docker- und GitHub-Actions-Konfiguration sowie Prüf- und Messplan für beide Varianten harmonisieren.
- [ ] Noch offene Fragen mit Optionen und Empfehlungen zur Entscheidung vorlegen.
- [ ] Vertrag der Projektleitung zur Freigabe vorlegen.

## Definition of Done

- [ ] Ein gemeinsamer, eindeutig implementierbarer API-Vertrag liegt vor.
- [ ] Zwei lokale Testidentitäten und Sicherheitseinschränkungen sind beschrieben.
- [ ] Testfallmatrix unterscheidet Unit-, API-, Integrations- und Infrastrukturtests.
- [ ] Gleiche PostgreSQL-Version und Vergleichsbedingungen sind dokumentiert.
- [ ] Docker und GitHub Actions sind für beide PoCs konkret geplant; kein Cloud-Deployment ist vorgesehen.
- [ ] Keine ungeklärten Technologien heimlich festgelegt.
- [ ] Spezifikation ist freigegeben; erst danach SPIKE-001/002 starten.
- [ ] Kein Spring-Boot-/NestJS-Anwendungscode geschrieben, kein Cloud-Dienst angelegt.

## Nicht Bestandteil des Issues

Entwicklung des Backends; produktive Authentifizierung; Frontend; Fotoverarbeitung; fertiges Datenmodell für die spätere Anwendung; endgültige Stack-Wahl.
