# Ergebnisse, Gruppeneingänge und Graphreferenzen

Stand: **22. November 2026**, veröffentlicht mit [0.6.5](https://github.com/TeutonStudio/Copycat-Architecture/releases/tag/v0.6.5). [Graph öffnen](https://teutonstudio.github.io/.github/copycat/?editor=graph) · [Bedienung](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio) · [Zahlen und Dächer](https://github.com/TeutonStudio/Copycat-Architecture/wiki/Graphstudio-Zahlen-und-Daecher)

## Direkt am Ergebnis erzeugen

Neue Graphkarten beginnen mit Ausgabetyp **Copycat** und Erzeugungsmodus **Direkt erzeugen**. Der Ergebnisknoten erzeugt unmittelbar den Standard-Copycat. Ein zusätzlicher Erzeugerknoten ist dafür nicht erforderlich.

Direkt auf der Knotenkarte stehen **Ausgabetyp**, **Erzeugungsmodus** und **Erzeugungsart**. Der Ausgabetyp ist der öffentliche Typvertrag des Graphen. Die Erzeugungsart wählt einen passenden Konstruktor oder Operator aus demselben Fachkatalog wie der Knotenwähler. Systemterminals wie Ergebnis und Gruppeneingang werden nicht als Erzeugungsarten angeboten. Bei mehrteiligen Ausgängen wählt **Ergebnisausgang** den gewünschten Bestandteil.

Anschlüsse, Einstellungen und Auswertung entsprechen dem normalen Erzeugerknoten. Eine direkt erzeugte **Dachvorlage** hat deshalb dieselben acht Bauteilanschlüsse und Dachparameter wie ein eigener Dachvorlagenknoten. Ein Operator behält seine Typableitung. Passt sein tatsächliches Ergebnis nicht zum gewählten öffentlichen Typ, zeigt der Knoten eine Diagnose; die Auswahl lässt sich anschließend korrigieren.

![Dachvorlage direkt am Ergebnis mit acht Bauteilanschlüssen](https://raw.githubusercontent.com/wiki/TeutonStudio/Copycat-Architecture/images/graphstudio-065-direktes-ergebnis.png)

## Einen Wert übernehmen

**Wert übernehmen** bietet einen einzelnen typisierten Ergebniseingang. Hier kann das Ergebnis eines beliebigen passenden Zweigs angeschlossen werden. Bestehende Ergebnisknoten öffnen in diesem bisherigen Modus.

Beim Wechsel zwischen beiden Modi bleiben direkte Konfiguration und Übernahmequelle erhalten. Beim Wechsel der Erzeugungsart werden passende Verbindungen übernommen. Entfallende inkompatible Verbindungen werden mit Hinweis getrennt. Die Änderung und diese Trennungen gehören zu einem gemeinsamen Rückgängig-/Wiederholen-Schritt.

## Einen Graphen als Gruppe verwenden

1. Im Knotenwähler **Gruppeneingang** wählen. Neue Einfügungen beginnen mit Typ **Anzahl**, einem Namen wie **Eingang 1** und offenem **Standardwert**.
2. Namen und Datentyp direkt am Knoten bearbeiten. Alle logischen Typen sind möglich, auch Dachvorlagen, Positionen, Segmente und Ganzzahlen.
3. Den Ausgang des Gruppeneingangs mit den benötigten Stellen im Graphen verbinden. Optional eine Quelle an **Standardwert** anschließen.
4. Den gewünschten öffentlichen Ausgabetyp und das Ergebnis festlegen und eine Version speichern.

Sobald mindestens ein Gruppeneingang vorhanden ist, gilt die Karte als Gruppe. Nach Entfernen des letzten Gruppeneingangs ist sie wieder ein normaler Graph. Dokumentidentität und Versionsfolge bleiben erhalten. Eine unverbundene, noch unvollständige Definition darf gespeichert werden.

Die Knotenkennung des Gruppeneingangs identifiziert den öffentlichen Anschluss. Umbenennen und Umsortieren ändern sie nicht. Am Ergebnis zeigt **Gruppeneingänge** die öffentliche Reihenfolge. Die runden Griffe lassen sich ziehen; Pfeiltasten verschieben den fokussierten Eintrag. Änderungen werden ausdrücklich gespeichert und sind rückgängig zu machen.

## Eine genaue Version referenzieren

1. In der Zielkarte **Bibliothek** öffnen und die gespeicherte Definition samt gewünschter Version wählen.
2. **Als Referenz einfügen** übernimmt einen typisierten **Graphreferenz**-Knoten.
3. Für jeden öffentlichen Gruppeneingang erscheint ein eigener benannter Anschluss. Die benötigten Argumente verbinden und den Referenzausgang weiterverwenden.

Ein äußerer Wert ersetzt die Standardquelle des zugehörigen Gruppeneingangs. Ohne äußeren Wert gilt die Standardquelle. Fehlt beides, entsteht erst bei benötigter Auswertung eine verständliche Meldung. Nur die tatsächlich verwendete Quelle wird berechnet. Die Typ- und Zyklusprüfung berücksichtigt dennoch auch überschreibbare Standardquellen.

Zwei Instanzen derselben Definition dürfen verschiedene Argumente erhalten. Ihre Standardwerte und Auswertungscaches bleiben getrennt. Referenzen dürfen weitere Referenzen enthalten; rekursive Definitionen und Graphzyklen werden abgewiesen. Eine Dachvorlagenreferenz liefert einen echten **Dachvorlagenwert** mit Bauteilen und Parametern und kann direkt am Dach angeschlossen werden.

Eine Referenz bleibt an ihre gespeicherte Version gebunden. Spätere Speicherstände verändern sie nicht automatisch. Beim ausdrücklichen Versionswechsel werden Argumentverbindungen anhand der stabilen Eingangskennungen und kompatibler Typen übernommen. Ein neuer Name allein trennt somit keine Leitung.

## Vorhandene Knotengruppen und Export

Neue gespeicherte Auswahlen werden ebenfalls als eigenständige Graphdefinition mit Gruppeneingängen und Ergebnis abgelegt. Dadurch gibt es eine gemeinsame öffentliche Schnittstelle für Karten und Gruppen. Ältere gespeicherte Gruppen bleiben lesbar; ihre benannten Kennungen werden übernommen. Alte Ganzzahl-Verbindungen an nun erforderliche Anzahl-Maße erhalten eine ausdrückliche **Als Anzahl**-Umwandlung.

Die Graphdefinitionen stehen in `graphDefinitions`; eine Definition enthält ihr Graphdokument sowie benötigte Formen und Module. Referenzen speichern ihren Versionsschlüssel und Argumentzuordnungen. Beim Export werden die benötigten Definitionen und ihre Abhängigkeiten mitgeführt. Browser-Materialbelegungen und eine vollständige Bibliothekssicherung sind weiterhin eigene Bestandteile; vor einem Browserwechsel eine Sicherung exportieren.

Die nativen Kennungen lauten `RESULT`, `GROUP_INPUT` und `GRAPH_REFERENCE`. Diese Funktionen verwenden **Gebäudegraphschema 14** im gemeinsamen Graphkartenformat. Formgraphschema 9 bleibt lesbar; ältere Formgraphen werden beim Bearbeiten in Karten überführt. Für den Import im Spiel ist ein Leser mit passendem Fachkern erforderlich.

## Reproduzierbares Beispiel

[Parameter und zwei Referenzinstanzen herunterladen](https://raw.githubusercontent.com/wiki/TeutonStudio/Copycat-Architecture/examples/graphstudio-065-parameter.json). Die eingebettete Definition hat einen Anzahl-Eingang mit Standardquelle **3**. Zwei Referenzinstanzen überschreiben ihn mit **5** beziehungsweise **9**. Das direkt erzeugte Additionsergebnis liefert **Anzahl: 14**. Werden die beiden äußeren Argumentleitungen entfernt, verwenden beide Instanzen unabhängig den Standardwert und die Summe ist **6**.

## Lokale Darstellungskorrekturen vom 22. November

Die separat gebaute Alpha begrenzt das Feld **Eingangsname** auf die Knotenbreite. Vergleichsmenüs zeigen die ausgeschriebenen Namen links und jeweils ein Symbol rechts. Diese Nachbesserungen sind lokal im Browser geprüft; sie gehören noch nicht zu den unveränderten Downloadartefakten von 0.6.5 oder zum oben genannten öffentlichen Adapterstand. Es ist kein neues Dateischema erforderlich.

![Eingangsname innerhalb der Vorschaukarte in der lokalen Alpha](https://raw.githubusercontent.com/wiki/TeutonStudio/Copycat-Architecture/images/graphstudio-065-eingangsname-alpha.png)

![Vergleichsnamen links, ein Symbol rechts in der lokalen Alpha](https://raw.githubusercontent.com/wiki/TeutonStudio/Copycat-Architecture/images/graphstudio-065-vergleichsnamen-alpha.png)
