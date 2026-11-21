# Knotenreferenz: Formgraph

Stand: **22. November 2026**, Knotenvertrag **0.6.5** mit **44 nativen Kennungen**. [Knotenübersicht](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knotenreferenz) · [Katalog herunterladen](https://raw.githubusercontent.com/wiki/TeutonStudio/Copycat-Architecture/reference/graph-models-0.6.5.json).

Kennungen bezeichnen das gespeicherte Format. Der Knotenwähler bündelt Einzelkennungen in fachliche Operatorfamilien. Neue Graphkarten verwenden den gemeinsamen Gebäudegraphvertrag; ältere Formgraphen bleiben importierbar. Die hier aufgeführten Anschlüsse zeigen einen offenen Standardentwurf. Operation, Modus und Argumentdefinition können ihre Zahl und Typen ändern. `INT`-Eingänge nehmen auch `COUNT` an. **Unbestimmt** bedeutet, dass die verbundenen Typen noch nicht ausreichen.

Die lesbaren Vergleichsnamen und ihre Anordnung sind in der [lokalen Alpha-Nachbesserung](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio-Ergebnisse-und-Gruppen#lokale-darstellungskorrekturen-vom-22-november) beschrieben. Die technischen Operationskennungen und der Typvertrag bleiben gleich.

Die [Detailbeschreibung vom 9. November](https://raw.githubusercontent.com/wiki/TeutonStudio/Copycat-Architecture/reference/Knoten-Formgraph-2026-11-09.md) bleibt als historisches Dokument erhalten. Für aktuelle Zahlenregeln, Ergebnisse und Dachmodi gelten die [Bedienungsanleitungen](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio).

## INPUT

**Grundform. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** shape.

### Anschlüsse im Standardentwurf

Keine festen Eingänge im offenen Standardentwurf.

### Deklarierte Felder

Diese technischen Pfade stammen aus dem gemeinsamen Katalog. Anschlussrelevante Auswahl steht auf der Knotenkarte; weitere Geometrie- und Materialparameter werden im Inspektor bearbeitet.

| Feld | Katalogvorgaben |
| --- | --- |
| `rotationAxis` | {"labelKey": "rotation_axis", "choices": ["X", "Y", "Z", "NORMAL"]} |
| `quarterTurns` | {"labelKey": "rotation_angle", "min": 0, "max": 3} |
| `part.source` | {"labelKey": "choose_base_copycat", "choices": ["copycats:copycat_block", "copycats:copycat_slab", "copycats:copycat_stairs", "create:copycat_panel", "copycats:copycat_slice", "copycats:copycat_vertical_slice", "copycats:copycat_corner_slice", "copycats:copycat_layer", "copycats:copycat_beam", "copycats:copycat_byte", "create:copycat_step", "copycats:copycat_vertical_step", "copycats:copycat_half_panel", "copycats:copycat_flat_pane", "copycats:copycat_byte_panel", "copycats:copycat_half_layer", "copycats:copycat_vertical_half_layer", "copycats:copycat_stacked_half_layer", "copycat_architect:copycat_roof"]} |
| `part.discCut` | {"min": 0, "max": 2} |
| `part.size` | {"labelKey": "size", "min": 1, "max": 8} |
| `part.top` | {"labelKey": "top"} |
| `part.group` | {"labelKey": "part_group"} |
| `part.turn` | {"min": 0, "max": 3} |
| `part.offset` | {} |
| `part.tilt` | {"min": 0, "max": 3} |
| `part.spin` | {"min": 0, "max": 3} |
| `part.roof` | {"when": {"part.source": "copycat_architect:copycat_roof"}} |

**Deklarierte Eingangsregel:** {"min": 0, "max": 0, "types": []}.

**Katalog-Standardwerte:** `{"part": {"source": "copycats:copycat_block", "turn": 0, "top": false, "size": 1, "offset": {"x": 0, "y": 0, "z": 0}, "tilt": 0, "group": "body", "cutMask": "", "recipeSource": "", "spin": 0, "discCut": 0}}`.

## UNION

**Vereinigung. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** shape.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `0` | — | `shape` |
| `1` | — | `shape` |

### Einstellungen direkt auf der Karte

| Einstellung | Schlüssel | Auswahl / Bereich |
| --- | --- | --- |
| Eingänge | `$inputCount` | 0…16 |

### Deklarierte Felder

Diese technischen Pfade stammen aus dem gemeinsamen Katalog. Anschlussrelevante Auswahl steht auf der Knotenkarte; weitere Geometrie- und Materialparameter werden im Inspektor bearbeitet.

| Feld | Katalogvorgaben |
| --- | --- |
| `materialMode` | {"labelKey": "material_mode", "choices": ["SEPARATED", "GROUPED"]} |
| `materialGroup` | {} |
| `inputGroups` | {} |

**Deklarierte Eingangsregel:** {"min": 0, "max": 16, "types": ["shape"]}.

## INTERSECTION

**Schnitt. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** shape.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `0` | — | `shape` |
| `1` | — | `shape` |

### Einstellungen direkt auf der Karte

| Einstellung | Schlüssel | Auswahl / Bereich |
| --- | --- | --- |
| Eingänge | `$inputCount` | 0…16 |

**Deklarierte Eingangsregel:** {"min": 0, "max": 16, "types": ["shape"]}.

## DIFFERENCE

**Differenz. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** shape.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `0` | — | `shape` |
| `1` | — | `shape` |

**Deklarierte Eingangsregel:** {"min": 2, "max": 2, "types": ["shape"]}.

## SYMMETRIC_DIFFERENCE

**Symmetrische Differenz. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** shape.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `0` | — | `shape` |
| `1` | — | `shape` |

### Einstellungen direkt auf der Karte

| Einstellung | Schlüssel | Auswahl / Bereich |
| --- | --- | --- |
| Eingänge | `$inputCount` | 2…16 |

### Deklarierte Felder

Diese technischen Pfade stammen aus dem gemeinsamen Katalog. Anschlussrelevante Auswahl steht auf der Knotenkarte; weitere Geometrie- und Materialparameter werden im Inspektor bearbeitet.

| Feld | Katalogvorgaben |
| --- | --- |
| `materialMode` | {"labelKey": "material_mode", "choices": ["SEPARATED", "GROUPED"]} |
| `materialGroup` | {} |
| `inputGroups` | {} |

**Deklarierte Eingangsregel:** {"min": 2, "max": 16, "types": ["shape"]}.

## ROTATE

**Copycat rotieren. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** shape.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `0` | — | `shape` |
| `1` | — | `rotation` |

### Deklarierte Felder

Diese technischen Pfade stammen aus dem gemeinsamen Katalog. Anschlussrelevante Auswahl steht auf der Knotenkarte; weitere Geometrie- und Materialparameter werden im Inspektor bearbeitet.

| Feld | Katalogvorgaben |
| --- | --- |
| `rotationAxis` | {"labelKey": "rotation_axis", "choices": ["X", "Y", "Z", "NORMAL"]} |
| `quarterTurns` | {"labelKey": "rotation_angle", "min": 0, "max": 3} |
| `rotationPivot` | {} |

**Deklarierte Eingangsregel:** {"min": 2, "max": 2, "types": ["shape", "rotation"]}.

**Katalog-Standardwerte:** `{"rotationAxis": "Y"}`.

## ROTATION

**Rotation. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** rotation.

### Anschlüsse im Standardentwurf

Keine festen Eingänge im offenen Standardentwurf.

### Deklarierte Felder

Diese technischen Pfade stammen aus dem gemeinsamen Katalog. Anschlussrelevante Auswahl steht auf der Knotenkarte; weitere Geometrie- und Materialparameter werden im Inspektor bearbeitet.

| Feld | Katalogvorgaben |
| --- | --- |
| `rotationAxis` | {"labelKey": "rotation_axis", "choices": ["X", "Y", "Z", "NORMAL"]} |
| `quarterTurns` | {"labelKey": "rotation_angle", "min": 0, "max": 3} |
| `rotationPivot` | {} |

**Deklarierte Eingangsregel:** {"min": 0, "max": 0, "types": []}.

**Katalog-Standardwerte:** `{"rotationAxis": "Y"}`.

## OUTPUT

**Ergebnis. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** Unbestimmt; aus Operation und Eingängen abgeleitet.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `0` | — | `shape` |

### Deklarierte Felder

Diese technischen Pfade stammen aus dem gemeinsamen Katalog. Anschlussrelevante Auswahl steht auf der Knotenkarte; weitere Geometrie- und Materialparameter werden im Inspektor bearbeitet.

| Feld | Katalogvorgaben |
| --- | --- |
| `previewGroup` | {} |

**Deklarierte Eingangsregel:** {"min": 1, "max": 1, "types": ["shape"]}.

## MIRROR

**Copycat spiegeln. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** shape.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `0` | — | `shape` |
| `1` | — | `mirroring` |

### Einstellungen direkt auf der Karte

| Einstellung | Schlüssel | Auswahl / Bereich |
| --- | --- | --- |
| Eingänge | `$inputCount` | 1…2 |

### Deklarierte Felder

Diese technischen Pfade stammen aus dem gemeinsamen Katalog. Anschlussrelevante Auswahl steht auf der Knotenkarte; weitere Geometrie- und Materialparameter werden im Inspektor bearbeitet.

| Feld | Katalogvorgaben |
| --- | --- |
| `mirror.plane` | {"labelKey": "mirror_plane", "choices": ["X", "Y", "Z", "XY", "XY_NEGATIVE", "XZ", "XZ_NEGATIVE", "YZ", "YZ_NEGATIVE", "BODY_PPP", "BODY_PPN", "BODY_PNP", "BODY_PNN"]} |

**Deklarierte Eingangsregel:** {"min": 1, "max": 2, "types": ["shape", "mirroring"]}.

## SAVED

**Gespeicherter Copycat. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** shape.

### Anschlüsse im Standardentwurf

Keine festen Eingänge im offenen Standardentwurf.

### Deklarierte Felder

Diese technischen Pfade stammen aus dem gemeinsamen Katalog. Anschlussrelevante Auswahl steht auf der Knotenkarte; weitere Geometrie- und Materialparameter werden im Inspektor bearbeitet.

| Feld | Katalogvorgaben |
| --- | --- |
| `savedCopycat` | {} |
| `rotationAxis` | {"labelKey": "rotation_axis", "choices": ["X", "Y", "Z", "NORMAL"]} |
| `quarterTurns` | {"labelKey": "rotation_angle", "min": 0, "max": 3} |

**Deklarierte Eingangsregel:** {"min": 0, "max": 0, "types": []}.

## MIRRORING

**Spiegelungen. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** mirroring.

### Anschlüsse im Standardentwurf

Keine festen Eingänge im offenen Standardentwurf.

### Deklarierte Felder

Diese technischen Pfade stammen aus dem gemeinsamen Katalog. Anschlussrelevante Auswahl steht auf der Knotenkarte; weitere Geometrie- und Materialparameter werden im Inspektor bearbeitet.

| Feld | Katalogvorgaben |
| --- | --- |
| `mirror.plane` | {} |

**Deklarierte Eingangsregel:** {"min": 0, "max": 0, "types": []}.

**Katalog-Standardwerte:** `{"mirror": {"plane": "X"}}`.

## POSITION

**Position (hB). Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** position.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `0` | — | `INT` |
| `1` | — | `INT` |
| `2` | — | `INT` |

### Deklarierte Felder

Diese technischen Pfade stammen aus dem gemeinsamen Katalog. Anschlussrelevante Auswahl steht auf der Knotenkarte; weitere Geometrie- und Materialparameter werden im Inspektor bearbeitet.

| Feld | Katalogvorgaben |
| --- | --- |
| `translation` | {} |

**Deklarierte Eingangsregel:** {"min": 0, "max": 3, "types": ["INT", "INT", "INT"]}.

**Katalog-Standardwerte:** `{"translation": {"x": 0, "y": 0, "z": 0}, "inputs": ["", "", ""]}`.

## TRANSLATE

**Copycat positionieren. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** shape.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `0` | — | `shape` |
| `1` | — | `position` |

### Deklarierte Felder

Diese technischen Pfade stammen aus dem gemeinsamen Katalog. Anschlussrelevante Auswahl steht auf der Knotenkarte; weitere Geometrie- und Materialparameter werden im Inspektor bearbeitet.

| Feld | Katalogvorgaben |
| --- | --- |
| `translation` | {} |

**Deklarierte Eingangsregel:** {"min": 2, "max": 2, "types": ["shape", "position"]}.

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

**Deklarierte Eingangsregel:** {"min": 0, "max": 0, "types": []}.

**Katalog-Standardwerte:** `{"inputs": [], "countValue": 0}`.

## INT_ADD

**Anzahl addieren. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** Unbestimmt; aus Operation und Eingängen abgeleitet.

[Zahlenmodell, Typableitung, Überlauf, Rest und Teilbarkeitsrichtung](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio-Zahlen-und-Daecher#ganzzahl-und-anzahl). Eine Anzahl ist an Ganzzahl-Eingängen zulässig; die Gegenrichtung erfordert eine ausdrückliche Umwandlung.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `0` | — | `INT` |
| `1` | — | `INT` |

### Einstellungen direkt auf der Karte

| Einstellung | Schlüssel | Auswahl / Bereich |
| --- | --- | --- |
| Eingänge | `$inputCount` | 2…16 |

**Deklarierte Eingangsregel:** {"min": 2, "max": 16, "types": ["INT", "INT"]}.

**Katalog-Standardwerte:** `{"inputs": ["", ""]}`.

## INT_SUBTRACT

**Anzahl subtrahieren. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** `INT`.

[Zahlenmodell, Typableitung, Überlauf, Rest und Teilbarkeitsrichtung](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio-Zahlen-und-Daecher#ganzzahl-und-anzahl). Eine Anzahl ist an Ganzzahl-Eingängen zulässig; die Gegenrichtung erfordert eine ausdrückliche Umwandlung.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `0` | — | `INT` |
| `1` | — | `INT` |

**Deklarierte Eingangsregel:** {"min": 2, "max": 2, "types": ["INT", "INT"]}.

**Katalog-Standardwerte:** `{"inputs": ["", ""]}`.

## INT_MULTIPLY

**Anzahl multiplizieren. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** Unbestimmt; aus Operation und Eingängen abgeleitet.

[Zahlenmodell, Typableitung, Überlauf, Rest und Teilbarkeitsrichtung](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio-Zahlen-und-Daecher#ganzzahl-und-anzahl). Eine Anzahl ist an Ganzzahl-Eingängen zulässig; die Gegenrichtung erfordert eine ausdrückliche Umwandlung.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `0` | — | `INT` |
| `1` | — | `INT` |

### Einstellungen direkt auf der Karte

| Einstellung | Schlüssel | Auswahl / Bereich |
| --- | --- | --- |
| Eingänge | `$inputCount` | 2…16 |

**Deklarierte Eingangsregel:** {"min": 2, "max": 16, "types": ["INT", "INT"]}.

**Katalog-Standardwerte:** `{"inputs": ["", ""]}`.

## INT_DIVIDE

**Anzahl dividieren. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** Unbestimmt; aus Operation und Eingängen abgeleitet.

[Zahlenmodell, Typableitung, Überlauf, Rest und Teilbarkeitsrichtung](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio-Zahlen-und-Daecher#ganzzahl-und-anzahl). Eine Anzahl ist an Ganzzahl-Eingängen zulässig; die Gegenrichtung erfordert eine ausdrückliche Umwandlung.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `0` | — | `INT` |
| `1` | — | `INT` |

**Deklarierte Eingangsregel:** {"min": 2, "max": 2, "types": ["INT", "INT"]}.

**Katalog-Standardwerte:** `{"inputs": ["", ""]}`.

## INT_MIN

**Anzahl Minimum. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** Unbestimmt; aus Operation und Eingängen abgeleitet.

[Zahlenmodell, Typableitung, Überlauf, Rest und Teilbarkeitsrichtung](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio-Zahlen-und-Daecher#ganzzahl-und-anzahl). Eine Anzahl ist an Ganzzahl-Eingängen zulässig; die Gegenrichtung erfordert eine ausdrückliche Umwandlung.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `0` | — | `INT` |
| `1` | — | `INT` |

### Einstellungen direkt auf der Karte

| Einstellung | Schlüssel | Auswahl / Bereich |
| --- | --- | --- |
| Eingänge | `$inputCount` | 2…16 |

**Deklarierte Eingangsregel:** {"min": 2, "max": 16, "types": ["INT", "INT"]}.

**Katalog-Standardwerte:** `{"inputs": ["", ""]}`.

## INT_MAX

**Anzahl Maximum. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** Unbestimmt; aus Operation und Eingängen abgeleitet.

[Zahlenmodell, Typableitung, Überlauf, Rest und Teilbarkeitsrichtung](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio-Zahlen-und-Daecher#ganzzahl-und-anzahl). Eine Anzahl ist an Ganzzahl-Eingängen zulässig; die Gegenrichtung erfordert eine ausdrückliche Umwandlung.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `0` | — | `INT` |
| `1` | — | `INT` |

### Einstellungen direkt auf der Karte

| Einstellung | Schlüssel | Auswahl / Bereich |
| --- | --- | --- |
| Eingänge | `$inputCount` | 2…16 |

**Deklarierte Eingangsregel:** {"min": 2, "max": 16, "types": ["INT", "INT"]}.

**Katalog-Standardwerte:** `{"inputs": ["", ""]}`.

## POSITION_ADD

**Position addieren. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** position.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `0` | — | `position` |
| `1` | — | `position` |

### Einstellungen direkt auf der Karte

| Einstellung | Schlüssel | Auswahl / Bereich |
| --- | --- | --- |
| Eingänge | `$inputCount` | 2…16 |

**Deklarierte Eingangsregel:** {"min": 2, "max": 16, "types": ["position", "position"]}.

**Katalog-Standardwerte:** `{"inputs": ["", ""]}`.

## POSITION_SUBTRACT

**Position subtrahieren. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** position.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `0` | — | `position` |
| `1` | — | `position` |

**Deklarierte Eingangsregel:** {"min": 2, "max": 2, "types": ["position", "position"]}.

**Katalog-Standardwerte:** `{"inputs": ["", ""]}`.

## POSITION_MULTIPLY

**Position multiplizieren. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** position.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `0` | — | `position` |
| `1` | — | `position` |

### Einstellungen direkt auf der Karte

| Einstellung | Schlüssel | Auswahl / Bereich |
| --- | --- | --- |
| Eingänge | `$inputCount` | 2…16 |

**Deklarierte Eingangsregel:** {"min": 2, "max": 16, "types": ["position", "position"]}.

**Katalog-Standardwerte:** `{"inputs": ["", ""]}`.

## POSITION_DIVIDE

**Position dividieren. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** position.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `0` | — | `position` |
| `1` | — | `position` |

**Deklarierte Eingangsregel:** {"min": 2, "max": 2, "types": ["position", "position"]}.

**Katalog-Standardwerte:** `{"inputs": ["", ""]}`.

## POSITION_MIN

**Position Minimum. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** position.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `0` | — | `position` |
| `1` | — | `position` |

### Einstellungen direkt auf der Karte

| Einstellung | Schlüssel | Auswahl / Bereich |
| --- | --- | --- |
| Eingänge | `$inputCount` | 2…16 |

**Deklarierte Eingangsregel:** {"min": 2, "max": 16, "types": ["position", "position"]}.

**Katalog-Standardwerte:** `{"inputs": ["", ""]}`.

## POSITION_MAX

**Position Maximum. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** position.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `0` | — | `position` |
| `1` | — | `position` |

### Einstellungen direkt auf der Karte

| Einstellung | Schlüssel | Auswahl / Bereich |
| --- | --- | --- |
| Eingänge | `$inputCount` | 2…16 |

**Deklarierte Eingangsregel:** {"min": 2, "max": 16, "types": ["position", "position"]}.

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
| `0` | — | `position` |

**Deklarierte Eingangsregel:** {"min": 1, "max": 1, "types": ["position"]}.

**Katalog-Standardwerte:** `{"inputs": [""]}`.

## POSITION_Y

**Position zerlegen · Y. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** `INT`.

Die Familie Positionsoperator enthält auch Zerlegen. Eine Position verwendet Ganzzahlkomponenten; Zerlegen stellt X/Y/Z als getrennte Ganzzahl-Ausgänge bereit. [Zahlen und Positionen](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio-Zahlen-und-Daecher#zahlenoperator).

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `0` | — | `position` |

**Deklarierte Eingangsregel:** {"min": 1, "max": 1, "types": ["position"]}.

**Katalog-Standardwerte:** `{"inputs": [""]}`.

## POSITION_Z

**Position zerlegen · Z. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** `INT`.

Die Familie Positionsoperator enthält auch Zerlegen. Eine Position verwendet Ganzzahlkomponenten; Zerlegen stellt X/Y/Z als getrennte Ganzzahl-Ausgänge bereit. [Zahlen und Positionen](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio-Zahlen-und-Daecher#zahlenoperator).

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `0` | — | `position` |

**Deklarierte Eingangsregel:** {"min": 1, "max": 1, "types": ["position"]}.

**Katalog-Standardwerte:** `{"inputs": [""]}`.

## TRANSFORMATION

**Transformation. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** transformation.

Die Transformationsreihenfolge wird direkt im Knoten gewählt; Standard ist SRP. Transformieren gehört zur jeweiligen Copycat- oder Segmentfamilie. [Transformationen](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio-Transformationen).

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `0` | — | `mirroring` |
| `1` | — | `rotation` |
| `2` | — | `position` |

### Einstellungen direkt auf der Karte

| Einstellung | Schlüssel | Auswahl / Bereich |
| --- | --- | --- |
| Reihenfolge | `transformationOrder` | SRP · Spiegeln → Rotieren → Positionieren, SPR · Spiegeln → Positionieren → Rotieren, RSP · Rotieren → Spiegeln → Positionieren, RPS · Rotieren → Positionieren → Spiegeln, PRS · Positionieren → Rotieren → Spiegeln, PSR · Positionieren → Spiegeln → Rotieren |

**Deklarierte Eingangsregel:** {"min": 3, "max": 3, "types": ["mirroring", "rotation", "position"]}.

**Katalog-Standardwerte:** `{"rotationAxis": "Y", "quarterTurns": 0, "transformationOrder": "SRP"}`.

## COPYCAT_TRANSFORM

**Copycat transformieren. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** shape.

Die Transformationsreihenfolge wird direkt im Knoten gewählt; Standard ist SRP. Transformieren gehört zur jeweiligen Copycat- oder Segmentfamilie. [Transformationen](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio-Transformationen).

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `0` | — | `shape` |
| `1` | — | `transformation` |

**Deklarierte Eingangsregel:** {"min": 2, "max": 2, "types": ["shape", "transformation"]}.

## COPYCAT_OPERATOR

**Copycat-Operator. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** shape.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `0` | — | `shape` |
| `1` | — | `shape` |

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

**Deklarierte Eingangsregel:** {"min": 2, "max": 16, "types": ["geometry"]}.

**Katalog-Standardwerte:** `{"operation": "UNION", "inputs": ["", ""], "numberValue": 0, "comparisonValue": 0, "booleanValue": false, "translation": {"x": 0, "y": 0, "z": 0}, "rotationAxis": "Y", "quarterTurns": 0}`.

## POSITION_OPERATOR

**Positionsoperator. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** position.

Die Familie Positionsoperator enthält auch Zerlegen. Eine Position verwendet Ganzzahlkomponenten; Zerlegen stellt X/Y/Z als getrennte Ganzzahl-Ausgänge bereit. [Zahlen und Positionen](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio-Zahlen-und-Daecher#zahlenoperator).

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `0` | — | `INT` |
| `1` | — | `INT` |
| `2` | — | `INT` |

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

**Deklarierte Eingangsregel:** {"min": 3, "max": 3, "types": ["INT"]}.

**Katalog-Standardwerte:** `{"operation": "VALUE", "inputs": [], "numberValue": 0, "comparisonValue": 0, "booleanValue": false, "translation": {"x": 0, "y": 0, "z": 0}, "rotationAxis": "Y", "quarterTurns": 0}`.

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

**Deklarierte Eingangsregel:** {"min": 0, "max": 0, "types": []}.

**Katalog-Standardwerte:** `{"operation": "VALUE", "inputs": [], "numberValue": 0, "comparisonValue": 0, "booleanValue": false, "translation": {"x": 0, "y": 0, "z": 0}, "rotationAxis": "Y", "quarterTurns": 0}`.

## RELATION_OPERATOR

**Zahlenvergleich. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** `BOOLEAN`.

[Zahlenmodell, Typableitung, Überlauf, Rest und Teilbarkeitsrichtung](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio-Zahlen-und-Daecher#ganzzahl-und-anzahl). Eine Anzahl ist an Ganzzahl-Eingängen zulässig; die Gegenrichtung erfordert eine ausdrückliche Umwandlung.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `0` | — | `INT` |
| `1` | — | `INT` |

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

**Deklarierte Eingangsregel:** {"min": 2, "max": 2, "types": ["INT", "INT"]}.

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

**Deklarierte Eingangsregel:** {"min": 0, "max": 0, "types": []}.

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

**Deklarierte Eingangsregel:** {"min": 0, "max": 0, "types": []}.

**Katalog-Standardwerte:** `{"inputs": [], "booleanValue": false}`.

## INT_COMPARE

**Zahlenvergleich. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** `BOOLEAN`.

[Zahlenmodell, Typableitung, Überlauf, Rest und Teilbarkeitsrichtung](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio-Zahlen-und-Daecher#ganzzahl-und-anzahl). Eine Anzahl ist an Ganzzahl-Eingängen zulässig; die Gegenrichtung erfordert eine ausdrückliche Umwandlung.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `0` | — | `INT` |
| `1` | — | `INT` |

### Einstellungen direkt auf der Karte

| Einstellung | Schlüssel | Auswahl / Bereich |
| --- | --- | --- |
| Vergleich | `operation` | Gleich, Ungleich, Kleiner, Kleiner oder gleich, Größer, Größer oder gleich, Ist teilbar durch |

### Deklarierte Felder

Diese technischen Pfade stammen aus dem gemeinsamen Katalog. Anschlussrelevante Auswahl steht auf der Knotenkarte; weitere Geometrie- und Materialparameter werden im Inspektor bearbeitet.

| Feld | Katalogvorgaben |
| --- | --- |
| `operation` | {"choices": ["EQUAL", "NOT_EQUAL", "LESS", "LESS_EQUAL", "GREATER", "GREATER_EQUAL", "DIVISIBLE"]} |

**Deklarierte Eingangsregel:** {"min": 2, "max": 2, "types": ["INT", "INT"]}.

**Katalog-Standardwerte:** `{"inputs": ["", ""], "operation": "EQUAL"}`.

## BOOLEAN_LOGIC

**Booleanoperator. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** `BOOLEAN`.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `0` | — | `BOOLEAN` |
| `1` | — | `BOOLEAN` |

### Einstellungen direkt auf der Karte

| Einstellung | Schlüssel | Auswahl / Bereich |
| --- | --- | --- |
| Operation | `operation` | UND, ODER, XOR, NICHT |

### Deklarierte Felder

Diese technischen Pfade stammen aus dem gemeinsamen Katalog. Anschlussrelevante Auswahl steht auf der Knotenkarte; weitere Geometrie- und Materialparameter werden im Inspektor bearbeitet.

| Feld | Katalogvorgaben |
| --- | --- |
| `operation` | {"choices": ["AND", "OR", "XOR", "NOT"]} |

**Deklarierte Eingangsregel:** {"min": 1, "max": 2, "types": ["BOOLEAN", "BOOLEAN"]}.

**Katalog-Standardwerte:** `{"inputs": ["", ""], "operation": "AND"}`.

## CONDITIONAL

**Bedingte Abbildung. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** Unbestimmt; aus Operation und Eingängen abgeleitet.

Feste Reihenfolge: Wert A, Boolean, Wert B. Wahr liefert A, falsch B. Nur der gewählte Zweig wird berechnet; Typ- und Zyklusprüfung erfassen beide Zweige. Gemischte Anzahl-/Ganzzahlzweige liefern Ganzzahl. [Bedingte Abbildung](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio-Zahlen-und-Daecher#bedingte-abbildung).

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `0` | — | `VALUE` |
| `1` | — | `BOOLEAN` |
| `2` | — | `VALUE` |

**Deklarierte Eingangsregel:** {"min": 3, "max": 3, "types": ["VALUE", "BOOLEAN", "VALUE"]}.

**Katalog-Standardwerte:** `{"inputs": ["", "", ""]}`.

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

**Deklarierte Eingangsregel:** {"min": 0, "max": 0, "types": []}.

**Katalog-Standardwerte:** `{"countValue": 0}`.

## INT_ABS

**Betrag |x|. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** `COUNT`.

[Zahlenmodell, Typableitung, Überlauf, Rest und Teilbarkeitsrichtung](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio-Zahlen-und-Daecher#ganzzahl-und-anzahl). Eine Anzahl ist an Ganzzahl-Eingängen zulässig; die Gegenrichtung erfordert eine ausdrückliche Umwandlung.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `0` | — | `INT` |

**Deklarierte Eingangsregel:** {"min": 1, "max": 1, "types": ["INT"]}.

**Katalog-Standardwerte:** `{"inputs": [""]}`.

## INT_TO_COUNT

**Als Anzahl. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** `COUNT`.

[Zahlenmodell, Typableitung, Überlauf, Rest und Teilbarkeitsrichtung](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio-Zahlen-und-Daecher#ganzzahl-und-anzahl). Eine Anzahl ist an Ganzzahl-Eingängen zulässig; die Gegenrichtung erfordert eine ausdrückliche Umwandlung.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `0` | — | `INT` |

**Deklarierte Eingangsregel:** {"min": 1, "max": 1, "types": ["INT"]}.

**Katalog-Standardwerte:** `{"inputs": [""]}`.

## INT_REMAINDER

**Divisionsrest. Verfügbarkeit:** Fachkern 0.6.5 und Browsercodec; die sichtbare Einfügeauswahl kann über eine Operatorfamilie erfolgen.

**Ausgang:** Unbestimmt; aus Operation und Eingängen abgeleitet.

[Zahlenmodell, Typableitung, Überlauf, Rest und Teilbarkeitsrichtung](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio-Zahlen-und-Daecher#ganzzahl-und-anzahl). Eine Anzahl ist an Ganzzahl-Eingängen zulässig; die Gegenrichtung erfordert eine ausdrückliche Umwandlung.

### Anschlüsse im Standardentwurf

| Kennung | Beschriftung, falls dynamisch benannt | Logische Typen |
| --- | --- | --- |
| `0` | — | `INT` |
| `1` | — | `INT` |

**Deklarierte Eingangsregel:** {"min": 2, "max": 2, "types": ["INT"]}.

**Katalog-Standardwerte:** `{"inputs": ["", ""]}`.
