# Benötigte Software und Accounts
## Generelles
### Microsoft Office
Word wird von jedem Teammitglied benötigt, um die wöchentlichen Berichte im einheitlichen Stil zu halten. Zumindest die Projektleiter sollten zudem auch PowerPoint nutzen. Die FH Aachen bietet die Produkte kostenlos an: https://www.fh-aachen.de/hochschule/datenverarbeitungszentrale/soft-und-hardware/microsoft/office365/

### Trello
Das Trello Board ist unter folgendem Link zu finden: https://trello.com/b/rsppiccG/dashboard-ip
Es ist aufgeteilt in mehrere Listen:
* **Backlog gesamt:** Hier werden alle offenen Tasks gespeichert, welche noch nicht im aktuellen Sprint bearbeitet werden. Diese Tasks sollten noch keinem Bearbeiter zugewisen worden sein. Dies wird erst in der Sprintplanung am Ende jedes Statusmeetings gemacht.
* **Backlog aktuell:** Hier werden die Tasks gespeichert, welche im aktuellen Sprint bearbeitet werden sollen. Diese Tasks sollten alle einen Bearbeiter zugewiesen haben!
* **Doing:** An diesen Tasks wird aktuell gearbeitet. Die Tasks werden von den jeweiligen Bearbeitern in diese Liste verschoben, sobald sie mit der Arbeit daran beginnen.
* **Review:** Wir arbeiten nach dem 4-Augen Prinzip. Das bedeutet, dass der jeweilige Bearbeiter seinen Task nach fertigstellung zunächst in Review gibt. Erst wenn ein anderes Mitglied das Ergebnis für gut befindet, wird der Task auf die "Done"-Liste verschoben.
* **Done:** Hier werden die abgeschlossenen Tasks abgelegt.

### GitHub
GitHub nutzen wir zum einen als git-Server und zum anderen für die Dokumentation (Wiki). Beim pushen bitte darauf achten aussagekräftige commit-messages zu verwenden und diese möglichst nicht länger als ca. 15 Wörter zu machen.

### Dropbox
Link zu Dropbox: https://www.dropbox.com/home/IP
Dropbox nutzen wir als File-Ablage und vor allem für die Abgabe der wöchentlichen Statusberichte.

### What's App
Es gibt eine What's App Gruppe für die schnelle Kommunikation miteinander.

## Entwicklung
### Camunda Modeler
Der Camunda Modeler kann in der Version 2.0.3 hier heruntergeladen werden: https://camunda.com/download/modeler/
Es ist ein Tool, mit welchem mann BPMN Prozesse modellieren und auch ausführbar machen kann. Genauere Infos gibt es in der Dokumentation von Camunda: https://docs.camunda.org/manual/7.9/modeler/camunda-modeler/
Wir nutzen NICHT das Eclipse plugin zum modellieren von Prozessen!

### Camunda BPM
Downloadlink: https://camunda.com/download/
Wir nutzen die Version 7.9.0.
Camunda BPM wird direkt mit einem Tomcat Server ausgeliefert und kann über die beigefügte Batchdatei gestartet werden. Camunda BPM ist der Server für die Ausführung der Prozesse. Bei der Prozessautomatisierung werden die Prozesse dorthin deployt und ausgeführt. Aber auch die Webentwickler müssen Camunda BPM nutzen. Dazu bietet es sich an die wirklich gut dokumentierte Rest-API zu verwenden: https://docs.camunda.org/manual/7.7/reference/rest/

### Postman
Um die calls der Rest-API zu testet bietet es sich an Postman zu verwenden. Diese App kann hier heruntergeladen werden: https://www.getpostman.com/

### Eclipse
Wir werden für die Java-Entwicklung Eclipse Photon in der Java EE Version verwenden: https://www.eclipse.org/photon/