# Trip Visualizer – Gemeinsame Backend-PoC-Spezifikation

**Stand:** 18. November 2026

**Version:** Entwurf 0.2

**Status:** Planung; keine Freigabe für Backend-Implementierung

**Geltungsbereich:** `experiments/backend-poc/` – keine automatische Übernahme in die spätere Produktarchitektur

**Entscheidungsstand:** Dieser Text bleibt ein Vertragsentwurf. Bestätigt sind zwei getrennte Backend-PoCs mit PostgreSQL als PoC-Testdatenbank, `user-a`/`user-b` über `X-PoC-User`, Docker und GitHub Actions in beiden PoCs sowie kein Cloud-Deployment im PoC. Konfigurationen, API-Details, Testwerkzeuge und Bewertungsgewichtung bleiben offen. Siehe [offene Entscheidungen](offene-entscheidungen.md).

## 1. Bestätigter Rahmen und Entwurfsannahmen

- Zwei **voneinander unabhängige** Proofs of Concept: **Java/Spring Boot** und **TypeScript/NestJS**.
- **PostgreSQL** ist die **gemeinsame Testdatenbank für den lokalen PoC** (noch keine Entscheidung über die Produktdatenbank).
- **Lokaler PoC** mit **Docker und GitHub Actions in beiden Implementierungen**; **kein Cloud-Deployment im PoC**. Die konkrete Docker- und CI-Konfiguration ist noch offen.
- Als Vergleichsregel vorgeschlagen: Beide Implementierungen erhalten denselben fachlichen Umfang, API-Vertrag, Akzeptanztests und vergleichbare Ressourcenbedingungen.
- **Zwei simulierte lokale Testbenutzer** `user-a` und `user-b` werden über `X-PoC-User` eingespeist. **Keine echte Authentifizierung** im PoC.
- Keine endgültige Wahl von Backend-Stack, Datenbankversion, ORM, API-Testwerkzeug oder Hosting-Dienst in dieser Planungsphase.

## 2. Ziel, Abgrenzung, Sicherheitsannahmen

**Ziel:** In einem sehr kleinen Reisemanagementsystem zeigen und messen, wie gut die beiden Frameworks API-Entwicklung, relationale Persistenz, Berechtigungsregeln, Tests und reproduzierbaren Betrieb unterstützen.

**Nichtziele:** Produktives Benutzerkonto/Login, Passwortverwaltung, OAuth, Frontend, Karte, Fotos, Journal, echte Freigabelinks, Deployment, finale UI, komplexes Domainmodell.

### Benutzeridentität ausschließlich für Tests

- Zwei feste Identitäten: **`user-a`** und **`user-b`**. Sie stehen für unterschiedliche Besitzer.
- Bei jeder geschützten API-Anfrage muss die Identität im **lokalen Testkontext** bestimmt werden; `ownerId` darf **nie aus einem Client-Request-Body** stammen.
- **Entschieden für den lokalen PoC:** Test-Harness sendet den Header `X-PoC-User: user-a` bzw. `X-PoC-User: user-b` (nur auf isolierter lokaler Testinstanz). Bei fehlendem oder ungültigem Testheader ist `401 UNAUTHENTICATED` verbindlich; dies hat Vorrang vor der JSON-Syntax- und Body-Validierung, auch bei Mehrfachfehlern.
- **Sicherheitsgrenze:** Ein solcher Header ist **keine Authentifizierung** – jeder Client könnte ihn setzen. Er darf nur in einem ausdrücklich als Testumgebung gekennzeichneten Adapter verwendet werden, niemals offen im Internet oder ungeprüft in der produktiven Anwendung. Die Testumgebung muss lokal/isoliert bleiben.
- Beide Implementierungen müssen die **gleiche Identitäts-Einspeisung** erhalten. SPIKE-000 muss die technische Abschottung des Headers und die gemeinsame Test-Harness-Nutzung präzisieren, **bevor** Vertragstests geschrieben werden.
- Besitzertrennung wird auf **jedem** Endpunkt, der Trip-Daten liest oder ändert, geprüft. Fremde oder unbekannte Trips liefern einheitlich `404` (kein Existenz-Leak). Berechtigungsprüfung ausschließlich im Backend.

## 3. Logisches Datenmodell (gemeinsam)

