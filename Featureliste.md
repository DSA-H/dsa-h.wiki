### Zusammenfassung zu Features

* Karteninteraktion
     - Kartenupload
     - kürzeste Route berechnen
     - Fahrende Händler antreffen
* Orte verwalten
* Warenpreis berechnen
* Händlersortiment berechnen
     - Kauf/Verkaufabwicklung
     - Kauf/Verkauf
     - Preis verhandeln
* Spielerrabatte
* Reisedauer
* Händler
     - Händler erstellen
     - Händlerkategorie
     - Wirtshäuser
* Zeit vorwärts stellen
     - Sortimente ändern
     - Fahrende Händler bewegen
     - Wirthaus Auslastung ändern
* Waren
     - Waren erstellen
     - Warenkategorien erstellen / zuteilen
* Händler eines Ortes drucken
* Währungs- und Einheitenumrechner
* Daten Import/Export 
* Wettergenerator

### Featureliste

1.1 1.2 Ort

Ein neuer Ort kann angelegt werden. Der Ort befindet sich in einem bestimmten Gebiet, hat eine Größe und einen Namen. Orte sollen auch wieder gelöscht werden können, wobei alle ihre Händler mit gelöscht werden. Ein Ort wird angelegt, indem auf die Weltkarte eine Position angeklickt wird. Es erscheint ein Vorschlag an Reiseverbindungen zu Orten in der Nähe (z.B. 50 km) samt einer vorgeschlagenen Entfernung (Luftlinie). Diese Reiseverbindungen können manuell hinzugefügt und entfernt werden, je nachdem, ob es einen direkten Weg laut Karte gibt. Das resultierende Netz an Verbindungen kann in einem weiteren Feature dazu benutzt werden, um eine kürzteste Reisezeit zwischen zwei Orten zu berechnen.

1.3 1.4	Ort

Zu einem Ort kann eine eigene Karte (Bild) geladen werden, auf welchem die Händler und Wirtshäuserposittionen eingetragen werden können.

2.1 2.2 Karte

Die Karte ist ein Bild, welches neu (extern modifiziert) hochgeladen werden kann. Hier zählt auch die grafische Aufbereitung der Karte dazu. Auf der Karte angezeigt werden die Orte als Punkte in Farben gruppiert nach ihren Gebieten und die Reiseverbindungen als Linien.

2.3 Karte

Der Spielerleiter kann mittels Klick auf die Orte zur Ortsansicht wechseln.

2.4 Karte

Der Spielleiter kann sich die kürzeste Route zwischen zwei Zielen aufgrund des (Reise)Verbindungsnetzes vorgeschlagen lassen. Er kann optional fixe Zwischenziele auswählen, aufgrund deren sich die Route automatisch ändert. Er bekommt auch die vorraussichtliche Reisedauer angezeigt.

2.5 Karte

Der Spielleiter kann sich die Fahrenden Händler zu einer Reiseverbindung anzeigen lassen. Dabei handelt es sich um die Fahrenden Händler der beiden angrenzenden Orte. Er kann in die Detailansicht der Händler wechseln.

3 Gebiet

Jeder Ort befindet sich in einem Gebiet. Der Spielleiter kann neue Gebiete und neue Grenzen anlegen, sowie vorhandene bearbeiten oder löschen. Die Grenzen haben Kosten die bei der Preis und Sortimentskalkulation den Aufwand des überschreitens eines Gebietes darstellen. Wenn sich die Kosten einer Grenze ändern, sollen die Preise aller Händler aktualisiert werden. Die Gebiete haben eine bevorzugte Währung, die zusätzlich zur Default Währung angezeigt wird.

4.1 Händler

Zu einem Ort wird einer oder mehrere neuer Händler angelegt. Ein Händler hat eine Kategorie (z.B. Schmied, Obsthändler, Pferdehändler, Gastwirt, ...) , einige Attribute (groß, mittel, klein, schäbig, exklusiv, fahrender Händler, Dealer, ...) und einen Namen. Das Sortiment und die Preise des Händlers werden automatisch generiert. Händler können gelöscht werden.

4.2 Händler

Einem Händler kann manuell eine bestimmte Ware hinzugefügt werden, oder ein Preis geändert werden.

