# Create: Copycat Architect

**Eigene Copycat-Formen entwerfen, Gebäude planen und mit einer Turtle bauen.** Copycat Architect ergänzt Create, Copycats+ und CC:Tweaked um einen Blockdrucker und einen Architektentisch. Der Drucker erzeugt einzelne geometrische Blöcke; der Tisch verbindet Bauteile zu Räumen, Stockwerken und vollständigen Bauaufträgen.

Diese Wiki beschreibt den **Entwicklungsstand 0.5.1 vom 2. November 2026** für Minecraft 1.21.1. Sie wurde mit der aktuellen Arbeitskopie abgeglichen. Der öffentliche Quellstand und ältere Builds können davon abweichen; eine fertige Release-JAR ist auf GitHub derzeit noch nicht veröffentlicht.

![Panelgebäude mit Schichtfenstern und Eckleisten](https://raw.githubusercontent.com/wiki/TeutonStudio/copycat-architect/images/panel-building-exterior-35.png)

*Ein Beispielgebäude mit dünnen Panelwänden, Glasfenstern und Leisten. Seine Vorlagen gehören zum bestehenden modulbasierten Gebäudeaufbau.*

## Dein Einstieg

| Du möchtest … | Hier geht es weiter |
| --- | --- |
| die Mod installieren oder Gegenstände herstellen | [Installation und Rezepte](https://github.com/TeutonStudio/copycat-architect/wiki/Installation) |
| deinen ersten eigenen Block drucken | [Blockdrucker](https://github.com/TeutonStudio/copycat-architect/wiki/Blockdrucker) |
| Formen ausschneiden, drehen oder kombinieren | [Formeditor](https://github.com/TeutonStudio/copycat-architect/wiki/Formeditor) |
| Zink herstellen und mehrere Oberflächen verwenden | [Kartuschen und Materialien](https://github.com/TeutonStudio/copycat-architect/wiki/Kartuschen-und-Materialien) |
| Räume und Stockwerke entwerfen | [Gebäudeplanung](https://github.com/TeutonStudio/copycat-architect/wiki/Gebaeudeplanung) |
| Form- und Gebäudegraphen im Browser bearbeiten | [Graphstudio](https://github.com/TeutonStudio/copycat-architect/wiki/Graphstudio) |
| ein Gebäude automatisch errichten | [Turtle-Bau](https://github.com/TeutonStudio/copycat-architect/wiki/Turtle-Bau) |
| Vorlagen laden oder Entwürfe austauschen | [Beispiele und Import](https://github.com/TeutonStudio/copycat-architect/wiki/Beispiele-und-Import) |
| ein Problem beheben | [Fehlerhilfe](https://github.com/TeutonStudio/copycat-architect/wiki/Fehlerhilfe) |

## So hängen die Werkzeuge zusammen

Im **Blockdrucker** verbindest du Grundformen mit Operationen wie Vereinigung oder Differenz. Das Ergebnis bleibt innerhalb einer Blockzelle. Bis zu acht Materialgruppen können unterschiedliche Oberflächen erhalten. Zink bezahlt die Geometrie, Verkleidungsblöcke bezahlen ihr Aussehen.

Am **Architektentisch** verwendest du gespeicherte Formen als Copycat-Quellen. Segmentanordnungen legen die Belegung von Wänden, Böden und Decken fest. Raumgeometrien bestimmen den Grundriss; Räume werden in Stockwerken angeordnet. Die Materialpalette übersetzt Rollen wie `wall` oder `frame` in konkrete Blöcke.

Eine **CC:Tweaked-Turtle mit Drucker-Upgrade** setzt den fertigen Bauauftrag um. Sie fährt tatsächlich durch die Welt und versorgt sich am Depot mit Zink, Baublöcken und Brennstoff.

## Drei Dinge vor dem ersten Bau

- **256 mB Zink** reichen für einen Vollblock. Ein Zinkbarren liefert **144 mB**; eine direkt hergestellte Kartusche ist deshalb noch nicht voll.
- Der neue Gebäudegraph enthält vorbereitete **Dach-/Dachanordnungsknoten**, deren Anordnung noch nicht implementiert ist. Lass diesen Zweig unverbunden; die oberste Decke schließt das Gebäude ab. Bestehende klassische und ältere Graphentwürfe behalten ihre bisherigen Dächer.
- Die Turtle benötigt einen **freien, geladenen Arbeitsraum**. Sie entfernt keine Hindernisse und schachtet keine Keller aus.

Gedruckte Copycats übernehmen Geometrie und Oberflächen. Maschinenfunktionen, Inventare und funktionale Türen entstehen dadurch nicht. Native funktionale Copycats findest du weiterhin im Kreativreiter **CopyCats → Speziell**. Connected Textures zwischen benachbarten Kompositblöcken sind noch nicht umgesetzt.

Weiter mit [Installation und Rezepten](https://github.com/TeutonStudio/copycat-architect/wiki/Installation) oder direkt zum [ersten Druck](https://github.com/TeutonStudio/copycat-architect/wiki/Blockdrucker).