| Entität | Feld | Typ / gemeinsame Regel |
| --- | --- | --- |
| Trip | `id` | UUID, serverseitig generiert |
| Trip | `ownerId` | Testbenutzer-ID, nur intern/serverseitig |
| Trip | `name` | String; `trim`; Länge 1–120 Zeichen |
| Stop | `id` | UUID, serverseitig generiert |
| Stop | `tripId` | Pflicht-Referenz auf Trip |
| Stop | `name` | String; `trim`; Länge 1–120 Zeichen |
| Stop | `latitude` | endliche Zahl zwischen −90 und +90, einschließlich |
| Stop | `longitude` | endliche Zahl zwischen −180 und +180, einschließlich |
| Stop | `position` | nichtnegative Ganzzahl, vom Backend vergeben; Beginn 0 |

**Beziehungen und Regeln:**

- Trip `1:n` Stop; Trip kann **0 Stopps** haben. Gleiche Positionen auf der Weltkarte und wiederholte Ortsbesuche sind gestattet, jeder Stopp erhält eine eigene ID.
- Neue Stopps erhalten Positionen **0, 1, 2, ...**. Auch bei **gleichzeitigen gültigen** `POST /trips/{tripId}/stops`-Anfragen müssen alle Anfragen erfolgreich mit `201` abgeschlossen werden, alle Stopps tatsächlich gespeichert werden und die Positionen pro Reise **eindeutig und lückenlos** bleiben. Sind vorher `0,1,2` belegt, erhalten zwei gleichzeitig erfolgreiche Anfragen `3` und `4` (die Zuordnung von `3`/`4` zu den Requests ist **nicht garantiert**). `GET /trips/{tripId}/stops` sortiert aufsteigend nach `position`. Die Positionsvergabe muss atomar/konsistent sein; konkrete Sperr-, Transaktions- oder Retry-Technik ist nicht vorgegeben. Fehlgeschlagene Validierungen dürfen keine Stopps anlegen oder Positionen verbrauchen.
- Bei Trip-Löschung werden zugehörige Stopps vollständig mitgelöscht. Fremde Trip-Daten werden nicht verändert.
- `ownerId` ist ein internes Datenfeld und wird in den öffentlichen PoC-JSON-Antworten **nicht** angezeigt.
- Identische PostgreSQL-Hauptversion, identisches **logisches Schema**; technische Mapping-/Migrationswerkzeuge dürfen sich frameworkbedingt unterscheiden. Jede Implementierung hat ihre eigenen isolierten Testdatenbanken.
- **Nicht im PoC:** Reisedaten, optionale Stopdaten, Änderung/Umsortierung und Fotos. Die einfache Trip-Liste über `GET /trips` ist hingegen Bestandteil des PoCs.

## 4. Gemeinsamer API-Vertrag – Entwurf zur Finalisierung in SPIKE-000

JSON über HTTP. Die hier dokumentierten **Pfadnamen, HTTP-Statuscodes, Antwortfelder und Fehlercodes** sind Kandidaten für einen einzufrierenden Vertrag; Änderungen müssen in SPIKE-000 konsistent für beide Varianten freigegeben werden.

| Methode | Pfad | Bei Erfolg | Bei unbekanntem/fremdem Trip |
| --- | --- | --- | --- |
| `POST` | `/trips` | `201` + Trip-JSON | nicht zutreffend |
| `GET` | `/trips` | `200` + Array eigener Trips (`[]` falls leer) | fremde Trips werden herausgefiltert |
| `GET` | `/trips/{tripId}` | `200` + Trip-JSON | `404` |
| `DELETE` | `/trips/{tripId}` | `204` ohne Body | `404` |
| `POST` | `/trips/{tripId}/stops` | `201` + Stop-JSON | `404` |
| `GET` | `/trips/{tripId}/stops` | `200` + Stop-Array | `404` |
| `GET` | `/health` | `200` bei erreichbarer Datenbank | `503` bei DB-Ausfall |

**Verbindliche Vergleichsregel:** Alle fachlichen Routen außer `/health` erfordern eine gültige lokale Testidentität; die Identität muss vor jeder Datenoperation geprüft werden. `/health` ist nicht benutzerspezifisch.

### 4.1 Beispiel-Payloads

`POST /trips`

```json
{"name":"Vietnam 2026"}
```

`201`:

```json
{"id":"550e8400-e29b-41d4-a716-446655440000","name":"Vietnam 2026"}
```

`POST /trips/{tripId}/stops`

```json
{"name":"Hanoi","latitude":21.0285,"longitude":105.8542}
```

