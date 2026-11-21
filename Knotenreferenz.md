# Knotenreferenz

Stand: **22. November 2026**, Fachkern und Browser **0.6.5**. Der öffentliche Katalog enthält **44 Form- und 78 Gebäudekennungen**. Der Knotenwähler bietet dafür fachliche Familien und konfigurierbare Vorschaukarten; die Zahl nativer Kennungen ist deshalb nicht die Zahl sichtbarer Auswahlkarten.

[Graph öffnen](https://teutonstudio.github.io/.github/copycat/?editor=graph) · [Veröffentlichungsstand](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Entwicklungsstand) · [Katalogsnapshot](https://raw.githubusercontent.com/wiki/TeutonStudio/Copycat-Architecture/reference/graph-models-0.6.5.json)

- [Ergebnisse, Gruppeneingänge und Referenzen](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio-Ergebnisse-und-Gruppen)
- [Ganzzahl, Anzahl, Bedingungen und Dächer](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio-Zahlen-und-Daecher)
- [Transformationen und Anschlussreihenfolge](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio-Transformationen)
- [Einheiten und Richtungen](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Einheiten-und-Ausrichtung)

## Fachliche Bedienung

Operation, Transformationsreihenfolge, Dachmodus, Flächenmodus, Eingangsanzahl und Ergebnistyp stehen direkt auf der Knotenkarte, auch im Knotenwähler. Der Inspektor enthält weitere Parameter. Rechtsbündige runde Griffe ordnen variable Eingänge mit ihren Verbindungen um.

Neue Ergebnisknoten erzeugen direkt. Gruppeneingänge definieren die öffentliche Schnittstelle; Graphreferenzen liefern den tatsächlichen logischen Ergebnistyp. Zahlentypen werden aus Quellen und Operation abgeleitet. Technische Schlüssel bleiben bei einer reinen Umbenennung stabil.

## Gebäudeknoten

| Kennung | Bezeichnung | Ausgang im offenen Standardentwurf |
| --- | --- | --- |
| [AREA](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#area) | Fläche | AREA |
| [COPYCAT](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#copycat) | Copycat | COPYCAT |
| [SEGMENT_LAYOUT](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#segment_layout) | Segmentanordnung | SEGMENT_LAYOUT |
| [SEGMENT](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#segment) | Wandsegment | WALL |
| [PATTERN](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#pattern) | Wandmuster | WALL |
| [ROOM_GEOMETRY](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#room_geometry) | Raumgrundriss | ROOM_GEOMETRY |
| [FLOOR](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#floor) | Boden | FLOOR |
| [CEILING](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#ceiling) | Decke | CEILING |
| [ROOM](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#room) | Raum | ROOM |
| [STOREY](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#storey) | Geschoss | STOREY |
| [ROOF_LEVEL](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#roof_level) | Dachebene | ROOF_LEVEL |
| [ROOF_LAYOUT](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#roof_layout) | Dachanordnung | ROOF_LAYOUT |
| [ROOF](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#roof) | Dach | ROOF |
| [STAIRWELL](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#stairwell) | Treppenhaus | STAIRWELL |
| [ELEVATOR_SHAFT](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#elevator_shaft) | Aufzugsschacht | ELEVATOR_SHAFT |
| [SERVICE_SHAFT](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#service_shaft) | Installationsschacht | SERVICE_SHAFT |
| [BUILDING](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#building) | Gebäude | BUILDING |
| [GARDEN](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#garden) | Garten | GARDEN |
| [PATH](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#path) | Weg | PATH |
| [SEGMENT_MIRROR](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#segment_mirror) | Segment spiegeln | WALL |
| [COPYCAT_MIRROR](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#copycat_mirror) | Copycat spiegeln | COPYCAT |
| [SEGMENT_ROTATE](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#segment_rotate) | Segment rotieren | WALL |
| [COPYCAT_ROTATE](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#copycat_rotate) | Copycat rotieren | COPYCAT |
| [ROOM_LAYOUT](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#room_layout) | Raumanordnung | ROOM_LAYOUT |
| [BAY_WINDOW](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#bay_window) | Erker | BAY_WINDOW |
| [DORMER](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#dormer) | Gaube | DORMER |
| [SEGMENT_UNION](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#segment_union) | Segment-Vereinigung | WALL |
| [SEGMENT_INTERSECTION](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#segment_intersection) | Segment-Schnitt | WALL |
| [SEGMENT_DIFFERENCE](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#segment_difference) | Segment-Differenz | WALL |
| [SEGMENT_SYMMETRIC_DIFFERENCE](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#segment_symmetric_difference) | Symmetrische Segment-Differenz | WALL |
| [COPYCAT_UNION](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#copycat_union) | Copycat-Vereinigung | COPYCAT |
| [COPYCAT_INTERSECTION](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#copycat_intersection) | Copycat-Schnitt | COPYCAT |
| [COPYCAT_DIFFERENCE](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#copycat_difference) | Copycat-Differenz | COPYCAT |
| [COPYCAT_SYMMETRIC_DIFFERENCE](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#copycat_symmetric_difference) | Symmetrische Copycat-Differenz | COPYCAT |
| [ROTATION](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#rotation) | Rotation | ROTATION |
| [MIRRORING](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#mirroring) | Spiegelungen | MIRRORING |
| [INT](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#int) | Ganzzahl | INT |
| [ROTATION_SEGMENT](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#rotation_segment) | Rotationssegment | WALL |
| [POSITION](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#position) | Position (hB) | POSITION |
| [COPYCAT_POSITION](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#copycat_position) | Copycat positionieren | COPYCAT |
| [INT_ADD](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#int_add) | Anzahl addieren | Unbestimmt / abgeleitet |
| [INT_SUBTRACT](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#int_subtract) | Anzahl subtrahieren | INT |
| [INT_MULTIPLY](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#int_multiply) | Anzahl multiplizieren | Unbestimmt / abgeleitet |
| [INT_DIVIDE](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#int_divide) | Anzahl dividieren | Unbestimmt / abgeleitet |
| [INT_MIN](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#int_min) | Anzahl Minimum | Unbestimmt / abgeleitet |
| [INT_MAX](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#int_max) | Anzahl Maximum | Unbestimmt / abgeleitet |
| [POSITION_ADD](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#position_add) | Position addieren | POSITION |
| [POSITION_SUBTRACT](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#position_subtract) | Position subtrahieren | POSITION |
| [POSITION_MULTIPLY](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#position_multiply) | Position multiplizieren | POSITION |
| [POSITION_DIVIDE](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#position_divide) | Position dividieren | POSITION |
| [POSITION_MIN](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#position_min) | Position Minimum | POSITION |
| [POSITION_MAX](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#position_max) | Position Maximum | POSITION |
| [POSITION_X](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#position_x) | Position zerlegen · X | INT |
| [POSITION_Y](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#position_y) | Position zerlegen · Y | INT |
| [POSITION_Z](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#position_z) | Position zerlegen · Z | INT |
| [TRANSFORMATION](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#transformation) | Transformation | TRANSFORMATION |
| [COPYCAT_TRANSFORM](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#copycat_transform) | Copycat transformieren | COPYCAT |
| [SEGMENT_TRANSFORM](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#segment_transform) | Segment transformieren | WALL |
| [COPYCAT_OPERATOR](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#copycat_operator) | Copycat-Operator | COPYCAT |
| [SEGMENT_OPERATOR](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#segment_operator) | Segment-Operator | WALL |
| [POSITION_OPERATOR](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#position_operator) | Positionsoperator | POSITION |
| [NUMBER_OPERATOR](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#number_operator) | Zahlenoperator | INT |
| [RELATION_OPERATOR](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#relation_operator) | Zahlenvergleich | BOOLEAN |
| [STATEMENT_OPERATOR](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#statement_operator) | Booleanoperator | BOOLEAN |
| [BOOLEAN](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#boolean) | Booleanwert | BOOLEAN |
| [INT_COMPARE](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#int_compare) | Zahlenvergleich | BOOLEAN |
| [BOOLEAN_LOGIC](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#boolean_logic) | Booleanoperator | BOOLEAN |
| [CONDITIONAL](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#conditional) | Bedingte Abbildung | Unbestimmt / abgeleitet |
| [ROOF_TEMPLATE](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#roof_template) | Dachvorlage | ROOF_TEMPLATE |
| [SERVICE_SHAFT_SEGMENT](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#service_shaft_segment) | Schachtsegment | WALL |
| [ELEVATOR_SHAFT_SEGMENT](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#elevator_shaft_segment) | Aufzugssegment | WALL |
| [COUNT](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#count) | Anzahl | COUNT |
| [INT_ABS](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#int_abs) | Betrag \|x\| | COUNT |
| [INT_TO_COUNT](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#int_to_count) | Als Anzahl | COUNT |
| [INT_REMAINDER](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#int_remainder) | Divisionsrest | Unbestimmt / abgeleitet |
| [RESULT](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#result) | Ergebnis | Gewählter öffentlicher Typ |
| [GROUP_INPUT](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#group_input) | Gruppeneingang | COUNT |
| [GRAPH_REFERENCE](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Gebaeudegraph#graph_reference) | Graphreferenz | COPYCAT |

## Formknoten

| Kennung | Bezeichnung | Ausgang im offenen Standardentwurf |
| --- | --- | --- |
| [INPUT](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Formgraph#input) | Grundform | shape |
| [UNION](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Formgraph#union) | Vereinigung | shape |
| [INTERSECTION](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Formgraph#intersection) | Schnitt | shape |
| [DIFFERENCE](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Formgraph#difference) | Differenz | shape |
| [SYMMETRIC_DIFFERENCE](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Formgraph#symmetric_difference) | Symmetrische Differenz | shape |
| [ROTATE](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Formgraph#rotate) | Copycat rotieren | shape |
| [ROTATION](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Formgraph#rotation) | Rotation | rotation |
| [OUTPUT](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Formgraph#output) | Ergebnis | Unbestimmt / abgeleitet |
| [MIRROR](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Formgraph#mirror) | Copycat spiegeln | shape |
| [SAVED](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Formgraph#saved) | Gespeicherter Copycat | shape |
| [MIRRORING](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Formgraph#mirroring) | Spiegelungen | mirroring |
| [POSITION](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Formgraph#position) | Position (hB) | position |
| [TRANSLATE](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Formgraph#translate) | Copycat positionieren | shape |
| [INT](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Formgraph#int) | Ganzzahl | INT |
| [INT_ADD](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Formgraph#int_add) | Anzahl addieren | Unbestimmt / abgeleitet |
| [INT_SUBTRACT](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Formgraph#int_subtract) | Anzahl subtrahieren | INT |
| [INT_MULTIPLY](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Formgraph#int_multiply) | Anzahl multiplizieren | Unbestimmt / abgeleitet |
| [INT_DIVIDE](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Formgraph#int_divide) | Anzahl dividieren | Unbestimmt / abgeleitet |
| [INT_MIN](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Formgraph#int_min) | Anzahl Minimum | Unbestimmt / abgeleitet |
| [INT_MAX](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Formgraph#int_max) | Anzahl Maximum | Unbestimmt / abgeleitet |
| [POSITION_ADD](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Formgraph#position_add) | Position addieren | position |
| [POSITION_SUBTRACT](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Formgraph#position_subtract) | Position subtrahieren | position |
| [POSITION_MULTIPLY](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Formgraph#position_multiply) | Position multiplizieren | position |
| [POSITION_DIVIDE](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Formgraph#position_divide) | Position dividieren | position |
| [POSITION_MIN](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Formgraph#position_min) | Position Minimum | position |
| [POSITION_MAX](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Formgraph#position_max) | Position Maximum | position |
| [POSITION_X](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Formgraph#position_x) | Position zerlegen · X | INT |
| [POSITION_Y](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Formgraph#position_y) | Position zerlegen · Y | INT |
| [POSITION_Z](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Formgraph#position_z) | Position zerlegen · Z | INT |
| [TRANSFORMATION](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Formgraph#transformation) | Transformation | transformation |
| [COPYCAT_TRANSFORM](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Formgraph#copycat_transform) | Copycat transformieren | shape |
| [COPYCAT_OPERATOR](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Formgraph#copycat_operator) | Copycat-Operator | shape |
| [POSITION_OPERATOR](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Formgraph#position_operator) | Positionsoperator | position |
| [NUMBER_OPERATOR](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Formgraph#number_operator) | Zahlenoperator | INT |
| [RELATION_OPERATOR](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Formgraph#relation_operator) | Zahlenvergleich | BOOLEAN |
| [STATEMENT_OPERATOR](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Formgraph#statement_operator) | Booleanoperator | BOOLEAN |
| [BOOLEAN](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Formgraph#boolean) | Booleanwert | BOOLEAN |
| [INT_COMPARE](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Formgraph#int_compare) | Zahlenvergleich | BOOLEAN |
| [BOOLEAN_LOGIC](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Formgraph#boolean_logic) | Booleanoperator | BOOLEAN |
| [CONDITIONAL](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Formgraph#conditional) | Bedingte Abbildung | Unbestimmt / abgeleitet |
| [COUNT](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Formgraph#count) | Anzahl | COUNT |
| [INT_ABS](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Formgraph#int_abs) | Betrag \|x\| | COUNT |
| [INT_TO_COUNT](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Formgraph#int_to_count) | Als Anzahl | COUNT |
| [INT_REMAINDER](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Formgraph#int_remainder) | Divisionsrest | Unbestimmt / abgeleitet |

## Komplexe Einstellungen

[Gemeinsame und verschachtelte Eigenschaften](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knoten-Eigenschaften) beschreibt die älteren Raum-, Dach- und Segmentstrukturen. Neue Ergebnis- und Referenzfelder sind in der [Anleitung](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio-Ergebnisse-und-Gruppen) und im aktuellen Katalog dokumentiert. Die Grenzen von Mengenoperationen stehen bei den [Segmentoperatoren](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Geplante-Segmentoperatoren).
