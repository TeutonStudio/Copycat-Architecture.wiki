# Transformationen und Operatorfamilien

Stand: **22. November 2026**, öffentlich verfügbar mit **0.6.5**. Der gemeinsame Fachkern unterstützt die Transformation-Werte und die folgenden Operatoren. [Veröffentlichungsstand](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Entwicklungsstand) · [Graph öffnen](https://teutonstudio.github.io/.github/copycat/?editor=graph)

## Ein Wert, zwei Operatorfamilien

**Transformation** bündelt Spiegelung, Rotation und Position in einem gemeinsamen Wert. Verbinde seinen Ausgang mit der Operation **Transformieren** in der Familie **Copycat-Operator** oder **Segment-Operator**.

| Auswahl | Eingänge | Ergebnis |
| --- | --- | --- |
| **Transformation** | Spiegelung, Rotation und Position; Reihenfolge direkt im Knoten | Typisierter Transformation-Wert |
| **Copycat-Operator → Transformieren** | Copycat und Transformation | Transformierter Copycat |
| **Segment-Operator → Transformieren** | Segment und Transformation | Transformiertes Segment |

Im Knotenwähler gibt es eine Vorschaukarte je Operatorfamilie. **Transformieren** wird dort im Operationsdropdown gewählt; dafür gibt es keine zusätzlichen eigenen Auswahlkarten. Auch direkt am eingefügten Operator lässt sich die Operation wechseln. Passende Geometrie- und Parameterverbindungen bleiben dabei erhalten. Die gespeicherten nativen Operationskennungen bleiben lesbar.

Ein Transformation-Wert ist ein strukturierter Wert, kein gewöhnlicher X/Y/Z-Vektor. **Position** bleibt der Vektor für den Versatz. Ein nicht verbundener Transformation-Eingang am Operator reicht seine Geometrie unverändert weiter.

![Transformieren in beiden Operatorfamilien](https://raw.githubusercontent.com/wiki/TeutonStudio/Copycat-Architecture/images/graphstudio-transform-operator-families.jpg)

## Reihenfolge direkt im Knoten

Direkt auf der Karte des Wertknotens **Transformation** und in dessen Knotenwählervorschau wählt das Dropdown **Reihenfolge** die Ausführung von links nach rechts. **SRP** ist der Standard. S steht für Spiegeln, R für Rotieren und P für Positionieren; englisch entspricht S dem M in Mirror.

| Auswahl | Ausführung |
| --- | --- |
| **SRP** | Spiegeln → Rotieren → Positionieren |
| **SPR** | Spiegeln → Positionieren → Rotieren |
| **RSP** | Rotieren → Spiegeln → Positionieren |
| **RPS** | Rotieren → Positionieren → Spiegeln |
| **PRS** | Positionieren → Rotieren → Spiegeln |
| **PSR** | Positionieren → Spiegeln → Rotieren |

Die Anschlüsse am Knoten, die Verbindungsfelder und die Einstellungsabschnitte im Inspektor folgen derselben Reihenfolge. Bestehende Leitungen bleiben am zugehörigen Bestandteil: Ein Positionswert bleibt mit Position verbunden, auch wenn dieser Anschluss nach oben wandert. Benannte Gruppenanschlüsse behalten ihre Zuordnung.

Die Reihenfolge beeinflusst das Ergebnis. Beispielsweise wirkt ein Versatz vor einer Drehung auf eine andere Ausgangslage als derselbe Versatz danach. Die sechs Varianten werden deshalb tatsächlich in der gewählten Folge berechnet. Segmentdrehungen und -spiegelungen arbeiten wie die Einzeloperationen am lokalen Segmentkasten.

Jeder offene Bestandteil verwendet seine lokale Einstellung am Transformation-Knoten. Ein verbundener Wert ersetzt diese Einstellung; die zugehörigen lokalen Felder sind dann deaktiviert. Ohne aktive Spiegelung, mit 0° und Position `(0, 0, 0)` entsteht die **Identität**. Alte Transformation-Werte ohne gespeicherte Reihenfolge verwenden ebenfalls SRP. Bereits gespeicherte explizite Schrittlisten behalten ihre eigene Reihenfolge.

Das folgende Bild zeigt die frühere Inspektoranordnung; in 0.6.5 befindet sich die Reihenfolgeauswahl direkt auf der Knotenkarte.

![Frühere PRS-Einstellungen und entsprechend angeordnete Anschlüsse](https://raw.githubusercontent.com/wiki/TeutonStudio/Copycat-Architecture/images/graphstudio-transform-order.jpg)

## Spiegelachsen als Raster auswählen

Die Spiegelachsen- beziehungsweise Spiegelebenenauswahl nutzt die verfügbare Inspektorbreite als Raster. Wird die Seitenleiste breiter oder schmaler, ändert sich die Spaltenzahl. Innerhalb einer Liste mehrerer Spiegelungen belegt jede Ebenenauswahl die volle Zeilenbreite; die Knöpfe zum Umsortieren und Entfernen stehen darunter.

Jede Kachel zeigt die Ebene im Würfel und ihre Achsenbezeichnung. Die aktive Ebene ist markiert. Die Bezeichnungen wie **X+Y** oder **X−Y** geben die Normale der Ebene an; sie sind keine zusätzliche Ausführungsreihenfolge.

- **Maus:** die gewünschte Kachel anklicken.
- **Tab:** die aktive Kachel der Auswahl fokussieren.
- **Links/Rechts:** vorherige beziehungsweise nächste Kachel wählen.
- **Oben/Unten:** entsprechend der aktuellen Rasterspaltenzahl wechseln.
- **Home/End:** erste beziehungsweise letzte Ebene wählen.

Copycats unterstützen X/Y/Z sowie die diagonalen Ebenen. Segmentspiegelungen verwenden **X, Y oder Z**. Eine reine Größenänderung des Inspektors verändert die ausgewählte Ebene nicht.

![Spiegelachsenraster im Inspektor](https://raw.githubusercontent.com/wiki/TeutonStudio/Copycat-Architecture/images/graphstudio-mirror-grid.jpg)

## Position und Grenzen

Positionen verwenden **hB**: **16 hB = 1 Block**. Copycats bleiben innerhalb ihrer Blockzelle; eine unzulässige Zwischenlage wird abgewiesen. Bei Segmenten bleiben auch negative Ursprünge erhalten. Ein Versatz um einen Teil eines Blocks verteilt die exakte Copycat-Geometrie auf die betroffenen Zellen.

Normale Minecraft-Blöcke, explizite Luft und Segmente mit semantischen Öffnungen benötigen beim Positionieren ganze Blöcke, also Vielfache von 16 hB. Segmentrotationen verwenden die Weltachsen X/Y/Z und Vierteldrehungen.

## Kommutativ & Assoziativ und variable Anschlüsse

**Kommutativ & Assoziativ** ist eine Eigenschaft der Operation und kein frei umschaltbarer Schalter. Die zulässige Eingangsanzahl folgt dem Fachkatalog. Auch gerichtete Operationen können umsortierbare gleichartige Eingänge anbieten; bei einer Differenz verändert A/B-Tauschen das Ergebnis.

Die **Eingangsanzahl** steht direkt im Knoten und im Knotenwähler. Zum Umsortieren den rechtsbündigen runden Griff einer Eingangszeile ziehen oder mit **↑/↓** verschieben. Das ersetzt die frühere Inspektorliste. Leitungen, Materialzuordnungen, Segmentversätze und benannte Gruppenanschlüsse folgen dem Eingang. Instanzen einer gemeinsamen Gruppendefinition behalten ihre eigenen externen Quellen. Materialprioritäten können weiterhin von der Eingangsreihenfolge abhängen.

Für Copycat-Vereinigung und Copycat-Schnitt sind **0–16 Eingänge** möglich:

| Ohne verbundene Eingänge | Ergebnis |
| --- | --- |
| **Vereinigung** | Leerer Copycat |
| **Schnitt** | Vollblock |

Offene Anschlussplätze zählen nicht als Operand. Ein verbundener leerer Copycat zählt dagegen als Operand. Differenz bleibt eine gerichtete Operation mit A und B. Transformationen sind ebenfalls reihenfolgeabhängig; ihr Reihenfolgedropdown ist unabhängig von dieser Eigenschaft.

## Knotenwähler und Minimap

Der Knotenwähler zeigt die Knoten im gleichen Stil wie die Arbeitsfläche, mit Anschlussnamen, Farben und Operationsauswahl. Ein Klick markiert zunächst die Vorschau. **Ausgewählten Knoten in Kartenmitte einfügen** übernimmt sie; Ziehen aus der Vorschau platziert den Knoten an der gewünschten Stelle. Suche, Sortierung und Gruppierung sowie die Filter nach Kategorie, Ausgang und **Kommutativ & Assoziativ** helfen bei der Auswahl.

Die Minimap färbt Knoten nach ihrer Kategorie: Quellen und Referenzen, Copycats, Segmente, Gebäude und Räume, Flächen und Anordnungen, Werte und Berechnungen sowie Außenanlagen. Dieselben Kategorien verwenden die Farbmarkierungen bei der Gruppierung im Knotenwähler.

## Speichern, Austausch und Prüfung

Reihenfolge und Verbindungen bleiben beim Speichern, Duplizieren und in gespeicherten oder referenzierten Knotengruppen erhalten. Der Transformation-Wert und die beiden Transformieren-Operationen benötigen **Formgraph-Schema 7** beziehungsweise **Gebäudegraph-Schema 10**. Die äußeren Dokumentformate bleiben unverändert. Der öffentliche Fachkern 0.6.5 unterstützt diese Schemata und zusätzlich die neueren gemeinsamen Karten bis Gebäudegraphschema 14.

Ein [Beispielgraph mit gemeinsamem Transformation-Wert](https://raw.githubusercontent.com/wiki/TeutonStudio/Copycat-Architecture/examples/graphstudio-srp-transformations.json) verbindet beide Operatorfamilien und verwendet SRP. Er kann mit dem Fachkern 0.6.5 gelesen werden.

Eine historische [Momentaufnahme des öffentlichen Prüfmanifests vom 20. November](https://raw.githubusercontent.com/wiki/TeutonStudio/Copycat-Architecture/reference/studio-2026-11-20.json) hält den früheren Quellenstand fest. Für den aktuellen Stand gilt die [Momentaufnahme vom 22. November](https://raw.githubusercontent.com/wiki/TeutonStudio/Copycat-Architecture/reference/studio-2026-11-22.json).

Lokal geprüft wurden alle sechs Reihenfolgen gegen entsprechende Ketten einzelner Operatoren, der Erhalt typisierter Verbindungen, Speichern und erneutes Lesen, Knotengruppen, Segmentpositionen über Blockgrenzen, Operationswechsel sowie Maus- und Tastaturauswahl bei verschiedenen Rasterbreiten. Der Browserbuild und die JVM-/Browser-Austauschprüfungen waren erfolgreich. Der gemeinsame Stand ist als [v0.6.5](https://github.com/TeutonStudio/Copycat-Architecture/releases/tag/v0.6.5) veröffentlicht. Die Prüfungen ersetzen keine vollständige Minecraft-Clientabnahme.
