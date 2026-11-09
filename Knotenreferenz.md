# Knotenreferenz

> **Veröffentlichungsstatus · 9. November 2026:** Diese Seite beschreibt auch die vorbereitete Erweiterung. Der Copycat-Auswahldialog mit 3D-Vorschaukarten und die vier booleschen `COPYCAT_*`-Gebäudeknoten sind **lokal implementiert, ihr Programmcode ist noch nicht veröffentlicht**. Segmentrotation/-spiegelung und das 2D-Anordnungsraster sind als [Programmcode auf einem separaten Entwicklungszweig](https://github.com/TeutonStudio/copycat-architect/tree/codex/segment-transforms-arrangement-grid) veröffentlicht, aber **noch nicht in master integriert oder im Live-Graphstudio bereitgestellt**. Gespeicherte Quellen, Copycatrotation/-spiegelung und die vier booleschen Segmentknoten sind durch PR #7 veröffentlicht. Einzelheiten und Versionsgrenzen: [Entwicklungsstand](https://github.com/TeutonStudio/copycat-architect/wiki/Entwicklungsstand).

> Dokumentationsgrundlage: **8. November 2026**, Veröffentlichungsstatus geprüft am **9. November 2026**. Diese Referenz beschreibt den vorbereiteten erweiterten Knotenvertrag und **Graphstudio 0.4 mit vorbereiteter Erweiterung**. Neue boolesche Gebäudeknoten sind im Modrelease **0.6.0** noch nicht enthalten. [Entwicklungsstand und Kompatibilität](https://github.com/TeutonStudio/copycat-architect/wiki/Entwicklungsstand)

Diese Referenz beschreibt **Anschlüsse**, **Ausgangstypen**, **Inspektoreigenschaften**, **Einheiten** und **Verfügbarkeit**. Sie ist nach Form- und Gebäudegraph getrennt, weil gleichnamige Rotations- oder Spiegelknoten unterschiedliche Porttypen besitzen.

| Nachschlagen | Inhalt |
| --- | --- |
| [Formgraph](https://github.com/TeutonStudio/copycat-architect/wiki/Knoten-Formgraph) | 10 aktuelle Typen: Quellen, vier Mengenoperationen, Rotation, Spiegelung und Ergebnis |
| [Gebäudegraph](https://github.com/TeutonStudio/copycat-architect/wiki/Knoten-Gebaeudegraph) | 32 Typen im vorbereiteten Zielstand, davon 21 im Browser (öffentlich nach PR #7: 28 und 15): Flächen, Copycats, Segmente, Räume, Stockwerke, Dächer, Schächte und Außenanlagen |
| [Gemeinsame und verschachtelte Eigenschaften](https://github.com/TeutonStudio/copycat-architect/wiki/Knoten-Eigenschaften) | Raum-/Dachkonfigurationen, Segmentmetadaten, Platzierungen und semantische Referenzen |
| [Boolesche Segmentoperatoren](https://github.com/TeutonStudio/copycat-architect/wiki/Geplante-Segmentoperatoren) | Vier implementierte boolesche Segmentknoten mit Vertrag und Grenzen |
| [Einheiten und Ausrichtung](https://github.com/TeutonStudio/copycat-architect/wiki/Einheiten-und-Ausrichtung) | hB, Weltachsen, Himmelsrichtungen, Montage und gespeicherte Werte |
| [Entwicklungsstand](https://github.com/TeutonStudio/copycat-architect/wiki/Entwicklungsstand) | Modrelease, gemeinsamer Quellstand, Browser und Dateiformate |

## Formknoten

| Knoten | ID | Ausgang | Öffentlicher Browser nach PR #7 |
| --- | --- | --- | --- |
| [Standard-Copycat](https://github.com/TeutonStudio/copycat-architect/wiki/Knoten-Formgraph#input) | `INPUT` | `shape` | Älterer Aufbau vorhanden |
| [Vereinigung](https://github.com/TeutonStudio/copycat-architect/wiki/Knoten-Formgraph#union) | `UNION` | `shape` | Älterer Aufbau vorhanden |
| [Schnitt](https://github.com/TeutonStudio/copycat-architect/wiki/Knoten-Formgraph#intersection) | `INTERSECTION` | `shape` | Älterer Aufbau vorhanden |
| [Differenz A − B](https://github.com/TeutonStudio/copycat-architect/wiki/Knoten-Formgraph#difference) | `DIFFERENCE` | `shape` | Älterer Aufbau vorhanden |
| [Symmetrische Differenz](https://github.com/TeutonStudio/copycat-architect/wiki/Knoten-Formgraph#symmetric_difference) | `SYMMETRIC_DIFFERENCE` | `shape` | Älterer Aufbau vorhanden |
| [Copycat rotieren](https://github.com/TeutonStudio/copycat-architect/wiki/Knoten-Formgraph#rotate) | `ROTATE` | `shape` | Älterer Aufbau vorhanden |
| [Rotation](https://github.com/TeutonStudio/copycat-architect/wiki/Knoten-Formgraph#rotation) | `ROTATION` | `rotation` | Älterer Aufbau vorhanden |
| [Ergebnis-Copycat](https://github.com/TeutonStudio/copycat-architect/wiki/Knoten-Formgraph#output) | `OUTPUT` | Ergebnis | Älterer Aufbau vorhanden |
| [Copycat spiegeln](https://github.com/TeutonStudio/copycat-architect/wiki/Knoten-Formgraph#mirror) | `MIRROR` | `shape` | Vorhanden |
| [Gespeicherter Copycat](https://github.com/TeutonStudio/copycat-architect/wiki/Knoten-Formgraph#saved) | `SAVED` | `shape` | Vorhanden |

## Gebäudeknoten

| Knoten | ID | Ausgang | Öffentlicher Browser nach PR #7 |
| --- | --- | --- | --- |
| [Flächengebiet](https://github.com/TeutonStudio/copycat-architect/wiki/Knoten-Gebaeudegraph#area) | `AREA` | `AREA` | Noch nicht vorhanden |
| [Copycat-Referenz](https://github.com/TeutonStudio/copycat-architect/wiki/Knoten-Gebaeudegraph#copycat) | `COPYCAT` | `COPYCAT` | Gespeicherte Form laden oder Form-JSON importieren |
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
| [Segment spiegeln](https://github.com/TeutonStudio/copycat-architect/wiki/Knoten-Gebaeudegraph#segment_mirror) | `SEGMENT_MIRROR` | `SEGMENT_MIRROR` | [Code auf Entwicklungszweig](https://github.com/TeutonStudio/copycat-architect/tree/codex/segment-transforms-arrangement-grid); noch nicht live |
| [Copycat spiegeln](https://github.com/TeutonStudio/copycat-architect/wiki/Knoten-Gebaeudegraph#copycat_mirror) | `COPYCAT_MIRROR` | `COPYCAT_MIRROR` | Vorhanden |
| [Segment rotieren](https://github.com/TeutonStudio/copycat-architect/wiki/Knoten-Gebaeudegraph#segment_rotate) | `SEGMENT_ROTATE` | `SEGMENT_ROTATE` | [Code auf Entwicklungszweig](https://github.com/TeutonStudio/copycat-architect/tree/codex/segment-transforms-arrangement-grid); noch nicht live |
| [Copycat rotieren](https://github.com/TeutonStudio/copycat-architect/wiki/Knoten-Gebaeudegraph#copycat_rotate) | `COPYCAT_ROTATE` | `COPYCAT_ROTATE` | Vorhanden |
| [Raumanordnung](https://github.com/TeutonStudio/copycat-architect/wiki/Knoten-Gebaeudegraph#room_layout) | `ROOM_LAYOUT` | `ROOM_LAYOUT` | Noch nicht vorhanden |
| [Segment-Vereinigung](https://github.com/TeutonStudio/copycat-architect/wiki/Knoten-Gebaeudegraph#segment_union) | `SEGMENT_UNION` | Segment | Vorhanden |
| [Segment-Schnitt](https://github.com/TeutonStudio/copycat-architect/wiki/Knoten-Gebaeudegraph#segment_intersection) | `SEGMENT_INTERSECTION` | Segment | Vorhanden |
| [Segment-Differenz](https://github.com/TeutonStudio/copycat-architect/wiki/Knoten-Gebaeudegraph#segment_difference) | `SEGMENT_DIFFERENCE` | Segment | Vorhanden |
| [Symmetrische Segment-Differenz](https://github.com/TeutonStudio/copycat-architect/wiki/Knoten-Gebaeudegraph#segment_symmetric_difference) | `SEGMENT_SYMMETRIC_DIFFERENCE` | Segment | Vorhanden |
| [Copycat-Vereinigung](https://github.com/TeutonStudio/copycat-architect/wiki/Knoten-Gebaeudegraph#copycat_union) | `COPYCAT_UNION` | Copycat | Vorbereitet, noch nicht veröffentlicht |
| [Copycat-Schnitt](https://github.com/TeutonStudio/copycat-architect/wiki/Knoten-Gebaeudegraph#copycat_intersection) | `COPYCAT_INTERSECTION` | Copycat | Vorbereitet, noch nicht veröffentlicht |
| [Copycat-Differenz](https://github.com/TeutonStudio/copycat-architect/wiki/Knoten-Gebaeudegraph#copycat_difference) | `COPYCAT_DIFFERENCE` | Copycat | Vorbereitet, noch nicht veröffentlicht |
| [Symmetrische Copycat-Differenz](https://github.com/TeutonStudio/copycat-architect/wiki/Knoten-Gebaeudegraph#copycat_symmetric_difference) | `COPYCAT_SYMMETRIC_DIFFERENCE` | Copycat | Vorbereitet, noch nicht veröffentlicht |

Der vorbereitete Zielstand bietet **Rotieren, Spiegeln, Vereinigung, Schnitt, Differenz und symmetrische Differenz** im Gebäudegraphen für beide Wertfamilien. Der öffentliche Browser unterstützt die oben als vorbereitet markierten Ergänzungen noch nicht. Die [Bedienungsanleitung](https://github.com/TeutonStudio/copycat-architect/wiki/Graphstudio) zeigt die Zuordnung und den Ablauf.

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
