# Tag Recommendations
Durch Tag Recommendations soll es ermöglicht werden, zu einer Liste von Tags eine weitere Liste von vorgeschlagenen Tags zu erhalten. Diese Liste an vorgeschlagenen Tags enthält Tags, welche der Nutzer höchwahrscheinlich zusätzlich zu den bisherigen Tags verknüpfen möchte. Berechnet wird diese Liste anhand der 
[Tag Counter](https://github.com/Archi-Lab/prox-tag-service/wiki/Tag-Counter), welche angeben, wie oft Tags miteinander genutzt wurden.
     
## Recommendation Calculator 
Die Berechnung der vorgeschlagenen Tags findet in der Klasse "TagRecommendationCalculator" statt und durchläuft dabei folgende Schritte:

1. In der Datenbank werden anhand von angegebenen Ids jene Tags gesucht, auf dessen Basis die Vorschläge berechnet werden sollen.
2. Für jeden Tag aus der Parameterliste wird nun geschaut, mit welchen anderen Tags dieser zusammen häufig genutzt wird. Dies geschieht anhand der Tag Counter.
3. Nachdem nun für jeden Tag aus der Parameterliste bekannt ist, welche Tags in Verbindung häufig vorkommen, werden die verschiedenen Listen der meistgenutzten Tags zu einer Einzigen verknüpft. Diese Liste enthält nun Tags mit je einer Wertung, wie häufig dieser in Verbindung mit allen anderen Tags aus der Parameterliste genutzt wurde.
4. Schlussendlich wird die Liste an vorgeschlagenen Tags absteigend nach der Häufigkeit in Verbindung mit anderen Tags sortiert und ab einer bestimmten Anzahl abgeschnitten. So kann beispielsweise für bestimmte fünf Tags geschaut werden, welche weiteren zehn Tags für den Nutzer am ehesten in Frage kommen.

## REST-API
Die Tag Vorschläge können über einen API Aufruf auf die URL "/tagRecommendations?tags=id1,id2" bezogen werden. Dabei werden in der URL eine Reihe von Tag-Ids übergeben, welche den Tags gehören, auf dessen Basis eine Liste von vorgeschlagenen Tags generiert werden soll. Bei der API-Schnittstelle handelt es sich hierbei um einen Level 3 REST Controller, welche den vorgeschlagenen Tags als Ressource Links anfügt. 