`201`:

```json
{
  "id":"6a6498e1-614e-4668-a59a-309ff0ad1771",
  "tripId":"550e8400-e29b-41d4-a716-446655440000",
  "name":"Hanoi",
  "latitude":21.0285,
  "longitude":105.8542,
  "position":0
}
```

`GET /trips/{tripId}/stops` gibt ein sortiertes JSON-Array zurück (`[]` bei einer Reise ohne Stopps). `GET /trips` gibt ein JSON-Array aus Trip-Objekten im Format `{ "id": "UUID", "name": "..." }` zurück; bei keiner eigenen Reise `[]`. `ownerId` wird nicht ausgegeben. Der Endpunkt liefert **ausschließlich alle Trips der Testidentität**, fremde Trips werden nicht sichtbar. **Es gibt keine garantierte Sortierung und keine Paginierung**; die Vertragstests vergleichen die enthaltenen IDs und Daten **unabhängig von der Reihenfolge**, ohne implizite Annahmen über Datenbank- oder Erstellreihenfolge. Sortier- und Paginierungsparameter sind nicht Bestandteil des PoC-Vertrags. **UUIDs in Beispielen sind nur illustrative Werte.**

### 4.2 Fehlervertrag

```json
{"code":"NOT_FOUND","message":"Ressource nicht gefunden"}
```

| Fall | HTTP | `code` |
| --- | --- | --- |
| Fehlende oder unbekannte Testidentität auf fachlicher Route | `401` | `UNAUTHENTICATED` |
| Ungültige Felder, **unbekannte POST-JSON-Felder einschließlich `ownerId`**, **syntaktisch fehlerhaftes JSON**, falsche Datentypen, fehlende Pflichtfelder, nicht-objektförmiger POST-Body, ungültige UUID-Form | `400` | `VALIDATION_ERROR` |
| Fehlender oder nicht unterstützter `Content-Type` bei POST nach gültiger Testidentität | `415` | `UNSUPPORTED_MEDIA_TYPE` |
| Leerer POST-Body bei gültiger Testidentität und gültigem Content-Type | `400` | `VALIDATION_ERROR` |
| Nicht existierender **oder fremder** Trip | `404` | `NOT_FOUND` |
| `/health` bei nicht erreichbarer Datenbank | `503` | `SERVICE_UNAVAILABLE` |

- **Fehlerpriorität (beschlossen):** Auf sämtlichen geschützten PoC-Routen wird zuerst die lokale Testidentität geprüft. Auf POST-Routen folgt die Prüfung des `Content-Type`, **bevor** JSON geparst und das Body-Schema validiert wird. Reihenfolge: **`401 UNAUTHENTICATED` vor `415 UNSUPPORTED_MEDIA_TYPE` vor `400 VALIDATION_ERROR`**. Fehlende/ungültige Identität ergibt `401` auch bei gleichzeitig falschem Content-Type, leerem Body oder kaputtem JSON. Fehlender/nicht unterstützter Content-Type ergibt `415` bei gültiger Identität auch dann, wenn der Body leer/kaputt ist. Es darf keine Änderung der Trip-/Stop-Daten erfolgen. `/health` ist ausgenommen. Die Implementierung muss diese beobachtbare Reihenfolge auch bei automatisch installierten Framework-Body-Parsern sicherstellen.
- Für Fehler müssen `code` und Status gleich sein; der menschenlesbare Text `message` muss nicht bytegleich sein.
- Fehlerantworten dürfen **keine** Informationen über fremde Trips/Stopps oder interne DB-Fehler enthalten.
- Alle `DELETE`-Erfolge: `204` mit **leerem Antwortkörper**.
### Bestätigter POST-Medientyp und Body-Regeln

- Beide POST-Routen (`POST /trips` und `POST /trips/{tripId}/stops`) erwarten den HTTP-Request-Header **`Content-Type: application/json`**. Fehlt er oder ist ein anderer Medientyp angegeben (z. B. `text/plain`, `application/xml`), folgt **HTTP `415` mit `code: "UNSUPPORTED_MEDIA_TYPE"`**. Über die Annahme von Zusatzparametern wie `; charset=utf-8` ist noch eine einheitliche Regel festzulegen; das Basis-Vertragstestbeispiel verwendet exakt `application/json`.
- Bei gültiger Identität und passendem Content-Type führt ein **leerer HTTP-Body (null Bytes)** auf beiden POST-Routen zu **`400 VALIDATION_ERROR`**. Dasselbe gilt weiterhin für einen nicht objektförmigen JSON-Body. Ein fehlender Body ist **nicht** gleichbedeutend mit `null` als JSON-Wert, beides ist jedoch unzulässig.
- **Keine Datenmutation:** Weder `415` noch `400` legt neue Trips/Stopps an oder ändert bestehende Daten. Die zuvor definierte Identitätspriorität bleibt bestehen.

