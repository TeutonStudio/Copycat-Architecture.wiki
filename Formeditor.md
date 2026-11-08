# Formeditor

[**Formgraph im Browser öffnen**](https://teutonstudio.github.io/copycat-architect/?editor=form) · [Graphstudio-Anleitung und unterstützter Spielstand](https://github.com/TeutonStudio/copycat-architect/wiki/Graphstudio)

[Wiki-Start](https://github.com/TeutonStudio/copycat-architect/wiki/Home) · [Blockdrucker](https://github.com/TeutonStudio/copycat-architect/wiki/Blockdrucker) · [Kartuschen und Materialien](https://github.com/TeutonStudio/copycat-architect/wiki/Kartuschen-und-Materialien)

Im Formeditor setzt du geometrische Copycat-Quellen zu einer eigenen Form zusammen. Jede fertige Form bleibt innerhalb **einer Blockposition** und wird in einem Raster von **16 × 16 × 16** kleinen Würfeln berechnet. Sichtbare Form und Kollision folgen derselben Geometrie. Für mehrere Blockpositionen verwendest du die [Gebäudeplanung](https://github.com/TeutonStudio/copycat-architect/wiki/Gebaeudeplanung).

Der aufgestellte [Blockdrucker](https://github.com/TeutonStudio/copycat-architect/wiki/Blockdrucker) öffnet den Formgraphen. Auch beim Bearbeiten einer Form aus einem Gebäude oder Modul begegnet dir derselbe Editor.

![Grundformen, Rotation und symmetrische Differenz im Formgraphen](https://raw.githubusercontent.com/wiki/TeutonStudio/copycat-architect/images/printer-node-previews.png)

*Jeder Geometrieknoten zeigt sein eigenes Zwischenergebnis. Der Rotationswert zeigt stattdessen Achse und Winkel.*

## Den Graphen bedienen

Über **Rechtsklick → Knoten hinzufügen** öffnest du den Katalog. Eine Quelle heißt im Graphen **Standard-Copycat**. Ziehe eine Verbindung von ihrem rechten Ausgang zum passenden Eingang des nächsten Knotens. Der letzte Geometrieausgang muss mit **Ergebnis-Copycat** verbunden sein. Eine Quelle darf mehrere Zweige versorgen.

Ein Klick wählt einen Knoten; **Umschalt + Klick** ergänzt die Auswahl. Der rechte Randreiter **Inspektor** öffnet die Eigenschaften. Die Auswahl selbst klappt ihn nicht automatisch auf. Bei Mehrfachauswahl kannst du Knoten duplizieren, entfernen, einer Materialgruppe zuweisen und ausrichten. Ein Klick auf eine freie Stelle wählt die gesamte Karte. Dann sind die Kartenaktionen und der rechte Drucken-Reiter erreichbar.

Der Button mit dem Item-Symbol einer Quelle öffnet den Grundformkatalog. Suche nach Namen oder Registry-ID und wähle die passende Form. Die Auswahl verbraucht keine Copycat-Items. **Strg+F** fokussiert die Suche; Pfeiltasten und Eingabe erlauben die Tastaturauswahl. **Esc** schließt den Katalog ohne Änderung.

Im eingebetteten Formeditor zeigen **Graph** und **Bedienfeld** denselben Entwurf: Der Graph bearbeitet Verbindungen räumlich, das Bedienfeld über Auswahllisten. Zahlenwerte öffnen Eingabefelder mit zulässigem Bereich. **Speichern** oder Eingabe übernimmt einen gültigen Wert; Abbruch oder Esc verwirft ihn.

## Die 20 Grundformen

Zur Auswahl stehen 18 native Copycat-Quellen sowie zwei Scheibenanteile:

| Familie | Formen |
|---|---|
| Große Grundformen | Vollblock, Stufe, Treppe, Balken, Byte |
| Paneele und Scheiben | Panel, halbes Panel, Byte-Panel, mittige Scheibe, halbe Scheibe, Halbbyte-Scheibe (¼) |
| Leisten und Schichten | Gerade Leiste (`copycat_slice`), vertikale Leiste (`copycat_vertical_slice`), Eckscheibe, Schicht, feste Leiste (`create:copycat_step`), feste vertikale Leiste (`copycat_vertical_step`) |
| Halb-Schichten | Halbe Schicht, vertikale halbe Schicht, gestapelte halbe Schicht |

Einige Bezeichnungen ähneln sich: Die größenverstellbare **Gerade Leiste** und die feste **Leiste** sind unterschiedliche Quellen. Bei Unsicherheit helfen Item-Vorschau und Registry-ID im Katalog. Die mittige Scheibe ist 2/16 Block dick. Ihre halbe und Viertelvariante verkleinern die Fläche, nicht die Dicke.

Schicht- und bestimmte Leistenformen besitzen acht Größenstufen. Versätze werden in Schritten von 1/16 Block angegeben. Kein Teil darf über die Blockgrenzen hinausragen. Welche räumlichen Drehungen zulässig sind, hängt von der Quelle ab.

## Operationen verstehen

| Knoten | Wirkung |
|---|---|
| Vereinigung | Behält alle belegten Bereiche der Eingänge. Überlappung zählt einmal. |
| Schnitt | Behält nur den Bereich, den alle Eingänge gemeinsam belegen. |
| Differenz A − B | Entfernt die Geometrie von B aus A. Die Reihenfolge zählt. |
| Symmetrische Differenz | Bei zwei Eingängen bleibt der jeweils allein belegte Bereich; ihre Überlappung verschwindet. |
| Copycat rotieren | Dreht den angeschlossenen Geometriezweig. |
| Rotation | Liefert Achse und Winkel an einen Rotationsanschluss. |

Vereinigung, Schnitt und symmetrische Differenz können zwei bis 16 Eingänge besitzen. Bei mehr als zwei Eingängen entspricht die symmetrische Differenz einem XOR: Bereiche mit ungerader Anzahl von Überdeckungen bleiben erhalten. Differenz besitzt genau die Eingänge A und B.

**Rotation** liefert keine Form. Verbinde diesen Wert mit dem Rotationseingang von **Copycat rotieren**. Ohne externen Rotationswert lassen sich Achse und Winkel direkt am Verarbeitungsknoten einstellen. X, Y und Z sind Weltachsen; **Fläche** dreht um die lokale Flächenachse. Es gibt Vierteldrehungen von 0°, 90°, 180° und 270°.

**R** dreht die gesamte Druckausgabe um die vertikale Achse, solange kein Textfeld fokussiert ist. Verwende einen Rotationsknoten, wenn nur ein Zweig gedreht werden soll.

## Beispiel: eine dünne Winkelleiste

1. Füge eine **Gerade Leiste** ein und stelle Größe 1 ein.
2. Leite ihren Ausgang direkt in den ersten Eingang einer **Vereinigung**.
3. Verbinde denselben Quellausgang zusätzlich mit **Copycat rotieren**.
4. Wähle dort die Y-Achse und 90°.
5. Verbinde den gedrehten Ausgang mit dem zweiten Vereinigungseingang.
6. Verbinde die Vereinigung mit **Ergebnis-Copycat**.
7. Prüfe die rechtwinklige Vorschau, benenne die Karte und drucke sie nach der [Druckeranleitung](https://github.com/TeutonStudio/copycat-architect/wiki/Blockdrucker).

Beide Arme stammen aus derselben Quelle. Eine Änderung der Größe verändert deshalb beide zugleich. Für unabhängig einstellbare Arme verwendest du zwei Quellen.

## Materialien, Speichern und Fehler

Über **Gruppen** legst du bis zu acht Materialgruppen an. Quellen erhalten ihre Gruppe im Inspektor. **Gruppiert** weist einer Operation eine gemeinsame Gruppe zu; **Separiert** erhält eingehende Zuordnungen. Vereinigung und symmetrische Differenz erlauben zusätzliche Gruppenzuweisungen je Eingang. Schnitt und Differenz behalten bei separierter Verarbeitung die Materialien von A. Bei überlappenden Gruppen gewinnt die höhere Vordergrundpriorität. Oberflächen und Kosten erklärt [Kartuschen und Materialien](https://github.com/TeutonStudio/copycat-architect/wiki/Kartuschen-und-Materialien).

Klicke ins Leere und öffne den Karteninspektor zum Benennen, **Speichern**, **Laden** oder Erstellen einer **Kopie**. Speichern legt eine neue unveränderliche Formversion an. Vollständig verdeckte oder wirkungslose Teile werden dabei bereinigt. Mehrere Karten behalten ihre eigenen Einstellungen und ihren Undo-Verlauf. **Strg+Z** macht rückgängig, **Strg+Y** wiederholt.

Ein leeres Ergebnis oder eine fehlende Verbindung verhindert den Druck. Gültige Quellen zeigen trotzdem ihre Zwischenergebnisse: Folge ihnen bis zum ersten fehlerhaften Knoten. Weitere Hinweise stehen in der [Fehlerhilfe](https://github.com/TeutonStudio/copycat-architect/wiki/Fehlerhilfe); fertige Dateien und JSON-Austausch unter [Beispiele und Import](https://github.com/TeutonStudio/copycat-architect/wiki/Beispiele-und-Import).
