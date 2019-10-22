# Berechtigungen

Die Authentifizierung findet über einen Keycloack Server statt, und es wird ein Bearer Token für Anfragen von Rollen erwartet.

Ressource: **Tag**  
Pfad: /tags/  
**Erlaubte Berechtigungen ** 

| Rolle     | Aktion                                       |
| --------- | -------------------------------------------- |
| Alle      | Get, Head, Options                           |
| professor | Post, Put, Delete, Patch, Get, Head, Options |



Ressource: **TagCollection**  
Pfad: /tagCollections/  
**Erlaubte Berechtigungen ** 

| Rolle     | Aktion                          |
| --------- | ------------------------------- |
| Alle      | Get, Head, Options              |
| professor | Put,  Patch, Get, Head, Options |



Ressource: **TagRecommendation**  
Pfad: /tagRecommendations/  
**Erlaubte Berechtigungen **  

| Rolle | Aktion |
| ----- | ------ |
| Alle  | Get    |