### Bestätigte POST-Request-Validierung

- Für `POST /trips` ist **ausschließlich** der JSON-Schlüssel `name` erlaubt. Für `POST /trips/{tripId}/stops` sind **ausschließlich** `name`, `latitude` und `longitude` erlaubt. Die erlaubten Felder folgen weiter ihren oben beschriebenen Typ-/Werte-Regeln.
- **Jeder zusätzliche JSON-Schlüssel** (auch `ownerId`, `tripId`, `id`, `position`, `farbe` oder beliebige weitere Schlüssel im Request-Body) führt für beide POST-Routen zu **HTTP `400` mit `code: "VALIDATION_ERROR"`**; die Anfrage wird insgesamt abgelehnt. Es werden keine Trip-/Stop-Daten geändert. Der tatsächliche Besitzer wird weiterhin ausschließlich aus der simulierten lokalen Testidentität bestimmt.
- **Syntaktisch ungültiger JSON-Body** (z. B. `{ "name": `, `{ "name": "Vietnam", }` oder `{name:"Vietnam"}`) führt auf beiden POST-Routen zu **HTTP `400` mit `code: "VALIDATION_ERROR"`**. Es findet keine Datenänderung statt; der Fehlertext enthält keine Parser-Interna oder Stacktraces.
- Auch ein syntaktisch gültiger JSON-Wert mit **nicht-objektförmiger Wurzel** (z. B. `[]` oder `null`) wird auf den POST-Routen mit `400 VALIDATION_ERROR` abgelehnt. Dieses Verhalten ist eine Validierungsfolge des vereinbarten Objekt-Schemas.
- **Fehlerantwort für diese Fälle**, beispielsweise: `{ "code": "VALIDATION_ERROR", "message": "Ungültige Anfrage" }`. HTTP-Status und `code` sind verbindlich, der exakte `message`-Text nicht.
- `400 VALIDATION_ERROR` für leeren Body, ungültiges JSON oder POST-Body-Schema gilt **erst nach erfolgreicher lokaler Identitäts- und Content-Type-Prüfung**. Ohne gültigen Testheader steht bei geschützten Routen `401 UNAUTHENTICATED` zuerst, anschließend folgt ggf. `415 UNSUPPORTED_MEDIA_TYPE`; `400 VALIDATION_ERROR` ist nachrangig. Noch zu klären sind einzelne Header-Parameter-Randfälle und parallele Schreiboperationen.

## 5. Rahmen für gemeinsame Vertragstests

**Testharness-Voraussetzungen (für beide gleich):**

1. Isolierte PostgreSQL-Testinstanz, reproduzierbar initialisierte DB und deterministischer Test-Reset.
2. Dieselben HTTP-Payloads, erwarteten Codes und Strukturprüfungen gegen beide Implementierungen.
3. Identitätskontexte `user-a`, `user-b` sowie `keine/ungültige Identität`.
4. Zufällig generierte IDs werden **gespeichert und wiederverwendet**, nicht als feste UUID erwartet.
5. Nach negativen Änderungsversuchen über erlaubte Abfragen oder die Testdatenbank verifizieren: **keine unerwünschte Mutation**.
6. Kein Test vertraut ausschließlich einer erfolgreichen Statusmeldung, sondern kontrolliert relevante Datenzustände.
7. Gemeinsame API-Vertragstests als **frameworkunabhängige Black-Box-Suite** planen; konkretes Werkzeug erst in SPIKE-000 bestimmen. Frameworkspezifische Unit-/Integrationstests ergänzen das.

### 5.1 Konkrete Testfälle (Entwurf)

