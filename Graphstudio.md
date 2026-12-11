# GraphStudio

Copycat-Formen, Gebäude und Lua-Programme für CC:Tweaked verwenden einen gemeinsamen Browsereditor. Der Ergebnisknoten wählt die Ausgabe. Die Lua-Erzeugung ist experimentell.

[GraphStudio öffnen](https://teutonstudio.github.io/.github/copycat/?editor=graph) · [GraphStudio im Organisationsrepo](https://github.com/TeutonStudio/.github/tree/main/graphstudio) · [Kompatibilitätsmanifest](https://teutonstudio.github.io/.github/copycat/compatibility.json)

Beim Austausch mit Minecraft muss der installierte Modstand die verwendeten Knoten und Schemata lesen können.

## CC-Aeroworks und Pult-Demos

Der Entwicklungszweig `graphstudio/declarative-lua-rebuild` enthält den vollständigen öffentlichen Lua-Katalog von **CC-Aeroworks 1.6.0**. Er ergänzt die gemeinsame Palette um Pult-, Display-, Kanal-, Telemetrie- und Ereignisknoten. **CC-Aeroworks → Pult-Demos** öffnet 13 bearbeitbare Lua-Demos und sechs typisierte Beispiele. **42 aufs Pult** gibt es für verkabelte und für im Pult installierte Computer. [Quellstand mit Pult-Demos](https://github.com/TeutonStudio/.github/tree/graphstudio/declarative-lua-rebuild/graphstudio)

1. Ein Beispiel öffnen und den Schaltplan auf das eigene Pult abstimmen. Einen schreibenden Aufruf über eine Sequenz ausführen. Nachfolgende Knoten übernehmen seinen Wert über den passenden Rückgabeknoten.
2. **Lua exportieren** erzeugt die Datei für CraftOS. **Graphpaket für CCVisual** exportiert Karte, Einstiegspfad und Laufzeitanforderungen. **CCVisual 0.2.1** öffnet Graphpakete der Versionen 1 und 2.
3. Ein normales Lua-Programm auf dem Zielcomputer starten. Eine als **Display-Handler** gekennzeichnete Datei wie `touch-test.lua` am erweiterten Display binden.

Der Pages-Workflow veröffentlicht den Branch `main`. Beide Exportwege und der gebundene Touch-Handler sind im Minecraft-1.21.1-Client geprüft. [Pult-Anleitung, Screenshots und Prüfsummen](https://github.com/TeutonStudio/CC-Aeroworks/wiki/GraphStudio-und-CCVisual) · [CCVisual-Paketimport](https://github.com/TeutonStudio/CCVisual#graphstudio-pakete-und-lua-transfer)

## Einen Entwurf bearbeiten

1. **Bibliothek** in der Graph-Kopfzeile öffnen. Dort liegen Neu, Öffnen, Speichern, Speichern unter, Import, Export, Beispiele und die JSON-Arbeitskopie.
2. Am Ergebnis **Ausgabetyp**, **Erzeugungsmodus** und gegebenenfalls **Erzeugungsart** wählen. Neue Karten erzeugen den Standard-Copycat unmittelbar am Ergebnis. **Wert übernehmen** bietet den bisherigen einzelnen Werteingang.
3. Über **+ Knoten** einen Knoten auswählen, konfigurieren und einfügen oder aus seiner Vorschau auf die gewünschte Kartenposition ziehen.
4. Anschlüsse verbinden und das Ergebnis unter **Graph** oder einen Zwischenstand unter **Selektiert** prüfen. Weitere Geometrie- und Materialeinstellungen stehen im Inspektor.
5. Mit dem Stift den Graphnamen ändern. **Als vX speichern** erzeugt die nächste unveränderliche Version; spätere Änderungen betreffen den Entwurf.

[Direkte Ergebniserzeugung, Standardwerte und Referenzen](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio-Ergebnisse-und-Gruppen) · [Zahlen, Bedingungen und Dächer](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio-Zahlen-und-Daecher)

## Knotenwähler und Anschlüsse

Knotenwähler und Karte verwenden dieselbe Knotendarstellung. Der Knotenwähler verwaltet vollständige Entwürfe: Operation, Eingangsanzahl, Dachmodus, Flächenmodus, Transformationsreihenfolge und andere anschlussrelevante Einstellungen können vor dem Einfügen gewählt werden. Einfügen und Ziehen übernehmen die sichtbaren Einstellungen und Anschlüsse.

Suche, Sortierung, Gruppierung und Filter grenzen den Katalog ein. Ein Klick auf eine Vorschau wählt sie zunächst aus. Dropdowns verändern die Vorschau unmittelbar. Copycat- und Segmentoperationen sowie Positions- und Zahlenoperationen werden in ihren fachlichen Familien angeboten. Erzeugende Segmentoperationen gehören ebenfalls zum Segment-Operator.

Zum **Umsortieren von Anschlüssen** dient der rechtsbündige Kreis an einer umsortierbaren Eingangszeile. Er zeigt mit seiner Farbe beziehungsweise Füllung auch die Verbindung an. Ziehen ordnet den Eingang neu; **↑/↓** verschiebt den fokussierten Griff mit der Tastatur. Leitungen und zugehörige Daten folgen dem Eingang. Die Eingangsanzahl steht direkt im Knoten. Benannte Gruppenanschlüsse behalten ihre Kennungen.

Jede Graphänderung ist ein gemeinsamer Undo-/Redo-Schritt. Dazu gehören notwendige Trennungen inkompatibler Leitungen. **Strg+Z** führt zurück; **Strg+Y** oder **Strg+Umschalt+Z** wiederholt. Die reine Vorschaukonfiguration im Knotenwähler verändert den Graphen erst beim Einfügen.

## Karten, Knotengruppen und Versionen

Eine Karte mit mindestens einem **Gruppeneingang** gilt als Gruppe. Jeder Gruppeneingang wird in einer Referenzinstanz zum benannten typisierten Anschluss und darf eine Standardquelle besitzen. Die stabile Knotenkennung bleibt bei Umbenennung und Umsortierung gleich. Am Ergebnis wird die öffentliche Anschlussreihenfolge gespeichert.

**Als Karte öffnen** öffnet gespeicherte Definitionen, **Als Referenz einfügen** übernimmt ihre genaue Version. Auch Dachvorlagen sind referenzierbare Ergebnisse. Ein äußerer Argumentwert überschreibt die Standardquelle nur in dieser Instanz. Verschachtelte Referenzen sind möglich; rekursive Definitionen und Zyklen werden erkannt.

**Löschen …** bietet einzelne Versionen und den gesamten Eintrag an. Verwendete Versionen zeigen ihre Abhängigkeiten und sind gesperrt. Vor Browserwechsel oder größeren Umbauten eine **Sicherung** exportieren; ein einzelner Graphexport ersetzt keine vollständige Bibliothekssicherung.

## Fläche im 2D-Raster

**Fläche** bietet **Quadrat**, **Rechteck** und **Zeichnen** direkt auf der Karte. Quadrat hat einen Anzahl-Anschluss für die Seitenlänge, Rechteck zwei Anzahl-Anschlüsse. Abmessungen und Mindestgrößen werden am Flächenknoten festgelegt.

Im Zeichenraster stehen **Malen**, **Rechteck ziehen** und **Quadrat ziehen** bereit. Die Ziehvorschau zeigt die betroffene Fläche, bevor sie übernommen wird. Die mittlere Maustaste verschiebt die Ansicht. Ein Rasterfeld entspricht einem Block. Gültigkeit und Rückgängig/Wiederholen gehören zur Bearbeitung.

## Copycat auswählen: Grundformen und gespeicherte Formen

**Copycat auswählen** öffnet Grundformen und gespeicherte Formen mit Ordnerreitern, globaler Suche, Vorschaukacheln und genauer Versionswahl. Erst **Auswahl übernehmen** setzt die Quelle. Eine gespeicherte Form behält ihre genaue Version; spätere Speicherstände ersetzen sie nicht automatisch.

Eine als **Copycat** gespeicherte Graphkarte kann über die Bibliothek als typisierte Referenz verwendet werden. Dasselbe Prinzip gilt für andere logische Ergebnistypen. [Bibliothek und Sicherungen](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Materialbibliothek)

## Transformationen und Operatorfamilien

**Copycat-Operator** bietet Mengenoperationen, Rotieren, Spiegeln, Positionieren und Transformieren. **Segment-Operator** bietet Mengenoperationen, Rotieren, Spiegeln, Transformieren und erzeugende Segmentoperationen. **Positionsoperator** enthält Zusammenführen, Rechenoperationen und Zerlegen. **Zahlenoperator** unterscheidet Anzahl und Ganzzahl und bietet Betrag, Als Anzahl und Divisionsrest.

**Transformation** bündelt Spiegelung, Rotation und Position. Das Dropdown **Reihenfolge** steht direkt im Knoten, auch im Knotenwähler; Standard ist SRP. [Alle sechs Reihenfolgen](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio-Transformationen)

## Segmente rotieren und spiegeln

1. Ein Segment, Dach oder passendes Operatorergebnis als Quelle verbinden.
2. Im **Segment-Operator** Rotieren oder Spiegeln wählen.
3. X/Y/Z und einen Vierteldrehungswinkel beziehungsweise die Spiegelachse einstellen.
4. Unter **Selektiert** prüfen und den Segmentausgang weiterverwenden.

Copycat-Operatoren verarbeiten die genaue Geometrie in einer Blockzelle. Segmentoperatoren verarbeiten ganze Bauteile. Die Materialherkunft und der lokale Ursprung bleiben Teil des Werts. [Mengenoperationen und Grenzen](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Geplante-Segmentoperatoren)

## 2D-Raster für Anordnungen

| Knoten | Bearbeitung |
| --- | --- |
| Wandmuster | Segmentinstanzen in X/Y, X/Z oder Z/Y anordnen; Versatz und Drehung je Eingang |
| Geschoss mit Räumen | Räume in der X/Z-Draufsicht relativ zueinander platzieren |

Der **Geschoss**-Knoten bietet eine **3D-Vorschau** zum Betrachten und eine **2D-Anordnung** zur relativen Raumplatzierung. Die Ansichten verwenden dieselben Instanzen; die Raumquelle bleibt erhalten.

Im Raster den Eingang oder seine belegte Fläche wählen und ziehen. Pfeiltasten verschieben um einen Block; die mittlere Maustaste verschiebt die Ansicht. Ansichtswechsel behalten die gerade unsichtbare Koordinate. **Escape** verwirft eine laufende Ziehbewegung. **Anordnung übernehmen** prüft und speichert als gemeinsamen Undo-Schritt; ungültige Anordnungen werden nicht übernommen.

## 3D-Vorschau: Graph oder Selektiert

**Graph** zeigt das Ergebnis der Karte; eine Knotenauswahl ändert dieses Ziel nicht. **Selektiert** zeigt den gewählten Zwischenwert. Zahlen, Positionen, Booleanwerte und Dachvorlagen erhalten eine passende Wertanzeige. Ein Geschoss kann zusätzlich in seiner 2D-Anordnung bearbeitet werden.

Kontextabhängige Bauteile benötigen ihren Grundriss oder Gebäudekontext. Dächer in den neuen Flächenmodi funktionieren auch ohne Gebäude. Neue Schachtsegmente nennen ohne Gebäudekontext die verwendete Vorschauhöhe. Bei einem fehlerhaften Entwurf bezeichnet **Letzter gültiger Stand** ausdrücklich eine ältere erfolgreiche Vorschau desselben Ziels.

## Blockrand und Einheiten

**16 hB = 1 Block**. Einzelne Copycat-Formen zeigen einen Blockrahmen mit Marken bei 4, 8 und 12 hB. Die 8-hB-Marke ist kräftiger. Ganze Bauteile erhalten keinen Einzelblockrahmen.

Die Achsenbezeichnungen bleiben beim Drehen der Kamera gleich: **+X Ost**, **−X West**, **+Y oben**, **−Y unten**, **+Z Süd**, **−Z Nord**. Flächen-, Kanten- und Eckanschlüsse benennen ihre beteiligten Richtungen; innere Bereiche und zusammenfallende Gegenseiten sind ausdrücklich bezeichnet. [Einheiten und Ausrichtung](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Einheiten-und-Ausrichtung)

## Seitenleiste anpassen

Der senkrechte Griff verändert die Breite von Graph und Seitenleiste; der waagerechte Griff verändert das Verhältnis von Vorschau und Inspektor. Beide Griffe sind mit Tab und Pfeiltasten bedienbar; Home/End springen an die Grenzen. Doppelklick stellt das Standardverhältnis wieder her. Die Bereiche sind einzeln einklappbar; bei schmalen Fenstern stehen sie untereinander.

## Kompatibilität und Darstellung

Die Dateiformate und der Nachweis der **35 JVM–Browser–JVM-Austauschfälle** stehen im [Entwicklungsstand](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Entwicklungsstand). Ältere Graphen behalten ihre Regeln beim Öffnen. Neue Zahlenfunktionen benötigen Formgraphschema 9 beziehungsweise Gebäudegraphschema 13; neue Ergebnisse und Graphparameter benötigen Gebäudegraphschema 14. Unbekannte neuere Schemata werden abgewiesen.

Der Browser zeigt Geometrie mit Farben oder Texturvorschauen. Minecraft-Spezialrenderer, Modell-UVs, CTM, Animationen und Mod-Effekte werden dadurch nicht vollständig nachgebildet. Materialien werden über **Meine Bibliotheken** verwaltet. [Materialbibliothek](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Materialbibliothek)

Die [lokalen Darstellungskorrekturen vom 22. November](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio-Ergebnisse-und-Gruppen#lokale-darstellungskorrekturen-vom-22-november) betreffen Eingangsname und Vergleichsmenü und sind getrennt vom veröffentlichten Adapterstand dokumentiert.
