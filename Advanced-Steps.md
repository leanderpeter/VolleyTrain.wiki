# Dashboard #
 

# Player #


# Team # 


# Training # 

## Trainingspläne ## 
Im Menüpunkt "Trainingspläne" werden alle geplanten und bereits vergangenen Trainings angezeigt, die als sichtbar in der Datenbank gekennzeichnet sind angezeigt. D.h. diese sind nicht archiviert und sind dementsprechend für den User bzw. den Trainer von Bedeutung.
Die Methode _getCurrentDateTime()_ holt sich die aktuelle Uhrzeit und Datum bei Aktualisierung der Seite und vergleicht diese in der Render-Methode mit der Uhrzeit und dem Datum des jeweiligen Trainings aus der Datenbank mithilfe der Funktion _getDatetime()_.
Die Komponenten hierfür sind **TrainingSchedule.js** sowie **TrainingScheduleEntry.js**.

## Trainingsplanung ##
Im Menüpunkt "Trainingsplanung" hat der User die Möglichkeit zwischen zwei Optionen zu wählen. Zum einen kann dieser einen bestehenden Trainingsplan bearbeiten und zum anderen einen neuen erstellen. Bei Letzterem muss der User zunächst das zugehörige Team im Dopdown-Menü auswählen und kann dann fortfahren durch Anklicken von "Trainingsablauf". Hier lässt sich dann ein Trainingsziel hinzufügen und anschließend auf Klicken des Buttons "Weitere Übung hinzufügen" entweder eine Übung aus der Bibliothek hinzufügen (noch nicht implementiert) oder eine neue Übung anlegen (siehe Exercise).
Die Komponente für das Auswählen des Teams ist **TrainingTeammanagement.js** und die Komponente, in der der Trainingsablauf dargestellt wird ist **TrainingPlaningPage**.


# Exercise #