| ID | Identität | Aktion / Eingabe | Erwartung / zusätzliche Prüfung |
| --- | --- | --- | --- |
| API-01 | A | `POST /trips` `{ "name": "Vietnam 2026" }` | `201`; neue UUID; Name; durch A abrufbar; `ownerId` nicht in JSON |
| API-02 | A | Name nur Leerzeichen, fehlend, `null`, Zahl oder >120 Zeichen | Jeweils `400 VALIDATION_ERROR`; kein Trip angelegt |
| API-03 | A | `POST /trips` mit Name `"  Vietnam  "` | `201`; gespeicherter Name `"Vietnam"` |
| API-04 | A | `GET /trips/{id}` eines eigenen Trips | `200`; gleiche ID und Name |
| API-05 | A | `GET /trips/{zufällige-gültige-UUID}` | `404 NOT_FOUND` |
| API-06 | A | `GET /trips/keine-uuid` | `400 VALIDATION_ERROR` |
| API-07 | A | `POST /trips/{id}/stops` mit Hanoi-Koordinaten | `201`; neue Stopp-UUID, richtige `tripId`, `position=0` |
| API-08 | A | Stopp ohne Pflichtfeld, Text statt Zahl oder Koordinaten außerhalb erlaubter Bereiche | Jeweils `400 VALIDATION_ERROR`; kein neuer Stopp |
| API-09 | A | Stopp an den gültigen Grenzen (+90/−90, +180/−180) | `201`; gültige Grenzwerte akzeptiert |
| API-10 | A | Drei Stopps sequenziell anlegen und abfragen | `200`; Reihenfolge und Positionen `0,1,2` |
| API-11 | A | Zwei Stopps mit exakt gleichen Koordinaten erstellen | Zwei verschiedene IDs; beide erhalten |
| API-12 | A | `GET /trips/{id}/stops` einer eigenen Reise ohne Stopps | `200`, Body `[]` |
| API-13 | A | `POST /trips/{unbekannte-UUID}/stops` | `404 NOT_FOUND`; kein Stopp erstellt |
| API-14 | B | `GET /trips/{tripA}` | `404 NOT_FOUND`, keine A-Daten offengelegt |
| API-15 | B | `GET /trips/{tripA}/stops` | `404 NOT_FOUND`, keine A-Stopps offengelegt |
| API-16 | B | `POST /trips/{tripA}/stops` | `404 NOT_FOUND`; Trip A bleibt unverändert |
| API-17 | B | `DELETE /trips/{tripA}` | `404 NOT_FOUND`; Trip und Stopps von A bleiben bestehen |
| API-18 | A und B | Beide erstellen je eigenen Trip und Stopp | Zugriff nur auf jeweils eigene Daten; keine Überschneidung |
| API-19 | Ohne Identität | Jede der sechs fachlichen Routen (einschließlich `GET /trips`) | `401 UNAUTHENTICATED`; kein Datenzugriff/-änderung |
| API-20 | Unbekannte Identität | Mindestens GET, POST und DELETE | `401 UNAUTHENTICATED`; kein Datenzugriff/-änderung |
| API-21 | A | `DELETE /trips/{tripA}` | `204`, leerer Body; danach Trip `404`, abhängige Stopps DB-seitig gelöscht |
| API-22 | A | Bereits gelöschten Trip nochmals löschen | `404 NOT_FOUND` |
| API-23 | Ohne Identität | `GET /health` bei erreichbarer PostgreSQL | `200` und definierte Health-Antwort |
| API-24 | Ohne Identität | `GET /health` bei unterbrochener DB-Verbindung | `503 SERVICE_UNAVAILABLE`, keine DB-Secrets/Stacktrace |
| API-25 | A | Trip erstellen, DB-Verbindung/Container neu starten, Trip abrufen | Daten bleiben erhalten (persistentes DB-Volume) |
| API-26 | A/B | Suites isoliert bzw. reproduzierbar nacheinander ausführen | Kein Übersprechen der Testdaten; sauberer Reset |
| API-27 | A | `GET /trips`, wenn A keine Trips hat (B besitzt mindestens einen) | `200`, Body `[]`; B-Daten nicht enthalten |
| API-28 | A | Zwei Trips erstellen, danach `GET /trips` | `200`; beide eigenen IDs und Namen als Trip-Objekte, reihenfolgeunabhängig verglichen; kein `ownerId`; keine weiteren Trips |
| API-29 | A/B | A und B erstellen jeweils Trips und rufen `GET /trips` auf | Jede Liste enthält ausschließlich eigene Trips; keine Überschneidung |
| API-30 | Ohne/ungültige Identität | `GET /trips` ohne Header und mit unbekanntem Header | Jeweils `401 UNAUTHENTICATED`, keine Datenoffenlegung |
| API-31 | A/B | A löscht eigenen Trip, anschließend `GET /trips` bei A und B | Gelöschter Trip fehlt bei A; Trips von B bleiben unverändert |
| API-32 | A | `POST /trips` mit erlaubtem `name` plus unbekanntem Feld `farbe` | `400 VALIDATION_ERROR`; Anzahl und Inhalt aller Trips vor/nach Anfrage unverändert |
| API-33 | A | `POST /trips` mit `name` und fremdem `ownerId: "user-b"` | `400 VALIDATION_ERROR`; weder A noch B erhält einen neuen Trip; kein Besitzerwechsel |
| API-34 | A | `POST /trips/{eigenerTripId}/stops` mit gültigen Stop-Feldern plus `ownerId`, `id`, `tripId` oder `position` (jeweils einzeln) | Jeweils `400 VALIDATION_ERROR`; Stoppliste bleibt unverändert; nächster gültiger Stop behält erwartete nächste Position |
| API-35 | A | Beide POST-Routen mit syntaktisch ungültigem JSON (unvollständig, trailing comma, unquotierter Schlüssel) | Jeweils `400 VALIDATION_ERROR`; keine neuen Trips/Stopps, keine Parser-Interna im Response-Body |
| API-36 | A | Beide POST-Routen mit JSON-Wurzel `[]` oder `null` | Jeweils `400 VALIDATION_ERROR`; unveränderte Trip-/Stop-Daten |
| API-37 | Keine Identität | Beide POST-Routen mit fehlendem `X-PoC-User` und gleichzeitig syntaktisch fehlerhaftem JSON (eigener Trip vorab angelegt, falls benötigt) | Jeweils `401 UNAUTHENTICATED`, nicht `400`; keine Trips/Stopps erstellt oder verändert |
| API-38 | Ungültige Identität | Beide POST-Routen mit `X-PoC-User: fremd` und gleichzeitig syntaktisch fehlerhaftem JSON | Jeweils `401 UNAUTHENTICATED`, nicht `400`; keine Trips/Stopps erstellt oder verändert |
| API-39 | Keine oder ungültige Identität | Beide POST-Routen mit an sich gültigem JSON, aber zusätzlichem unbekanntem Feld `farbe` oder `ownerId` | Jeweils `401 UNAUTHENTICATED` vor `400`; kein Datenzugriff und keine Mutation; mit `user-a` als Kontrollfall dagegen `400 VALIDATION_ERROR` |
| API-40 | A | Beide POST-Routen mit gültigem JSON-Body, aber ohne `Content-Type` | Jeweils `415 UNSUPPORTED_MEDIA_TYPE`; weder Trip noch Stopp wird angelegt |
| API-41 | A | Beide POST-Routen mit gültigem JSON-Body, aber `Content-Type: text/plain` oder `application/xml` | Jeweils `415 UNSUPPORTED_MEDIA_TYPE`; keine Datenmutation |
| API-42 | A | Beide POST-Routen mit `Content-Type: application/json`, aber leerem HTTP-Body (0 Bytes) | Jeweils `400 VALIDATION_ERROR`; keine Datenmutation |
| API-43 | Ohne oder ungültige Identität | Beide POST-Routen ohne/mit falschem `Content-Type` und zugleich leerem oder kaputtem Body | Jeweils `401 UNAUTHENTICATED` vor `415` und `400`; keine Mutation |
| API-44 | A | Beide POST-Routen mit `Content-Type: text/plain` und zugleich leerem oder syntaktisch fehlerhaftem JSON-Body | Jeweils `415 UNSUPPORTED_MEDIA_TYPE` vor `400`; keine Mutation |
| API-45 | A | Eigener Trip mit Stopps an Position `0,1,2`; zwei gültige Stopp-POSTs möglichst zeitgleich starten | Beide `201`, verschiedene Stopp-IDs, beide gespeichert, neue Positionen als Menge `{3,4}`, `GET` gibt aufsteigend `0..4` zurück; keine Zusage, welcher Request Position 3 erhält |
| API-46 | A | Auf leerem eigenem Trip acht gültige Stopp-POSTs zeitgleich starten | Achtmal `201`, acht verschiedene IDs, alle Stopps vorhanden, Positionen genau `0..7` ohne Duplikate oder Lücken; keine `409`/`500`-Fehler |
| API-47 | A und B | Parallele gültige Stopp-POSTs an zwei unterschiedlichen eigenen Trips von A und B | Jeder Trip hat seine eigene Positionsfolge beginnend bei `0`; keine fremden Stopps, keine global vermischten Positionsnummern |
| API-48 | A | Nach erfolgreichem parallelem Batch mit Positionen `0..7` weiteren gültigen Stopp sequenziell anlegen | `201`, neue Position `8`; bisherige Stopps bleiben unverändert und sortiert |
| API-49 | A | Zwei gültige und eine ungültige Stopp-Anfrage (z. B. Koordinate außerhalb erlaubten Bereichs) zeitgleich senden | Zwei `201`, einmal `400 VALIDATION_ERROR`; nur zwei neue Stopps gespeichert, fortlaufende eindeutige Positionen ohne Lücke; fehlerhafte Anfrage verändert Daten nicht |

