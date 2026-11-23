# Trip Visualizer

Trip Visualizer ist ein geplantes Mobile-First-PWA-Projekt zur Visualisierung und Dokumentation von Reisen. Es soll zugleich als professionelles Fullstack-Portfolio-Projekt dienen.

## Projektstand

Das Projekt befindet sich in der Planungsphase. Anforderungen, Architektur und Design werden schrittweise dokumentiert. Ein endgültiger Tech-Stack ist nicht festgelegt. Java/Spring Boot und TypeScript/NestJS werden später in getrennten Backend-Proofs-of-Concept verglichen.

Für diesen lokalen Vergleich ist PostgreSQL als Testdatenbank vorgesehen. `user-a` und `user-b` werden ausschließlich im PoC über `X-PoC-User` simuliert; dies ist keine produktive Authentifizierung. Docker und GitHub Actions gehören zu beiden PoCs; ein Cloud-Deployment ist für den PoC ausgeschlossen. Beide POST-Routen akzeptieren `application/json` und `application/json; charset=utf-8`. Der [Vertragsentwurf 0.3 und die Entscheidungsvorlage](docs/architecture/README.md) werden vor der Backend-Implementierung geprüft und ausdrücklich freigegeben.

## Repository-Struktur

- [`docs/`](docs/README.md): Anforderungen, Entscheidungen und Initialisierung
- [`.github/ISSUE_TEMPLATE/`](.github/ISSUE_TEMPLATE/): Vorlagen für User Stories und technische Aufgaben
- [`experiments/backend-poc/`](experiments/backend-poc/README.md): Platz für spätere, getrennte Backend-Vergleiche
- [`AGENTS.md`](AGENTS.md): Regeln für KI-gestützte Beiträge

## Nächste Schritte

Die noch ausstehenden Anforderungen werden aus den vorhandenen Projektinformationen übernommen und geprüft. Danach können offene Entscheidungen dokumentiert, die Backend-PoCs geplant und die Umsetzung in kleinen, überprüfbaren Schritten begonnen werden.
