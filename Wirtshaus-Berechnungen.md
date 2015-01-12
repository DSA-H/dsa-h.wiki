### Auslastung 
Soll ein Zufallswert sein (Anzahl der belegten Betten). Gaußverteilt.

Zusätzlich zu der Anzahl der Betten und der Auslastung soll die Qualität des Wirtshaus angegeben werden könne (selbe Enum wie bei Waren reicht).

### Preis 
Wird in Abhängigkeit von Auslastung, Ortsgröße, Qualität sowie einem Zufallsfaktor nach einer Formel berechnet:

_außergewöhnlich:_ Basispreis x {1 + ( 12,5 x Größe + W20 - W20 + [0,2 + Auslastung] + 2 x [0,1 + Auslastung] + 20 x [Auslastung] ) / 100 }

_hochwertig:_ Basispreis x {1 + ( 5 x Größe+W20 - W20 + [0,1 + Auslastung] + 20 x [Auslastung] ) / 100 }

_Normal:_ Basispreis x {1 + ( W20 -W20 + 20[Auslastung] ) / 100 }

_schlecht:_ Basispreis x {1 + (-1,25 x Größe + W20 - W20 + 10 x [Auslastung] ) / 100 }

_mies:_ Basispreis x {1 + (-5 x Größe + W20 - W20 + 5 x [Auslastung] ) / 100 }

_[]   ... abrundende Gaußklammern_  
_W20 ... random(1-20)_

**Basispreise:**  
_außergöhnlich = 1D_  
_hochwertig = 5S_  
_Normal= 1S_  
_schlecht = 5H_  
_mies = 1 H_  
 

* Optional: Damit das Wirtshausfenster nicht so leer wirkt wäre es sinnvoll zu jedem Wirtshaus einen Händler (Wirt) mit zu erstellen. Die Angebote dieses Händlers wären dann direkt im Wirtshausfenster sichtbar (quasi die Tageskarte).
* Erweiterbarkeit: Ein Wirtshaus könnte in einer späteren Version (nach Projektende) unterschiedliche Räume, unterschiedlicher Größe und Qualität anbieten. Die Raumaufteilung könnte in Abhängigkeit der größe des Wirtshauses automatisch generiert werden.