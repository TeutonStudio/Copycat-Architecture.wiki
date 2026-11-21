# Knotenreferenz: Gebäudegraph und gemeinsame Karten

Stand: **22. November 2026**, Knotenvertrag **0.6.5** mit **78 nativen Kennungen**. [Knotenübersicht](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knotenreferenz) · [Katalog herunterladen](https://raw.githubusercontent.com/wiki/TeutonStudio/Copycat-Architecture/reference/graph-models-0.6.5.json).

Kennungen bezeichnen das gespeicherte Format. Der Knotenwähler bündelt Einzelkennungen in fachliche Operatorfamilien. Neue Graphkarten verwenden den gemeinsamen Gebäudegraphvertrag; ältere Formgraphen bleiben importierbar. Die hier aufgeführten Anschlüsse zeigen einen offenen Standardentwurf. Operation, Modus und Argumentdefinition können ihre Zahl und Typen ändern. `INT`-Eingänge nehmen auch `COUNT` an. **Unbestimmt** bedeutet, dass die verbundenen Typen noch nicht ausreichen.

Die lesbaren Vergleichsnamen und ihre Anordnung sind in der [lokalen Alpha-Nachbesserung](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio-Ergebnisse-und-Gruppen#lokale-darstellungskorrekturen-vom-22-november) beschrieben. Die technischen Operationskennungen und der Typvertrag bleiben gleich.

Die [Detailbeschreibung vom 9. November](https://raw.githubusercontent.com/wiki/TeutonStudio/Copycat-Architecture/reference/Knoten-Gebaeudegraph-2026-11-09.md) bleibt als historisches Dokument erhalten. Für aktuelle Zahlenregeln, Ergebnisse und Dachmodi gelten die [Bedienungsanleitungen](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio).

## Wertfamilien

Die Kennung eines Knotens und der logische Typ seines Werts sind getrennt. Operatorfamilien können je nach Operation andere Typen liefern; Positionszerlegung liefert beispielsweise drei Ganzzahlen. Die Tabellen nennen den offenen Standardentwurf. Bei Verbindungen gilt die tatsächliche Typableitung.

| Bereich | Logische Typen / Besonderheiten |
| --- | --- |
| Copycat | `COPYCAT`: genaue Geometrie einer Blockzelle |
| Segmente und Dächer | `WALL` bezeichnet den Segmentwert; `ROOF` ist an passende Segmentoperatoren anschließbar |
| Räume und Aufbau | `ROOM`, `STOREY`, `BUILDING` sowie Boden, Decke und weitere Bauteiltypen |
| Zahlen | `INT`, `COUNT`; Anzahl ist direkt als Ganzzahl zulässig |
| Parameter | `BOOLEAN`, `POSITION`, `ROTATION`, `MIRRORING`, `TRANSFORMATION`, `ROOF_TEMPLATE` |
| Flächen und Anordnungen | `AREA`, `SEGMENT_LAYOUT`, `ROOM_GEOMETRY`, `ROOM_LAYOUT`, `ROOF_LEVEL`, `ROOF_LAYOUT` |

Die akzeptierten Typen werden am konkreten Anschluss geprüft. Ein Familienname allein ersetzt diese Prüfung nicht. Offene oder nicht eindeutig ableitbare Verbindungen bleiben im Entwurf bearbeitbar.

## AREA

**Fläche. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** `AREA`.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `length` | — | `COUNT` |

Weitere deklarierte Anschlussmuster: `length`, `length`, `height`. Ein `*` bezeichnet dynamische beziehungsweise wiederholte Anschlüsse.

### Einstellungen direkt auf der Karte

| Einstellung | Schlüssel | Auswahl / Bereich |
| --- | --- | --- |
| Flächenmodus | `areaMode` | Quadrat, Rechteck, Zeichnen |
| Seitenlänge | `length` | 1…128 |

### Deklarierte Felder

Diese technischen Pfade stammen aus dem gemeinsamen Katalog. Anschlussrelevante Auswahl steht auf der Knotenkarte; weitere Geometrie- und Materialparameter werden im Inspektor bearbeitet.

| Feld | Katalogvorgaben |
| --- | --- |
| `areaMode` | {} |
| `length` | {"min": 1, "max": 128} |
| `height` | {"min": 1, "max": 128} |

**Katalog-Standardwerte:** `{"coordinates": [{"x": 0, "y": 0, "z": 0}, {"x": 1, "y": 0, "z": 0}, {"x": 2, "y": 0, "z": 0}, {"x": 0, "y": 0, "z": 1}, {"x": 1, "y": 0, "z": 1}, {"x": 2, "y": 0, "z": 1}, {"x": 0, "y": 0, "z": 2}, {"x": 1, "y": 0, "z": 2}, {"x": 2, "y": 0, "z": 2}], "areaMode": "SQUARE", "length": 3, "height": 3}`.

## COPYCAT

**Copycat. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** `COPYCAT`.

### Anschlüsse im Standardentwurf

Keine festen Eingänge im offenen Standardentwurf.

### Deklarierte Felder

Diese technischen Pfade stammen aus dem gemeinsamen Katalog. Anschlussrelevante Auswahl steht auf der Knotenkarte; weitere Geometrie- und Materialparameter werden im Inspektor bearbeitet.

| Feld | Katalogvorgaben |
| --- | --- |
| `form` | {} |
| `role` | {"labelKey": "role"} |
| `surfaces` | {} |
| `rotationAxis` | {"labelKey": "rotation_axis", "choices": ["X", "Y", "Z"]} |
| `quarterTurns` | {"labelKey": "rotation_angle", "min": 0, "max": 3} |

## SEGMENT_LAYOUT

**Segmentanordnung. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** SEGMENT_LAYOUT.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `geometry` | — | `AREA` |

Weitere deklarierte Anschlussmuster: `geometry`. Ein `*` bezeichnet dynamische beziehungsweise wiederholte Anschlüsse.

### Deklarierte Felder

Diese technischen Pfade stammen aus dem gemeinsamen Katalog. Anschlussrelevante Auswahl steht auf der Knotenkarte; weitere Geometrie- und Materialparameter werden im Inspektor bearbeitet.

| Feld | Katalogvorgaben |
| --- | --- |
| `length` | {"min": 1, "max": 128} |
| `height` | {"min": 1, "max": 128} |
| `depth` | {"min": 1, "max": 128} |
| `layoutCells` | {} |

**Katalog-Standardwerte:** `{"module": ""}`.

## SEGMENT

**Wandsegment. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** `WALL`.

Flächenmaße kommen vom angeschlossenen Flächenknoten. Dynamische Achsen verändern die Segmentanschlüsse; Achsenanzahlen werden am Flächenknoten festgelegt. [Achsenbezeichnungen](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Einheiten-und-Ausrichtung).

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `layout` | — | `AREA`, `SEGMENT_LAYOUT` |
| `in:0` | — | `COPYCAT` |
| `region:x0_y0_zb` | — | `COPYCAT` |
| `region:x0_yi_zb` | — | `COPYCAT` |
| `region:x0_y1_zb` | — | `COPYCAT` |
| `region:xi_y0_zb` | — | `COPYCAT` |
| `region:xi_yi_zb` | — | `COPYCAT` |
| `region:xi_y1_zb` | — | `COPYCAT` |
| `region:x1_y0_zb` | — | `COPYCAT` |
| `region:x1_yi_zb` | — | `COPYCAT` |
| `region:x1_y1_zb` | — | `COPYCAT` |

Weitere deklarierte Anschlussmuster: `layout`, `in:*`, `region:*`. Ein `*` bezeichnet dynamische beziehungsweise wiederholte Anschlüsse.

### Einstellungen direkt auf der Karte

| Einstellung | Schlüssel | Auswahl / Bereich |
| --- | --- | --- |
| Dynamische Achsen | `dynamicAxes` | Feste Maße, X, Y, Z, X / Y, X / Z, Y / Z, X / Y / Z |

### Deklarierte Felder

Diese technischen Pfade stammen aus dem gemeinsamen Katalog. Anschlussrelevante Auswahl steht auf der Knotenkarte; weitere Geometrie- und Materialparameter werden im Inspektor bearbeitet.

| Feld | Katalogvorgaben |
| --- | --- |
| `length` | {"min": 1, "max": 128} |
| `height` | {"min": 1, "max": 128} |
| `depth` | {"min": 1, "max": 128} |
| `module` | {} |
| `block` | {"labelKey": "native_block"} |
| `role` | {"labelKey": "role"} |
| `materialMode` | {"labelKey": "material_mode", "choices": ["SEPARATED", "GROUPED"]} |
| `features` | {} |
| `attachments` | {} |
| `dynamicAxes` | {} |
| `layoutCells` | {} |

**Katalog-Standardwerte:** `{"assembly": true, "module": ""}`.

## PATTERN

**Wandmuster. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** `WALL`.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `in:0` | — | `WALL`, `ROOF` |
| `in:1` | — | `WALL`, `ROOF` |

Weitere deklarierte Anschlussmuster: `in:*`. Ein `*` bezeichnet dynamische beziehungsweise wiederholte Anschlüsse.

### Einstellungen direkt auf der Karte

| Einstellung | Schlüssel | Auswahl / Bereich |
| --- | --- | --- |
| Eingänge | `$inputCount` | 2…16 |

### Deklarierte Felder

Diese technischen Pfade stammen aus dem gemeinsamen Katalog. Anschlussrelevante Auswahl steht auf der Knotenkarte; weitere Geometrie- und Materialparameter werden im Inspektor bearbeitet.

| Feld | Katalogvorgaben |
| --- | --- |
| `patternAxis` | {"labelKey": "bg_pattern_axis", "choices": ["horizontal", "vertical", "depth", "transform"]} |
| `role` | {"labelKey": "role"} |
| `materialMode` | {"labelKey": "material_mode", "choices": ["SEPARATED", "GROUPED"]} |
| `transforms` | {} |
| `features` | {} |

**Katalog-Standardwerte:** `{"assembly": true, "inputs": ["", ""]}`.

## ROOM_GEOMETRY

**Raumgrundriss. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** ROOM_GEOMETRY.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `geometry` | — | `AREA` |

Weitere deklarierte Anschlussmuster: `geometry`. Ein `*` bezeichnet dynamische beziehungsweise wiederholte Anschlüsse.

### Deklarierte Felder

Diese technischen Pfade stammen aus dem gemeinsamen Katalog. Anschlussrelevante Auswahl steht auf der Knotenkarte; weitere Geometrie- und Materialparameter werden im Inspektor bearbeitet.

| Feld | Katalogvorgaben |
| --- | --- |
| `coordinates` | {} |
| `height` | {"labelKey": "height", "min": 1, "max": 128} |

**Katalog-Standardwerte:** `{"coordinates": [{"x": 0, "y": 0, "z": 0}, {"x": 1, "y": 0, "z": 0}, {"x": 2, "y": 0, "z": 0}, {"x": 0, "y": 0, "z": 1}, {"x": 1, "y": 0, "z": 1}, {"x": 2, "y": 0, "z": 1}, {"x": 0, "y": 0, "z": 2}, {"x": 1, "y": 0, "z": 2}, {"x": 2, "y": 0, "z": 2}]}`.

## FLOOR

**Boden. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** FLOOR.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `in:0` | — | `COPYCAT` |

Weitere deklarierte Anschlussmuster: `in:*`. Ein `*` bezeichnet dynamische beziehungsweise wiederholte Anschlüsse.

### Deklarierte Felder

Diese technischen Pfade stammen aus dem gemeinsamen Katalog. Anschlussrelevante Auswahl steht auf der Knotenkarte; weitere Geometrie- und Materialparameter werden im Inspektor bearbeitet.

| Feld | Katalogvorgaben |
| --- | --- |
| `form` | {} |
| `thickness` | {"labelKey": "bg_thickness", "min": 1, "max": 4} |
| `occupied` | {} |
| `finish` | {} |
| `role` | {"labelKey": "role"} |

## CEILING

**Decke. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** CEILING.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `in:0` | — | `COPYCAT` |

Weitere deklarierte Anschlussmuster: `in:*`. Ein `*` bezeichnet dynamische beziehungsweise wiederholte Anschlüsse.

### Deklarierte Felder

Diese technischen Pfade stammen aus dem gemeinsamen Katalog. Anschlussrelevante Auswahl steht auf der Knotenkarte; weitere Geometrie- und Materialparameter werden im Inspektor bearbeitet.

| Feld | Katalogvorgaben |
| --- | --- |
| `form` | {} |
| `thickness` | {"labelKey": "bg_thickness", "min": 1, "max": 4} |
| `occupied` | {} |
| `role` | {"labelKey": "role"} |
| `attachments` | {} |

## ROOM

**Raum. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** ROOM.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `geometry` | — | `AREA`, `ROOM_GEOMETRY` |
| `wall:0:0:0` | — | `WALL`, `ROOF` |
| `wall:1:2:0` | — | `WALL`, `ROOF` |
| `wall:2:2:2` | — | `WALL`, `ROOF` |
| `wall:3:0:2` | — | `WALL`, `ROOF` |
| `floor` | — | `FLOOR`, `WALL`, `ROOF` |
| `ceiling` | — | `CEILING`, `WALL`, `ROOF` |
| `corner` | — | `COPYCAT` |
| `edge:0:0` | — | `WALL`, `ROOF` |
| `edge:3:0` | — | `WALL`, `ROOF` |
| `edge:0:3` | — | `WALL`, `ROOF` |
| `edge:3:3` | — | `WALL`, `ROOF` |

Weitere deklarierte Anschlussmuster: `layout`, `floor`, `ceiling`, `geometry`, `wall:*`, `floor`, `floor`, `ceiling`, `ceiling`, `corner`, `edge:*`. Ein `*` bezeichnet dynamische beziehungsweise wiederholte Anschlüsse.

### Einstellungen direkt auf der Karte

| Einstellung | Schlüssel | Auswahl / Bereich |
| --- | --- | --- |
| Raumaufbau | `roomConfig.mode` | Fläche und Wände, Segmente |

### Deklarierte Felder

Diese technischen Pfade stammen aus dem gemeinsamen Katalog. Anschlussrelevante Auswahl steht auf der Knotenkarte; weitere Geometrie- und Materialparameter werden im Inspektor bearbeitet.

| Feld | Katalogvorgaben |
| --- | --- |
| `height` | {"labelKey": "height", "min": 1, "max": 128} |
| `rectangles` | {} |
| `roomConfig` | {} |
| `roomConfig.mode` | {"choices": ["FOOTPRINT", "SEGMENTS"]} |
| `joinWallEnds` | {} |
| `bayWindows` | {} |
| `materialMode` | {"labelKey": "material_mode", "choices": ["SEPARATED", "GROUPED"]} |
| `role` | {"labelKey": "role"} |

**Katalog-Standardwerte:** `{"assembly": true}`.

## STOREY

**Geschoss. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** STOREY.

Neben der 3D-Vorschau steht für Räume die 2D-Anordnung zur relativen Platzierung bereit. [Anordnung](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio#2d-raster-für-anordnungen).

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `in:0` | — | `ROOM` |

Weitere deklarierte Anschlussmuster: `wall:*`, `floor`, `floor`, `ceiling`, `ceiling`, `corner`, `in:*`. Ein `*` bezeichnet dynamische beziehungsweise wiederholte Anschlüsse.

### Einstellungen direkt auf der Karte

| Einstellung | Schlüssel | Auswahl / Bereich |
| --- | --- | --- |
| Geschossaufbau | `storeyMode` | Räume, Wände |

### Deklarierte Felder

Diese technischen Pfade stammen aus dem gemeinsamen Katalog. Anschlussrelevante Auswahl steht auf der Knotenkarte; weitere Geometrie- und Materialparameter werden im Inspektor bearbeitet.

| Feld | Katalogvorgaben |
| --- | --- |
| `storeyMode` | {"labelKey": "bg_storey_mode", "choices": ["rooms", "walls"]} |
| `height` | {"labelKey": "height", "min": 1, "max": 128} |
| `rectangles` | {} |
| `offsets` | {} |
| `facade` | {} |
| `materialMode` | {"labelKey": "material_mode", "choices": ["SEPARATED", "GROUPED"]} |
| `role` | {"labelKey": "role"} |

**Katalog-Standardwerte:** `{"inputs": [""]}`.

## ROOF_LEVEL

**Dachebene. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** ROOF_LEVEL.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `area` | — | `AREA` |

Weitere deklarierte Anschlussmuster: `area`. Ein `*` bezeichnet dynamische beziehungsweise wiederholte Anschlüsse.

### Deklarierte Felder

Diese technischen Pfade stammen aus dem gemeinsamen Katalog. Anschlussrelevante Auswahl steht auf der Knotenkarte; weitere Geometrie- und Materialparameter werden im Inspektor bearbeitet.

| Feld | Katalogvorgaben |
| --- | --- |
| `roofLevel` | {} |
| `roofLevel.form` | {"choices": ["FLAT", "PENT", "GABLE", "HIP", "MANSARD", "CROSS"]} |
| `roofLevel.mode` | {"choices": ["HEIGHT", "ANGLE"]} |
| `dormers` | {} |

**Katalog-Standardwerte:** `{"role": "roof", "roofLevel": {"storey": "", "area": "", "form": "GABLE", "axis": 0, "mode": "ANGLE", "slope": {"p": 1, "q": 1}, "upperSlope": {"p": 1, "q": 2}, "height16": 64, "knee16": 0, "overhang16": 16, "breakRatio": {"p": 1, "q": 3}, "family": ""}}`.

## ROOF_LAYOUT

**Dachanordnung. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** ROOF_LAYOUT.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `in:0` | — | `ROOF_LEVEL` |

Weitere deklarierte Anschlussmuster: `in:*`. Ein `*` bezeichnet dynamische beziehungsweise wiederholte Anschlüsse.

**Katalog-Standardwerte:** `{"role": "roof"}`.

## ROOF

**Dach. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** `ROOF`.

[Acht Bauteilarten, Dachparameter und beide Flächenmodi](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio-Zahlen-und-Daecher#acht-bauteile-einer-dachvorlage). Neue Dächer verwenden den Vorlagenmodus; ältere Dachmodi bleiben lesbar.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `geometry` | — | `AREA` |
| `roofTemplate` | — | `ROOF_TEMPLATE` |

Weitere deklarierte Anschlussmuster: `area:*`, `sectionDormer:*`, `layout`, `in:0`, `in:1`, `in:2`, `in:3`, `in:4`, `in:*`, `in:*`, `roofPeak`, `roofEave`, `wall:*`. Ein `*` bezeichnet dynamische beziehungsweise wiederholte Anschlüsse.

### Einstellungen direkt auf der Karte

| Einstellung | Schlüssel | Auswahl / Bereich |
| --- | --- | --- |
| Dachaufbau | `roofInputMode` | Fläche, Dachvorlage, Fläche, Segmente … |

### Deklarierte Felder

Diese technischen Pfade stammen aus dem gemeinsamen Katalog. Anschlussrelevante Auswahl steht auf der Knotenkarte; weitere Geometrie- und Materialparameter werden im Inspektor bearbeitet.

| Feld | Katalogvorgaben |
| --- | --- |
| `role` | {"labelKey": "role"} |
| `roofType` | {"labelKey": "roof", "choices": ["flat", "gable"]} |
| `ridge` | {"when": {"roofType": "gable"}, "min": 0, "max": 1} |
| `overhang` | {"min": 0, "max": 2} |
| `roofConfig` | {} |
| `materialMode` | {"labelKey": "material_mode", "choices": ["SEPARATED", "GROUPED"]} |
| `roofSections` | {} |

**Katalog-Standardwerte:** `{"assembly": true, "role": "roof", "adaptiveRoof": true}`. Neue Dachknoten verwenden zusätzlich den Vorlagenmodus der gemeinsamen Authoring-Fabrik.

## STAIRWELL

**Treppenhaus. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** STAIRWELL.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `tread` | — | `COPYCAT` |
| `landing` | — | `COPYCAT` |
| `enclosure` | — | `COPYCAT` |

Weitere deklarierte Anschlussmuster: `tread`, `landing`, `enclosure`. Ein `*` bezeichnet dynamische beziehungsweise wiederholte Anschlüsse.

### Deklarierte Felder

Diese technischen Pfade stammen aus dem gemeinsamen Katalog. Anschlussrelevante Auswahl steht auf der Knotenkarte; weitere Geometrie- und Materialparameter werden im Inspektor bearbeitet.

| Feld | Katalogvorgaben |
| --- | --- |
| `stairwell` | {} |
| `stairwell.layout` | {"choices": ["STRAIGHT", "L", "U"]} |

**Katalog-Standardwerte:** `{"stairwell": {"layout": "U", "width": 2, "landingDepth": 2, "headroom": 2, "clockwise": true, "enclosed": true, "tread": "", "landing": "", "enclosure": ""}}`.

## ELEVATOR_SHAFT

**Aufzugsschacht. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** ELEVATOR_SHAFT.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `enclosure` | — | `COPYCAT` |

Weitere deklarierte Anschlussmuster: `enclosure`. Ein `*` bezeichnet dynamische beziehungsweise wiederholte Anschlüsse.

### Deklarierte Felder

Diese technischen Pfade stammen aus dem gemeinsamen Katalog. Anschlussrelevante Auswahl steht auf der Knotenkarte; weitere Geometrie- und Materialparameter werden im Inspektor bearbeitet.

| Feld | Katalogvorgaben |
| --- | --- |
| `elevatorShaft` | {} |

**Katalog-Standardwerte:** `{"elevatorShaft": {"width": 2, "depth": 2, "headroom": 2, "enclosed": true, "enclosure": ""}}`.

## SERVICE_SHAFT

**Installationsschacht. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** SERVICE_SHAFT.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `enclosure` | — | `COPYCAT` |

Weitere deklarierte Anschlussmuster: `enclosure`. Ein `*` bezeichnet dynamische beziehungsweise wiederholte Anschlüsse.

### Deklarierte Felder

Diese technischen Pfade stammen aus dem gemeinsamen Katalog. Anschlussrelevante Auswahl steht auf der Knotenkarte; weitere Geometrie- und Materialparameter werden im Inspektor bearbeitet.

| Feld | Katalogvorgaben |
| --- | --- |
| `serviceShaft` | {} |

**Katalog-Standardwerte:** `{"serviceShaft": {"width": 1, "depth": 1, "enclosed": true, "enclosure": ""}}`.

## BUILDING

**Gebäude. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** BUILDING.

Im gemeinsamen Kartenformat ist dies ein gewöhnlicher Gebäude-Erzeuger; `RESULT` ist der öffentliche Ergebnisknoten. Ältere Gebäudegraphen mit diesem bisherigen Terminal bleiben lesbar.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `roof` | — | `ROOF` |
| `access:0` | — | `STAIRWELL`, `ELEVATOR_SHAFT`, `SERVICE_SHAFT`, `WALL` |
| `level:1` | — | `STOREY` |
| `level:0` | — | `STOREY` |
| `level:-1` | — | `STOREY` |
| `in:0` | — | `GARDEN`, `PATH`, `BUILDING` |

Weitere deklarierte Anschlussmuster: `in:*`, `in:*`, `in:0`, `in:0`, `in:0`, `in:0`, `in:0`, `in:0`, `in:0`, `in:0`, `in:0`, `in:0`, `in:0`, `in:0`, `in:0`, `in:0`, `in:0`, `in:0`, `in:0`, `in:0`, `in:0`, `in:0`, `in:0`, `in:0`, `in:0`, `in:0`, `in:0`, `roof`, `access:*`, `level:*`, `in:*`. Ein `*` bezeichnet dynamische beziehungsweise wiederholte Anschlüsse.

### Deklarierte Felder

Diese technischen Pfade stammen aus dem gemeinsamen Katalog. Anschlussrelevante Auswahl steht auf der Knotenkarte; weitere Geometrie- und Materialparameter werden im Inspektor bearbeitet.

| Feld | Katalogvorgaben |
| --- | --- |
| `offsets` | {} |
| `buildingOffset` | {} |
| `sitePaths` | {} |
| `accessInstances` | {} |
| `materialMode` | {"labelKey": "material_mode", "choices": ["SEPARATED", "GROUPED"]} |
| `role` | {"labelKey": "role"} |

## GARDEN

**Garten. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** GARDEN.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `geometry` | — | `AREA` |
| `floor` | — | `COPYCAT` |

Weitere deklarierte Anschlussmuster: `geometry`, `floor`. Ein `*` bezeichnet dynamische beziehungsweise wiederholte Anschlüsse.

### Deklarierte Felder

Diese technischen Pfade stammen aus dem gemeinsamen Katalog. Anschlussrelevante Auswahl steht auf der Knotenkarte; weitere Geometrie- und Materialparameter werden im Inspektor bearbeitet.

| Feld | Katalogvorgaben |
| --- | --- |
| `block` | {"labelKey": "native_block"} |
| `coordinates` | {} |
| `fenced` | {} |
| `fenceBlock` | {} |
| `fenceHeight` | {"min": 1, "max": 4} |
| `role` | {"labelKey": "role"} |
| `materialMode` | {"labelKey": "material_mode", "choices": ["SEPARATED", "GROUPED"]} |
| `elevation` | {"min": -64, "max": 64} |
| `groundDepth` | {"min": 1, "max": 16} |
| `groundBlock` | {} |
| `clearance` | {"min": 0, "max": 16} |

**Katalog-Standardwerte:** `{"block": "minecraft:grass_block", "coordinates": [{"x": 0, "y": 0, "z": 0}, {"x": 1, "y": 0, "z": 0}, {"x": 2, "y": 0, "z": 0}, {"x": 3, "y": 0, "z": 0}, {"x": 4, "y": 0, "z": 0}, {"x": 0, "y": 0, "z": 1}, {"x": 1, "y": 0, "z": 1}, {"x": 2, "y": 0, "z": 1}, {"x": 3, "y": 0, "z": 1}, {"x": 4, "y": 0, "z": 1}, {"x": 0, "y": 0, "z": 2}, {"x": 1, "y": 0, "z": 2}, {"x": 2, "y": 0, "z": 2}, {"x": 3, "y": 0, "z": 2}, {"x": 4, "y": 0, "z": 2}, {"x": 0, "y": 0, "z": 3}, {"x": 1, "y": 0, "z": 3}, {"x": 2, "y": 0, "z": 3}, {"x": 3, "y": 0, "z": 3}, {"x": 4, "y": 0, "z": 3}, {"x": 0, "y": 0, "z": 4}, {"x": 1, "y": 0, "z": 4}, {"x": 2, "y": 0, "z": 4}, {"x": 3, "y": 0, "z": 4}, {"x": 4, "y": 0, "z": 4}]}`.

## PATH

**Weg. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** PATH.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `floor` | — | `COPYCAT` |

Weitere deklarierte Anschlussmuster: `floor`. Ein `*` bezeichnet dynamische beziehungsweise wiederholte Anschlüsse.

### Deklarierte Felder

Diese technischen Pfade stammen aus dem gemeinsamen Katalog. Anschlussrelevante Auswahl steht auf der Knotenkarte; weitere Geometrie- und Materialparameter werden im Inspektor bearbeitet.

| Feld | Katalogvorgaben |
| --- | --- |
| `block` | {"labelKey": "native_block"} |
| `coordinates` | {} |
| `pathWidth` | {} |
| `groundBlock` | {} |
| `groundDepth` | {"min": 1, "max": 16} |
| `clearance` | {"min": 0, "max": 16} |
| `role` | {"labelKey": "role"} |
| `materialMode` | {"labelKey": "material_mode", "choices": ["SEPARATED", "GROUPED"]} |
| `elevation` | {"min": -64, "max": 64} |

**Katalog-Standardwerte:** `{"block": "minecraft:gravel", "coordinates": [{"x": 0, "y": 0, "z": 0}, {"x": 0, "y": 0, "z": 4}]}`.

## SEGMENT_MIRROR

**Segment spiegeln. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** `WALL`.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `in:0` | — | `WALL`, `ROOF` |
| `mirroring` | — | `MIRRORING` |

Weitere deklarierte Anschlussmuster: `in:0`, `mirroring`. Ein `*` bezeichnet dynamische beziehungsweise wiederholte Anschlüsse.

### Deklarierte Felder

Diese technischen Pfade stammen aus dem gemeinsamen Katalog. Anschlussrelevante Auswahl steht auf der Knotenkarte; weitere Geometrie- und Materialparameter werden im Inspektor bearbeitet.

| Feld | Katalogvorgaben |
| --- | --- |
| `rotationAxis` | {"labelKey": "rotation_axis", "choices": ["X", "Y", "Z"]} |
| `mirrorPositionsOnly` | {} |
| `materialMode` | {"labelKey": "material_mode", "choices": ["SEPARATED", "GROUPED"]} |
| `role` | {"labelKey": "role"} |
| `features` | {} |

**Katalog-Standardwerte:** `{"inputs": [""], "rotationAxis": "X"}`.

## COPYCAT_MIRROR

**Copycat spiegeln. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** `COPYCAT`.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `in:0` | — | `COPYCAT` |
| `mirroring` | — | `MIRRORING` |

Weitere deklarierte Anschlussmuster: `in:0`, `mirroring`. Ein `*` bezeichnet dynamische beziehungsweise wiederholte Anschlüsse.

### Deklarierte Felder

Diese technischen Pfade stammen aus dem gemeinsamen Katalog. Anschlussrelevante Auswahl steht auf der Knotenkarte; weitere Geometrie- und Materialparameter werden im Inspektor bearbeitet.

| Feld | Katalogvorgaben |
| --- | --- |
| `mirror.plane` | {"labelKey": "mirror_plane", "choices": ["X", "Y", "Z", "XY", "XY_NEGATIVE", "XZ", "XZ_NEGATIVE", "YZ", "YZ_NEGATIVE", "BODY_PPP", "BODY_PPN", "BODY_PNP", "BODY_PNN"]} |
| `materialMode` | {"labelKey": "material_mode", "choices": ["SEPARATED", "GROUPED"]} |
| `role` | {"labelKey": "role"} |

**Katalog-Standardwerte:** `{"inputs": [""], "mirror": {"plane": "X"}}`.

## SEGMENT_ROTATE

**Segment rotieren. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** `WALL`.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `in:0` | — | `WALL`, `ROOF` |
| `rotation` | — | `ROTATION` |

Weitere deklarierte Anschlussmuster: `in:0`, `rotation`. Ein `*` bezeichnet dynamische beziehungsweise wiederholte Anschlüsse.

### Deklarierte Felder

Diese technischen Pfade stammen aus dem gemeinsamen Katalog. Anschlussrelevante Auswahl steht auf der Knotenkarte; weitere Geometrie- und Materialparameter werden im Inspektor bearbeitet.

| Feld | Katalogvorgaben |
| --- | --- |
| `rotationAxis` | {"labelKey": "rotation_axis", "choices": ["X", "Y", "Z"]} |
| `quarterTurns` | {"labelKey": "rotation_angle", "min": 0, "max": 3} |
| `features` | {} |
| `materialMode` | {"labelKey": "material_mode", "choices": ["SEPARATED", "GROUPED"]} |
| `role` | {"labelKey": "role"} |

**Katalog-Standardwerte:** `{"inputs": [""], "quarterTurns": 1}`.

## COPYCAT_ROTATE

**Copycat rotieren. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** `COPYCAT`.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `in:0` | — | `COPYCAT` |
| `rotation` | — | `ROTATION` |

Weitere deklarierte Anschlussmuster: `in:0`, `rotation`. Ein `*` bezeichnet dynamische beziehungsweise wiederholte Anschlüsse.

### Deklarierte Felder

Diese technischen Pfade stammen aus dem gemeinsamen Katalog. Anschlussrelevante Auswahl steht auf der Knotenkarte; weitere Geometrie- und Materialparameter werden im Inspektor bearbeitet.

| Feld | Katalogvorgaben |
| --- | --- |
| `rotationAxis` | {"labelKey": "rotation_axis", "choices": ["X", "Y", "Z"]} |
| `quarterTurns` | {"labelKey": "rotation_angle", "min": 0, "max": 3} |
| `materialMode` | {"labelKey": "material_mode", "choices": ["SEPARATED", "GROUPED"]} |
| `role` | {"labelKey": "role"} |
| `rotationPivot` | {} |

**Katalog-Standardwerte:** `{"inputs": [""], "quarterTurns": 1}`.

## ROOM_LAYOUT

**Raumanordnung. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** ROOM_LAYOUT.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `in:0` | — | `WALL`, `ROOF` |

Weitere deklarierte Anschlussmuster: `in:*`. Ein `*` bezeichnet dynamische beziehungsweise wiederholte Anschlüsse.

### Deklarierte Felder

Diese technischen Pfade stammen aus dem gemeinsamen Katalog. Anschlussrelevante Auswahl steht auf der Knotenkarte; weitere Geometrie- und Materialparameter werden im Inspektor bearbeitet.

| Feld | Katalogvorgaben |
| --- | --- |
| `roomLayout` | {} |

## BAY_WINDOW

**Erker. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** BAY_WINDOW.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `semantic:bay:wall` | — | `WALL` |
| `semantic:bay:front` | — | `WALL` |
| `semantic:bay:floor` | — | `FLOOR`, `WALL` |
| `semantic:bay:ceiling` | — | `CEILING`, `WALL` |

### Deklarierte Felder

Diese technischen Pfade stammen aus dem gemeinsamen Katalog. Anschlussrelevante Auswahl steht auf der Knotenkarte; weitere Geometrie- und Materialparameter werden im Inspektor bearbeitet.

| Feld | Katalogvorgaben |
| --- | --- |
| `bayWindow` | {} |

**Katalog-Standardwerte:** `{"bayWindow": {"width": 3, "depth": 2, "wall": "", "front": "", "floor": "", "ceiling": ""}}`.

## DORMER

**Gaube. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** DORMER.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `semantic:dormer:wall` | — | `WALL` |
| `semantic:dormer:front` | — | `WALL` |
| `semantic:dormer:roof` | — | `COPYCAT` |

### Deklarierte Felder

Diese technischen Pfade stammen aus dem gemeinsamen Katalog. Anschlussrelevante Auswahl steht auf der Knotenkarte; weitere Geometrie- und Materialparameter werden im Inspektor bearbeitet.

| Feld | Katalogvorgaben |
| --- | --- |
| `dormer` | {} |

**Katalog-Standardwerte:** `{"dormer": {"width": 3, "depth": 3, "wallHeight": 2, "slope": {"p": 1, "q": 1}, "wall": "", "front": "", "roof": ""}}`.

## SEGMENT_UNION

**Segment-Vereinigung. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** `WALL`.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `in:0` | — | `WALL`, `ROOF` |
| `in:1` | — | `WALL`, `ROOF` |

Weitere deklarierte Anschlussmuster: `in:*`. Ein `*` bezeichnet dynamische beziehungsweise wiederholte Anschlüsse.

### Einstellungen direkt auf der Karte

| Einstellung | Schlüssel | Auswahl / Bereich |
| --- | --- | --- |
| Eingänge | `$inputCount` | 2…16 |

### Deklarierte Felder

Diese technischen Pfade stammen aus dem gemeinsamen Katalog. Anschlussrelevante Auswahl steht auf der Knotenkarte; weitere Geometrie- und Materialparameter werden im Inspektor bearbeitet.

| Feld | Katalogvorgaben |
| --- | --- |
| `materialMode` | {"labelKey": "material_mode", "choices": ["SEPARATED", "GROUPED"]} |
| `role` | {"labelKey": "role"} |

**Katalog-Standardwerte:** `{"inputs": ["", ""]}`.

## SEGMENT_INTERSECTION

**Segment-Schnitt. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** `WALL`.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `in:0` | — | `WALL`, `ROOF` |
| `in:1` | — | `WALL`, `ROOF` |

Weitere deklarierte Anschlussmuster: `in:*`. Ein `*` bezeichnet dynamische beziehungsweise wiederholte Anschlüsse.

### Einstellungen direkt auf der Karte

| Einstellung | Schlüssel | Auswahl / Bereich |
| --- | --- | --- |
| Eingänge | `$inputCount` | 2…16 |

### Deklarierte Felder

Diese technischen Pfade stammen aus dem gemeinsamen Katalog. Anschlussrelevante Auswahl steht auf der Knotenkarte; weitere Geometrie- und Materialparameter werden im Inspektor bearbeitet.

| Feld | Katalogvorgaben |
| --- | --- |
| `materialMode` | {"labelKey": "material_mode", "choices": ["SEPARATED", "GROUPED"]} |
| `role` | {"labelKey": "role"} |

**Katalog-Standardwerte:** `{"inputs": ["", ""]}`.

## SEGMENT_DIFFERENCE

**Segment-Differenz. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** `WALL`.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `in:0` | — | `WALL`, `ROOF` |
| `in:1` | — | `WALL`, `ROOF` |

Weitere deklarierte Anschlussmuster: `in:*`. Ein `*` bezeichnet dynamische beziehungsweise wiederholte Anschlüsse.

### Deklarierte Felder

Diese technischen Pfade stammen aus dem gemeinsamen Katalog. Anschlussrelevante Auswahl steht auf der Knotenkarte; weitere Geometrie- und Materialparameter werden im Inspektor bearbeitet.

| Feld | Katalogvorgaben |
| --- | --- |
| `materialMode` | {"labelKey": "material_mode", "choices": ["SEPARATED", "GROUPED"]} |
| `role` | {"labelKey": "role"} |

**Katalog-Standardwerte:** `{"inputs": ["", ""]}`.

## SEGMENT_SYMMETRIC_DIFFERENCE

**Symmetrische Segment-Differenz. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** `WALL`.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `in:0` | — | `WALL`, `ROOF` |
| `in:1` | — | `WALL`, `ROOF` |

Weitere deklarierte Anschlussmuster: `in:*`. Ein `*` bezeichnet dynamische beziehungsweise wiederholte Anschlüsse.

### Einstellungen direkt auf der Karte

| Einstellung | Schlüssel | Auswahl / Bereich |
| --- | --- | --- |
| Eingänge | `$inputCount` | 2…16 |

### Deklarierte Felder

Diese technischen Pfade stammen aus dem gemeinsamen Katalog. Anschlussrelevante Auswahl steht auf der Knotenkarte; weitere Geometrie- und Materialparameter werden im Inspektor bearbeitet.

| Feld | Katalogvorgaben |
| --- | --- |
| `materialMode` | {"labelKey": "material_mode", "choices": ["SEPARATED", "GROUPED"]} |
| `role` | {"labelKey": "role"} |

**Katalog-Standardwerte:** `{"inputs": ["", ""]}`.

## COPYCAT_UNION

**Copycat-Vereinigung. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** `COPYCAT`.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `in:0` | — | `COPYCAT` |
| `in:1` | — | `COPYCAT` |

Weitere deklarierte Anschlussmuster: `in:*`. Ein `*` bezeichnet dynamische beziehungsweise wiederholte Anschlüsse.

### Einstellungen direkt auf der Karte

| Einstellung | Schlüssel | Auswahl / Bereich |
| --- | --- | --- |
| Eingänge | `$inputCount` | 0…16 |

### Deklarierte Felder

Diese technischen Pfade stammen aus dem gemeinsamen Katalog. Anschlussrelevante Auswahl steht auf der Knotenkarte; weitere Geometrie- und Materialparameter werden im Inspektor bearbeitet.

| Feld | Katalogvorgaben |
| --- | --- |
| `materialMode` | {"labelKey": "material_mode", "choices": ["SEPARATED", "GROUPED"]} |
| `role` | {"labelKey": "role"} |

**Katalog-Standardwerte:** `{"inputs": ["", ""]}`.

## COPYCAT_INTERSECTION

**Copycat-Schnitt. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** `COPYCAT`.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `in:0` | — | `COPYCAT` |
| `in:1` | — | `COPYCAT` |

Weitere deklarierte Anschlussmuster: `in:*`. Ein `*` bezeichnet dynamische beziehungsweise wiederholte Anschlüsse.

### Einstellungen direkt auf der Karte

| Einstellung | Schlüssel | Auswahl / Bereich |
| --- | --- | --- |
| Eingänge | `$inputCount` | 0…16 |

### Deklarierte Felder

Diese technischen Pfade stammen aus dem gemeinsamen Katalog. Anschlussrelevante Auswahl steht auf der Knotenkarte; weitere Geometrie- und Materialparameter werden im Inspektor bearbeitet.

| Feld | Katalogvorgaben |
| --- | --- |
| `materialMode` | {"labelKey": "material_mode", "choices": ["SEPARATED", "GROUPED"]} |
| `role` | {"labelKey": "role"} |

**Katalog-Standardwerte:** `{"inputs": ["", ""]}`.

## COPYCAT_DIFFERENCE

**Copycat-Differenz. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** `COPYCAT`.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `in:0` | — | `COPYCAT` |
| `in:1` | — | `COPYCAT` |

Weitere deklarierte Anschlussmuster: `in:*`. Ein `*` bezeichnet dynamische beziehungsweise wiederholte Anschlüsse.

### Deklarierte Felder

Diese technischen Pfade stammen aus dem gemeinsamen Katalog. Anschlussrelevante Auswahl steht auf der Knotenkarte; weitere Geometrie- und Materialparameter werden im Inspektor bearbeitet.

| Feld | Katalogvorgaben |
| --- | --- |
| `materialMode` | {"labelKey": "material_mode", "choices": ["SEPARATED", "GROUPED"]} |
| `role` | {"labelKey": "role"} |

**Katalog-Standardwerte:** `{"inputs": ["", ""]}`.

## COPYCAT_SYMMETRIC_DIFFERENCE

**Symmetrische Copycat-Differenz. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** `COPYCAT`.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `in:0` | — | `COPYCAT` |
| `in:1` | — | `COPYCAT` |

Weitere deklarierte Anschlussmuster: `in:*`. Ein `*` bezeichnet dynamische beziehungsweise wiederholte Anschlüsse.

### Einstellungen direkt auf der Karte

| Einstellung | Schlüssel | Auswahl / Bereich |
| --- | --- | --- |
| Eingänge | `$inputCount` | 2…16 |

### Deklarierte Felder

Diese technischen Pfade stammen aus dem gemeinsamen Katalog. Anschlussrelevante Auswahl steht auf der Knotenkarte; weitere Geometrie- und Materialparameter werden im Inspektor bearbeitet.

| Feld | Katalogvorgaben |
| --- | --- |
| `materialMode` | {"labelKey": "material_mode", "choices": ["SEPARATED", "GROUPED"]} |
| `role` | {"labelKey": "role"} |

**Katalog-Standardwerte:** `{"inputs": ["", ""]}`.

## ROTATION

**Rotation. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** ROTATION.

### Anschlüsse im Standardentwurf

Keine festen Eingänge im offenen Standardentwurf.

### Deklarierte Felder

Diese technischen Pfade stammen aus dem gemeinsamen Katalog. Anschlussrelevante Auswahl steht auf der Knotenkarte; weitere Geometrie- und Materialparameter werden im Inspektor bearbeitet.

| Feld | Katalogvorgaben |
| --- | --- |
| `rotations` | {} |
| `rotationPivot` | {} |

**Katalog-Standardwerte:** `{"rotations": [{"axis": "Y", "quarterTurns": 1}]}`.

## MIRRORING

**Spiegelungen. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** MIRRORING.

### Anschlüsse im Standardentwurf

Keine festen Eingänge im offenen Standardentwurf.

### Deklarierte Felder

Diese technischen Pfade stammen aus dem gemeinsamen Katalog. Anschlussrelevante Auswahl steht auf der Knotenkarte; weitere Geometrie- und Materialparameter werden im Inspektor bearbeitet.

| Feld | Katalogvorgaben |
| --- | --- |
| `mirrors` | {} |

**Katalog-Standardwerte:** `{"mirrors": [{"plane": "X"}]}`.

## INT

**Ganzzahl. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** `INT`.

[Zahlenmodell, Typableitung, Überlauf, Rest und Teilbarkeitsrichtung](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio-Zahlen-und-Daecher#ganzzahl-und-anzahl). Eine Anzahl ist an Ganzzahl-Eingängen zulässig; die Gegenrichtung erfordert eine ausdrückliche Umwandlung.

### Anschlüsse im Standardentwurf

Keine festen Eingänge im offenen Standardentwurf.

### Einstellungen direkt auf der Karte

| Einstellung | Schlüssel | Auswahl / Bereich |
| --- | --- | --- |
| Zahlentyp | `$numberType` | Anzahl, Ganzzahl |
| Wert | `countValue` | -2147483648…2147483647 |

### Deklarierte Felder

Diese technischen Pfade stammen aus dem gemeinsamen Katalog. Anschlussrelevante Auswahl steht auf der Knotenkarte; weitere Geometrie- und Materialparameter werden im Inspektor bearbeitet.

| Feld | Katalogvorgaben |
| --- | --- |
| `countValue` | {"min": -2147483648, "max": 2147483647} |

**Katalog-Standardwerte:** `{"inputs": [], "countValue": 4}`.

## ROTATION_SEGMENT

**Rotationssegment. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** `WALL`.

Erzeugende Operation im Segment-Operator. [Schachtsegmente und Gebäudekontext](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio-Zahlen-und-Daecher#schacht--und-aufzugssegmente).

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `length` | — | `COUNT` |
| `in:0` | — | `COPYCAT` |

Weitere deklarierte Anschlussmuster: `length`, `in:0`. Ein `*` bezeichnet dynamische beziehungsweise wiederholte Anschlüsse.

### Deklarierte Felder

Diese technischen Pfade stammen aus dem gemeinsamen Katalog. Anschlussrelevante Auswahl steht auf der Knotenkarte; weitere Geometrie- und Materialparameter werden im Inspektor bearbeitet.

| Feld | Katalogvorgaben |
| --- | --- |
| `length` | {"labelKey": "bg_fixed_length", "min": 1, "max": 128} |
| `materialMode` | {"labelKey": "material_mode", "choices": ["SEPARATED", "GROUPED"]} |
| `role` | {"labelKey": "role"} |
| `columnMode` | {"choices": ["OVERLAY", "ADJACENT"]} |

**Katalog-Standardwerte:** `{"inputs": [""], "length": 4, "height": 1, "depth": 1, "module": "", "columnMode": "OVERLAY"}`.

## POSITION

**Position (hB). Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** `POSITION`.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `in:0` | — | `INT` |
| `in:1` | — | `INT` |
| `in:2` | — | `INT` |

Weitere deklarierte Anschlussmuster: `in:*`. Ein `*` bezeichnet dynamische beziehungsweise wiederholte Anschlüsse.

### Deklarierte Felder

Diese technischen Pfade stammen aus dem gemeinsamen Katalog. Anschlussrelevante Auswahl steht auf der Knotenkarte; weitere Geometrie- und Materialparameter werden im Inspektor bearbeitet.

| Feld | Katalogvorgaben |
| --- | --- |
| `translation` | {} |

**Katalog-Standardwerte:** `{"translation": {"x": 0, "y": 0, "z": 0}, "inputs": ["", "", ""]}`.

## COPYCAT_POSITION

**Copycat positionieren. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** `COPYCAT`.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `in:0` | — | `COPYCAT` |
| `positionValue` | — | `POSITION` |

Weitere deklarierte Anschlussmuster: `in:0`, `positionValue`. Ein `*` bezeichnet dynamische beziehungsweise wiederholte Anschlüsse.

### Deklarierte Felder

Diese technischen Pfade stammen aus dem gemeinsamen Katalog. Anschlussrelevante Auswahl steht auf der Knotenkarte; weitere Geometrie- und Materialparameter werden im Inspektor bearbeitet.

| Feld | Katalogvorgaben |
| --- | --- |
| `translation` | {} |

**Katalog-Standardwerte:** `{"inputs": [""]}`.

## INT_ADD

**Anzahl addieren. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** Unbestimmt; aus Operation und Eingängen abgeleitet.

[Zahlenmodell, Typableitung, Überlauf, Rest und Teilbarkeitsrichtung](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio-Zahlen-und-Daecher#ganzzahl-und-anzahl). Eine Anzahl ist an Ganzzahl-Eingängen zulässig; die Gegenrichtung erfordert eine ausdrückliche Umwandlung.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `in:0` | — | `INT` |
| `in:1` | — | `INT` |

Weitere deklarierte Anschlussmuster: `in:*`. Ein `*` bezeichnet dynamische beziehungsweise wiederholte Anschlüsse.

### Einstellungen direkt auf der Karte

| Einstellung | Schlüssel | Auswahl / Bereich |
| --- | --- | --- |
| Eingänge | `$inputCount` | 2…16 |

**Katalog-Standardwerte:** `{"inputs": ["", ""]}`.

## INT_SUBTRACT

**Anzahl subtrahieren. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** `INT`.

[Zahlenmodell, Typableitung, Überlauf, Rest und Teilbarkeitsrichtung](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio-Zahlen-und-Daecher#ganzzahl-und-anzahl). Eine Anzahl ist an Ganzzahl-Eingängen zulässig; die Gegenrichtung erfordert eine ausdrückliche Umwandlung.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `in:0` | — | `INT` |
| `in:1` | — | `INT` |

Weitere deklarierte Anschlussmuster: `in:*`. Ein `*` bezeichnet dynamische beziehungsweise wiederholte Anschlüsse.

**Katalog-Standardwerte:** `{"inputs": ["", ""]}`.

## INT_MULTIPLY

**Anzahl multiplizieren. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** Unbestimmt; aus Operation und Eingängen abgeleitet.

[Zahlenmodell, Typableitung, Überlauf, Rest und Teilbarkeitsrichtung](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio-Zahlen-und-Daecher#ganzzahl-und-anzahl). Eine Anzahl ist an Ganzzahl-Eingängen zulässig; die Gegenrichtung erfordert eine ausdrückliche Umwandlung.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `in:0` | — | `INT` |
| `in:1` | — | `INT` |

Weitere deklarierte Anschlussmuster: `in:*`. Ein `*` bezeichnet dynamische beziehungsweise wiederholte Anschlüsse.

### Einstellungen direkt auf der Karte

| Einstellung | Schlüssel | Auswahl / Bereich |
| --- | --- | --- |
| Eingänge | `$inputCount` | 2…16 |

**Katalog-Standardwerte:** `{"inputs": ["", ""]}`.

## INT_DIVIDE

**Anzahl dividieren. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** Unbestimmt; aus Operation und Eingängen abgeleitet.

[Zahlenmodell, Typableitung, Überlauf, Rest und Teilbarkeitsrichtung](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio-Zahlen-und-Daecher#ganzzahl-und-anzahl). Eine Anzahl ist an Ganzzahl-Eingängen zulässig; die Gegenrichtung erfordert eine ausdrückliche Umwandlung.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `in:0` | — | `INT` |
| `in:1` | — | `INT` |

Weitere deklarierte Anschlussmuster: `in:*`. Ein `*` bezeichnet dynamische beziehungsweise wiederholte Anschlüsse.

**Katalog-Standardwerte:** `{"inputs": ["", ""]}`.

## INT_MIN

**Anzahl Minimum. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** Unbestimmt; aus Operation und Eingängen abgeleitet.

[Zahlenmodell, Typableitung, Überlauf, Rest und Teilbarkeitsrichtung](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio-Zahlen-und-Daecher#ganzzahl-und-anzahl). Eine Anzahl ist an Ganzzahl-Eingängen zulässig; die Gegenrichtung erfordert eine ausdrückliche Umwandlung.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `in:0` | — | `INT` |
| `in:1` | — | `INT` |

Weitere deklarierte Anschlussmuster: `in:*`. Ein `*` bezeichnet dynamische beziehungsweise wiederholte Anschlüsse.

### Einstellungen direkt auf der Karte

| Einstellung | Schlüssel | Auswahl / Bereich |
| --- | --- | --- |
| Eingänge | `$inputCount` | 2…16 |

**Katalog-Standardwerte:** `{"inputs": ["", ""]}`.

## INT_MAX

**Anzahl Maximum. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** Unbestimmt; aus Operation und Eingängen abgeleitet.

[Zahlenmodell, Typableitung, Überlauf, Rest und Teilbarkeitsrichtung](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio-Zahlen-und-Daecher#ganzzahl-und-anzahl). Eine Anzahl ist an Ganzzahl-Eingängen zulässig; die Gegenrichtung erfordert eine ausdrückliche Umwandlung.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `in:0` | — | `INT` |
| `in:1` | — | `INT` |

Weitere deklarierte Anschlussmuster: `in:*`. Ein `*` bezeichnet dynamische beziehungsweise wiederholte Anschlüsse.

### Einstellungen direkt auf der Karte

| Einstellung | Schlüssel | Auswahl / Bereich |
| --- | --- | --- |
| Eingänge | `$inputCount` | 2…16 |

**Katalog-Standardwerte:** `{"inputs": ["", ""]}`.

## POSITION_ADD

**Position addieren. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** `POSITION`.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `in:0` | — | `POSITION` |
| `in:1` | — | `POSITION` |

Weitere deklarierte Anschlussmuster: `in:*`. Ein `*` bezeichnet dynamische beziehungsweise wiederholte Anschlüsse.

### Einstellungen direkt auf der Karte

| Einstellung | Schlüssel | Auswahl / Bereich |
| --- | --- | --- |
| Eingänge | `$inputCount` | 2…16 |

**Katalog-Standardwerte:** `{"inputs": ["", ""]}`.

## POSITION_SUBTRACT

**Position subtrahieren. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** `POSITION`.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `in:0` | — | `POSITION` |
| `in:1` | — | `POSITION` |

Weitere deklarierte Anschlussmuster: `in:*`. Ein `*` bezeichnet dynamische beziehungsweise wiederholte Anschlüsse.

**Katalog-Standardwerte:** `{"inputs": ["", ""]}`.

## POSITION_MULTIPLY

**Position multiplizieren. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** `POSITION`.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `in:0` | — | `POSITION` |
| `in:1` | — | `POSITION` |

Weitere deklarierte Anschlussmuster: `in:*`. Ein `*` bezeichnet dynamische beziehungsweise wiederholte Anschlüsse.

### Einstellungen direkt auf der Karte

| Einstellung | Schlüssel | Auswahl / Bereich |
| --- | --- | --- |
| Eingänge | `$inputCount` | 2…16 |

**Katalog-Standardwerte:** `{"inputs": ["", ""]}`.

## POSITION_DIVIDE

**Position dividieren. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** `POSITION`.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `in:0` | — | `POSITION` |
| `in:1` | — | `POSITION` |

Weitere deklarierte Anschlussmuster: `in:*`. Ein `*` bezeichnet dynamische beziehungsweise wiederholte Anschlüsse.

**Katalog-Standardwerte:** `{"inputs": ["", ""]}`.

## POSITION_MIN

**Position Minimum. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** `POSITION`.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `in:0` | — | `POSITION` |
| `in:1` | — | `POSITION` |

Weitere deklarierte Anschlussmuster: `in:*`. Ein `*` bezeichnet dynamische beziehungsweise wiederholte Anschlüsse.

### Einstellungen direkt auf der Karte

| Einstellung | Schlüssel | Auswahl / Bereich |
| --- | --- | --- |
| Eingänge | `$inputCount` | 2…16 |

**Katalog-Standardwerte:** `{"inputs": ["", ""]}`.

## POSITION_MAX

**Position Maximum. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** `POSITION`.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `in:0` | — | `POSITION` |
| `in:1` | — | `POSITION` |

Weitere deklarierte Anschlussmuster: `in:*`. Ein `*` bezeichnet dynamische beziehungsweise wiederholte Anschlüsse.

### Einstellungen direkt auf der Karte

| Einstellung | Schlüssel | Auswahl / Bereich |
| --- | --- | --- |
| Eingänge | `$inputCount` | 2…16 |

**Katalog-Standardwerte:** `{"inputs": ["", ""]}`.

## POSITION_X

**Position zerlegen · X. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** `INT`.

Die Familie Positionsoperator enthält auch Zerlegen. Eine Position verwendet Ganzzahlkomponenten; Zerlegen stellt X/Y/Z als getrennte Ganzzahl-Ausgänge bereit. [Zahlen und Positionen](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio-Zahlen-und-Daecher#zahlenoperator).

### Sichtbare Ausgänge

| Kennung | Name | Typ |
| --- | --- | --- |
| `X` | X · erste horizontale Achse · Ost/West | `INT` |
| `Y` | Y · vertikale Achse | `INT` |
| `Z` | Z · zweite horizontale Achse · Süd/Nord | `INT` |

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `in:0` | — | `POSITION` |

Weitere deklarierte Anschlussmuster: `in:*`. Ein `*` bezeichnet dynamische beziehungsweise wiederholte Anschlüsse.

**Katalog-Standardwerte:** `{"inputs": [""]}`.

## POSITION_Y

**Position zerlegen · Y. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** `INT`.

Die Familie Positionsoperator enthält auch Zerlegen. Eine Position verwendet Ganzzahlkomponenten; Zerlegen stellt X/Y/Z als getrennte Ganzzahl-Ausgänge bereit. [Zahlen und Positionen](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio-Zahlen-und-Daecher#zahlenoperator).

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `in:0` | — | `POSITION` |

Weitere deklarierte Anschlussmuster: `in:*`. Ein `*` bezeichnet dynamische beziehungsweise wiederholte Anschlüsse.

**Katalog-Standardwerte:** `{"inputs": [""]}`.

## POSITION_Z

**Position zerlegen · Z. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** `INT`.

Die Familie Positionsoperator enthält auch Zerlegen. Eine Position verwendet Ganzzahlkomponenten; Zerlegen stellt X/Y/Z als getrennte Ganzzahl-Ausgänge bereit. [Zahlen und Positionen](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio-Zahlen-und-Daecher#zahlenoperator).

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `in:0` | — | `POSITION` |

Weitere deklarierte Anschlussmuster: `in:*`. Ein `*` bezeichnet dynamische beziehungsweise wiederholte Anschlüsse.

**Katalog-Standardwerte:** `{"inputs": [""]}`.

## TRANSFORMATION

**Transformation. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** `TRANSFORMATION`.

Die Transformationsreihenfolge wird direkt im Knoten gewählt; Standard ist SRP. Transformieren gehört zur jeweiligen Copycat- oder Segmentfamilie. [Transformationen](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio-Transformationen).

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `mirroring` | — | `MIRRORING` |
| `rotation` | — | `ROTATION` |
| `positionValue` | — | `POSITION` |

Weitere deklarierte Anschlussmuster: `mirroring`, `rotation`, `positionValue`. Ein `*` bezeichnet dynamische beziehungsweise wiederholte Anschlüsse.

### Einstellungen direkt auf der Karte

| Einstellung | Schlüssel | Auswahl / Bereich |
| --- | --- | --- |
| Reihenfolge | `transformationOrder` | SRP · Spiegeln → Rotieren → Positionieren, SPR · Spiegeln → Positionieren → Rotieren, RSP · Rotieren → Spiegeln → Positionieren, RPS · Rotieren → Positionieren → Spiegeln, PRS · Positionieren → Rotieren → Spiegeln, PSR · Positionieren → Spiegeln → Rotieren |

**Katalog-Standardwerte:** `{"rotationAxis": "Y", "quarterTurns": 0, "transformationOrder": "SRP"}`.

## COPYCAT_TRANSFORM

**Copycat transformieren. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** `COPYCAT`.

Die Transformationsreihenfolge wird direkt im Knoten gewählt; Standard ist SRP. Transformieren gehört zur jeweiligen Copycat- oder Segmentfamilie. [Transformationen](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio-Transformationen).

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `in:0` | — | `COPYCAT` |
| `transformationValue` | — | `TRANSFORMATION` |

Weitere deklarierte Anschlussmuster: `in:0`, `transformationValue`. Ein `*` bezeichnet dynamische beziehungsweise wiederholte Anschlüsse.

### Deklarierte Felder

Diese technischen Pfade stammen aus dem gemeinsamen Katalog. Anschlussrelevante Auswahl steht auf der Knotenkarte; weitere Geometrie- und Materialparameter werden im Inspektor bearbeitet.

| Feld | Katalogvorgaben |
| --- | --- |
| `materialMode` | {"choices": ["SEPARATED", "GROUPED"]} |
| `role` | {} |

**Katalog-Standardwerte:** `{"inputs": [""]}`.

## SEGMENT_TRANSFORM

**Segment transformieren. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** `WALL`.

Die Transformationsreihenfolge wird direkt im Knoten gewählt; Standard ist SRP. Transformieren gehört zur jeweiligen Copycat- oder Segmentfamilie. [Transformationen](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio-Transformationen).

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `in:0` | — | `WALL`, `ROOF` |
| `transformationValue` | — | `TRANSFORMATION` |

Weitere deklarierte Anschlussmuster: `in:0`, `transformationValue`. Ein `*` bezeichnet dynamische beziehungsweise wiederholte Anschlüsse.

### Deklarierte Felder

Diese technischen Pfade stammen aus dem gemeinsamen Katalog. Anschlussrelevante Auswahl steht auf der Knotenkarte; weitere Geometrie- und Materialparameter werden im Inspektor bearbeitet.

| Feld | Katalogvorgaben |
| --- | --- |
| `materialMode` | {"choices": ["SEPARATED", "GROUPED"]} |
| `role` | {} |

**Katalog-Standardwerte:** `{"inputs": [""]}`.

## COPYCAT_OPERATOR

**Copycat-Operator. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** `COPYCAT`.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `in:0` | — | `COPYCAT` |
| `in:1` | — | `COPYCAT` |

### Einstellungen direkt auf der Karte

| Einstellung | Schlüssel | Auswahl / Bereich |
| --- | --- | --- |
| Eingänge | `$inputCount` | 2…16 |

### Operationen der Familie

| Gespeicherte Operation | Name | Eingangsanzahl |
| --- | --- | --- |
| `UNION` | Vereinigung | 2–16 |
| `INTERSECTION` | Schnitt | 2–16 |
| `DIFFERENCE` | Differenz | 2–2 |
| `SYMMETRIC_DIFFERENCE` | Symmetrische Differenz | 2–16 |
| `ROTATE` | Rotieren | 2–2 |
| `MIRROR` | Spiegeln | 2–2 |
| `TRANSLATE` | Positionieren | 2–2 |
| `INVERT` | Invertieren | 1–1 |

**Katalog-Standardwerte:** `{"operation": "UNION", "inputs": ["", ""], "numberValue": 0, "comparisonValue": 0, "booleanValue": false, "translation": {"x": 0, "y": 0, "z": 0}, "rotationAxis": "Y", "quarterTurns": 0}`.

## SEGMENT_OPERATOR

**Segment-Operator. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** `WALL`.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `in:0` | — | `WALL`, `SEGMENT_LAYOUT`, `FLOOR`, `CEILING`, `ROOF` |
| `in:1` | — | `WALL`, `SEGMENT_LAYOUT`, `FLOOR`, `CEILING`, `ROOF` |

### Einstellungen direkt auf der Karte

| Einstellung | Schlüssel | Auswahl / Bereich |
| --- | --- | --- |
| Eingänge | `$inputCount` | 2…16 |

### Operationen der Familie

| Gespeicherte Operation | Name | Eingangsanzahl |
| --- | --- | --- |
| `UNION` | Vereinigung | 2–16 |
| `INTERSECTION` | Schnitt | 2–16 |
| `DIFFERENCE` | Differenz | 2–2 |
| `SYMMETRIC_DIFFERENCE` | Symmetrische Differenz | 2–16 |
| `ROTATE` | Rotieren | 2–2 |
| `MIRROR` | Spiegeln | 2–2 |
| `TRANSLATE` | Positionieren | 2–2 |

**Katalog-Standardwerte:** `{"operation": "UNION", "inputs": ["", ""], "numberValue": 0, "comparisonValue": 0, "booleanValue": false, "translation": {"x": 0, "y": 0, "z": 0}, "rotationAxis": "Y", "quarterTurns": 0}`.

## POSITION_OPERATOR

**Positionsoperator. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** `POSITION`.

Die Familie Positionsoperator enthält auch Zerlegen. Eine Position verwendet Ganzzahlkomponenten; Zerlegen stellt X/Y/Z als getrennte Ganzzahl-Ausgänge bereit. [Zahlen und Positionen](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio-Zahlen-und-Daecher#zahlenoperator).

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `in:0` | — | `COUNT`, `INT` |
| `in:1` | — | `COUNT`, `INT` |
| `in:2` | — | `COUNT`, `INT` |

### Operationen der Familie

| Gespeicherte Operation | Name | Eingangsanzahl |
| --- | --- | --- |
| `VALUE` | XYZ-Wert | 3–3 |
| `ADD` | Addieren | 2–2 |
| `SUBTRACT` | Subtrahieren | 2–2 |
| `SCALE` | Skalieren | 2–2 |
| `ROTATE` | Rotieren | 2–2 |
| `MIRROR` | Spiegeln | 2–2 |
| `MULTIPLY` | Komponenten multiplizieren | 2–2 |
| `DIVIDE` | Komponenten dividieren | 2–2 |
| `MIN` | Komponentenminimum | 2–2 |
| `MAX` | Komponentenmaximum | 2–2 |

**Katalog-Standardwerte:** `{"operation": "VALUE", "inputs": ["", "", ""], "numberValue": 0, "comparisonValue": 0, "booleanValue": false, "translation": {"x": 0, "y": 0, "z": 0}, "rotationAxis": "Y", "quarterTurns": 0}`.

## NUMBER_OPERATOR

**Zahlenoperator. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** `INT`.

[Zahlenmodell, Typableitung, Überlauf, Rest und Teilbarkeitsrichtung](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio-Zahlen-und-Daecher#ganzzahl-und-anzahl). Eine Anzahl ist an Ganzzahl-Eingängen zulässig; die Gegenrichtung erfordert eine ausdrückliche Umwandlung.

### Anschlüsse im Standardentwurf

Keine festen Eingänge im offenen Standardentwurf.

### Operationen der Familie

| Gespeicherte Operation | Name | Eingangsanzahl |
| --- | --- | --- |
| `VALUE` | Ganzzahlwert | 0–0 |
| `ADD` | Addition | 2–2 |
| `SUBTRACT` | Subtraktion | 2–2 |
| `MULTIPLY` | Multiplikation | 2–2 |
| `DIVIDE` | Ganzzahldivision | 2–2 |
| `REMAINDER` | Rest | 2–2 |
| `MIN` | Minimum | 2–2 |
| `MAX` | Maximum | 2–2 |
| `ABS` | Betrag | 1–1 |

**Katalog-Standardwerte:** `{"operation": "VALUE", "inputs": [], "numberValue": 0, "comparisonValue": 0, "booleanValue": false, "translation": {"x": 0, "y": 0, "z": 0}, "rotationAxis": "Y", "quarterTurns": 0}`.

## RELATION_OPERATOR

**Zahlenvergleich. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** `BOOLEAN`.

[Zahlenmodell, Typableitung, Überlauf, Rest und Teilbarkeitsrichtung](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio-Zahlen-und-Daecher#ganzzahl-und-anzahl). Eine Anzahl ist an Ganzzahl-Eingängen zulässig; die Gegenrichtung erfordert eine ausdrückliche Umwandlung.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `in:0` | — | `COUNT`, `INT` |
| `in:1` | — | `COUNT`, `INT` |

### Operationen der Familie

| Gespeicherte Operation | Name | Eingangsanzahl |
| --- | --- | --- |
| `EQUAL` | Gleich | 2–2 |
| `NOT_EQUAL` | Ungleich | 2–2 |
| `LESS` | Kleiner | 2–2 |
| `LESS_EQUAL` | Kleiner oder gleich | 2–2 |
| `GREATER` | Größer | 2–2 |
| `GREATER_EQUAL` | Größer oder gleich | 2–2 |
| `DIVISIBLE` | Ist teilbar durch | 2–2 |

**Katalog-Standardwerte:** `{"operation": "EQUAL", "inputs": ["", ""], "numberValue": 0, "comparisonValue": 0, "booleanValue": false, "translation": {"x": 0, "y": 0, "z": 0}, "rotationAxis": "Y", "quarterTurns": 0}`.

## STATEMENT_OPERATOR

**Booleanoperator. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** `BOOLEAN`.

### Anschlüsse im Standardentwurf

Keine festen Eingänge im offenen Standardentwurf.

### Operationen der Familie

| Gespeicherte Operation | Name | Eingangsanzahl |
| --- | --- | --- |
| `VALUE` | Wahr/Falsch | 0–0 |
| `AND` | UND | 2–2 |
| `OR` | ODER | 2–2 |
| `XOR` | Entweder oder | 2–2 |
| `NOT` | NICHT | 1–1 |
| `IMPLIES` | Implikation | 2–2 |
| `EQUIVALENT` | Äquivalenz | 2–2 |

**Katalog-Standardwerte:** `{"operation": "VALUE", "inputs": [], "numberValue": 0, "comparisonValue": 0, "booleanValue": false, "translation": {"x": 0, "y": 0, "z": 0}, "rotationAxis": "Y", "quarterTurns": 0}`.

## BOOLEAN

**Booleanwert. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** `BOOLEAN`.

### Anschlüsse im Standardentwurf

Keine festen Eingänge im offenen Standardentwurf.

### Einstellungen direkt auf der Karte

| Einstellung | Schlüssel | Auswahl / Bereich |
| --- | --- | --- |
| Booleanwert | `booleanValue` | Falsch, Wahr |

### Deklarierte Felder

Diese technischen Pfade stammen aus dem gemeinsamen Katalog. Anschlussrelevante Auswahl steht auf der Knotenkarte; weitere Geometrie- und Materialparameter werden im Inspektor bearbeitet.

| Feld | Katalogvorgaben |
| --- | --- |
| `booleanValue` | {} |

**Katalog-Standardwerte:** `{"inputs": [], "booleanValue": false}`.

## INT_COMPARE

**Zahlenvergleich. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** `BOOLEAN`.

[Zahlenmodell, Typableitung, Überlauf, Rest und Teilbarkeitsrichtung](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio-Zahlen-und-Daecher#ganzzahl-und-anzahl). Eine Anzahl ist an Ganzzahl-Eingängen zulässig; die Gegenrichtung erfordert eine ausdrückliche Umwandlung.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `in:0` | — | `INT` |
| `in:1` | — | `INT` |

Weitere deklarierte Anschlussmuster: `in:0`, `in:1`. Ein `*` bezeichnet dynamische beziehungsweise wiederholte Anschlüsse.

### Einstellungen direkt auf der Karte

| Einstellung | Schlüssel | Auswahl / Bereich |
| --- | --- | --- |
| Vergleich | `operation` | Gleich, Ungleich, Kleiner, Kleiner oder gleich, Größer, Größer oder gleich, Ist teilbar durch |

### Deklarierte Felder

Diese technischen Pfade stammen aus dem gemeinsamen Katalog. Anschlussrelevante Auswahl steht auf der Knotenkarte; weitere Geometrie- und Materialparameter werden im Inspektor bearbeitet.

| Feld | Katalogvorgaben |
| --- | --- |
| `operation` | {"choices": ["EQUAL", "NOT_EQUAL", "LESS", "LESS_EQUAL", "GREATER", "GREATER_EQUAL", "DIVISIBLE"]} |

**Katalog-Standardwerte:** `{"inputs": ["", ""], "operation": "EQUAL"}`.

## BOOLEAN_LOGIC

**Booleanoperator. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** `BOOLEAN`.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `in:0` | — | `BOOLEAN` |
| `in:1` | — | `BOOLEAN` |

Weitere deklarierte Anschlussmuster: `in:0`, `in:1`. Ein `*` bezeichnet dynamische beziehungsweise wiederholte Anschlüsse.

### Einstellungen direkt auf der Karte

| Einstellung | Schlüssel | Auswahl / Bereich |
| --- | --- | --- |
| Operation | `operation` | UND, ODER, XOR, NICHT |

### Deklarierte Felder

Diese technischen Pfade stammen aus dem gemeinsamen Katalog. Anschlussrelevante Auswahl steht auf der Knotenkarte; weitere Geometrie- und Materialparameter werden im Inspektor bearbeitet.

| Feld | Katalogvorgaben |
| --- | --- |
| `operation` | {"choices": ["AND", "OR", "XOR", "NOT"]} |

**Katalog-Standardwerte:** `{"inputs": ["", ""], "operation": "AND"}`.

## CONDITIONAL

**Bedingte Abbildung. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** Unbestimmt; aus Operation und Eingängen abgeleitet.

Feste Reihenfolge: Wert A, Boolean, Wert B. Wahr liefert A, falsch B. Nur der gewählte Zweig wird berechnet; Typ- und Zyklusprüfung erfassen beide Zweige. Gemischte Anzahl-/Ganzzahlzweige liefern Ganzzahl. [Bedingte Abbildung](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio-Zahlen-und-Daecher#bedingte-abbildung).

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `in:0` | — | `COUNT`, `INT`, `BOOLEAN`, `ROOF_TEMPLATE`, `WALL`, `AREA`, `COPYCAT`, `SEGMENT_LAYOUT`, `ROOM_GEOMETRY`, `FLOOR`, `CEILING`, `ROOM`, `STOREY`, `ROOF_LEVEL`, `ROOF_LAYOUT`, `ROOF`, `STAIRWELL`, `ELEVATOR_SHAFT`, `SERVICE_SHAFT`, `BUILDING`, `GARDEN`, `PATH`, `ROOM_LAYOUT`, `ROTATION`, `MIRRORING`, `BAY_WINDOW`, `DORMER`, `POSITION`, `TRANSFORMATION` |
| `in:1` | — | `BOOLEAN` |
| `in:2` | — | `COUNT`, `INT`, `BOOLEAN`, `ROOF_TEMPLATE`, `WALL`, `AREA`, `COPYCAT`, `SEGMENT_LAYOUT`, `ROOM_GEOMETRY`, `FLOOR`, `CEILING`, `ROOM`, `STOREY`, `ROOF_LEVEL`, `ROOF_LAYOUT`, `ROOF`, `STAIRWELL`, `ELEVATOR_SHAFT`, `SERVICE_SHAFT`, `BUILDING`, `GARDEN`, `PATH`, `ROOM_LAYOUT`, `ROTATION`, `MIRRORING`, `BAY_WINDOW`, `DORMER`, `POSITION`, `TRANSFORMATION` |

Weitere deklarierte Anschlussmuster: `in:0`, `in:1`, `in:2`. Ein `*` bezeichnet dynamische beziehungsweise wiederholte Anschlüsse.

**Katalog-Standardwerte:** `{"inputs": ["", "", ""]}`.

## ROOF_TEMPLATE

**Dachvorlage. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** `ROOF_TEMPLATE`.

[Acht Bauteilarten, Dachparameter und beide Flächenmodi](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio-Zahlen-und-Daecher#acht-bauteile-einer-dachvorlage). Neue Dächer verwenden den Vorlagenmodus; ältere Dachmodi bleiben lesbar.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `in:0` | — | `WALL`, `COPYCAT`, `ROOF` |
| `in:1` | — | `WALL`, `COPYCAT`, `ROOF` |
| `in:2` | — | `WALL`, `COPYCAT`, `ROOF` |
| `in:3` | — | `WALL`, `COPYCAT`, `ROOF` |
| `in:4` | — | `WALL`, `COPYCAT`, `ROOF` |
| `in:5` | — | `WALL`, `COPYCAT`, `ROOF` |
| `in:6` | — | `WALL`, `COPYCAT`, `ROOF` |
| `in:7` | — | `WALL`, `COPYCAT`, `ROOF` |

Weitere deklarierte Anschlussmuster: `in:0`, `in:1`, `in:2`, `in:3`, `in:4`, `in:5`, `in:6`, `in:7`. Ein `*` bezeichnet dynamische beziehungsweise wiederholte Anschlüsse.

### Deklarierte Felder

Diese technischen Pfade stammen aus dem gemeinsamen Katalog. Anschlussrelevante Auswahl steht auf der Knotenkarte; weitere Geometrie- und Materialparameter werden im Inspektor bearbeitet.

| Feld | Katalogvorgaben |
| --- | --- |
| `roofSettings` | {} |

**Katalog-Standardwerte:** `{"inputs": ["", "", "", "", "", "", "", ""], "roofSettings": {}}`.

## SERVICE_SHAFT_SEGMENT

**Schachtsegment. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** `WALL`.

Erzeugende Operation im Segment-Operator. [Schachtsegmente und Gebäudekontext](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio-Zahlen-und-Daecher#schacht--und-aufzugssegmente).

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `enclosure` | — | `COPYCAT` |

Weitere deklarierte Anschlussmuster: `enclosure`. Ein `*` bezeichnet dynamische beziehungsweise wiederholte Anschlüsse.

### Deklarierte Felder

Diese technischen Pfade stammen aus dem gemeinsamen Katalog. Anschlussrelevante Auswahl steht auf der Knotenkarte; weitere Geometrie- und Materialparameter werden im Inspektor bearbeitet.

| Feld | Katalogvorgaben |
| --- | --- |
| `serviceShaft` | {} |

**Katalog-Standardwerte:** `{"serviceShaft": {"width": 1, "depth": 1, "enclosed": true, "enclosure": ""}, "height": 4}`.

## ELEVATOR_SHAFT_SEGMENT

**Aufzugssegment. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** `WALL`.

Erzeugende Operation im Segment-Operator. [Schachtsegmente und Gebäudekontext](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio-Zahlen-und-Daecher#schacht--und-aufzugssegmente).

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `enclosure` | — | `COPYCAT` |

Weitere deklarierte Anschlussmuster: `enclosure`. Ein `*` bezeichnet dynamische beziehungsweise wiederholte Anschlüsse.

### Deklarierte Felder

Diese technischen Pfade stammen aus dem gemeinsamen Katalog. Anschlussrelevante Auswahl steht auf der Knotenkarte; weitere Geometrie- und Materialparameter werden im Inspektor bearbeitet.

| Feld | Katalogvorgaben |
| --- | --- |
| `elevatorShaft` | {} |

**Katalog-Standardwerte:** `{"elevatorShaft": {"width": 2, "depth": 2, "headroom": 2, "enclosed": true, "enclosure": ""}, "height": 4}`.

## COUNT

**Anzahl. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** `COUNT`.

[Zahlenmodell, Typableitung, Überlauf, Rest und Teilbarkeitsrichtung](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio-Zahlen-und-Daecher#ganzzahl-und-anzahl). Eine Anzahl ist an Ganzzahl-Eingängen zulässig; die Gegenrichtung erfordert eine ausdrückliche Umwandlung.

### Anschlüsse im Standardentwurf

Keine festen Eingänge im offenen Standardentwurf.

### Einstellungen direkt auf der Karte

| Einstellung | Schlüssel | Auswahl / Bereich |
| --- | --- | --- |
| Zahlentyp | `$numberType` | Anzahl, Ganzzahl |
| Wert | `countValue` | 0…2147483647 |

### Deklarierte Felder

Diese technischen Pfade stammen aus dem gemeinsamen Katalog. Anschlussrelevante Auswahl steht auf der Knotenkarte; weitere Geometrie- und Materialparameter werden im Inspektor bearbeitet.

| Feld | Katalogvorgaben |
| --- | --- |
| `countValue` | {"min": 0, "max": 2147483647} |

**Katalog-Standardwerte:** `{"countValue": 0}`.

## INT_ABS

**Betrag |x|. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** `COUNT`.

[Zahlenmodell, Typableitung, Überlauf, Rest und Teilbarkeitsrichtung](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio-Zahlen-und-Daecher#ganzzahl-und-anzahl). Eine Anzahl ist an Ganzzahl-Eingängen zulässig; die Gegenrichtung erfordert eine ausdrückliche Umwandlung.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `in:0` | — | `INT` |

Weitere deklarierte Anschlussmuster: `in:0`. Ein `*` bezeichnet dynamische beziehungsweise wiederholte Anschlüsse.

**Katalog-Standardwerte:** `{"inputs": [""]}`.

## INT_TO_COUNT

**Als Anzahl. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** `COUNT`.

[Zahlenmodell, Typableitung, Überlauf, Rest und Teilbarkeitsrichtung](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio-Zahlen-und-Daecher#ganzzahl-und-anzahl). Eine Anzahl ist an Ganzzahl-Eingängen zulässig; die Gegenrichtung erfordert eine ausdrückliche Umwandlung.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `in:0` | — | `INT` |

Weitere deklarierte Anschlussmuster: `in:0`. Ein `*` bezeichnet dynamische beziehungsweise wiederholte Anschlüsse.

**Katalog-Standardwerte:** `{"inputs": [""]}`.

## INT_REMAINDER

**Divisionsrest. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** Unbestimmt; aus Operation und Eingängen abgeleitet.

[Zahlenmodell, Typableitung, Überlauf, Rest und Teilbarkeitsrichtung](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio-Zahlen-und-Daecher#ganzzahl-und-anzahl). Eine Anzahl ist an Ganzzahl-Eingängen zulässig; die Gegenrichtung erfordert eine ausdrückliche Umwandlung.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `in:0` | — | `INT` |
| `in:1` | — | `INT` |

Weitere deklarierte Anschlussmuster: `in:0`, `in:1`. Ein `*` bezeichnet dynamische beziehungsweise wiederholte Anschlüsse.

**Katalog-Standardwerte:** `{"inputs": ["", ""]}`.

## RESULT

**Ergebnis. Verfügbarkeit:** Systemterminal neuer Graphkarten im Fachkern 0.6.5 und im Browser. Ergebnis ist selbst keine auswählbare Erzeugungsart.

**Ausgang:** Öffentlicher resultType; Standard COPYCAT.

Neue Graphkarten erzeugen Copycat direkt. `resultType` ist der öffentliche Typvertrag; `resultMode` wählt `CONSTRUCT` oder `VALUE`. `producerKind` und bei mehreren Ausgängen `producerOutput` wählen die direkte Erzeugung. Im Übernahmemodus gilt `resultSource`. [Bedienung und Moduswechsel](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio-Ergebnisse-und-Gruppen).

### Anschlüsse im Standardentwurf

Direkt erzeugen delegiert an die gewählte Erzeugungsart. Wert übernehmen verwendet `resultSource`.

**Katalog-Standardwerte:** `{"resultType": "COPYCAT", "resultMode": "CONSTRUCT", "producerKind": "COPYCAT", "inlinePart": {"source": "copycats:copycat_block"}}`.

## GROUP_INPUT

**Gruppeneingang. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** `COUNT`.

`valueType` legt den logischen Typ fest; `name` ist die sichtbare Beschriftung. `defaultSource` ist optional. Die stabile Knoten-ID ist die öffentliche Anschlusskennung; `groupInputOrder` speichert die Reihenfolge im Graphen. Vorhandene Gruppeneingänge machen die Karte automatisch zur Gruppe. [Standardwerte und Referenzen](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio-Ergebnisse-und-Gruppen).

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `defaultSource` | Standardwert | `COUNT` |

### Einstellungen direkt auf der Karte

| Einstellung | Schlüssel | Auswahl / Bereich |
| --- | --- | --- |
| Datentyp | `valueType` | Anzahl, Ganzzahl, Boolean, Dachvorlage, Segment, Fläche, Copycat, Segmentanordnung, Raumgrundriss, Boden, Decke, Raum, Geschoss, Dachebene, Dachanordnung, Dach, Treppenhaus, Aufzugsschacht, Installationsschacht, Gebäude, Garten, Weg, Raumanordnung, Rotation, Spiegelung, Erker, Gaube, Position, Transformation |

**Katalog-Standardwerte:** `{"name": "Eingang", "valueType": "COUNT", "module": "", "form": ""}`.

## GRAPH_REFERENCE

**Graphreferenz. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** `COPYCAT`.

`referenceKey` bindet die genaue gespeicherte Version aus `graphDefinitions`; `arguments` ordnet öffentliche Eingangskennungen äußeren Quellen zu. Die Ports `arg:<Kennung>` und der Ausgangstyp folgen der gewählten Definition. Die Vorschau ohne gewählte Definition besitzt deshalb noch keine Argumentanschlüsse. [Versionen und Standardwerte](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio-Ergebnisse-und-Gruppen#eine-genaue-version-referenzieren).

### Anschlüsse im Standardentwurf

Keine festen Eingänge im offenen Standardentwurf.

**Katalog-Standardwerte:** `{"valueType": "COPYCAT", "module": "", "form": ""}`.
