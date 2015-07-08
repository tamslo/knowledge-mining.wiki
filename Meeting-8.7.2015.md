## Posterpräsentation 22.07.2015

* 5 Minutes + 5 Minutes Fragen
* Ausblick in den nächsten zwei Wochen
* Anzahl generierter Vorschläge abschätzen

## Ausarbeitung

* 31. August Abgabe
* Können auch noch was nach dem Poster machen

## Evaluation

- Self Link entfernen
- Bei nicht vorhandenem Property einfach ergänzen
- Statistik was ist functional
- Drei UTC Vorschläge sind auch ok :)
- Alles ist ein Phylum, ob Subphylum oder Phylum ... also alles vorschlagen

## TODO

- Vorschläge verbessern (Marcus und Tamara)
   - Lists und Lists of Lists rausfiltern [Marcus]
   - owl:FunctionalProperty in neue Tabelle (entweder unsere Werte sind falsch oder die in DBPedia) [Tamara]
      - zusätzlich Statistik über Properties → AVG, MAX, MAX bei 95% (Ausreißer)
   - Redirects im Preprocessing kicken (mit Redirect Dump rausfinden) [Marcus]
- Performanceaspekte beleuchten (Peter und Aaron)
   - devide and conquer (Speicher reicht für MySQL DB nicht)
   - CHAR(32) zu BINARY(16)
      - zu wenig Speicher
         - Join mit MyIsam (oder so) anstatt InnoDB
            - Insert besser, Indexerstellung wesentlich schlechter
         - Aufteilung in Chunks läuft auch über
      - Speicherproblem mit MySQL lösbar?
      - Indexproblem bei MyIsam lösbar?
   - zusätzliche Indizes?