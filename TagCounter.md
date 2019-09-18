# Tag Counter

Tag Counter werden verwendet, um zu zählen, wie oft zwei Tags gemeinsam verwendet wurden. Daraus können dann anschließend die Vorschläge ermittelt werden.    
     
 ## Model
 Ein Tag Counter besteht immer aus den zwei Tags und der Anzahl der gemeinsamen Verwendungen (Count).
<p align="center">
    <img src="images/tag_counter.PNG" width="250" height="250">
</p>

## Tag Counter Updater

Im Tag Counter Updater werden die Tag Counter immer wieder neu berechnet. Dazu werden zuerst alle Tag Collection geladen und anschließend wird der Counter für jede Tag Kombination in jeder Tag Collection aktualisiert. 


```
for (TagCollection col : collection){
  for (int i = 0; i < col.tags.size() - 1; i++){
    for(int k = i + 1; k < col.tags.size(); k++){
          var tag1 = tags.get(i);
          var tag2 = tags.get(k);

          ...
    }
  }
}
```

## Scheduling

Das Aktualisieren der Tag Counter wird nicht nach jedem Bearbeiten von Projekten oder hinzufügen von Tags neu ausgeführt, sondern läuft in einem fest definierten Zeitintervall automatisch ab.   
Wir haben uns für diese Methode entschieden, da beim hinzufügen von Tags jeder Tag einzeln eingetragen wird und wenn mehrere neue Tags hinzukommen, würde diese Berechnung oft ausgeführt werden müssen. 

Die Zeiten für die Aktualisierung der Tag Counter kann nicht application.yml eingestellt werden.   
Zuerst kann eine Verzögerung angegeben werden, die nach dem Start des Services gewartet werden soll und anschließend die Zeit in Minuten, für die regelmäßige Aktualisierung.

```
tagCounter:
  delay:
    initial:
       seconds: 10
  minutes: 120
```
