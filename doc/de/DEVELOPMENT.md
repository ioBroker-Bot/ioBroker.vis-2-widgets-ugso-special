# Entwicklung und Releases

[Zurück zur Benutzerdokumentation](README.md)

`npm ci` installiert die im Lockfile festgelegten Abhängigkeiten.
`npm run release:verify` baut die Widgets und prüft sie mit der gemeinsamen
ioBroker-ESLint-/Prettier-Konfiguration, Unit-Tests und Paketvalidierung.
ESLint wird über die Peer-Abhängigkeiten dieser Konfiguration installiert.
`npm test` prüft zusätzlich alle elf Sprachen in einer temporären ioBroker-/VIS-2-
Installation und exportiert deren tatsächliche Objektstruktur. Vorhandene
ioBroker-Installationen und Projekte werden dabei nicht angefasst.

Die CI verwendet dafür den stabilen ioBroker js-controller 7.2.5.
Das ältere Testwerkzeug wählt unter Node.js 24 sonst einen Entwicklungsstand;
die Entwicklungsstände von Controller 8 führen die erwartete Einrichtung bei
der Installation nicht mehr aus.

Dependabot prüft npm und GitHub Actions monatlich zu versetzten Cron-Zeiten,
mit bis zu 15 offenen Vorschlägen je Bereich. Für npm-Versionsupdates gelten
sieben Tage Wartezeit; Hauptversionen der Node-Typdefinitionen werden bewusst
manuell aktualisiert. Vorschläge werden geprüft, getestet und manuell
zusammengeführt. Automatisches Zusammenführen bleibt absichtlich deaktiviert.

Für ein Release die Änderungen im englischen Changelog unter `WORK IN PROGRESS`
und die elf Übersetzungen in `io-package.json` unter der Zielversion vorbereiten.
`npm run release -- patch --dry --yes` zeigt den Plan an;
`npm run release -- patch --yes` erstellt anschließend den lokalen Release-Commit
und Tag. `@alcalzone/release-script` mit ioBroker-, Lizenz- und Review-Plugin
gleicht Versionen, Changelog und News ab, prüft Lizenzjahre und fordert eine
abschließende Diff-Prüfung an. Vor dem Commit wird `release:verify` ausgeführt.
Durch `noPush` erfolgt keine automatische Übertragung: Commit und Tag erst nach
der Prüfung pushen. Die bestehende offizielle ioBroker-Deployment-Action
veröffentlicht anschließend nur bei erfolgreichen CI-Prüfungen.
