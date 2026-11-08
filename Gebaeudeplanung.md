# Gebäude am Architektentisch planen

[**Gebäudegraph im Browser öffnen**](https://teutonstudio.github.io/copycat-architect/?editor=building) · [Graphstudio-Anleitung und unterstützter Spielstand](https://github.com/TeutonStudio/copycat-architect/wiki/Graphstudio)

[Wiki-Start](https://github.com/TeutonStudio/copycat-architect/wiki/Home) · [Formeditor](https://github.com/TeutonStudio/copycat-architect/wiki/Formeditor) · [Beispiele und Import](https://github.com/TeutonStudio/copycat-architect/wiki/Beispiele-und-Import) · [Turtle-Bau](https://github.com/TeutonStudio/copycat-architect/wiki/Turtle-Bau) · [Fehlerhilfe](https://github.com/TeutonStudio/copycat-architect/wiki/Fehlerhilfe)

Am **Architektentisch** setzt du gespeicherte Copycat-Formen zu Wänden, Räumen und Stockwerken zusammen. Der fertige Entwurf enthält die Baupositionen und den Materialbedarf für einen Turtle-Auftrag. Diese Seite beschreibt den lokalen Entwicklungsstand **0.5.1** und verwendet den aktuellen Graphentwurf als Einstieg.

## Einen Entwurf beginnen

Stelle den Architektentisch auf und öffne ihn per Rechtsklick. Das **+ rechts unten** öffnet das Menü **Entwurf**. Wähle **Neuer Gebäudeentwurf mit Graph**. Der Startentwurf enthält bereits einen verbundenen Raum mit Boden, Decke und Stockwerk. Du kannst ihn schrittweise verändern. Gib oben einen Namen ein und verwende die Diskettentaste **Speichern**.

Die linken Randreiter öffnen **Graph**, **Bedienfeld**, **Grundriss**, **Module**, **Material** und **Bauen**. Im Graph blendet der rechte Reiter **Inspektor** die Eigenschaften des ausgewählten Knotens ein. Das Bedienfeld zeigt dieselben Definitionen in fünf Abschnitten: **Segmente**, **Räume**, **Stockwerke**, **Gebäude** und **Dach**. Ein Ansichtswechsel erhält den Entwurf.

Oben liegen **Zurück**, **Vor** und **Einpassen**. Mit **Strg+Z** und **Strg+Y** kannst du Änderungen rückgängig machen beziehungsweise wiederholen. Zahleneingaben werden erst nach gültiger Eingabe übernommen; **Esc** verwirft einen offenen Eingabedialog.

## Der aktuelle Gebäudegraph

Der Aufbau besteht aus mehreren wiederverwendbaren Quellen:

| Definition | Aufgabe |
| --- | --- |
| **Copycat** | Gespeicherte Form und Materialrolle auswählen |
| **Segmentanordnung** | Größe und Belegung einer rechteckigen Bauteilfläche festlegen |
| **Segment** | Anordnung mit einer oder mehreren Copycat-Quellen verbinden |
| **Raumgeometrie** | Innenfläche eines Raums im Blockraster bestimmen |
| **Raum** | Geometrie, Wände, Boden und Decke zusammenführen |
| **Stockwerk** | Räume als verschiebbare Instanzen anordnen |
| **Gebäude dieses Tisches** | Stockwerke als Erd-, Ober- und Untergeschosse verbinden |

Neue Knoten entstehen über das Rechtsklickmenü im Graph oder **+ Definition** im Bedienfeld. Ziehe ein Kabel vom Ausgang einer Quelle an einen passenden Eingang. Unpassende Anschlüsse nehmen das Kabel nicht an. Kopfzeilen verschieben Knoten; Rechts- oder Mittelziehen im Hintergrund verschiebt die Ansicht, das Mausrad zoomt. **Entf** entfernt ausgewählte Kabel oder zulässige Knoten. Das Gebäude-Ergebnis und **Leere Wand** bleiben erhalten.

## Segmente für Wände und Platten

Wähle zunächst an einer **Copycat**-Quelle eine gespeicherte Form und ihre Materialrolle. Eigene Formen erstellst du im [Formeditor](https://github.com/TeutonStudio/copycat-architect/wiki/Formeditor). Verbinde die Quelle mit einem **Segment** und dessen Eingang **Segmentanordnung** mit einer passenden Anordnung.

Die Anordnung legt **Länge** und **Höhe** fest. Ohne eigene Belegung wiederholt das Segment seine verbundenen Copycats automatisch zeilenweise. Mehrere Quellen können so beispielsweise abwechselnde Fassadenfelder bilden.

Für eine genaue Belegung öffnest du an der Anordnung **Copycat-Anordnung bearbeiten**. Das Format lautet:

```text
x,y,Copycatnummer,Drehung; x,y,Copycatnummer,Drehung
```

Beispiel: `0,0,1,0; 1,0,2,90` verwendet an zwei Positionen die erste und zweite Copycat-Quelle. Koordinaten beginnen bei null, Copycatnummern bei eins. Zulässige Drehungen sind **0, 90, 180 und 270 Grad**. Bei einer ausdrücklichen Belegung bleiben ausgelassene Zellen frei. Eine leere Liste schaltet zur automatischen Wiederholung zurück. Das kleine Raster zeigt die Belegung; bearbeitet wird sie über die Liste.

Ein Segment wird je nach Raumanschluss senkrecht als Wand oder waagerecht als Boden beziehungsweise Decke eingebaut: **Wand: XY · Boden/Decke: XZ**. Die zweite Anordnungskoordinate beschreibt bei einer Platte also die Tiefe.

Feste Wandsegmente müssen genau zur Breite und Höhe ihres Wandanschlusses passen. Boden und Decke benötigen das rechteckige **Außenmaß einschließlich Wandhülle**. Deshalb verwendet der Startraum mit **3 × 3 Innenzellen** eine **5 × 5** große Plattenanordnung. Wenn du den Raum vergrößerst, passe auch seine Segmente an. Bei unregelmäßigen Räumen werden Plattenzellen außerhalb der Raumhülle ausgelassen.

**Wandmuster** verbinden Segmente **Nebeneinander** oder **Übereinander**. Nebeneinander müssen die festen Höhen, übereinander die festen Längen übereinstimmen. Verschachtelte Muster sind möglich; feste Fenster werden dabei nicht gedehnt oder abgeschnitten.

## Räume im Grundriss zeichnen

Ein neuer Raum benötigt eine **Raumgeometrie**-Quelle. Über **Koordinatenliste bearbeiten** kannst du Innenzellen als `x,z; x,z; …` eingeben. Ein 2 × 2-Raum lautet beispielsweise `0,0; 1,0; 0,1; 1,1`. Im Quellenraster kannst du einzelne Zellen ebenfalls umschalten. **Raumgeometrie öffnen ↗** führt vom Raum zu seiner Quelle.

Für größere Änderungen ist der Reiter **Grundriss** praktischer. Wähle links den gewünschten Raum:

- **Linksklick** schaltet eine einzelne Innenzelle um.
- **Linksziehen** ergänzt ein Rechteck.
- **Rechtsklick oder Rechtsziehen** entfernt Zellen.
- **Mausrad** zoomt; **Mittelziehen** verschiebt die Ansicht.
- **Esc** verwirft eine laufende Zeichenaktion.

Während des Ziehens siehst du eine Vorschau. Erst das Loslassen übernimmt die Änderung als einen gemeinsamen Undo-Schritt. Ein Raum muss mindestens eine Zelle behalten, über gemeinsame Kanten verbunden bleiben und darf keine eingeschlossenen Löcher enthalten. Innenflächen verschiedener Räume dürfen sich nicht überlappen.

![Grundriss im kompakten Architektentisch](https://raw.githubusercontent.com/wiki/TeutonStudio/copycat-architect/images/architect-table-floorplan-compact.png)

*Der gemeinsame Grundriss und die Randreiter. Dieses Bild zeigt einen älteren Startentwurf; aktuelle Räume besitzen zusätzlich eine eigene Raumgeometrie-Quelle.*

Unter dem ausgewählten Raum listet der Inspektor alle Wandläufe mit Richtung und Breite auf. Wähle dort passende Segmentquellen sowie **Boden**, **Decke** und gegebenenfalls **Eckleisten-Copycat (optional)**. Die Kontur erzeugt die Wandanschlüsse automatisch. Neue Läufe erhalten zunächst **Leere Wand**; bestehende Zuordnungen bleiben möglichst erhalten.

**Leere Wand** passt sich jeder Wandgröße an und fordert freien Raum. Sie verbraucht keine Items und entfernt keine vorhandenen Weltblöcke. Die normale Wandhülle ist einen Block dick. Am Raum stehen außerdem Innenmaß, Außenmaß und Gesamthöhe.

Mehrere Räume können dieselbe Raumgeometrie verwenden. Eine Änderung dieser Quelle gilt dann für **alle abhängigen Räume**. Auch mehrere Instanzen derselben Raumdefinition teilen ihre Kontur.

## Stockwerke und Tischbezug

Öffne **Bedienfeld → Stockwerke** und wähle links ein Stockwerk. Ziehe seine Raumflächen im Raster an die gewünschte Position. Im kompakten Fenster wechseln **Eigenschaften** und **Räume verschieben** zwischen den Ansichten. X/Z lassen sich auch direkt eingeben. Verschieben verändert nur die gewählte Instanz und rastet auf ganze Blöcke ein.

Kompatible Copycat-Wände benachbarter Räume können dieselbe Blockzelle gemeinsam nutzen. Widersprüchliche Wand- und Freiraumforderungen verhindern den Bauplan. Die Innenflächen müssen frei bleiben.

Im Stockwerkraster erscheint der **Architektentisch als einzelner Block**. Ziehe diesen Marker oder ändere **Tisch X/Z**, um das Modell relativ zum geöffneten Tisch auszurichten. **Tisch Y** ist die Tischhöhe innerhalb des Gebäudemodells: Steht der Tisch auf Welthöhe 64 und ist Tisch Y = −2, liegt der Bauursprung auf Höhe 66. Die Drehung erfolgt um diesen Tischbezug und gilt für alle Stockwerke.

Verbinde Stockwerke am Gebäude mit **Erdgeschoss** und den zusätzlichen Ober-/Untergeschossanschlüssen. Dieselbe Stockwerkquelle darf mehrfach verwendet werden. Geschosse werden vom tiefsten Untergeschoss aufwärts gestapelt; passende gemeinsame Boden-/Deckenplatten werden zusammengeführt. Der Bauursprung bezeichnet die **tiefste konstruktive Schicht**.

## Dach und ältere Entwürfe

**Im aktuellen Aufbau sind Dachanordnung und das daran angeschlossene Dach noch Platzhalter.** Der Startentwurf lässt diesen Zweig deshalb unverbunden. Schließt du ihn am Gebäude an, entsteht kein baubarer Plan. Lass den Dachanschluss frei: Die oberste Decke schließt das Gebäude als Flachdach ab, ohne zusätzliche Dachplatte.

Bestehende ältere Graphen unterstützen weiterhin ihre eigenen Boden-/Deckenknoten und fertige Flach- beziehungsweise Treppensatteldächer. **Neues klassisches Gebäude** bietet ebenfalls den bisherigen Weg mit Grundriss, Modulen, Wandmustern, Platten und Dach. Die Modulwerkstatt dient diesen modulbasierten Entwürfen; sie ersetzt keine Segmentanordnung des aktuellen Graphen. Die Graphansicht klassischer Gebäude ist eine schreibgeschützte Übersicht. Passende Vorlagen findest du unter [Beispiele und Import](https://github.com/TeutonStudio/copycat-architect/wiki/Beispiele-und-Import).

## Materialien prüfen und weiterbauen

Unter **Material** weist du Rollen wie Wand oder Dach ihre Verkleidungsblöcke zu. **Gruppiert** übernimmt die gemeinsame Rolle einer Verarbeitung; **Separiert** erhält die Rollen der Quellen. Die Ergebnisvorschau und Kostenanzeige helfen bei der Kontrolle. Das Augensymbol gibt die transparente Weltvorschau frei. Unter **Bauen** kannst du diese auch nach dem Schließen eingeschaltet lassen.

Pro Gebäude sind **96 Graphknoten**, **16 Materialrollen**, **16 Räume je Stockwerk** sowie Erdgeschoss und jeweils **acht Ober-/Untergeschosse** möglich. Räume unterstützen bis zu **4.096 Innenzellen** zwischen −32 und 63 sowie höchstens 64 Wandläufe. Fehlende Quellen oder falsche Segmentmaße müssen vor dem Auftrag behoben werden; die [Fehlerhilfe](https://github.com/TeutonStudio/copycat-architect/wiki/Fehlerhilfe) erklärt typische Meldungen.

Speichere den geprüften Entwurf. Ursprung und Drehung im Reiter **Bauen** übernehmen die Tischausrichtung. Depot, Vorräte und Ausführung beschreibt [Mit einer Turtle bauen](https://github.com/TeutonStudio/copycat-architect/wiki/Turtle-Bau).
