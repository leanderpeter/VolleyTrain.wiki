# Dashboard #
 

# Player #

## Use Case Player ##

<img src="https://github.com/leanderpeter/VolleyTrain/blob/dev_local/wikiAssets/Abbildung%201%20(Use%20Case).png" width="450">

_(Abbildung 1: Ausschnitt aus Übungserstellung)_

<img src="https://github.com/leanderpeter/VolleyTrain/blob/dev_local/wikiAssets/Abbildung%202%20(Use%20Case).PNG" width="450">

## PlayerBusinessObject ##

<img src="https://github.com/leanderpeter/VolleyTrain/blob/dev_local/wikiAssets/Abbildung%203%20(BO).png" width="450">

_(Abbildung 2: Spieler BO Aufbau)_

Die Abbildung 2 führt einen Ausschnitt der BusinessObject Klassen auf. Es ist zu sehen das die Klasse NamedBuinessObject von der Super-Klasse BusinessObject erbt und die Klasse Player wiederrum von der Klasse NamedBuinessObject. Die Klassen NamedBuinessObject und Player erben sowohl alle Attribute der BusinessObject Klasse als auch die Methoden.

## PlayerMapper ##

<img src="https://github.com/leanderpeter/VolleyTrain/blob/dev_local/wikiAssets/Abbildung%204%20(Mapper).png" width="450">

_(Abbildung 3: Spieler Mapper Aufbau)_

Die Abbildung 3 führt einen Ausschnitt der Mapper Klassen auf. Des Weiteren erkennt man das die Mapper Klasse eine Abstrakte Klasse ist. Die Methoden, die in der Mapper Klasse vorhanden sind, werden von den Klasse Player geerbt.

## Benutzerhandbuch (Player) ##

Der Benutzer kann unter der Kategorie „Teams“ in der Navigationsleiste, sich die Spieler für besagte Teams, anzeigen lassen. Diese bestehen aus Name, Vorname, Trikot-Nummer und der zugewiesenen Rolle auf dem Spielfeld. 

Mit dem „+“ Zeichen kann der Benutzer neue Spieler anlegen. Hierbei muss er Vorname, Nachname, Rolle und die Trikot-Nummer des zu erstellenden Spielers angeben. Der Spieler wird dann automatisch dem Team zugewiesen, in dem sich der Nutzer gerade befindet und bekommt die entsprechende Team-ID in der Datenbank automatisch zugewiesen. 

Die Komponenten dafür befinden sich unter ViewTraining.js und CreatePlayer.js.

<img src="https://github.com/leanderpeter/VolleyTrain/blob/dev_local/wikiAssets/Abbildung%205%20(Handbuch).png" width="800">

## Ziele (Player) ##

•	Zurzeit muss man die Rollen des Spielers noch mit einem dynamischen Layout erstellen, allerdings sollten diese statisch festgelegt werden, um unterschiedliche Rollenbezeichnungen zu vermeiden.

•	Es sollte möglich sein bestehende Spieler zu bearbeiten und auch aus Teams wieder zu löschen. Die Funktionen wurden im Backend schon implementiert aber noch nicht im Frontend umgesetzt. 

•	Zukünftig soll noch ein Bewertungssystem für Spieler eingeführt werden, damit der Nutzer die Spieler für das absolvierte Training bewerten kann. Diese sollen bestenfalls grafisch unter der Kategorie „Spieler“ aufgelistet werden und dem Nutzer zeigen, wo noch Verbesserungsbedarf für den Spieler existiert. Visuelle Darstellungen dazu gibt es unter dem Figma Link.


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