**Wichtig:** Tests API-09, API-24, API-25 und **API-45 bis API-49** benötigen gezielt konfigurierbare Testumgebungen und ggf. einen eigenständigen Integrationslauf. Parallelitätstests müssen HTTP-Anfragen mit einem koordinierten Start auslösen und mehrfach wiederholen; bloß sequenzielles Ausführen erfüllt diese Fälle nicht. Das sind nicht automatisch schnelle Unit-Tests. Nicht jeder Test muss auf jedem Commit den teuren Neustart ausführen.

### 5.2 Zusätzliche Rahmenprüfungen (noch keine detaillierten Testskripte)

- **Unit-Tests:** Validierungsregeln, Positionierungslogik, Owner-Filter/Autorisierungsentscheidung unabhängig vom HTTP-Layer.
- **PostgreSQL-Integrationstests:** Relationen, Löschkaskade, echte Persistenz und Transaktionsverhalten.
- **Docker-Smoke-Test:** Build, Start, Health, API-Grundfunktion, geregeltes Stoppen.
- **CI:** Jeder PoC kann unabhängig geprüft werden; gemeinsame Vertragstests werden gegen beide Implementierungen ausgeführt.
- **Code-Review:** Kein Weglassen von `ownerId`-Filtern; Testidentitätsadapter strikt isoliert; keine Secrets im Repo.

