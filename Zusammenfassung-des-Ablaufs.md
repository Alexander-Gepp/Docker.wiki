**Container erstellen**

Aufruf des navcontainerhelper-Befehls "new-navcontainer" um einen neuen Container zu erstellen.
Die möglichen Parameter sind auf der GitHub Seite des [NavContainerHelper-Repositorys](https://github.com/Microsoft/navcontainerhelper) zu finden.

Dieser Befehl führt eine Reihe von Schritten aus, die an einem Beispiel erläutert werden.
________________________________________________________________________________________________________________________________________
Bsp.:

new-navcontainer -accept_eula -containerName BCConAditi -UseBestContainerOS -includeCSide -doNotExportObjectsToText -shortcuts Desktop -imageName mcr.microsoft.com/businesscentral/onprem:13.1.25940.0

**Schritt 1:**
Ausgabe der Versionsnummer des Hosts, des Docker Clients und des Docker Servers.

**Schritt 2:**
Die Verfügbarkeit des im Parameter "imageName" angegebenen Images überprüfen und falls dieses noch nicht lokal vorhanden ist dieses aus dem entsprechenden Repository auf DockerHub beziehen.

**Schritt 3:**
Überprüfen ob schon ein Container mit dem durch den Parameter "containerName" festgelegtem Namen existiert, falls ja wird dieser jetzt enfernt.
(Es gibt hierfür keine extra Abfrage)

**Schritt 4:**
Durch den Parameter "UseBestContainerOS" sucht die Funktion ein Betreibssystem für den Container, das am Besten mit dem Betriebsystem des Hosts harmoniert. Wenn ein Image mit solch einem Betriebsystem gefunden wurde wird nun dieses verwendet.

**Schritt 5:**
Erstellen des Containers und Installation der benötigten Komponenten.

**Schritt 6:**
Starten des lokalen SQL-Servers und des Internet Information Servers.
![Teil1 des Containererstellvorganges](https://github.com/Alexander-Gepp/Docker/blob/master/Ablauf%20Teil%201.png)
**Schritt 7:**
Kopieren der Dateien in den Container.

**Schritt 8:**
Einrichtung der Anwendung aufgrund der in den Skripten hinterlegten Informationen.

**Schritt 9:**
Ausgabe der Verbindungsdaten zum Container

**Schritt 10:**
Erstellen der mit dem Parameter "shortcuts" geforderten Verknüpfungen auf dem Desktop
![Teil2 des Containererstellvorganges](https://github.com/Alexander-Gepp/Docker/blob/master/Ablauf%20Teil%202.png)
________________________________________________________________________________________________________________________