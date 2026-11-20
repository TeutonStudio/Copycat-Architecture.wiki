# Transformationen und Operatorfamilien

**Dokumentationsstand: 20. November 2026.** Dieses Kapitel beschreibt die lokal geprüfte Erweiterung des Organisations-Graphstudios. Der öffentliche Browser verwendet laut [Prüfmanifest](https://teutonstudio.github.io/.github/studio.json) am 20. November 2026 den Fachkern `557689c3394747c5474eb492df7da918c687d212`: Formgraph-Schema bis 6, Gebäudegraph-Schema bis 9. Er enthält den neuen Wert **Transformation** noch nicht. Die folgenden Neuerungen benötigen den erweiterten Fachkern. [Veröffentlichungsstand und Kompatibilität](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Entwicklungsstand)

**Öffentlich verfügbar seit 20. November 2026:** Das responsive Spiegelachsenraster und die [Flächenwerkzeuge Malen, Rechteck ziehen und Quadrat ziehen](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio#fläche-im-2d-raster) sind im öffentlichen Editor veröffentlicht. Der Transformation-Wert und seine sechs Reihenfolgen bleiben der hier beschriebene lokale Entwicklungsstand.

## Ein Wert, zwei Operatorfamilien

**Transformation** bündelt Spiegelung, Rotation und Position in einem gemeinsamen Wert. Verbinde seinen Ausgang mit der Operation **Transformieren** in der Familie **Copycat-Operator** oder **Segment-Operator**.

| Auswahl | Eingänge | Ergebnis |
| --- | --- | --- |
| **Transformation** | Spiegelung, Rotation und Position; Reihenfolge nach Auswahl im Inspektor | Typisierter Transformation-Wert |
| **Copycat-Operator → Transformieren** | Copycat und Transformation | Transformierter Copycat |
| **Segment-Operator → Transformieren** | Segment und Transformation | Transformiertes Segment |

Im Knotenwähler gibt es eine Vorschaukarte je Operatorfamilie. **Transformieren** wird dort im Operationsdropdown gewählt; dafür gibt es keine zusätzlichen eigenen Auswahlkarten. Auch am eingefügten Operator und im Inspektor lässt sich die Operation wechseln. Passende Geometrie- und Parameterverbindungen bleiben dabei erhalten. Die gespeicherten nativen Operationskennungen bleiben lesbar.

Ein Transformation-Wert ist ein strukturierter Wert, kein gewöhnlicher X/Y/Z-Vektor. **Position** bleibt der Vektor für den Versatz. Ein nicht verbundener Transformation-Eingang am Operator reicht seine Geometrie unverändert weiter.

![Transformieren in beiden Operatorfamilien](https://raw.githubusercontent.com/wiki/TeutonStudio/Copycat-Architecture/images/graphstudio-transform-operator-families.jpg)

## Reihenfolge im Inspektor

Am Wertknoten **Transformation** wählt das Dropdown **Reihenfolge** die Ausführung von links nach rechts. **SRP** ist der Standard. S steht für Spiegeln, R für Rotieren und P für Positionieren; englisch entspricht S dem M in Mirror.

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

![PRS im Inspektor und entsprechend angeordnete Anschlüsse](https://raw.githubusercontent.com/wiki/TeutonStudio/Copycat-Architecture/images/graphstudio-transform-order.jpg)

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

**Kommutativ & Assoziativ** ist eine einzige Eigenschaft der Operation. Sie kennzeichnet, dass die Eingangsanzahl im erlaubten Bereich variabel und die Reihenfolge für die Berechnung unerheblich ist. Nur solche Operationen erhalten im Inspektor die umsortierbare Anschlussliste. Die Eigenschaft wird durch die Operation bestimmt und ist kein frei umschaltbarer Schalter je Instanz.

Die Liste bietet **+**, **↑**, **↓** und **×**. Ihre Zeilen benötigen keine zusätzlichen Einzelüberschriften oder Rahmen. Beim Umsortieren folgen Leitungen, Eingangszuordnungen, Materialzuordnungen, Segmentversätze und benannte Gruppenanschlüsse dem jeweiligen Eingang. Instanzen einer gemeinsamen Gruppendefinition behalten ihre eigenen externen Quellen. Materialprioritäten können weiterhin von der Eingangsreihenfolge abhängen.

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

Reihenfolge und Verbindungen bleiben beim Speichern, Duplizieren und in gespeicherten oder referenzierten Knotengruppen erhalten. Der Transformation-Wert und die beiden Transformieren-Operationen benötigen **Formgraph-Schema 7** beziehungsweise **Gebäudegraph-Schema 10**. Die äußeren Dokumentformate bleiben unverändert. Der öffentliche Fachkern aus dem oben genannten Prüfmanifest kann diese neuen Graphen noch nicht lesen.

Ein [Beispielgraph mit gemeinsamem Transformation-Wert](https://raw.githubusercontent.com/wiki/TeutonStudio/Copycat-Architecture/examples/graphstudio-srp-transformations.json) verbindet beide Operatorfamilien und verwendet SRP. Er benötigt den erweiterten Fachkern.

Eine [Momentaufnahme des öffentlichen Prüfmanifests vom 20. November](https://raw.githubusercontent.com/wiki/TeutonStudio/Copycat-Architecture/reference/studio-2026-11-20.json) hält den oben genannten öffentlichen Quellenstand und seine unterstützten Knotentypen fest.

Lokal geprüft wurden alle sechs Reihenfolgen gegen entsprechende Ketten einzelner Operatoren, der Erhalt typisierter Verbindungen, Speichern und erneutes Lesen, Knotengruppen, Segmentpositionen über Blockgrenzen, Operationswechsel sowie Maus- und Tastaturauswahl bei verschiedenen Rasterbreiten. Der Browserbuild und die JVM-/Browser-Austauschprüfungen waren erfolgreich. Das ist kein Nachweis eines neuen Modreleases.
