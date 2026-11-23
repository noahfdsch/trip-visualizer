# SPIKE-000 – Entscheidungsvorlage vor Backend-Implementierung

**Stand:** 23. November 2026 · **Status:** Vorschläge, keine Freigabe · **Bezug:** [Vertragsentwurf 0.3](backend-poc-spezifikation-0.3-entwurf.md), [Issue #1](https://github.com/noahfdsch/trip-visualizer/issues/1)

Diese Vorlage bündelt Entscheidungen für **beide lokalen PoCs**. Eine Empfehlung ist kein Beschluss. Zustimmung zu einzelnen Punkten bitte mit Kennung dokumentieren; ohne Zustimmung bleiben sie offen. Produktarchitektur, produktive Authentifizierung und endgültige Backend-Technologie werden hier nicht festgelegt.

## Bereits beschlossen – keine erneute Freigabe nötig

- Zwei getrennte PoCs vergleichen Spring Boot und NestJS; PostgreSQL ist nur die PoC-Testdatenbank.
- `user-a` und `user-b` werden lokal über `X-PoC-User` simuliert, ohne produktive Authentifizierung.
- Docker und GitHub Actions gehören zu beiden PoCs; kein Cloud-Deployment im PoC.
- `GET /trips` liefert nur eigene Reisen als ungeordnetes, unpaginiertes Array.
- Unbekannte POST-JSON-Felder und ungültige JSON-Syntax ergeben `400 VALIDATION_ERROR`, ohne Mutation.
- Fehlende/ungültige Testidentität hat auf geschützten Routen Vorrang (`401`), danach folgt bei POST die Medientypprüfung (`415`) vor JSON-/Body-Prüfung (`400`). Leerer Body mit erlaubtem Medientyp ergibt `400`.
- Beide POST-Routen akzeptieren `application/json` und `application/json; charset=utf-8`; andere Medientypen werden abgelehnt.
- Gleichzeitige gültige Stopp-Erstellungen sind alle erfolgreich und vergeben pro Trip eindeutige, lückenlose Positionen, ohne zugesicherte Request-Reihenfolge.

## P0 – Vertrag vor Implementierung einfrieren

| ID | Entscheidung mit Empfehlung | Alternative und Abwägung |
| --- | --- | --- |
| P0-1 API-Schema | **Empfehlung:** Sieben Routen und öffentliche Trip-/Stop-Felder, Statuscodes, UUID-Pfadvalidierung, Trim-/Wertebereiche und Löschkaskade aus Vertragsentwurf 0.3 als gemeinsamen PoC-Vertrag freigeben. So bleiben beide PoCs direkt vergleichbar. | Umfang verkleinern oder einzelne Felder/Routen ändern; weniger Arbeit, aber Vergleich und vorhandene Testfälle müssen entsprechend angepasst werden. Klären: Unicode-Länge, Koordinatenpräzision, JSON-Duplikatschlüssel, unbekannte Query-Parameter. |
| P0-2 Fehlervertrag | **Empfehlung:** Einheitliches JSON `{code,message}` für bekannte 400/401/404/415/503-Fälle; keine Interna, fremder und unbekannter Trip identisch; klare Reihenfolge auch für Pfadfehler vor Body und Trip-Lookup. Das macht Black-Box-Tests stabil. | Framework-Standardfehler zulassen; spart Adapterarbeit, erschwert faire Tests. Zu entscheiden: 500-/DB-Fehler, unbekannte Route/Methode, `Accept`, doppelte Header und genaue Pfad-vor-Body-Priorität. |
| P0-3 Content-Type-Randfälle | **Empfehlung:** HTTP-gerechte Groß-/Kleinschreibung und optionale Leerzeichen der beiden bestätigten Formen akzeptieren; nur `charset=utf-8` als Parameter erlauben, weitere Parameter ablehnen. So bleibt der Vertrag eng und interoperabel. | Nur exakte Zeichenfolgen akzeptieren (einfacher, aber unüblich); oder beliebige JSON-Parameter akzeptieren (flexibler, schwächerer Vertrag). Doppelte/konfligierende Header und andere Charset-Werte gesondert festlegen. |
| P0-4 Testidentität | **Empfehlung:** Nur exakt `user-a`/`user-b` als einzelne Headerwerte auf an localhost gebundener Testinstanz akzeptieren; fehlende, leere, mehrfache und unbekannte Werte als `401`. Gleiche Fixture-Zufuhr für beide PoCs. | Case-insensitive/Whitespace-normalisiert akzeptieren; bequem, aber mehr Grenzfälle. Der Header darf nie als produktive Authentifizierung gelten. |
| P0-5 Datenmodell/DB | **Empfehlung:** Eine gemeinsam gepinnte PostgreSQL-Hauptversion und identisches logisches Schema (Trip-Owner, Stop-FK, eindeutige `(tripId,position)`-Regel), getrennte Datenbanken und reproduzierbare Migration/Reset-Sequenz. Das macht Tests und Vergleich belastbar. | Unterschiedliche Schemas/Versionen je Framework; idiomatischer, aber schwächt Vergleich. Konkrete Version, Image-Digest, Mapping, Reset und Positionstransaktion noch wählen. |

## P1 – Reproduzierbarkeit und fairer Vergleich

| ID | Entscheidung mit Empfehlung | Alternative und Abwägung |
| --- | --- | --- |
| P1-1 Vertragstests | **Empfehlung:** Eine gemeinsame Black-Box-HTTP-Suite gegen beide PoCs, mit Fixtures/Reset, Zustandsassertionen und getrenntem Lauf für API-24/25/45–49. Werkzeug erst nach kurzer Probe auswählen; Kriterien: plattformneutral, einfache CI-Nutzung, klare Reports. | Frameworkeigene Tests allein; weniger gemeinsamer Aufwand, aber Verhalten kann auseinanderlaufen. Konkretes Werkzeug und lokale Befehle bleiben offen. |
| P1-2 Docker | **Empfehlung:** Je PoC ein reproduzierbarer lokaler App-Container mit derselben gepinnten PostgreSQL-Basis, Health-Checks und persistentem DB-Volume für Neustarttest; Test-Reset über separate Umgebung/Volume. | Nur DB containerisieren; schneller, aber Build/Start des Backends wird nicht gleichartig geprüft. Dockerfiles, Compose-Struktur, Ports, Ressourcenlimits und Image-Pins freigeben. |
| P1-3 GitHub Actions | **Empfehlung:** Je PoC unabhängige Build-/Testjobs plus identische gemeinsame Vertragstests; teure Neustart-/Parallelitätsläufe als gesonderter CI-Schritt, ohne Deployment. | Alles in einem Job; einfacher, aber Fehlerursachen und Laufzeiten schwerer zuzuordnen. Trigger, Matrix, Caching, Artefakte, Zeitlimits und Prüfintervalle offen. |
| P1-4 Vergleichsmethodik | **Empfehlung:** Identische Daten, Hardware und Ressourcenlimits; je Messung mehrere Wiederholungen, Warm-/Cold-Start getrennt, Median und Streuung protokollieren. Funktionale Gates vor subjektiver Bewertung. | Rein qualitative Review; weniger Aufwand, aber geringere Nachvollziehbarkeit. Zahl der Läufe, Lastprofil, Messwerkzeuge und Gewichtung bewusst freigeben. |

## P2 – fachliche Klärung vor dem Produkt, ggf. außerhalb dieses PoCs

- Soll der PoC-Reisebegriff über `name` hinaus Daten, Sichtbarkeit, Zeiträume oder Freigaben abbilden? Der bisherige Minimalumfang ist ein **Entwurf**, keine vollständige Produktanforderung.
- Welche Datenschutz-, Berechtigungs- und Exportanforderungen gelten später für echte Reisedaten und Benutzer? Der lokale Testheader beantwortet das nicht.
- Welche realen Nutzungsszenarien und Qualitätsziele sollen die spätere Stackbewertung prägen? Die bisherige prozentuale Rubrik in Entwurf 0.3 ist **unbestätigt**.

## Lückenregister und Auswirkung auf die Vertragstests

| Bereich | Konkret noch offen | Wirkung ohne Entscheidung |
| --- | --- | --- |
| API | Query-Parameter, `Accept`, nicht vereinbarte Pfade/Methoden, Pfad-UUID gegen Body-Fehler, Response-Header und UUID-Version | Beide Frameworks könnten unterschiedlich antworten, obwohl Basisfälle bestehen. |
| Datenmodell | Unicode-Längenmaß, Koordinatenpräzision, Namensnormalisierung, doppelte JSON-Schlüssel, physische Schlüssel/Constraints | Grenzwerte und gespeicherte Werte wären nicht zuverlässig vergleichbar. |
| Fehler | Unerwartete `500`, DB-Ausfall auf fachlichen Routen, exakte Fehlerfelder und Mehrfachfehler-Priorität | Negative Black-Box-Tests blieben lückenhaft. |
| Testidentitäten | Mehrfachheader, leere Werte, Whitespace/Schreibweise, lokale Bindung und Verhinderung produktiver Aktivierung | Der Simulationsheader könnte uneinheitlich oder außerhalb des Testkontexts wirken. |
| Datenbank | Hauptversion/Image, Isolation, Migration/Seed/Reset, Persistenz-Volume und Atomarität der Positionen | Reproduzierbarkeit, Löschkaskade und Parallelität wären nicht belastbar geprüft. |
| Docker | Build- und Compose-Dateien, Ports, Health/Startreihenfolge, Limits und Image-Pins | Lokale Starts wären nicht gleichartig oder wiederholbar. |
| CI | Trigger, Job-Trennung, Testlaufintervalle, Caches, Zeitlimits und Artefakte | Gleiche Gates könnten in den beiden PoCs unterschiedlich laufen. |
| Vergleich | Lastprofil, Wiederholungen, Messrechner, Warm-up, Bewertungsrubrik und Lernaufwand-Protokoll | Ergebnisse wären nicht fair interpretierbar; die finale Stackwahl bleibt ohnehin separat. |

Tests API-01 bis API-54 bilden den heutigen Entwurf ab. Für noch offene Randfälle werden nach Entscheidung neue fortlaufende IDs vergeben. Kein offener Punkt gilt durch das bloße Vorhandensein eines Tests oder einer Empfehlung als entschieden.

## Freigabefeld

| Kennungen | Status | Entscheidung / Begründung / Datum |
| --- | --- | --- |
| P0-1 bis P0-5 | offen | |
| P1-1 bis P1-4 | offen | |

SPIKE-000 bleibt offen, bis die für die Implementierung erforderlichen P0-/P1-Punkte entschieden, der gemeinsame Vertrag entsprechend angepasst und ausdrücklich freigegeben sind. SPIKE-001/002 starten erst danach.