4.3 Händler

Ein existierender Händler kann einem neuen Ort zugewiesen werden (umziehen). Dabei wird sein Sortiment nicht neu berechnet (er nimmt es mit), die Preise jedoch schon.

4.4 Händler

Es sollen Kategorien von Händlern angelegt, bearbeitet und gelöscht werden können. Die Kategorien dienen als Schablone um das Sortiment eines Händlers einzuschränken. Jeder Händlerkategorie können eine oder mehrere Warenkategorien hinzugefügt werden. Zu den Warenkategorien kann relativ angeben werden, wie wahrscheinlich der Händler diese hat (z.B. hat ein Schwerthändler vielleicht selten auch mal eine Axt im Angebot).

4.5 Händler

Für das Sortiment eines Händlers wird für jede mögliche Ware eine Wahrscheinlichkeit errechnet. Die Waren werden mit dieser Wahrscheinlichkeit gewichteter und eine bestimme Anzahl (je nach Größe des Händlers) zufällig ausgewählter. Die Wahrscheinlichkeit ist abhängig von der Entfernung (also Anzahl und Kosten der Grenzen) zum Produktionsort, den Händlereigenschaften und seiner Händlerkategorie sowie den relativen Produktionsmengen. Ein Händler kann mehrere Stück einer Ware haben.

4.6 Händler

Der Preis einer Ware bei einem konkreten Händler errechnet sich aus dem Basispreis, der Entfernung vom nächsten Produktionsort (also der zu überschreitenden Grenzen -> "Kürzester-Weg/Kosten"-Algorithmus), der Qualität, evtl. einem Stammkundenrabatt und einem Zufallsfaktor (siehe DSA Regelwerk). 

4.7 Händler

Der Spielleiter zu jedem Händler den Preis einer beliebigen Ware (auch wenn sie nicht im Sortiment ist) berechnen lassen. Das ist nützlich wenn ein Spieler eine Ware verkaufen will, und der Spielleiter einen groben Richtpreis feststellen will. Auf Basis dieses Wertes kann der Spielleiter dann mit dem Spieler verhandeln (natürlich wird der Händler die Ware vermutlich nur billiger kaufen, als er sie verkaufen würde).

5.1 5.3 Kauf/Verkauf

Wird eine Ware gekauft oder verkauft, kann der Spielleiter dies beim Händler angeben. Der Spielleiter hat die Möglichkeit einen eigenen Preis anzugeben. Der Händler verliert/bekommt diese Ware in sein Sortiment. Der Spielleiter sieht was/wie oft der Spieler bei dem Händler bereits gekauft hat und kann dementsprechend Rabatte vergeben. Das Händlertool schlägt automatisch einen Rabatt vor.

5.2 Kauf/Verkauf

Jeder erstellte Händler hat einen automatisch abhängig von seinen Eigenschaften generierten Überreden-Wert, der auch vom Spielleiter verändert werden kann. Das Tool bietet die Möglichkeit der Würfelwurf auf diesen Wert automatisch mit einer angegebenen Erschwernis durchzuführen.

6.1 Spieler

Es können Spieler angelegt und gelöscht werden (Name genügt) und bei jedem Kauf wird der entsprechende Spieler dazu gespeichert.

6.2 Spieler

Zu jedem Spieler können alle getätigten Käufe / Verkäufe mit dem jeweiligen Händler und Preisen angezeigt werden.

7 Wirtshaus

Wirtshäuser bieten Lebensmittel und sind Unterkünfte. Sie können unterschiedliche Zimmer haben (1-Bett, 2-Bett, Großraum, Fenster, etc) die abhängig von der Klasse (schäbig, luxuriös, etc) des Wirtshauses sind. Die Auslastung wird automatisch generiert. Geht man an einem Tag mehrmals zu dem Wirtshaus und fragt nach einer Unterkunft, so ist die Antwort stets die gleiche. Der Preis ist abhängig Auslastung, Qualität und Zimmergröße.

8 Zeit vorwärts stellen

