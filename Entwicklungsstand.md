# Entwicklungsstand und Kompatibilität

**Aktuelles Organisations-Graphstudio · geprüft am 20. November 2026:** [Graph öffnen](https://teutonstudio.github.io/.github/copycat/?editor=graph) · [Bedienung](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio) · [Prüfmanifest](https://teutonstudio.github.io/.github/studio.json).

Der aktuelle Browser bietet einen gemeinsamen Graphen mit typisiertem Ergebnis, Flächenraster, dynamischen Segmenten und adaptiven Dachquellen. Bibliothekseinträge bündeln genaue unveränderliche Versionen; verwendete Versionen sind beim Löschen gesperrt. Knotengruppen öffnen als eigene Karten. Fachkern: [`557689c`](https://github.com/TeutonStudio/Copycat-Architecture/commit/557689c3394747c5474eb492df7da918c687d212) auf Basis 0.6.4; Formgraph-Schema 1–6 und Gebäudegraph-Schema 1–9. Ältere Leser benötigen für neue Funktionen einen passenden Fachkernstand.

[PR #3 und Veröffentlichung](https://github.com/TeutonStudio/.github/pull/3) · [Prüfbericht mit Grenzen](https://github.com/TeutonStudio/.github/blob/main/graphstudio/reports/graph-cards-area-2026-11-15.md). Der geprüfte Austausch umfasst 23 JVM–Browser–JVM-Fälle; die Browserprüfungen sind laut öffentlichem Manifest erfolgreich. Ein neues Modrelease oder eine vollständige Minecraft-Clientabnahme ist damit nicht verbunden.

## Öffentliche Oberflächenaktualisierung vom 20. November 2026

Das Spiegelachsenraster passt sich der Inspektorbreite an. Der Fläche-Knoten bietet unter **Bedienung** die Zeichenwerkzeuge **Malen**, **Rechteck ziehen** und **Quadrat ziehen**, einschließlich Ziehvorschau und Rückgängig. Diese Oberflächenänderungen verwenden weiterhin den oben genannten Fachkern und dessen Dateiformate. [Bedienung](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio#fläche-im-2d-raster) · [Prüfbericht](https://github.com/TeutonStudio/.github/blob/main/graphstudio/reports/mirror-grid-area-tools-2026-11-20.md)

## Lokal geprüfte Erweiterung vom 20. November 2026

**Transformation** bündelt Spiegelung, Rotation und Position. **Transformieren** wird in der passenden Copycat- oder Segment-Operatorfamilie gewählt. Im Inspektor sind SRP, SPR, RSP, RPS, PRS und PSR verfügbar; SRP ist Standard. Anschlüsse folgen der Auswahl mit ihren Verbindungen. Spiegelachsen werden in einem breitenabhängigen Raster gewählt. Die einzige Eigenschaft **Kommutativ & Assoziativ** steuert die variable Anschlussliste; die Minimap verwendet Kategoriefarben.

Diese Erweiterung ist lokal implementiert und geprüft. Das öffentliche Manifest vom 20. November führt den neuen Wert noch nicht. Für ihn und die beiden Transformieren-Operationen sind Formgraph-Schema **7** beziehungsweise Gebäudegraph-Schema **10** erforderlich. [Bedienung, Bilder und Beispielgraph](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio-Transformationen)

## Frühere Bestandsaufnahme

Die nachfolgende Bestandsaufnahme vom 9. November dokumentiert den früheren Stand. Für den aktuellen Browsereditor gelten die oben verlinkte Organisationsadresse und deren Prüfmanifest.

Abgleich vom **9. November 2026**. Die Überarbeitung aus [PR #8](https://github.com/TeutonStudio/copycat-architect/pull/8) ist in master integriert und im [Live-Graphstudio](https://teutonstudio.github.io/Copycat-Architecture/) bereitgestellt. Nachweis: [Merge-Commit `2fbafbd`](https://github.com/TeutonStudio/copycat-architect/commit/2fbafbdc3fcead5dfc512ae94162630b4c7ebbba) und [erfolgreicher Pages-Prüf- und Deploymentlauf](https://github.com/TeutonStudio/copycat-architect/actions/runs/42626969242). Ein neues Modrelease wurde dabei nicht erstellt.

| Stand | Vorhanden | Grenzen |
| --- | --- | --- |
| Veröffentlichtes Modrelease **0.6.0** | 10 Formknotentypen, 24 Gebäudeknotentypen; gespeicherte Quellen, Spiegelungen und Drehungen, räumliche Segmentanordnungen, semantische Räume, Fassaden, Dachebenen, Schächte und Außenanlagen | Enthält die acht neuen booleschen Gebäude-Knoten für Copycats und Segmente noch nicht. |
| Öffentlicher Fachkern in **master** nach PR #8 | **10 Formknotentypen und 32 Gebäudeknotentypen**; alle sechs Copycat- und Segmentoperationen | Für die neuen booleschen Operator-IDs ist im Spiel ein entsprechend aktualisierter Mod-Build erforderlich. Der Quellcode-Merge ersetzt kein Modrelease. |
| **Graphstudio 0.4 – live** | **10 Formknotentypen und 21 Gebäudeknotentypen**; Copycat-Auswahldialog mit echten Geometrievorschauen für 19 Grundformen und gespeicherte Formen, alle sechs Operationen für beide Wertfamilien sowie das 2D-Anordnungsraster | Segmentlayout-, Raumlayout-, Schacht- und Garten-/Wegknoten, native Gruppen und exakte Geometrieimporte bleiben außerhalb des Browserumfangs. Die Vorschau bildet Minecraft-Spezialrenderer und Mod-Effekte nicht vollständig nach. |

## Operationen im Gebäudegraphen

| Operation | Copycat-Wert | Segmentwert | Graphstudio 0.4 live |
| --- | --- | --- | --- |
| Rotieren | `COPYCAT_ROTATE` | `SEGMENT_ROTATE` | Beide vorhanden |
| Spiegeln | `COPYCAT_MIRROR` | `SEGMENT_MIRROR` | Beide vorhanden |
| Vereinigung | `COPYCAT_UNION` | `SEGMENT_UNION` | Beide vorhanden |
| Schnitt | `COPYCAT_INTERSECTION` | `SEGMENT_INTERSECTION` | Beide vorhanden |
| Differenz A − B | `COPYCAT_DIFFERENCE` | `SEGMENT_DIFFERENCE` | Beide vorhanden |
| Symmetrische Differenz | `COPYCAT_SYMMETRIC_DIFFERENCE` | `SEGMENT_SYMMETRIC_DIFFERENCE` | Beide vorhanden |

Alle zwölf Kombinationen sind im Live-Browser auswählbar. Die Ausgänge behalten ihre jeweilige Wertfamilie und lassen sich weiter verbinden. Rotation und Spiegelung verwenden im Browser X/Y/Z; diagonale Spiegelebenen benötigen den nativen Editor. Die [Graphstudio-Anleitung](https://github.com/TeutonStudio/copycat-architect/wiki/Graphstudio) beschreibt gespeicherte Quellen, Eingänge und Materialmodi.

Das [2D-Anordnungsraster](https://github.com/TeutonStudio/copycat-architect/wiki/Graphstudio#2d-raster-für-anordnungen) ist für Wandmuster und Rauminstanzen am Geschoss live verfügbar. Es speichert Versätze, Drehungen und die Zuordnung pro Eingang im bestehenden Minecraft-Format.

Teilweise geschnittene normale Vollblöcke und semantische Segmentmetadaten werden bei booleschen Segmentoperationen ausdrücklich abgewiesen. Die [Operatorreferenz](https://github.com/TeutonStudio/copycat-architect/wiki/Geplante-Segmentoperatoren) erklärt diese Grenzen.

## Dateiformate

| Bereich | Veröffentlichter nativer Fachkern | Graphstudio 0.4 |
| --- | --- | --- |
| Formdokument | Schema 1–4 | Schema 1–3, Export als Schema 3 |
| Formgraph | Schema 1–3 | Schema 1–2 |
| Gebäudedokument | Schema 1–2 | Graphdokumente, Export als Schema 2 |
| Gebäudegraph | Schema 1–3 | Schema 1 |

Das Schema allein genügt nicht: Eine Datei muss auch ausschließlich unterstützte Knotentypen und Eigenschaften enthalten. Im Browser nicht unterstützte Typen, exakte native Geometriedaten und Einstellungen werden abgewiesen. Umgekehrt können Browserdateien im passenden Spielstand geöffnet werden; referenzierte Bibliotheksversionen müssen vorhanden sein. Ältere Graphen werden nicht still in den neuesten Raumaufbau umgewandelt.

Eine im Copycat-Referenzknoten geladene Form wird als feste Version in der **Referenzbibliothek des Browserentwurfs** aufbewahrt. Benannte Browsergraphen und Graphstudio-Sicherungen enthalten diese Bibliothek. Der normale Minecraft-Gebäudeexport enthält weiterhin nur Referenzen wie `ID@Version`; er bündelt keine Formbibliothek und installiert sie nicht im Spiel.

## Gemeinsamer Vertrag und Prüfungen

Der [Knotenvertrag des veröffentlichten Merge-Commits](https://github.com/TeutonStudio/copycat-architect/blob/2fbafbdc3fcead5dfc512ae94162630b4c7ebbba/src/main/resources/assets/copycat_architect/graph-models.json) legt Knotentypen, Anschlüsse, Standardwerte und Felder fest. Der [Wiki-Snapshot](https://raw.githubusercontent.com/wiki/TeutonStudio/copycat-architect/reference/graph-models-2026-11-08.json) ist mit diesem Vertrag identisch. SHA-256: `87c757d9f628c2f9d1276f5a8a68fd7ce48dcd840e69c7e24b94e47581ffa4eb`. Die Browseroberfläche gibt nur die 21 vollständig unterstützten Gebäudeknotentypen und ihre Felder frei; der veröffentlichte Fachkern besitzt insgesamt 32 Gebäudeknotentypen.

Die Knotenreferenz beschreibt auch native Funktionen, die im Browser fehlen. Ein implementierter Knoten kann unvollständige Eingänge besitzen oder im Gebäudekontext unzulässig sein. Ein gültiger Typvertrag ersetzt deshalb keine erfolgreiche Ergebnisberechnung.

Der Graphstudio-Workflow prüft den gemeinsamen Fachkern mit JVM-Tests sowie die Browseradapter und erstellt den Produktionsbuild vor der Bereitstellung. Das ersetzt keine Abnahme des vollständigen Minecraft-Clients und veröffentlicht kein neues Modrelease.

## Kosten und Darstellung

Mod und Browser verwenden die gemeinsame Volumenberechnung des Fachkerns: Ein voller Copycat-Block benötigt **256 mB** Zink; Überlappungen werden im belegten Volumen einmal gezählt. Für den tatsächlichen Bau gelten der im Spiel verwendete Build, seine Materialpalette und die verfügbaren Bibliotheken.

Die Browseransicht zeigt Geometrie mit Materialfarben oder Texturvorschauen. Minecraft-Spezialrenderer, exakte Modell-UVs, CTM, Animationen und weitere Mod-Effekte werden nicht vollständig nachgebildet. Baurechte, Inventare und die Ausführung des Bauauftrags bleiben Aufgaben des Spiels.
