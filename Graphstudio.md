# Graphstudio

[**Graph öffnen**](https://teutonstudio.github.io/.github/copycat/?editor=graph) · [Startseite](https://teutonstudio.github.io/.github/) · [Öffentliches Prüfmanifest](https://teutonstudio.github.io/.github/studio.json)

**Veröffentlichter Browserstand · geprüft am 20. November 2026:** Ein gemeinsamer Graph erlaubt alle Knoten. Am **Ergebnis** wird der Ausgabetyp der Karte gewählt, zum Beispiel Copycat, Anzahl, Position, Fläche, Segment, Dach, Gebäude oder Garten. Frühere Form- und Gebäudeadressen öffnen ebenfalls diese Arbeitsfläche. [Prüfbericht und Grenzen](https://github.com/TeutonStudio/.github/blob/main/graphstudio/reports/graph-cards-area-2026-11-15.md) · [Quellenstand und Bedienung](https://github.com/TeutonStudio/.github/tree/main/graphstudio).

Der Browser verwendet den veröffentlichten Fachkerncommit `557689c3394747c5474eb492df7da918c687d212` auf Basis 0.6.4. Ein neues Modrelease wurde dabei nicht erstellt; für den Austausch gilt der tatsächlich installierte Modstand. Das Prüfmanifest weist den genauen Quellenstand, Adapterfingerabdruck und die Austauschprüfungen aus.

## Neue Transformationen und Bedienung

Die lokal geprüfte Erweiterung vom **20. November 2026** ergänzt den Wert **Transformation**, **Transformieren** in den Copycat- und Segment-Operatorfamilien, die sechs wählbaren Reihenfolgen mit **SRP** als Standard und variable Anschlusslisten für **Kommutativ & Assoziativ**. Die Minimap verwendet Kategoriefarben.

Die [Anleitung mit Bildern und Beispielgraph](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio-Transformationen) beschreibt Bedienung und Grenzen. Der oben genannte öffentliche Fachkern enthält den neuen Transformation-Wert noch nicht; die Erweiterung benötigt Formgraph-Schema 7 beziehungsweise Gebäudegraph-Schema 10.

## Einen Entwurf bearbeiten

1. **Bibliothek** in der Graph-Kopfzeile öffnen. Dort liegen Neu, Öffnen, Speichern, Speichern unter, Import, Export, Beispiele und die JSON-Arbeitskopie.
2. Am Ergebnisknoten den **Ausgabetyp** wählen. Alle Knotenfamilien stehen in derselben Karte zur Verfügung; Verbindungen werden nach ihren Porttypen geprüft.
3. Knoten einfügen, verbinden und im Inspektor bearbeiten. **Copycat auswählen** öffnet Grundformen sowie gespeicherte Formen mit Ordnerreitern, globaler Suche, Vorschaukacheln und genauer Versionswahl.
4. Der Stift in der Kopfzeile ändert den Namen. **Ungespeichertes** ist der bearbeitbare Entwurf; **Als vX speichern** legt die nächste unveränderliche Version an. Gespeicherte Versionen lassen sich betrachten und ihre Knoten zur Ansicht verschieben; strukturelle Änderungen erfolgen am Entwurf.
5. **Strg+Z / Strg+Umschalt+Z** führt Änderungen zurück beziehungsweise wieder aus. Mehrfachauswahl zeigt gemeinsame Aktionen im Inspektor. JSON wird in einer getrennten Arbeitskopie geprüft; Abbrechen verändert den Entwurf nicht.

## Karten, Knotengruppen und Versionen

Die Bibliothek zeigt pro gespeicherter Identität einen Eintrag. Die Auswahl daneben bestimmt die genaue Version. **Als Karte öffnen** öffnet auch eine Knotengruppe als eigene Karte. **Als Referenz einfügen** setzt die gewählte Version als typisierten Knoten in die aktuelle Karte; eine Referenz auf dieselbe Karte ist gesperrt.

**Löschen …** öffnet einen eigenen Dialog. Dort können eine Version oder der gesamte Eintrag gewählt werden. Verwendete Versionen zeigen ihre Abhängigkeiten und sind nicht löschbar; auch der gesamte Eintrag ist gesperrt, sobald eine seiner Versionen verwendet wird. Eigenständige eingebettete Kopien bleiben erhalten.

Vor Browserwechsel oder größeren Umbauten eine **Sicherung** exportieren. Ein einzelner Graph-JSON-Export ersetzt keine vollständige Bibliothekssicherung.

## Fläche im 2D-Raster

**Fläche** bietet die parametrischen Flächenformen **Quadrat** und **Rechteck** sowie das freie Raster **Anklicken**. Quadrat verwendet einen Anzahl-Eingang für beide Seiten, Rechteck zwei für X und Z, das freie Raster keinen.

**Öffentliche Aktualisierung vom 20. November 2026:** Unter **Bedienung → Zeichenwerkzeug** stehen **Malen**, **Rechteck ziehen** und **Quadrat ziehen** zur Auswahl. Die Wahl eines Werkzeugs übernimmt eine bisher über Anzahlen definierte Fläche ins freie Raster und erhält die belegten Zellen.

| Werkzeug | Bedienung |
| --- | --- |
| **Malen** | Zellen anklicken oder übermalen. Auf einer belegten Zelle beginnen, um einen Bereich zu löschen. |
| **Rechteck ziehen** | Linke Maustaste halten und die gegenüberliegende Ecke ziehen; beim Loslassen die Vorschau übernehmen. |
| **Quadrat ziehen** | Wie beim Rechteck; beide Seiten bleiben gleich lang. |

**Alt** entfernt den gezogenen Bereich. **Escape** verwirft den aktuellen Strich. Ein kompletter Ziehvorgang ist ein einzelner Rückgängig-Schritt; **Strg+Z** funktioniert auch bei fokussiertem Raster. Die Vorschau hinterlässt beim Verkleinern eines Rechtecks keine Spur. Höchstens 16384 Zellen und X/Z von −128 bis 127 sind zulässig.

Pfeiltasten bewegen die aktive Zelle, die Leertaste schaltet sie um. Die mittlere Maustaste verschiebt das Raster. Vergrößern, Verkleinern und Einpassen betreffen die Ansicht. 1 Zelle entspricht 1 Block.

![Quadrat ziehen im Flächenraster](https://raw.githubusercontent.com/wiki/TeutonStudio/Copycat-Architecture/images/graphstudio-area-tools.jpg)

## Spiegelachsenraster

Die öffentliche Aktualisierung vom 20. November verwendet für Spiegelungen ein Raster nach verfügbarer Inspektorbreite. Die Ebenenauswahl belegt die ganze Zeilenbreite; Reihenfolge- und Entfernenknöpfe liegen darunter. Die Kacheln zeigen Würfelvorschau, Achsenbezeichnung und aktive Auswahl. Pfeiltasten folgen dem Raster, Home/End wählen die erste beziehungsweise letzte Ebene. Auch die Spiegeloperation einer Operatorfamilie verwendet diese Auswahl.

[Prüfbericht mit Bildern](https://github.com/TeutonStudio/.github/blob/main/graphstudio/reports/mirror-grid-area-tools-2026-11-20.md) · [Pages-Deployment](https://github.com/TeutonStudio/.github/actions/runs/44762622329)

## Dynamische Segmente und Dächer

Segmentquellen können einzelne Achsen dynamisch erhalten. Eine dynamische Quelle besitzt nur den Eingang für ihr Inneres. Segmentoperatoren übernehmen die dynamischen Richtungen; erst der verwendende Knoten bestimmt die benötigte Größe. Neue adaptive Dachknoten verwenden Quellen für Dachfläche, First, innere Ecke, äußere Ecke und Wandsegment. Nicht belegte Quellen verwenden die native Dachgeometrie. Ältere gespeicherte Dachknoten behalten ihre bisherige Anschlussbelegung.

> **Zu den folgenden Fachbeschreibungen:** Einige Abschnitte verwenden noch die früheren Begriffe Formgraph und Gebäudegraph sowie ältere Menübezeichnungen. Heute werden beide in derselben Karte bearbeitet. Die aktuellen Dateiaktionen liegen unter **Bibliothek**; das Prüfmanifest bestimmt die unterstützten Schemata.

## Copycat auswählen: Grundformen und gespeicherte Formen

**Status: im Live-Graphstudio verfügbar.** Die folgenden Schritte gelten für den veröffentlichten Auswahldialog; der Einzeldatei-Import bleibt zusätzlich verfügbar.

**Copycat auswählen** öffnet im Browser einen Auswahldialog. Die Schaltfläche steht in der Werkzeugleiste und im Inspektor der Formquellen **Grundform** (`INPUT`) und **Gespeicherter Copycat** (`SAVED`) sowie der Gebäudequelle **Copycat-Referenz** (`COPYCAT`). Ist eine solche Quelle ausgewählt, ersetzt die Übernahme ihren Inhalt. Ohne ausgewählte Quelle legt **Copycat auswählen** in der Werkzeugleiste beim Bestätigen einen neuen Quellknoten an.

| Reiter | Inhalt |
| --- | --- |
| **Grundformen** | 19 Standardformen einschließlich **Dachvorlage**, jeweils mit gerenderter Geometrievorschau. |
| **Gespeicherte Formen** | Persönliche Formgraphen mit der Herkunft **Meine gespeicherten Formen** sowie Formen der geladenen Bibliothek mit ihrem Versionsschlüssel. |

Unter **Formen suchen** nach Name oder Bibliotheksreferenz suchen. Eine Karte markieren und die berechnete Geometrie in der größeren Vorschau prüfen: Ziehen dreht die Ansicht, Scrollen zoomt. Erst **Auswahl übernehmen** ändert den Graphen. **Abbrechen** oder **Escape** schließt den Dialog ohne Änderung, auch wenn zuvor eine andere Karte markiert wurde. Nicht auswertbare Formen zeigen eine Fehlermeldung und können nicht übernommen werden.

Gespeicherte Formen übernehmen ihre Geometrie mit den Materialgruppen. Eine neue Auswahl setzt die zusätzlichen Drehwerte des Quellknotens zurück, damit seine Ausrichtung der Dialogvorschau entspricht. Nachgeschaltete Dreh- und Spiegelknoten bleiben erhalten. Bei Grundformen können Größe und Ausrichtung anschließend im Formgraph-Inspektor angepasst werden.

Im Formgraphen kann dieselbe Quelle zwischen Grundform und gespeicherter Form wechseln: Der Knoten wird entsprechend `INPUT` oder `SAVED`; seine ID und vorhandene Verbindungen bleiben erhalten. Im Gebäudegraphen bleibt er eine Copycat-Referenz. Eine Bibliotheksform übernimmt dort ihren bestehenden Versionsschlüssel; persönliche Formgraphen und Grundformen werden als feste Version in die Referenzbibliothek des Gebäudeentwurfs aufgenommen.

## Gespeicherte Formen im Gebäude verwenden

1. Eine Karte mit Ausgabetyp **Copycat** verbinden, benennen und als Version speichern.
2. Die Zielkarte öffnen und über **Bibliothek** die gespeicherte Form und ihre genaue Version auswählen.
3. **Als Referenz einfügen** setzt einen Copycat-Ausgang in die Zielkarte. Diesen mit einem Copycat-Operator oder dem passenden Segment-Eingang verbinden. **Selektiert** zeigt das lokale Ergebnis.

Eine Referenz behält ihre genaue Version; spätere Speicherstände ersetzen sie nicht automatisch. Verwendete Versionen sind im Löschdialog gesperrt. Für den Minecraft-Import müssen die benötigten Bibliotheksversionen im installierten Mod verfügbar sein.

## Alle sechs Operationen für Copycats und Segmente

Im veröffentlichten Gebäudegraphen stehen alle sechs Operationen für beide Wertarten bereit:

| Operation | Copycat-Knoten | Segmentknoten |
| --- | --- | --- |
| Rotieren | `COPYCAT_ROTATE` | `SEGMENT_ROTATE` |
| Spiegeln | `COPYCAT_MIRROR` | `SEGMENT_MIRROR` |
| Vereinigung | `COPYCAT_UNION` | `SEGMENT_UNION` |
| Schnitt | `COPYCAT_INTERSECTION` | `SEGMENT_INTERSECTION` |
| Differenz A − B | `COPYCAT_DIFFERENCE` | `SEGMENT_DIFFERENCE` |
| Symmetrische Differenz | `COPYCAT_SYMMETRIC_DIFFERENCE` | `SEGMENT_SYMMETRIC_DIFFERENCE` |

Copycat-Operatoren bearbeiten die Geometrie innerhalb einer Blockzelle und liefern wieder Copycat-Werte. Segmentoperatoren bearbeiten ein vollständiges Bauteil und liefern wieder Segmentwerte. Beide Familien lassen sich jeweils weiter verbinden: etwa **Copycat-Referenz → Copycat rotieren → Copycat-Differenz → Wandsegment → Segment spiegeln**.

Rotation verwendet die Weltachsen **X, Y oder Z** und **0°, 90°, 180° oder 270°**. Spiegelung verwendet eine mittige Ebene mit X, Y oder Z als Normale. Beim Segment wählt **Nur Blockpositionen spiegeln**, ob nur die Blockanordnung oder zusätzlich die Copycat-Geometrie in jeder Zelle gespiegelt wird; standardmäßig wird beides gespiegelt. Die Spiegelebene wird im Inspektor über eine kleine Vorschau gewählt.

Vereinigung, Schnitt und symmetrische Differenz erlauben **2–16 Eingänge**, die Differenz genau **A und B**. **A / B tauschen** kehrt die Abzugsrichtung um. Symmetrische Differenz verwendet ungerade Überdeckung: Zwei identische Eingänge verschwinden, drei identische Eingänge bleiben erhalten. Leere Zwischenergebnisse können weiterverarbeitet werden. **Separiert** erhält die Materialherkunft; **Gruppiert** verwendet die gewählte gemeinsame Gebäuderolle.

**Wandmuster** (`PATTERN`) setzt Segmente in Reihenfolge zusammen. Für das boolesche Zusammenführen überlagerter Geometrien **Segment-Vereinigung** verwenden. Details, insbesondere zum Schneiden normaler Vollblöcke und semantischer Segmente, stehen bei den [booleschen Segmentoperatoren](https://github.com/TeutonStudio/copycat-architect/wiki/Geplante-Segmentoperatoren).

## Segmente rotieren und spiegeln

**Status: im nativen Fachkern und im Live-Graphstudio vorhanden.** Die folgenden Schritte gelten für den [veröffentlichten Stand](https://github.com/TeutonStudio/copycat-architect/commit/2fbafbdc3fcead5dfc512ae94162630b4c7ebbba).

1. Ein **Wandsegment** (`SEGMENT`), **Wandmuster** (`PATTERN`) oder das Ergebnis einer booleschen Segmentoperation als Quelle verwenden.
2. **Segment rotieren** (`SEGMENT_ROTATE`) oder **Segment spiegeln** (`SEGMENT_MIRROR`) einfügen und die Quelle mit `in:0` verbinden.
3. Zum Rotieren **X**, **Y** oder **Z** und **0°, 90°, 180° oder 270°** wählen. Die Drehung verändert die Blockpositionen und die Ausrichtung der enthaltenen Copycat-Formen gemeinsam. X und Z können ein stehendes Segment in eine liegende Anordnung drehen.
4. Zum Spiegeln die Normale der Spiegelebene **X**, **Y** oder **Z** wählen. Ohne **Nur Blockpositionen spiegeln** werden sowohl die Anordnung als auch die Copycat-Formen gespiegelt. Mit dieser Option wechseln nur die Zellpositionen; die Formen selbst behalten ihre Ausrichtung.
5. Unter **Selektiert** das Ergebnis prüfen. Der Ausgang bleibt ein **Segmentwert** und kann beispielsweise in weitere Segmentoperationen oder einen passenden Raumanschluss fließen.

Beispiel: **Wandsegment → Segment rotieren (Y, 90°) → Segment spiegeln (X) → Segment-Differenz**. Die Bearbeitung des vollständigen Bauteils erfolgt dabei an den Segmentknoten; die einzelnen Quellen müssen dafür nicht separat transformiert werden. [Segmentrotation nachschlagen](https://github.com/TeutonStudio/copycat-architect/wiki/Knoten-Gebaeudegraph#segment_rotate) · [Segmentspiegelung nachschlagen](https://github.com/TeutonStudio/copycat-architect/wiki/Knoten-Gebaeudegraph#segment_mirror)

## 2D-Raster für Anordnungen

**Status: im Live-Graphstudio verfügbar.** Diese Browserfunktion ergänzt die getrennten Raster im Minecraft-Editor.

| Knoten | Raster und Bearbeitung |
| --- | --- |
| **Wandmuster** (`PATTERN`) | Angeschlossene Segmente räumlich anordnen. **Vorne · X/Y**, **Oben · X/Z** und **Seite · Z/Y** zeigen dieselbe Anordnung aus drei Richtungen. Pro Eingang sind X/Y/Z-Versatz sowie Drehachse und Vierteldrehung einstellbar. |
| **Geschoss** (`STOREY`), Zusammensetzung **Aus Räumen** | Angeschlossene Rauminstanzen in der X/Z-Draufsicht platzieren. Die Raumquelle bleibt erhalten; jeder Eingang hat seinen eigenen Versatz. |

Alle Eingänge zuerst mit gültigen Quellen verbinden. Im Inspektor **2D-Raster** öffnen, den gewünschten **Eingang** wählen oder seine belegte Fläche anklicken und ziehen. Eine Zelle entspricht **1 Block = 16 hB**. Die **Pfeiltasten** bewegen den markierten Eingang um einen Block. Bei einer Vorder- oder Seitenansicht liegt positives Y nach oben. Ein Ansichtswechsel erhält die dritte, gerade unsichtbare Koordinate.

**X/Y/Z · Blöcke** erlauben genaue Versätze; im Raumraster sind nur X/Z veränderbar. Segmentversätze liegen zwischen −128 und 128, Raumversätze zwischen −64 und 64 Blöcken. Wiederholt angeschlossene Quellen lassen sich pro Eingang getrennt platzieren. Beim Wandmuster startet das Raster mit der bisherigen Reihenfolge; die erste Übernahme speichert die expliziten `transforms` mit `patternAxis=transform`.

Die mittlere Maustaste verschiebt die Ansicht. **Vergrößern**, **Verkleinern** und **Einpassen** ändern nur die Darstellung. **Escape** verwirft eine laufende Ziehbewegung. **Verwerfen** entfernt alle noch nicht übernommenen Rasteränderungen. Erst **Anordnung übernehmen** prüft das Ergebnis und speichert es als einen Schritt in der gemeinsamen Rückgängig-/Wiederholen-Historie. Fehlerhafte Anordnungen zeigen eine Meldung und werden nicht übernommen. Der JSON-Export bewahrt Versätze und Segmentdrehungen im vorhandenen Minecraft-Format.

## 3D-Vorschau: Graph oder Selektiert

| Auswahl | Darstellung |
| --- | --- |
| **Graph** | Das endgültige Ergebnis des Formgraphen beziehungsweise das vollständige Gebäude. Die Knotenauswahl verändert dieses Vorschauziel nicht. |
| **Selektiert** | Das Zwischenergebnis des angeklickten Knotens. Eine Standardquelle kann deshalb angezeigt werden, obwohl der Ergebnisknoten noch nicht verbunden ist. |
| Selektiert, aber kein Knoten gewählt | Aufforderung zur Knotenauswahl; es wird kein Gebäude-Endergebnis als Ersatz ausgegeben. |
| Rotationswert | Achse und Winkel; dieser Port liefert keine Geometrie. |

Copycat-Quellen und Segmente werden lokal angezeigt, Räume und Stockwerke als eigene Teilpläne. Boden und Decke benötigen ihren Grundriss: Der Browser verwendet den ersten angeschlossenen Raum beziehungsweise ein direkt aus Wänden aufgebautes Stockwerk und benennt den Kontext. Das ausgewählte Dach wird im Kontext des obersten Geschosses ausgewertet. Ohne den benötigten Kontext wird eine Meldung gezeigt.

Bei einem ungültigen Entwurf bezeichnet **Letzter gültiger Stand** ausdrücklich die ältere Vorschau desselben Ziels. Sie ist kein Beleg, dass der aktuelle Entwurf gebaut werden kann.

## Blockrand und Einheiten

Im Formeditor bleibt der große Referenzwürfel **1 × 1 × 1 Block = 16 × 16 × 16 hB** groß, auch wenn die Form kleiner ist. Seine zwölf Kanten zeigen die Blockgrenze. Vorderkanten sind hell, hintere Kanten schwächer; diese Zuordnung folgt der gedrehten Ansicht.

**Jede Kante** trägt drei orange Marken ohne Zahlenbeschriftung: bei **8 hB** einen längeren, kräftigeren Strich, bei **4 hB** und **12 hB** jeweils einen kürzeren, schmaleren Strich. Die Achsenlegende verwendet durchgehend Minecraft-X/Y/Z: X Ost/West, Y Höhe, Z Süd/Nord. [Einheiten und Ausrichtung](https://github.com/TeutonStudio/copycat-architect/wiki/Einheiten-und-Ausrichtung)

Der Blockrahmen und seine Marken erscheinen bei einzelnen Copycat-Formen: im Formgraphen und beim ausgewählten Copycat-Knoten im Gebäudegraphen. Vorschauen von Segmenten, Räumen, Stockwerken und ganzen Gebäuden erhalten keinen Rahmen. Geometrie über mehr als einen Block wird ebenfalls ohne Blockrahmen dargestellt. **3D einpassen** setzt die Kamera auf die aktuelle Vorschau zurück. Die Ansicht lässt sich mit der Maus drehen und zoomen. WebGL 2 ist erforderlich.

## Seitenleiste anpassen

Graph und die Spalte aus **3D-Vorschau** und **Inspektor** besitzen auf dem Desktop dieselbe Gesamthöhe. Der senkrechte Griff verändert ihre Breite; der waagerechte Griff zwischen Vorschau und Inspektor verändert deren Höhenverhältnis. Beide Griffe lassen sich mit Tab fokussieren und mit den passenden Pfeiltasten verändern; Home/End springen an die Grenzen. Doppelklick stellt das Standardverhältnis wieder her.

Beide Bereiche sind einzeln einklappbar. Ein offener Bereich übernimmt den freien Platz. Sind beide eingeklappt, darf die Seitenleiste kürzer als der Graph sein. Bei schmalen Fenstern stehen Graph und Seitenleiste untereinander.

## Kompatibilität

Unterstützt: **Formgraph-Schema 1–6**, **Gebäudegraph-Schema 1–9** und die ausdrücklich als Browserknoten markierten Typen. Nicht unterstützte Knotentypen, neuere Schemata und ungültige Einstellungen werden mit einer verständlichen Meldung abgewiesen. Neue Kartenfunktionen verwenden Gebäudegraph-Schema 8; ältere Dokumente bleiben mit ihrem unterstützten Schema lesbar. Die neuen Copycat- und Segment-Mengenoperationen benötigen auch im Spiel einen Mod-Build mit diesen IDs. Referenzbibliotheken und die Grenzen der Texturvorschau sind im [Entwicklungsstand](https://github.com/TeutonStudio/copycat-architect/wiki/Entwicklungsstand) erläutert.

## Materialien und eigene Bibliotheken

Die [Materialbibliothek](https://github.com/TeutonStudio/copycat-architect/wiki/Materialbibliothek) stellt Minecraft- und Mod-Materialien für die Vorschau bereit. **Meine Bibliotheken** verwaltet verlinkte Mod-Repositories und Sicherungen. Graphen und Knotengruppen können über die Leiste oberhalb des Editors gespeichert und wiederverwendet werden; der letzte Entwurf wird automatisch im Browser aufbewahrt.
