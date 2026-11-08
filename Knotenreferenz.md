# Knotenreferenz

> Stand: **8. November 2026**. Diese Spielanleitung beschreibt die **lokale Mod 0.5.1**. Der kleinere Funktionsumfang des **Graphstudio 0.2** ist im [Entwicklungsstand](https://github.com/TeutonStudio/copycat-architect/wiki/Entwicklungsstand) getrennt ausgewiesen.

Diese Referenz beschreibt **Anschlüsse**, **Ausgangstypen**, **Inspektoreigenschaften**, **Einheiten** und **Verfügbarkeit**. Sie ist nach Form- und Gebäudegraph getrennt, weil gleichnamige Rotations- oder Spiegelknoten unterschiedliche Porttypen besitzen.

| Nachschlagen | Inhalt |
| --- | --- |
| [Formgraph](https://github.com/TeutonStudio/copycat-architect/wiki/Knoten-Formgraph) | 10 aktuelle Typen: Quellen, vier Mengenoperationen, Rotation, Spiegelung und Ergebnis |
| [Gebäudegraph](https://github.com/TeutonStudio/copycat-architect/wiki/Knoten-Gebaeudegraph) | 24 aktuelle Typen: Flächen, Copycats, Segmente, Räume, Stockwerke, Dächer, Schächte und Außenanlagen |
| [Gemeinsame und verschachtelte Eigenschaften](https://github.com/TeutonStudio/copycat-architect/wiki/Knoten-Eigenschaften) | Raum-/Dachkonfigurationen, Segmentmetadaten, Platzierungen und semantische Referenzen |
| [Geplante Segmentoperatoren](https://github.com/TeutonStudio/copycat-architect/wiki/Geplante-Segmentoperatoren) | Vier noch nicht implementierte boolesche Segmentknoten, einschließlich ihres Auswertungsvertrags |
| [Einheiten und Ausrichtung](https://github.com/TeutonStudio/copycat-architect/wiki/Einheiten-und-Ausrichtung) | hB, Weltachsen, Himmelsrichtungen, Montage und gespeicherte Werte |
| [Entwicklungsstand](https://github.com/TeutonStudio/copycat-architect/wiki/Entwicklungsstand) | Lokale Mod, öffentlicher Browser und Dateiformate |

## Formknoten

| Knoten | ID | Ausgang | Graphstudio 0.2 |
| --- | --- | --- | --- |
| [Standard-Copycat](https://github.com/TeutonStudio/copycat-architect/wiki/Knoten-Formgraph#input) | `INPUT` | `shape` | Älterer Aufbau vorhanden |
| [Vereinigung](https://github.com/TeutonStudio/copycat-architect/wiki/Knoten-Formgraph#union) | `UNION` | `shape` | Älterer Aufbau vorhanden |
| [Schnitt](https://github.com/TeutonStudio/copycat-architect/wiki/Knoten-Formgraph#intersection) | `INTERSECTION` | `shape` | Älterer Aufbau vorhanden |
| [Differenz A − B](https://github.com/TeutonStudio/copycat-architect/wiki/Knoten-Formgraph#difference) | `DIFFERENCE` | `shape` | Älterer Aufbau vorhanden |
| [Symmetrische Differenz](https://github.com/TeutonStudio/copycat-architect/wiki/Knoten-Formgraph#symmetric_difference) | `SYMMETRIC_DIFFERENCE` | `shape` | Älterer Aufbau vorhanden |
| [Copycat rotieren](https://github.com/TeutonStudio/copycat-architect/wiki/Knoten-Formgraph#rotate) | `ROTATE` | `shape` | Älterer Aufbau vorhanden |
| [Rotation](https://github.com/TeutonStudio/copycat-architect/wiki/Knoten-Formgraph#rotation) | `ROTATION` | `rotation` | Älterer Aufbau vorhanden |
| [Ergebnis-Copycat](https://github.com/TeutonStudio/copycat-architect/wiki/Knoten-Formgraph#output) | `OUTPUT` | Ergebnis | Älterer Aufbau vorhanden |
| [Copycat spiegeln](https://github.com/TeutonStudio/copycat-architect/wiki/Knoten-Formgraph#mirror) | `MIRROR` | `shape` | Noch nicht vorhanden |
| [Gespeicherter Copycat](https://github.com/TeutonStudio/copycat-architect/wiki/Knoten-Formgraph#saved) | `SAVED` | `shape` | Noch nicht vorhanden |

## Gebäudeknoten

| Knoten | ID | Ausgang | Graphstudio 0.2 |
| --- | --- | --- | --- |
| [Flächengebiet](https://github.com/TeutonStudio/copycat-architect/wiki/Knoten-Gebaeudegraph#area) | `AREA` | `AREA` | Noch nicht vorhanden |
| [Copycat](https://github.com/TeutonStudio/copycat-architect/wiki/Knoten-Gebaeudegraph#copycat) | `COPYCAT` | `COPYCAT` | Älterer Aufbau vorhanden |
| [Segmentgeometrie](https://github.com/TeutonStudio/copycat-architect/wiki/Knoten-Gebaeudegraph#segment_layout) | `SEGMENT_LAYOUT` | `SEGMENT_LAYOUT` | Noch nicht vorhanden |
| [Segment](https://github.com/TeutonStudio/copycat-architect/wiki/Knoten-Gebaeudegraph#segment) | `SEGMENT` | `SEGMENT` | Älterer Aufbau vorhanden |
| [Segmente vereinigen](https://github.com/TeutonStudio/copycat-architect/wiki/Knoten-Gebaeudegraph#pattern) | `PATTERN` | `PATTERN` | Älterer Aufbau vorhanden |
| [Raumgeometrie](https://github.com/TeutonStudio/copycat-architect/wiki/Knoten-Gebaeudegraph#room_geometry) | `ROOM_GEOMETRY` | `ROOM_GEOMETRY` | Noch nicht vorhanden |
| [Boden](https://github.com/TeutonStudio/copycat-architect/wiki/Knoten-Gebaeudegraph#floor) | `FLOOR` | `FLOOR` | Älterer Aufbau vorhanden |
| [Decke](https://github.com/TeutonStudio/copycat-architect/wiki/Knoten-Gebaeudegraph#ceiling) | `CEILING` | `CEILING` | Älterer Aufbau vorhanden |
| [Raum](https://github.com/TeutonStudio/copycat-architect/wiki/Knoten-Gebaeudegraph#room) | `ROOM` | `ROOM` | Älterer Aufbau vorhanden |
| [Stockwerk](https://github.com/TeutonStudio/copycat-architect/wiki/Knoten-Gebaeudegraph#storey) | `STOREY` | `STOREY` | Älterer Aufbau vorhanden |
| [Dachebene](https://github.com/TeutonStudio/copycat-architect/wiki/Knoten-Gebaeudegraph#roof_level) | `ROOF_LEVEL` | `ROOF_LEVEL` | Noch nicht vorhanden |
| [Dachanordnung](https://github.com/TeutonStudio/copycat-architect/wiki/Knoten-Gebaeudegraph#roof_layout) | `ROOF_LAYOUT` | `ROOF_LAYOUT` | Noch nicht vorhanden |
| [Dach](https://github.com/TeutonStudio/copycat-architect/wiki/Knoten-Gebaeudegraph#roof) | `ROOF` | `ROOF` | Älterer Aufbau vorhanden |
| [Treppenhaus](https://github.com/TeutonStudio/copycat-architect/wiki/Knoten-Gebaeudegraph#stairwell) | `STAIRWELL` | `STAIRWELL` | Noch nicht vorhanden |
| [Aufzugsvorbereitung](https://github.com/TeutonStudio/copycat-architect/wiki/Knoten-Gebaeudegraph#elevator_shaft) | `ELEVATOR_SHAFT` | `ELEVATOR_SHAFT` | Noch nicht vorhanden |
| [Versorgungsschacht](https://github.com/TeutonStudio/copycat-architect/wiki/Knoten-Gebaeudegraph#service_shaft) | `SERVICE_SHAFT` | `SERVICE_SHAFT` | Noch nicht vorhanden |
| [Gebäude](https://github.com/TeutonStudio/copycat-architect/wiki/Knoten-Gebaeudegraph#building) | `BUILDING` | Ergebnis | Älterer Aufbau vorhanden |
| [Garten](https://github.com/TeutonStudio/copycat-architect/wiki/Knoten-Gebaeudegraph#garden) | `GARDEN` | `GARDEN` | Noch nicht vorhanden |
| [Weg](https://github.com/TeutonStudio/copycat-architect/wiki/Knoten-Gebaeudegraph#path) | `PATH` | `PATH` | Noch nicht vorhanden |
| [Segment spiegeln](https://github.com/TeutonStudio/copycat-architect/wiki/Knoten-Gebaeudegraph#segment_mirror) | `SEGMENT_MIRROR` | `SEGMENT_MIRROR` | Noch nicht vorhanden |
| [Copycat spiegeln](https://github.com/TeutonStudio/copycat-architect/wiki/Knoten-Gebaeudegraph#copycat_mirror) | `COPYCAT_MIRROR` | `COPYCAT_MIRROR` | Noch nicht vorhanden |
| [Segment rotieren](https://github.com/TeutonStudio/copycat-architect/wiki/Knoten-Gebaeudegraph#segment_rotate) | `SEGMENT_ROTATE` | `SEGMENT_ROTATE` | Noch nicht vorhanden |
| [Copycat rotieren](https://github.com/TeutonStudio/copycat-architect/wiki/Knoten-Gebaeudegraph#copycat_rotate) | `COPYCAT_ROTATE` | `COPYCAT_ROTATE` | Noch nicht vorhanden |
| [Raumanordnung](https://github.com/TeutonStudio/copycat-architect/wiki/Knoten-Gebaeudegraph#room_layout) | `ROOM_LAYOUT` | `ROOM_LAYOUT` | Noch nicht vorhanden |

## Anschlussregeln

Ein Eingang nimmt genau eine Quelle des angegebenen Typs an. Eine Quelle darf mehrere Ziele versorgen. `shape` und `rotation` sind im Formgraph unterschiedliche Werttypen. Im Gebäudegraph sind beispielsweise `COPYCAT`, `SEGMENT`, `ROOM` und `STOREY` ebenfalls verschiedene Ergebnisse. Nur weil zwei Knoten dieselbe sichtbare Geometrie zeigen, sind ihre Anschlüsse nicht austauschbar.

Leere Eingänge sind als unfertiger Entwurf zulässig, soweit die Strukturregeln sie erlauben. Die Berechnung meldet fehlende benötigte Quellen. Zyklen und unbekannte Referenzen werden abgewiesen. Ein Formgraph hat genau einen OUTPUT, ein Gebäudegraph genau einen BUILDING-Knoten; `empty_wall` ist eine geschützte Standardquelle.

## Grenzen und allgemeine Eigenschaften

| Bereich | Grenze / Bedeutung |
| --- | --- |
| Formgraph | höchstens 64 Knoten und 32 Standard-/gespeicherte Quellen |
| Gebäudegraph | höchstens 96 Knoten; üblicherweise höchstens 16 Sequenzeingänge je Knoten |
| Stockwerke | Erdgeschoss 0, höchstens acht Ober- und acht Untergeschosse |
| Materialgruppen | höchstens acht im Formdokument; Prioritäten lösen Überdeckungen auf |
| `id` | Eindeutiger technischer Knotenbezeichner; Verbindungen speichern diese ID |
| `name` | Anzeigename eines Gebäudeknotens |
| `x`, `y` | Lage auf der Diagrammfläche, kein Weltversatz |
| Graphgruppen | Gemeinsame Gruppendefinitionen und verknüpfte Instanzen; keine zusätzlichen geometrischen Porttypen |

Die Tabellen listen den Datenvertrag; ein Feld kann im Inspektor nur im zugehörigen Modus sichtbar sein. Werte einer verbundenen Geometriequelle können lokale Maße übersteuern. Gemeinsame Auswahl-, Gruppierungs-, Undo-/Redo- und Kartenaktionen gehören zur Editorbedienung, nicht zu den geometrischen Eingängen eines Knotens.

Die Feldgrenzen stammen aus dem Knotenvertrag. Zusätzliche Zusammenhänge werden erst bei der Auswertung geprüft, etwa passende Wandmaße, geschlossene Raumgrenzen, ausreichend hohe Räume oder vollständige Dachperioden. Ein Wert innerhalb seines Zahlenbereichs garantiert allein noch keinen gültigen Gesamtentwurf.
