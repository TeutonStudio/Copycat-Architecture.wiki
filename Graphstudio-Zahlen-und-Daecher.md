# Zahlen, Bedingungen, Dachvorlagen und Schachtsegmente

Stand: **22. November 2026**, Fachkern und Browser **0.6.5**. [Graph öffnen](https://teutonstudio.github.io/.github/copycat/?editor=graph) · [Ergebnisse und Gruppen](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio-Ergebnisse-und-Gruppen) · [Knotenreferenz](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Knotenreferenz)

## Ganzzahl und Anzahl

| Typ | Wertebereich | Typische Verwendung |
| --- | --- | --- |
| **Ganzzahl** (`INT`) | −2.147.483.648 bis 2.147.483.647 | Positionskomponenten, Differenzen und Werte mit Vorzeichen |
| **Anzahl** (`COUNT`) | 0 bis 2.147.483.647 | Wiederholungen und Rasterabmessungen; deren zusätzliche Mindestgrößen gelten weiterhin |

Neue Zahlenquellen beginnen mit **Anzahl 0**. Die Typauswahl steht direkt auf der Karte und im Knotenwähler. Eine Anzahl darf an einen Ganzzahl-Eingang angeschlossen werden. Die Gegenrichtung erfordert **Als Anzahl**; negative Eingaben werden dabei als Fehler gemeldet. Ein Überlauf ist eine reparierbare Knotendiagnose und wird nicht abgeschnitten oder auf einen Grenzwert geklemmt.

## Zahlenoperator

| Operation | Abgeleiteter Ausgang |
| --- | --- |
| Wert | Gewählter Quellentyp |
| Addition, Multiplikation, Minimum, Maximum | Anzahl, wenn alle Operanden Anzahlen sind; sonst Ganzzahl |
| Subtraktion | Immer Ganzzahl |
| Ganzzahldivision, Divisionsrest | Anzahl bei ausschließlich Anzahl-Operanden; sonst Ganzzahl |
| Betrag `\|x\|` | Immer Anzahl |
| Als Anzahl | Anzahl; negative Eingabe ist ungültig |

Der Typ folgt den Eingangstypen und der Operation, unabhängig von den aktuellen Zahlenwerten. Ein nicht eindeutig ableitbarer Ausgang wird als **Unbestimmt** angezeigt. Variable Operandenlisten bleiben erhalten; Betrag und Als Anzahl besitzen genau einen Eingang.

Ganzzahldivision schneidet Richtung null ab: `−7 / 3 = −2`. Der Rest folgt `a − (a / b) × b`; deshalb ist `−7 % 3 = −1`. Divisor 0 ist für beide Operationen ungültig. Auch `−2.147.483.648 / −1` läuft über. Der Betrag der kleinsten Ganzzahl läuft ebenfalls über, weil 2.147.483.648 nicht im Anzahl-Bereich liegt.

**Beispiel:** Position `(-7, 0, 0)` an **Positionsoperator → Zerlegen** anschließen, den Ganzzahl-Ausgang **X** über **Betrag** führen und die entstehende Anzahl **7** als Wiederholungsanzahl verwenden. Zerlegen hat einen Positionseingang und drei getrennte Ganzzahl-Ausgänge X/Y/Z.

Neue native Kennungen sind `COUNT`, `INT_ABS`, `INT_TO_COUNT` und `INT_REMAINDER`. Ältere Rechenknoten bleiben lesbar.

## Zahlenvergleiche und Booleanwerte

**Zahlenvergleich** bietet Gleich, Ungleich, Kleiner, Kleiner oder gleich, Größer, Größer oder gleich und **Teilbarkeit**. Die hier verwendete Teilbarkeitsrichtung lautet **A ÷ B ∈ ℤ**, also `A % B = 0`; B darf nicht 0 sein. Ganzzahlen und Anzahlen dürfen gemeinsam verglichen werden. Ein neuer **Booleanwert** beginnt mit **Falsch**. **Booleanoperator** bietet UND, ODER, XOR und NICHT; die Auswahl passt die Anschlüsse unmittelbar an.

## Bedingte Abbildung

Die feste Reihenfolge ist **Wert A – Boolean – Wert B**, mit einem Wertausgang. Wahr liefert A, falsch liefert B. Die beiden Wertzweige benötigen denselben logischen Typ; gemischte Anzahl-/Ganzzahlzweige liefern Ganzzahl. Alle logischen Typen einschließlich Dachvorlage sind möglich.

Der Typ wird aus verbundenen Wertquellen abgeleitet. Offene Entwürfe bleiben bearbeitbar, inkompatible Wiederverbindungen werden abgewiesen. Alle drei Eingänge werden benötigt. Nur der gewählte Wertzweig wird berechnet: Ein ungewählter Zweig mit einem Rechenfehler wie Division durch 0 verhindert die gewählte Auswertung nicht. Typprüfung und Zyklenerkennung prüfen weiterhin den gesamten Graphen.

## Acht Bauteile einer Dachvorlage

**Dachvorlage** (`ROOF_TEMPLATE`) enthält Bauteile und Dachparameter und kann selbst das gespeicherte Ergebnis eines Graphen sein.

| Anschluss | Bauteil |
| --- | --- |
| `in:0` | Dachschräge gerade |
| `in:1` | Innenecke |
| `in:2` | Außenecke |
| `in:3` | First gerade |
| `in:4` | Firstkurve 90° |
| `in:5` | First T |
| `in:6` | First X |
| `in:7` | Einzelne Spitze |

Die Anschlüsse akzeptieren Copycats und Segmentwerte einschließlich Operatorergebnissen; fertige Dächer können ebenfalls als Segmentwerte weiterverarbeitet werden. Gespeichert werden Dachform, Firstrichtung, Steigung beziehungsweise Höhenmodus, Höhe, Kniewand und Überhang. Neue Vorlagen beginnen mit **Satteldach** und **Steigung 1:1**.

## Zwei Dachmodi

| Dachaufbau direkt im Knoten | Anschlüsse und Parameter |
| --- | --- |
| **Fläche, Dachvorlage** | Fläche und Dachvorlagenwert; Parameter stammen aus der Vorlage. Standard für neue Dachknoten. |
| **Fläche, Segmente …** | Fläche und dieselben acht Bauteilanschlüsse; Parameter stehen am Dach. |

Beide Modi arbeiten mit derselben exakten Dachgeometrie und können ohne Gebäude verwendet werden. Benötigte Bauteilarten und Ausrichtungen folgen dem erzeugten Dach; Firstkreuzungen ersetzen zusammenlaufende Firststücke. Nur tatsächlich benötigte Bauteilarten müssen verbunden sein. Fehlende benötigte Arten oder ungeeignete Bauteilgeometrien werden gemeldet.

Beim Moduswechsel bleiben die gemeinsame Fläche sowie inaktive Einstellungen und Verdrahtungen für einen Rückwechsel erhalten. Ältere Dokumente behalten ihren bisherigen Dachaufbau. Ein fertiges Dach ist an Segmentoperatoren anschließbar; Ursprung, Materialien und exakte Ausschnitte werden weitergeführt.

## Schacht- und Aufzugssegmente

Im **Segment-Operator** stehen neben Transformieren und Rotationssegment auch **Schachtsegment** und **Aufzugssegment**. Neue Einfügungen erzeugen gewöhnliche Segmentwerte mit dynamischer Y-Höhe; Breite, Tiefe und Wandquelle bleiben einstellbar.

Eine gebäudebezogene Instanz liefert die konkrete Höhe, Geschosse und Haltestellen. Daraus werden Türen und Deckendurchbrüche abgeleitet. Ohne Gebäudekontext verwendet die Vorschau eine ausdrücklich bezeichnete Vorschauhöhe. Dieselbe Definition kann mehrfach mit unterschiedlichen Höhen verwendet werden.

Transformationen führen Schachtgeometrie und Öffnungsbereiche gemeinsam mit. Mengenoperationen begrenzen die Öffnungswirkung auf den verbleibenden Wirkungsbereich; vollständig entfernte Schachtgeometrie hinterlässt keine Durchbrüche. Diese Schachtöffnungsbereiche sind von allgemeinen semantischen Raum-/Wandmetadaten zu unterscheiden: Segmente mit noch nicht beschneidbaren semantischen Instanzen werden vom Fachkern weiterhin ausdrücklich abgewiesen. Bestehende ältere Schachtdefinitionen behalten ihre bisherige Auswertung.

## Migration und Dateiformate

| Neue Funktion | Formgraphschema | Gebäudegraphschema |
| --- | --- | --- |
| Transformation-Wert und Transformieren | 7 | 10 |
| Bedingungen, Dachvorlagenwerte und neue Schachtsegmente | 8 | 12 |
| Anzahl und neue Zahlenoperatoren | 9 | 13 |
| Universelles Ergebnis, Gruppeneingang und Graphreferenz | Als Formgraph 9 lesbar; Bearbeitung in Karten | 14 |

Ältere Dokumente behalten beim Öffnen ihre bisherigen Regeln. Beim Hochstufen bleiben alte Zahlquellen Ganzzahlen. Vorhandene Verbindungen zu nun erforderlichen Anzahl-Eingängen erhalten **Als Anzahl**, ohne Vorzeichen zu verändern; negative Werte bleiben als Fehler sichtbar. Migration und auslösende Bearbeitung gehören zu einem gemeinsamen Undo-/Redo-Schritt. Passende Verbindungen bleiben bei konkreten Typwechseln erhalten; inkompatible werden mit Hinweis im selben Schritt getrennt.