Das Sortiment der Händler verändert sich mit der Zeit leicht. Der Spielleiter kann angeben wie viel Zeit vergangen ist, und alle Händler passen ihr Sortiment automatisch entsprechend an.
Fahrende Händler ziehen mit einer gewissen Wahrscheinlichkeit um (je nach Händlerattributen durchschnittliche Verweilzeit in Städten, reist nur in große Städte, nur bestimmte Gebiete, ...) und sind dann in einer anderen Stadt anzutreffen. Die Auslastung von Wirtshäusern ändert sich von Tag zu Tag (Zufallswurf) und damit auch der Preis (leicht).

9.1 Waren

Waren können vom Spielleiter angelegt, bearbeitet und gelöscht werden. Eine Ware hat ein Gewicht, einen Basispreis und Attribute (z.B. illegal, sperrig, zerbrechlich). Außerdem werden die Produktionsgebiete einer Ware angegeben. Die Entfernung vom nächsten Produktionsgebiet zum Verkaufsgebiet fließt in Verfügbarkeit und Preis ein. Jede Ware wird in mindestens einem Gebiet erzeugt. Ändert sich der Basispreis einer Ware müssen alle Händler den Preis für diese Ware neu berechnen. Waren haben eine relative Produktionshäufigkeit.

9.2 Waren

Um die Waren einfacher zu Händlerkategorien zuordnen zu können werden sie in Warenkategorien gruppiert. Jede Ware kann dabei in mehreren Kategorien sein. Warenkategorien können nicht nur Waren sondern weitere Warenkategorien enthalten: z.B. „Waffen“ enthält „Zweihandwaffen“, „Äxte“ und „Bögen“.Der Spielleiter kann Kategorien anlegen, bearbeiten oder löschen. Beispielsweise gibt es auch "Prunkschwerter", welche eher Schmuck sind (bestehen aus Gold und Edelsteinen) aber auch Waffe.

9.3 Waren

Waren können gesucht bzw. gefiltert werden.

10 Drucken

Der Spielleiter soll alle Händler inkl. Sortiment und Preise eines Ortes ausdrucken können. Damit ist das Tool auch für Spielleiter, die während des Spiels keinen PC benutzten, verwendbar. Dazu kann der Spielleiter die Händler eines Ortes als PDF exportieren.

11 Umrechner für Währungen, Gewichts und Maßeinheiten

Der Spielleiter hat die Möglichkeit Währungen und Einheiten mit einem Tool umzurechnen. Es gibt verschiedene Währungen in den unterschiedlichen Gebieten. Die Kurse dafür können vom Spielleiter verändert werden und neue Währungen angelegt werden. Es gibt viele mittelalterliche und erfundene Maßeinheiten. Beispiele: 1 Spann --> 20cm; 1 Drasch --> 6,7 m; usw. (siehe auch: Tool namens "dsa metrik").Die Maßeinheiten sind fix. 
Händler Preise und Warenbasispreise werden grundsätzlich in der Default-Währung (Dukaten, Silber, Kreuzer, Heller) berechnet. Der Spielleiter kann die Preise im Nachhinein in eine beliebige Währung umrechnen lassen. Die im Gebiet bevorzugte Währung wird zusätzlich angezeigt.

12 Wettergenerator

Gibt je nach Gebiet das aktuelle Wetter an einem Ort aus (Regen, Schnee, Hagel, Sturm, ...). Jedes Gebiet hat dazu einige optionale Basisinformationen (wie Regenwahrscheinlichkeit, ...). Das Wetter wird dann aufgrund dieser Wahrscheinlichkeiten automatisch ausgewürfelt. Der Zeitpunkt der letzten Wetterberechnung wird berechnet und angezeigt, das Wetter ändert sich innerhalb eines Tages nicht.

13 Datenpackage importieren/exportieren

Das Tool wird mit einer Basis an Waren, Gebieten, Grenzen, Warenkategorien und Händlerkategorien ausgeliefert. Da es in DSA wirklich. viele Waren gibt, die in vielen unterschiedlichen und teilweise widersprüchlichen Quellen zu finden sind, ist eine umfassendere Datenbasis eine große Herausforderung. Dazu kann der Spielleiter alle Daten exportieren und importieren. So kann sich die Community ihre eigene Datenbasen zusammenstellen.