# Entwicklungsstand und Kompatibilität

Abgleich vom **9. November 2026**. Die vollständige Überarbeitung ist als Programmcode in [PR #8](https://github.com/TeutonStudio/copycat-architect/pull/8) veröffentlicht. Der Live-Browser und das Modrelease bleiben davon getrennte Veröffentlichungsstände.

| Stand | Vorhanden | Grenzen |
| --- | --- | --- |
| Veröffentlichtes Modrelease **0.6.0** | 10 Formknotentypen, 24 Gebäudeknotentypen; gespeicherte Quellen, Spiegelungen und Drehungen, räumliche Segmentanordnungen, semantische Räume, Fassaden, Dachebenen, Schächte und Außenanlagen | Enthält die neuen booleschen Gebäude-Knoten für Copycats und Segmente noch nicht. |
| Öffentlicher Quellstand nach [PR #7](https://github.com/TeutonStudio/copycat-architect/pull/7), Commit [`db61243`](https://github.com/TeutonStudio/copycat-architect/commit/db61243c936ae155fda14bc55b85ec968df495ac) | Gemeinsamer Fachkern: 10 Formknotentypen und **28 Gebäudeknotentypen**; gespeicherte Quellen, Copycatrotation/-spiegelung und die vier booleschen Segmentknoten | Die vier booleschen Copycat-Gebäudeknoten und der neue Vorschau-Auswahldialog fehlen noch. Ein Quellcode-Merge ersetzt kein neues Modrelease. |
| Veröffentlichtes **Graphstudio 0.4** nach PR #7 | **10 Formknotentypen und 15 Gebäudeknotentypen**; gespeicherte Formen und Einzeldatei-Import, Copycatrotation/-spiegelung und boolesche Segmentoperationen; Graph-/Selektionsvorschau und Browserbibliotheken | Der neue Auswahldialog mit Vorschaukarten, boolesche Copycat-Gebäudeoperationen und Segmentrotation/-spiegelung im Browser fehlen noch. Der [Deploymentlauf zu PR #7](https://github.com/TeutonStudio/copycat-architect/actions/runs/42511442551) war erfolgreich. |
| **[Vollständige Überarbeitung in PR #8](https://github.com/TeutonStudio/copycat-architect/pull/8) – Programmcode veröffentlicht, noch nicht live** | Implementierter Auswahldialog mit Grundformen, gespeicherten Formen und 3D-Vorschauen; alle sechs Copycat- und Segmentoperationen; zusätzlich 2D-Anordnungsraster; **32 Gebäudeknotentypen im Fachkern, 21 im Browser** | Die nachfolgend dokumentierte Bedienung dieser Ergänzungen ist erst mit einem entsprechend veröffentlichten Browser-/Mod-Build verfügbar. Die Versionsbezeichnung „Graphstudio 0.4“ allein unterscheidet die Stände nicht. |

Die Bedienungsanleitungen und Vertragsdatei dieses Wikis beschreiben den erweiterten Zielstand. Noch nicht im Live-Browser verfügbare Ergänzungen sind ausdrücklich gekennzeichnet. Segmentlayout-, Raumlayout-, Schacht- und Garten-/Wegknoten sowie native Gruppen und exakte Geometrieimporte bleiben außerhalb des Browserumfangs. Die Materialbibliothek zeigt Faithful-Texturen und verlinkbare Mod-Ressourcen; eigene Modell-Loader werden nicht ausgeführt.

## Operationen im Gebäudegraphen

| Operation | Copycat-Wert | Segmentwert | Öffentlicher Browser nach PR #7 |
| --- | --- | --- | --- |
| Rotieren | `COPYCAT_ROTATE` | `SEGMENT_ROTATE` | Copycat live vorhanden; Segment-Code auf Entwicklungszweig, noch nicht live |
| Spiegeln | `COPYCAT_MIRROR` | `SEGMENT_MIRROR` | Copycat live vorhanden; Segment-Code auf Entwicklungszweig, noch nicht live |
| Vereinigung | `COPYCAT_UNION` | `SEGMENT_UNION` | Segment live vorhanden; Copycat-Code in PR #8, noch nicht live |
| Schnitt | `COPYCAT_INTERSECTION` | `SEGMENT_INTERSECTION` | Segment live vorhanden; Copycat-Code in PR #8, noch nicht live |
| Differenz A − B | `COPYCAT_DIFFERENCE` | `SEGMENT_DIFFERENCE` | Segment live vorhanden; Copycat-Code in PR #8, noch nicht live |
| Symmetrische Differenz | `COPYCAT_SYMMETRIC_DIFFERENCE` | `SEGMENT_SYMMETRIC_DIFFERENCE` | Segment live vorhanden; Copycat-Code in PR #8, noch nicht live |

Alle zwölf Kombinationen sind im veröffentlichten Quellstand von PR #8 auswählbar; im öffentlichen Browser gilt die letzte Tabellenspalte. Segmentrotation und -spiegelung sind bereits im nativen Fachkern vorhanden, ihre Browserbedienung ist auf dem [Entwicklungszweig](https://github.com/TeutonStudio/copycat-architect/tree/codex/segment-transforms-arrangement-grid) veröffentlicht, aber noch nicht live bereitgestellt. Die Ausgänge bleiben mit ihrer jeweiligen Wertfamilie verbindbar. Rotation und Spiegelung verwenden im Browser X/Y/Z; diagonale Spiegelebenen benötigen den nativen Editor. Die [Graphstudio-Anleitung](https://github.com/TeutonStudio/copycat-architect/wiki/Graphstudio) beschreibt gespeicherte Quellen, Eingänge und Materialmodi.

Teilweise geschnittene normale Vollblöcke und semantische Segmentmetadaten werden bei booleschen Segmentoperationen ausdrücklich abgewiesen. Die [Operatorreferenz](https://github.com/TeutonStudio/copycat-architect/wiki/Geplante-Segmentoperatoren) erklärt diese Grenzen.

**Auf dem [separaten Entwicklungszweig veröffentlicht](https://github.com/TeutonStudio/copycat-architect/tree/codex/segment-transforms-arrangement-grid), noch nicht in master oder live bereitgestellt:** ein [2D-Anordnungsraster](https://github.com/TeutonStudio/copycat-architect/wiki/Graphstudio#2d-raster-für-anordnungen) für Wandmuster und Rauminstanzen am Geschoss. Der [veröffentlichte Commit 1896c21](https://github.com/TeutonStudio/copycat-architect/commit/1896c21b2ae6962fdf5791579efe064655d3a391) ergänzt die vollständige Überarbeitung auf PR #7 (21 Browser-Gebäudeknotentypen). Er enthält jetzt auch den Vorschau-Auswahldialog und die booleschen Copycat-Gebäudeknoten.

## Dateiformate

| Bereich | Aktueller nativer Fachkern | Graphstudio 0.4 |
| --- | --- | --- |
| Formdokument | Schema 1–4 | Schema 1–3, Export als Schema 3 |
| Formgraph | Schema 1–3 | Schema 1–2 |
| Gebäudedokument | Schema 1–2 | Graphdokumente, Export als Schema 2 |
| Gebäudegraph | Schema 1–3 | Schema 1 |

Das Schema allein genügt nicht: Eine Datei muss auch ausschließlich unterstützte Knotentypen und Eigenschaften enthalten. Im Browser nicht unterstützte Typen, exakte native Geometriedaten und Einstellungen werden abgewiesen. Umgekehrt können Browserdateien im passenden Spielstand geöffnet werden; referenzierte Bibliotheksversionen müssen vorhanden sein. Ältere Graphen werden nicht still in den neuesten Raumaufbau umgewandelt.

Eine im Copycat-Referenzknoten geladene Form wird als feste Version in der **Referenzbibliothek des Browserentwurfs** aufbewahrt. Benannte Browsergraphen und Graphstudio-Sicherungen enthalten diese Bibliothek. Der normale Minecraft-Gebäudeexport enthält weiterhin nur Referenzen wie `ID@Version`; er bündelt keine Formbibliothek und installiert sie nicht im Spiel.

## Gemeinsamer Vertrag und Prüfungen

Der [veröffentlichte Knotenvertrag nach PR #7](https://github.com/TeutonStudio/copycat-architect/blob/db61243c936ae155fda14bc55b85ec968df495ac/src/main/resources/assets/copycat_architect/graph-models.json) legt die öffentlichen Knotentypen, Anschlüsse, Standardwerte und Felder fest. Der [Wiki-Snapshot der vorbereiteten Erweiterung](https://raw.githubusercontent.com/wiki/TeutonStudio/copycat-architect/reference/graph-models-2026-11-08.json) dokumentiert dagegen den lokalen Zielstand einschließlich der in PR #8 implementierten Copycat-Gebäudeknoten; er entspricht [dem Vertragsstand dieses Commits](https://github.com/TeutonStudio/copycat-architect/blob/1896c21b2ae6962fdf5791579efe064655d3a391/src/main/resources/assets/copycat_architect/graph-models.json). SHA-256: `87c757d9f628c2f9d1276f5a8a68fd7ce48dcd840e69c7e24b94e47581ffa4eb`. Er ist kein Nachweis, dass diese IDs im Live-Graphstudio oder im veröffentlichten Modrelease bereits unterstützt werden. Die Browseroberfläche gibt nur die Typen und Felder frei, die ihr Parser und Exporter vollständig unterstützen.

Die Knotenreferenz beschreibt auch native Funktionen, die im Browser fehlen. Ein implementierter Knoten kann unvollständige Eingänge besitzen oder im Gebäudekontext unzulässig sein. Ein gültiger Typvertrag ersetzt deshalb keine erfolgreiche Ergebnisberechnung.

Der Graphstudio-Workflow prüft den gemeinsamen Fachkern mit JVM-Tests sowie die Browseradapter und erstellt den Produktionsbuild vor der Bereitstellung. Das ersetzt keine Abnahme des vollständigen Minecraft-Clients und veröffentlicht kein neues Modrelease.

## Kosten und Darstellung

Mod und Browser verwenden die gemeinsame Volumenberechnung des Fachkerns: Ein voller Copycat-Block benötigt **256 mB** Zink; Überlappungen werden im belegten Volumen einmal gezählt. Für den tatsächlichen Bau gelten der im Spiel verwendete Build, seine Materialpalette und die verfügbaren Bibliotheken.

Die Browseransicht zeigt Geometrie mit Materialfarben oder Texturvorschauen. Minecraft-Spezialrenderer, exakte Modell-UVs, CTM, Animationen und weitere Mod-Effekte werden nicht vollständig nachgebildet. Baurechte, Inventare und die Ausführung des Bauauftrags bleiben Aufgaben des Spiels.
