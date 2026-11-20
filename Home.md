# Create: Copycat Architect

> Stand: **8. November 2026**. Diese Spielanleitung beschreibt die **lokale Mod 0.5.1**. Der aktuelle Browsereditor ist auf der Seite [Graphstudio](https://github.com/TeutonStudio/copycat-architect/wiki/Graphstudio) verlinkt.

**Copycat-Formen entwerfen, Gebäude aus Bauteilen zusammensetzen und mit einer Turtle bauen.**

Die Wiki trennt die aktuelle lokale Mod, das veröffentlichte Graphstudio und geplante Funktionen. Eine identische Mod-Versionsnummer bedeutet noch keinen identischen Quellstand. Beginne bei [Entwicklungsstand und Kompatibilität](https://github.com/TeutonStudio/copycat-architect/wiki/Entwicklungsstand), wenn Menüs oder Knotentypen bei dir abweichen.

## Graphstudio live öffnen

[**Graph öffnen**](https://teutonstudio.github.io/.github/copycat/?editor=graph)

Seit **15. November 2026** liegt der aktuelle Editor im Organisations-Graphstudio: ein gemeinsamer Graph mit wählbarem Ergebnistyp, Flächenraster, dynamischen Segmenten, Ordnerreitern und Vorschaukacheln. Die Bibliothek bündelt Versionen und zeigt beim Löschen verwendete und gesperrte Versionen an. Knotengruppen öffnen als eigene Karten; genaue Versionen lassen sich als Referenzknoten einfügen. Die frühere Copycat-Adresse zeigt weiterhin den alten Stand. [Bedienung](https://github.com/TeutonStudio/copycat-architect/wiki/Graphstudio) · [Veröffentlichungsstand](https://github.com/TeutonStudio/copycat-architect/wiki/Entwicklungsstand)

## Neu dokumentiert: Transformationen

Die [Erweiterung vom 20. November 2026](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio-Transformationen) erklärt **Transformieren** in den Copycat- und Segment-Operatorfamilien, den gemeinsamen Transformation-Wert, alle sechs Reihenfolgen mit SRP als Standard sowie das responsive Spiegelachsenraster. Bilder und ein Beispielgraph zeigen den lokal geprüften Entwicklungsstand; die Seite nennt die benötigten Fachkern- und Graphschemata.

## Dein Einstieg

| Du möchtest … | Anleitung |
| --- | --- |
| Die Mod installieren | [Installation und Rezepte](https://github.com/TeutonStudio/copycat-architect/wiki/Installation) |
| Einen eigenen Block drucken | [Blockdrucker](https://github.com/TeutonStudio/copycat-architect/wiki/Blockdrucker) |
| Formen vereinigen, schneiden, drehen oder spiegeln | [Formeditor](https://github.com/TeutonStudio/copycat-architect/wiki/Formeditor) |
| Zink und Oberflächen bereitstellen | [Kartuschen und Materialien](https://github.com/TeutonStudio/copycat-architect/wiki/Kartuschen-und-Materialien) |
| Segmente, Räume, Fassaden, Stockwerke und Dächer planen | [Gebäudeplanung](https://github.com/TeutonStudio/copycat-architect/wiki/Gebaeudeplanung) |
| Raumgrenzen, Fensterdurchbrüche und Wandanschlüsse verstehen | [Raumaufbau und Fassaden](https://github.com/TeutonStudio/copycat-architect/wiki/Raumaufbau-und-Fassaden) |
| Graphen im Browser bearbeiten | [Graphstudio](https://github.com/TeutonStudio/copycat-architect/wiki/Graphstudio) |
| Einen Knoten, Anschluss oder Inspektorwert nachschlagen | [Knotenreferenz](https://github.com/TeutonStudio/copycat-architect/wiki/Knotenreferenz) |
| Ein Gebäude in der Welt errichten | [Turtle-Bau](https://github.com/TeutonStudio/copycat-architect/wiki/Turtle-Bau) |
| JSON-Entwürfe austauschen | [Beispiele und Import](https://github.com/TeutonStudio/copycat-architect/wiki/Beispiele-und-Import) |
| Eine Meldung beheben | [Fehlerhilfe](https://github.com/TeutonStudio/copycat-architect/wiki/Fehlerhilfe) |

## Der Arbeitsablauf

1. Im **Formeditor** erzeugst du die Geometrie eines einzelnen Blocks. Standardquellen und gespeicherte Copycats lassen sich zu neuen Formen verbinden. Materialgruppen trennen ihre sichtbaren Oberflächen.
2. Am **Architektentisch** werden Copycat-Quellen über Segmentanordnungen zu Bauteilen. Räume verwenden entweder einen Grundriss oder platzierte Segmente. Stockwerke verbinden Räume; Fassaden und gemeinsame Wände werden im Gebäudekontext ausgewertet.
3. **Dachebenen** beschreiben Form, Neigung, Höhe und Bezugsgeschoss. Eine Dachanordnung sammelt sie; der Dachknoten wählt Deckung und Vorlagen. Treppenhäuser und Schächte werden als eigene Definitionen über konkrete Gebäudeinstanzen eingebaut.
4. Der Bauplan enthält Geometrie, Materialbedarf und erforderliche Freiräume. Eine **CC:Tweaked-Turtle mit Drucker-Upgrade** setzt ihn in einem vorbereiteten, geladenen Arbeitsraum um.

## Vor dem ersten Bau

- In der aktuellen lokalen Mod enthält eine Standardkartusche **256 mB** Zink; ein Barren liefert **144 mB**. Das aktuelle Graphstudio verwendet die gemeinsame Volumenberechnung des Fachkerns; für den Bau gilt der tatsächlich installierte Mod-Build.
- Neue Dächer sind inzwischen implementiert. Eine leere Dachanordnung besitzt aber noch keine Dachebene. Ohne Dachverbindung bleibt die oberste Decke der Abschluss.
- Der Drucker baut Geometrie und Oberflächen. Inventare, Maschinenfunktionen und ein beweglicher Aufzug entstehen dadurch nicht. Die Turtle entfernt keine Hindernisse.

![Panelgebäude mit dünnen Wänden und Schichtfenstern](https://raw.githubusercontent.com/wiki/TeutonStudio/copycat-architect/images/panel-building-exterior-35.png)

Das [Panelgebäude](https://github.com/TeutonStudio/copycat-architect/wiki/Panelgebaeude) bleibt als älteres Modulbeispiel dokumentiert. Seine feste Materialliste gilt nur für den unveränderten Entwurf und den dort genannten Spielstand.

[Materialbibliothek und persönliche Browserbibliotheken](https://github.com/TeutonStudio/copycat-architect/wiki/Materialbibliothek) · Faithful-Texturen, Mod-Repositories, gespeicherte Graphen und Knotengruppen.
