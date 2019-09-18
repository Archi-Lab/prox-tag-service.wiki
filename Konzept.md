# Konzept

Der Tag Microservice basiert darauf, dass beliebig viele Tags angelegt werden können, die anschließend TagCollections zugewiesen werden können. Um den Microservice möglichst universell zu halten, gibt es keine Projekte oder Profile,sondern diese werden als Sammlung von Tags zu einem bestimmten ID betrachtet (TagCollection). Für jedes Projekt wird z.B. eine neue Collection angelegt mit der ID des Projektes.    
Zusätzlich zur Verwaltung der Zuordnung von Tags zu Projekten, Profilen, etc. ist es die Aufgabe dieses Services Vorschläge für ähnliche Tags anzubieten.

## 1. Model
<p align="center">
    <img src="images/tag_konzept_model.PNG" Height=250>
</p>

### 1.1 Tag
- Ein Tag ist ein eindeutiger String, der mit einer ID versehen wird.

#### 1.1.1 TagName
- Name des Tags zur Validierung (40 Zeichen).

### 1.2 TagCollection

- Liste von Tags die einer Entity (Projekt, Profil, ...) zugeordnet werden

### 1.3 TagCounter
- Anzahl der Collections, in der zwei Tags gemeinsam verwendet wurden.
- Grundlage für die Vorschläge.
- Je öfter gemeinsam verwendet, deso eher wird der Tag vorgeschlagen.

## 2. Datenbank
<p align="center">
    <img src="images/tag_konzept.PNG" Height=250>
</p>


## 3. Recommendations

### 3.1 Tag Counter

### 3.2 Recommendation Controller

