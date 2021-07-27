* * Welcome to the VolleyTrain wiki!

## Some stuff=== === == = 

**S**

1. > * 

[API DOKU](https://github.com/leanderpeter/VolleyTrain/wiki/API-DOKU)
***

***

## Core Concept
Das Projekt ist als verteiltes System mit moderner 4-Tier Architektur aufgebaut.
<img src="https://github.com/leanderpeter/VolleyTrain/blob/dev_local/wikiAssets/4-tier-architecture.PNG" width="350">

Der Source-Code ist in 4 Schichten aufgeteilt: 
Presentation Layer (Frontend auf Client-Seite), Service Layer (API), Business Logic Layer (Business-Logik) and Database Layer (Datenbankzugriff/Mapper)

Mithilfe des Moduls mysql-connector-python wird in den Mapper-Dateien unter src/server/db/ auf die Datenbank zugegriffen (Database Layer), je Datenbank-Tabelle gibt es eine Datei bzw. Klasse.
Anschließend werden die Daten gegebenenfalls im Business Logik Layer (volleytrainAdministration.py) verarbeitet und daraufhin im Service Layer (main.py) bereitgestellt (-> API). Die Presentation Layer bzw. das Frontend (unter volleytrain/src/ ) greift auf diese Daten zu und zeigt sie an.

Die Daten werden in Frontend sowie Backend in sogenannten Business-Object-Models gekapselt. Die zugehörigen Klassen sind für das Frontend unter volleytrain/src/api/ und für das Backend unter src/server/bo/ zu finden.

Die Datenbank ist folgendermaßen strukturiert:
<img src="https://github.com/leanderpeter/VolleyTrain/blob/dev_local/wikiAssets/database-structure.PNG" width="700">


