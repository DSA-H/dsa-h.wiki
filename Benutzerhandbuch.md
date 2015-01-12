### Benutzerhandbuch

Die Anwendung soll den Spielleiter im Pen & Paper Spiel DSA dabei unterstützen, Händler und ihr Sortiment zu erstellen, zu verwalten und zu speichern. Zusätzlich soll sie Interaktionen mit den Händlern vereinfachen. In DSA übernimmt jeder Spieler die Rolle eines Charakters. Der Spielleiter stellt die komplette Welt dar, er beschreibt die Welt und spielt Nicht-Spieler-Charaktere (NPC) wie z.B. Händler. Die Verfügbarkeit und der Preis bestimmter Waren werden dabei üblicherweise nach komplizierten Regeln ausgewürfelt.

Bisher können die Spielregeln ausgenutzt werden, da die Verfügbarkeit von Waren und Händlern vom Spielleiter nicht persistiert werden, in dem Städte wiederholt neu betreten werden und dadurch jedes Mal neu ausgewürfelte Händler vor Ort sind bis schließlich der gewünschte erscheint. Das selbe Prinzip gilt auch für die Verfügbarkeit von Waren und deren Preise. Außerdem sind die Berechnungen der Wahrscheinlichkeiten für die Verfügbarkeiten aufwendig und zeitraubend, weshalb sie in der Praxis selten exakt durchgeführt werden.
 
Unser Tool gliedert sich in zwei Schritte
* Das Anlegen von Daten
* Spielphase

### Das Anlegen von Daten
Alle Daten werden im Menüpunkt DATEN VERWALTEN angelegt. Dies gilt jedoch nicht für Orte bzw. Händler. Dies erfolgt direkt im Hauptfenster über ORT PLATZIEREN bzw. HÄNDLER / WIRTSHAUS PLATZIEREN im jeweiligen Ort.

Unter DATEI/Händler drucken können ALLE Händler ausgedruckt werden um während des Spieles übersichtlicher auf diese zuzugreifen. Es wird ein PDF erzeugt, welches beliebig weiterverarbeitet werden kann.

Bestehende Spiel- und Weltdaten lassen sich über IMPORT / EXPORT samt der verwendeten Karten im-bzw. exportieren.

Mit den KARTENOPTIONEN kann man die Farbe und Größe der Symbole bestimmen und so sicherstellen, dass die Bezeichnungen lesbar sind.

### Spielphase
Zunächst sind unter SPIEL/SPIELER die am aktuellen Spiel beteiligten Spieler einzutragen.  
Das Umrechnen von Währungen wie auch das Berechnen von Preisen ist im Menü SPIEL aufzufinden.  
Der Menüpunkt Zeit vorwärts stellen füllt das Sortiment der Händler wieder auf bzw. sorgt dafür, dass Fahrende Händler weiterziehen.  
Jeder Ort weist eine Ortsansicht auf in der die Wirtshäuser bzw. Händler im Ort angezeigt werden.  

### Installation
* Aktuellste Version aus dem GIT auschecken und mit: mvm -install installieren
* ZIP herunterladen & entpacken