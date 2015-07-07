## Poster
* mit HPI Logo und unseren Namen (und vllt Seminartitel und sowas)

## Paper
* ca. 20 Seiten (höchstens), nähere Informationen kommen noch
* im Ausblick z.B. so Sachen wie Mapping von Properties verbessern
* was kann die Community mit unserem Zeug anfangen? (Datenset)

## Evaluierung
* gml Statement drin lassen (verweisen auf GIS)
* aufpassen: DBPedia Type != rdf:type (z.B. bei der komischen Burg in Polen)
* Taxonomien:
  * mehrere Taxonomien ... (also kein Baum)
  * Verbindungen mit sko:broader Predicate
* UTC Offset verschiedene Formate
* Tradeoff: viele richtige neue Werte vs. ein paar falsche

# Fehler finden
* Lists und Lists of Lists rausfiltern
* owl:FunctionalProperty in neue Tabelle (entweder unsere Werte sind falsch oder die in DBPedia)
* Redirects im Preprocessing kicken (mit Redirect Dump rausfinden)

## Todo für die restliche Zeit
* Fehler lösen
* Performance (vllt manche Sachen doch wieder mit Cursorn, nachdem andere Sachen vorberechnet wurden?)