## 6. Vergleichsbedingungen und Bewertung

- Framework-spezifische Implementierungen dürfen sich idiomatisch unterscheiden, **nicht jedoch fachlich oder im API-Verhalten**.
- Die beiden Implementierungen nutzen dieselbe PostgreSQL-Hauptversion, identisches logisches Schema, die gleiche Messhardware, dieselben CPU-/RAM-Limits und möglichst gleiche Testdaten.
- Zu protokollieren: Buildzeit, Imagegröße, Startzeit bis Healthcheck, RAM-Verbrauch, Antwortzeiten unter definierter kleiner Last, Teststabilität, Review-Korrekturen, Wartbarkeit und persönlicher Lernaufwand.
- Je Messung mehrere Wiederholungen; Warm-up/Cold-Start unterscheiden. Ergebnisse eines Mini-PoCs nicht als allgemeine Performance-Rankings präsentieren.
- **Pflicht-Gates vor einer Empfehlung:** gemeinsame Vertragstests bestehen, Besitzertrennung funktioniert, keine bekannten kritischen Sicherheitsmängel, lokale Builds reproduzierbar.
- **Vorläufige Gewichtung**, noch freizugeben: Portfolio/Arbeitsmarktrelevanz 25 %, Lernwert 25 %, Projekteignung 20 %, kostenlose Hosting-Eignung 15 %, Wartbarkeit 15 %.
- Eine endgültige Stackentscheidung bleibt ausdrücklich der Projektleitung vorbehalten.

## 7. Codex-Arbeitspakete – geplant, nicht implementiert

### SPIKE-000 – Gemeinsamen Backend-PoC-Vertrag finalisieren

**Ziel:** Ein frameworkneutraler, prüfbarer Vertrag, der *vor* dem Start der beiden Implementierungs-Spikes eingefroren wird.

**Teilaufgaben:**

