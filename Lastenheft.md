# 1. Beschreibung des Soll-Konzepts
* Java-Webanwendung.
* Verteiltes System (die Anwendung soll auf mehrere Server verteilt werden können).
* Die Webapplikation ist ein Web-Shop.
* Webdesign ist nicht notwendig.
* Produkte werden in den Warenkorb gelegt.
* Ein Bezahlvorgang ist nicht notwendig.

# 2. Beschreibung von Schnittstellen
* Webseite - Schnittstelle für die Benutzer.

# 3. Funktionale Anforderungen
* Horizontale Skalierung (wenn zusätzliche Rechner in das System aufgenommen werden, soll die Leistung steigen).
* Applikation soll auf m Servern laufen.
* Die Benutzer sollen voneinander durch Sessions unterschieden werden.
* Die aktuellen Benutzersessions sollen auf allen Servern verfügbar sein.
* Der Benutzer, der sich am nächsten an einer Infrastruktur befindet, wird ihr zugeteilt.
* Warenkorbzustand muss persistiert werden.

# 4. Nichtfunktionale Anforderungen
## 4.1. Zuverlässigkeit
* Der Server soll nicht überlastet werden, wenn mehrere Benutzer das System verwenden.
* Der Server muss immer verfügbar sein - auch während Wartungszeiten/Upgrades.

# 5. Lieferumfang
* Abgabe des Codes vom Projekt. Eine 5-minütige Live-Demo muss in der letzten Vorlesung präsentiert werden.

# 6. Abnahmekriterien
* Live-Demo darf maximal 5 Minuten dauern.

# 7. Fragen
* Was ist mit "Systemen" gemeint? (Mindestausstattung von n-m Servern)