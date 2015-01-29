Die Formeln und Berechnung sind den DSA-Regelwerken entnommen und entsprechend an unsere Datenstruktur angepasst und verfeinert.

### Preisberechnung
**Preis = Basispreis**  
       **+ Basispreis x (Grenzkosten/100) x Warentransportfähigkeitsfaktor**    ... für jede Grenze am kürzesten Weg
 
_Warentransportfähigkeitsfaktoren_  
 normal = 1  
 verderblich = 1,5  
 lagerbar = 0,875  
 empfindlich = 1,5  
 
_Einige typische Grenzkosten (können varieren)_  
Landweg = 40  
Seeweg = 20  


### Sortimentsberechnung
Für jede Ware in den Warenkategorien der Händlerkategorie des Händlers wird eine Gewichtung berechnet:  
**Gewichtung = ( 1**  
**- ( (Grenzkosten) / (800-Warentransportfähigkeitssubtrahend )**  ... für jede Grenze am kürzesten Weg  
**) x defaultOccurence/100** ... aus Händlerkategorie  
**x occurence/100** ... aus Ware (Product) 
 
Mit dieser Gewichtung werden dann solange zufällig Waren ausgewählt, bis der Händler keinen Platz mehr hat. Ein Händler hält maximal n Units. Über die defaultOccurence kann man das Verhältnis der Waren die ein Händler hat vernünftig einstellen, wobei hier der Standardwert 100 ist. Daher ist eigentlich keine absolute oder relative Warenhäufigkeit mehr nötig und die Produktionsmenge von Produkten muss nicht mehr in der Datenbank angegeben werden.
 
_Warentransportfähigkeit Subtrahend_  
normal = 0  
verderblich = 320  
lagerbar = 200  
empfindlich = 0  