1. Bestehende Projektdokumentation/`AGENTS.md` prüfen; vorliegende Version 0.2 als **Entwurf** einordnen.
2. Datenmodell einschließlich Lösch- und Positionsregeln sowie JSON-Schemas finalisieren.
3. Lokalen Testidentitätsadapter mit dem beschlossenen `X-PoC-User`-Header spezifizieren; Abschottung, Bedrohung und Abgrenzung dokumentieren.
4. API-Routen, Statuscodes, Fehler-JSON und Randfallregeln für beide Frameworks fixieren.
5. API-01 bis API-49 in reproduzierbare gemeinsame Testfälle mit eindeutigen Voraussetzungen, Aktionen und erwarteten Zuständen übersetzen (noch kein Anwendungscode).
6. PostgreSQL-Hauptversion, Testdatenbank-Lebenszyklus, Schema-Reproduzierbarkeit und Test-Reset vor Implementierung festlegen.
7. Gemeinsames frameworkneutrales HTTP-Testwerkzeug auswählen und begründen; Testorganisation für lokale Ausführung und spätere GitHub Actions planen.
8. Faire Messumgebung und Protokollvorlage definieren, Bewertungskriterien zur Freigabe vorlegen.
9. Endgültigen Vertragsentwurf der Projektleitung zur ausdrücklichen Freigabe vorlegen.

**Definition of Done für SPIKE-000:**

- [ ] Vertrag enthält klar festgelegte JSON-Schemas und Fehlersemantik für alle Endpunkte.
- [ ] Testidentitäten, Sicherheitsgrenzen und Besitzertrennung sind unmissverständlich beschrieben.
- [ ] Alle gemeinsamen Testfälle haben Setup, Request, Response und Zustandsassertion.
- [ ] DB-Version, Testisolierung und Testwerkzeug sind für beide PoCs identisch festgelegt.
- [ ] Docker-/CI-Prüfplan und Messprotokoll liegen vor.
- [ ] Offene Designentscheidungen sind sichtbar; nicht stillschweigend getroffen.
- [ ] Projektleitung hat die Spezifikation freigegeben.
- [ ] **Es wurde noch kein Spring-Boot-/NestJS-Anwendungscode geschrieben.**

**Erwartete Artefakte:** gemeinsame `BACKEND_POC.md` bzw. verlinkte PoC-Vertragsdokumente; Testfallmatrix; Entscheidungsprotokoll/ADR-Entwurf; spätere Issues SPIKE-001 und SPIKE-002 nach Freigabe.

### SPIKE-001 – Spring Boot (erst nach SPIKE-000)

Eigenständiger Branch/PR; gemeinsamer Vertrag, PostgreSQL, isolierter Identitätsadapter, Unit-/Integrations-/Vertragstests, Container und CI; Messungen protokollieren. Keine Zusatzfeatures.

### SPIKE-002 – NestJS (erst nach SPIKE-000)

Getrennter Branch/PR und unabhängige Umsetzung exakt desselben Vertrags; dieselben Test- und Messbedingungen. Keine Zusatzfeatures.

### SPIKE-003 – Vergleich / ADR (erst nach SPIKE-001 und SPIKE-002)

Unabhängiges Review, Messwerte und Lernaufwand vergleichen; Abweichungen und Einschränkungen offen darstellen; begründete Empfehlung zur Zustimmung vorlegen.

## 8. Offene Entscheidungen für SPIKE-000

1. **Technische Abschottung des beschlossenen lokalen Identitätsmechanismus** und genaue Fehlersemantik für fehlende oder unbekannte Headerwerte.
2. **Entschieden:** Unbekannte JSON-Felder und fehlerhaftes JSON: `400` (API-32 bis API-36); fehlender/ungültiger Testheader: `401` vorrangig (API-37 bis API-39); falscher/fehlender POST-Content-Type: `415`, leerer Body mit gültigem Content-Type: `400`, Fehlerpriorität `401` → `415` → `400` (API-40 bis API-44). **Weiter offen:** Behandlung zusätzlicher `Content-Type`-Parameter und einzelner Header-Randfälle. **Entschieden:** Gleichzeitige gültige Stopp-Erstellungen müssen mit eindeutigen lückenlosen Positionen und ohne Reihenfolgegarantie zwischen den Requests gelingen (API-45 bis API-49); konkrete technische Absicherung bleibt Implementierungsentscheidung.
3. PostgreSQL-Version/Image und gemeinsame Datenbankinitialisierung.
4. Frameworkneutrales API-Testwerkzeug und Test-Ausführungsplan (lokal/CI).
5. Konkrete Messwiederholungen und finale Bewertungsrubrik.

**Nächster Arbeitsschritt:** Entwurf 0.2 überprüfen, offene Punkte innerhalb von SPIKE-000 klären, Spezifikation freigeben. **Noch keine Implementierung.**
