### Gewicht
Viele Waren die nicht nach Gewicht verkauft werden (also als UnitType nicht Gewicht haben) haben laut DSA-Regelwerk trotzdem ein Gewicht (um z.B. festzustellen wie schwer der Rucksack eines Spielers ist). Dazu stellen wir ein nullable Double Feld in Product zur Verfügung in welchem das Gewicht notiert werden kann. Das Gewicht ist vorläufig nur eine Notiz und wird vom Programm nicht weiter verarbeitet.


### Unit
Jedes Produkt bekommt hat (laut Datenmodell) genau eine Unit und einen UnitType in der auch die Offers angegeben werden. Die Menge wird jedoch als Double angegeben. Wenn der Spieler einen Kauf/Verkauf durchführt kann er die Unit auf eine andere des gleichen UnitTypes ändern. Im Deal kann die tatsächliche VerkaufsUnit gespeichert werden, im Offer wird entsprechend viel abgezogen / hinzugefügt (eventuell keine ganze Zahl).  