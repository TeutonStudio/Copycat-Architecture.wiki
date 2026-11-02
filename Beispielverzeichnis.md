# Reproduzierbare Beispiele

Die JSON-Dateien werden von den bestandenen Fachtests aus denselben Modellen erzeugt, die der Mod verwendet.

- `library.json`: vollständige Startbibliothek als Referenzpaket.
- `inner-corner.json`: L-Innenecke aus zwei rechtwinkligen Leisten.
- `window-module.json`: drei Blöcke breites Fenstersegment mit Freiraumzellen.
- `interlude-module.json`: einblockbreites Zwischenstück mit explizitem Füllbereich.
- `l-building.json`: zwei Geschosse, L-Grundriss, Wände, Platten, Leisten und Satteldach.
- `flat-building.json`: rechteckige Variante mit separatem Flachdach.
- `multi-material-form.json`: Stein-Grundkörper und vordere Deckschicht in separaten Gruppen.

Für einen Einzelentwurf die entsprechende JSON-Datei kopieren und im passenden Editor bei nicht fokussiertem Textfeld Strg+V verwenden, dann speichern. Die Mod prüft Referenzen und vergibt beim Import eine neue ID. `library.json` ist ein Referenzpaket; der Importknopf erwartet jeweils eine einzelne Form, ein einzelnes Modul oder ein Gebäude, nicht das gesamte Paket.

- `nodegraph-form.json`: Vollblock minus vertikale Eckleiste, als bearbeitbarer Differenzgraph. Im Formeditor mit Strg+V importieren und „Graph“ öffnen; danach speichern.

- `nodegraph-material-groups.json`: Eine geteilte Vollblockquelle mit zwei Materialien. Die Vereinigung weist ihren beiden Eingängen die Gruppen Stone und Wood zu. Am Ergebnisknoten „Alles“, „Stone“ oder „Wood“ auswählen. In der Handpistole die beiden Gruppenmaterialien einstellen. Die Quelle benötigt insgesamt 256 Zinkeinheiten.

- `building-graph.json`: Direkt baubares Gebäudegraph-Startbeispiel mit festen Wandsegmenten, Boden, Decke, Raum, Stockwerk und Dach.
- `building-graph-basements.json`: A und BC werden zum festen Wandmuster verbunden. Ein Raum wird je Stockwerk zweimal angeordnet, das Stockwerk für Untergeschoss/Erdgeschoss/Obergeschoss wiederverwendet. Weiße Teppiche belegen die unterste Raumzelle; die Konstruktion umfasst 603 Positionen. Gesamten JSON-Text im Gebäudeeditor mit Strg+V importieren, „Graph“ öffnen und speichern. Die Standardform `full@1` muss vorhanden sein.

- `nodegraph-rotation-xor.json`: Eigener Rotationsknoten mit angeschlossenem Rotation-Wert und symmetrischer Differenz.
- `building-graph-assembly.json`: Copycat-Quellen, Wandsegmente, Boden und Decke bilden direkt ein Stockwerk; das Dach erhält Copycat-Deckung und Giebelsegmente.

- `panel-building/`: geprüftes Panelhaus mit 3/16-Wänden, 2/16-Schichtfenstern, Kantenleisten, vollständigen Quellformen und Modulen. Bedienung, Materialliste und Importhinweise stehen in [der zugehörigen Anleitung](https://github.com/TeutonStudio/copycat-architect/wiki/Panelgebaeude).

## Dateien zum Kopieren

- [building-graph-assembly.json](https://raw.githubusercontent.com/wiki/TeutonStudio/copycat-architect/examples/building-graph-assembly.json)
- [building-graph-basements.json](https://raw.githubusercontent.com/wiki/TeutonStudio/copycat-architect/examples/building-graph-basements.json)
- [building-graph.json](https://raw.githubusercontent.com/wiki/TeutonStudio/copycat-architect/examples/building-graph.json)
- [flat-building.json](https://raw.githubusercontent.com/wiki/TeutonStudio/copycat-architect/examples/flat-building.json)
- [inner-corner.json](https://raw.githubusercontent.com/wiki/TeutonStudio/copycat-architect/examples/inner-corner.json)
- [interlude-module.json](https://raw.githubusercontent.com/wiki/TeutonStudio/copycat-architect/examples/interlude-module.json)
- [l-building.json](https://raw.githubusercontent.com/wiki/TeutonStudio/copycat-architect/examples/l-building.json)
- [library.json](https://raw.githubusercontent.com/wiki/TeutonStudio/copycat-architect/examples/library.json)
- [multi-material-form.json](https://raw.githubusercontent.com/wiki/TeutonStudio/copycat-architect/examples/multi-material-form.json)
- [nodegraph-form.json](https://raw.githubusercontent.com/wiki/TeutonStudio/copycat-architect/examples/nodegraph-form.json)
- [nodegraph-material-groups.json](https://raw.githubusercontent.com/wiki/TeutonStudio/copycat-architect/examples/nodegraph-material-groups.json)
- [nodegraph-rotation-xor.json](https://raw.githubusercontent.com/wiki/TeutonStudio/copycat-architect/examples/nodegraph-rotation-xor.json)
- [panel-building/building.json](https://raw.githubusercontent.com/wiki/TeutonStudio/copycat-architect/examples/panel-building/building.json)
- [panel-building/forms/corner_rail.json](https://raw.githubusercontent.com/wiki/TeutonStudio/copycat-architect/examples/panel-building/forms/corner_rail.json)
- [panel-building/forms/full.json](https://raw.githubusercontent.com/wiki/TeutonStudio/copycat-architect/examples/panel-building/forms/full.json)
- [panel-building/forms/layer_window.json](https://raw.githubusercontent.com/wiki/TeutonStudio/copycat-architect/examples/panel-building/forms/layer_window.json)
- [panel-building/forms/panel_lower.json](https://raw.githubusercontent.com/wiki/TeutonStudio/copycat-architect/examples/panel-building/forms/panel_lower.json)
- [panel-building/forms/panel_upper.json](https://raw.githubusercontent.com/wiki/TeutonStudio/copycat-architect/examples/panel-building/forms/panel_upper.json)
- [panel-building/forms/panel_wall.json](https://raw.githubusercontent.com/wiki/TeutonStudio/copycat-architect/examples/panel-building/forms/panel_wall.json)
- [panel-building/library.json](https://raw.githubusercontent.com/wiki/TeutonStudio/copycat-architect/examples/panel-building/library.json)
- [panel-building/modules/panel_edge.json](https://raw.githubusercontent.com/wiki/TeutonStudio/copycat-architect/examples/panel-building/modules/panel_edge.json)
- [panel-building/modules/panel_window.json](https://raw.githubusercontent.com/wiki/TeutonStudio/copycat-architect/examples/panel-building/modules/panel_window.json)
- [window-module.json](https://raw.githubusercontent.com/wiki/TeutonStudio/copycat-architect/examples/window-module.json)

[Zur Anleitung für Import und Referenzen](https://github.com/TeutonStudio/copycat-architect/wiki/Beispiele-und-Import)
