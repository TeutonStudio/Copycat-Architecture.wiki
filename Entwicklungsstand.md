# Entwicklungsstand und Kompatibilität

Stand: **22. November 2026**. [Graphstudio öffnen](https://teutonstudio.github.io/.github/copycat/?editor=graph) · [Release 0.6.5](https://github.com/TeutonStudio/Copycat-Architecture/releases/tag/v0.6.5) · [Bedienung](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio)

## Veröffentlichter Stand 0.6.5

| Bestandteil | Nachweis |
| --- | --- |
| Fachkern und Mod-JAR | [v0.6.5](https://github.com/TeutonStudio/Copycat-Architecture/releases/tag/v0.6.5), Commit [`8cd97f2`](https://github.com/TeutonStudio/Copycat-Architecture/commit/8cd97f23b702718fd1c8494bdde6cf52b190ebbd) |
| Öffentlicher Organisationsadapter | [Commit `0a98997`](https://github.com/TeutonStudio/.github/commit/0a989973fefb197203fe3f7b1bc040aaecd70d32) |
| Prüfung und Pages-Deployment | [Erfolgreicher Lauf vom 21. November](https://github.com/TeutonStudio/.github/actions/runs/44953027302) |
| Formate | Formdokument 1–5, Formgraph 1–9; Gebäudedokument 1–2, Gebäudegraph 1–14 |
| Native Kennungen im Browser | 44 Form- und 78 Gebäudeknoten; der Knotenwähler bündelt mehrere davon in Operatorfamilien |
| Austausch | 35 JVM–Browser–JVM-Fälle; native Tests, 336 Browserprüfungen und Rückimport erfolgreich |

Die [Momentaufnahme des öffentlichen Manifests](https://raw.githubusercontent.com/wiki/TeutonStudio/Copycat-Architecture/reference/studio-2026-11-22.json) hält Commit, Adapterfingerabdruck und Prüfstatus fest. Das [Kompatibilitätsmanifest](https://raw.githubusercontent.com/wiki/TeutonStudio/Copycat-Architecture/reference/compatibility-0.6.5.json) nennt die unterstützten Kennungen und Schemata. Der [Knotenvertrag 0.6.5](https://raw.githubusercontent.com/wiki/TeutonStudio/Copycat-Architecture/reference/graph-models-0.6.5.json) beschreibt Felder und Standardwerte.

Der Release enthält Mod-JAR, Browserpaket, Kompatibilitätsmanifest und SHA-256-Prüfsummen. Die Browserabnahme umfasst öffentliche Oberfläche und separat gebaute lokale Alpha. Dies ersetzt keine vollständige Minecraft-Client- oder Multiplayerabnahme.

## Funktionen und Schemaübergänge

- [Universelle Ergebniserzeugung und parametrisierte Graphreferenzen](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio-Ergebnisse-und-Gruppen): direkte Konstruktoren/Operatoren, Gruppeneingänge mit Standardquellen, stabile Anschlüsse und genaue Referenzversionen. Gebäudegraphschema 14.
- [Zahlen, Bedingungen, Dachvorlagen und Schächte](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio-Zahlen-und-Daecher): Ganzzahl/Anzahl, Betrag, Rest und Umwandlung; Booleanwerte, Teilbarkeit und bedingte Abbildung; zwei neue Dachmodi und wiederverwendbare Dachvorlagen.
- [Transformationen](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio-Transformationen): sechs Reihenfolgen mit SRP als Standard. Operation und anschlussrelevante Einstellungen stehen direkt auf den Knoten und in der Vorschau des Knotenwählers.
- Anschlussreihenfolge über die runden Griffe, zweidimensionale Geschossanordnung neben 3D-Vorschau und zentrale Minecraft-Achsennamen.

Ältere Graphen bleiben lesbar und behalten beim Öffnen ihre bisherigen Regeln. Beim Hochstufen auf das neue Zahlenmodell bleiben alte Quellen Ganzzahlen; Anzahl-Eingänge erhalten nötigenfalls **Als Anzahl**. Migration und auslösende Änderung sind gemeinsam rückgängig zu machen. Für den Spielimport muss der tatsächlich installierte Leser die verwendeten Knoten und Schemata unterstützen.

## Lokale Alpha-Nachbesserung vom 22. November

Die separat gebaute lokale Alpha begrenzt **Eingangsname** auf die Knotenbreite und zeigt Vergleichsnamen links mit genau einem Symbol rechts. 17 gezielte Oberflächentests, der Alpha-Build und die Browserprüfung waren erfolgreich. Diese Darstellungskorrekturen sind noch nicht im unveränderten öffentlichen Releasepaket enthalten. [Bilder und Abgrenzung](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio-Ergebnisse-und-Gruppen#lokale-darstellungskorrekturen-vom-22-november)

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
