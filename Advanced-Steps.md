### Dashboard ###
 

### Player ### 


### Team ### 


### Training ### 

## Trainingspläne ## 
Im Menüpunkt "Trainingspläne" werden alle geplanten und bereits vergangenen Trainings angezeigt, die als sichtbar in der Datenbank gekennzeichnet sind angezeigt. D.h. diese sind nicht archiviert und sind dementsprechend für den User bzw. den Trainer von Bedeutung.
Die Methode _getCurrentDateTime()_ holt sich die aktuelle Uhrzeit und Datum bei Aktualisierung der Seite und vergleicht diese in der Render-Methode mit der Uhrzeit und dem Datum des jeweiligen Trainings aus der Datenbank mithilfe der Funktion _getDatetime()_.
Die Komponenten hierfür sind **TrainingSchedule.js** sowie **TrainingScheduleEntry.js**.

## Trainingsplanung ##


### Exercise ### 