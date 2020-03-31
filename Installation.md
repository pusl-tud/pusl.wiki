# Installation

### Datenbank

**pusl** verwendet MongoDB als Datenbankmanagementsystem (DBMS). Vor der Installation muss MongoDB installiert sein.
Eine Anleitung hierzu findet sich auf der Webseite von [MongoDB](https://docs.mongodb.com/manual/installation/).

### Executable

Die **pusl**-Executable-JAR befindet sich im Projektverzeichnis unter [install/pusl-1.0.0.jar](https://github.com/pusl-tud/pusl/blob/master/install/pusl-1.0.0.jar?raw=true).
Befindet man sich im selben Verzeichnis wie die Datei, kann auf Unix-Systemen **pusl** direkt durch den Befehl  
`./pusl-1.0.0.jar` ausgeführt werden.

Per default startet **pusl** auf dem port 8080.

Wurden Veränderungen am Quellcode durchgeführt, kann eine neue Executable durch den Befehl  
`mvn clean package -Pproduction` erzeugt werden.

> Bevor die Executable ausgeführt werden kann muss möglicherweise erst eine Execute-Berechtigung für die Datei gesetzt werden  
`$ sudo chmod +x pusl-1.0.0.jar`

### init.d service

**pusl** lässt sich einfach als init.d service konfigurieren, um die Anwendung automatisch bei einem Server-Neustart auszuführen.  

Befindet sich die JAR beispielsweise in `/opt/pusl`, ist es möglich über den Befehl:  
`sudo ln -s /opt/pusl-1.0.0.jar /etc/init.d/pusl`  
den **pusl**-Service zu erstellen.  

Um **pusl** bei Systemstart automatisch auszuführen ist folgender Befehl nötig:  
`sudo update-rc.d pusl defaults`

Der **pusl**-Service lässt sich nun über `sudo service pusl start` starten und über  
`sudo service pusl stop` beenden.

Es wird stark empfohlen **pusl** als eigenen Nutzer mit eingeschränkten Zugriffsrechten auszuführen. Dies wird durch folgende Befehle erreicht:  

`sudo adduser pusl --shell=/bin/false --no-create-home`  
`sudo chown pusl:pusl /opt/pusl/pusl-1.0.0.jar`  
`sudo chmod 500 /opt/pusl/pusl-1.0.0.jar`

# Konfiguration

Konfiguration der Applikation ist über eine `application.properties` Datei möglich, welche sich im gleichen Verzeichnis wie die Executable befinden muss.  
Es ist möglich das Log-Level, sowie Server-port und Datenbank-Credentials zu konfigurieren.  
Eine Beispiel-Datei findet sich in [install/application.properties](https://github.com/pusl-tud/pusl/blob/master/install/application.properties?raw=true)

Es wird stark empfohlen den Datenbankzugriff auf MongoDB mittels Authentifizierung durchzuführen.  
Eine Anleitung zur Einrichtung von Authentifizierung in MongoDB findet sich auf der [MongoDB Webseite](https://docs.mongodb.com/manual/tutorial/enable-authentication/).  
Die Anmeldedaten können anschließend in der `application.properties` gesetzt werden.

# SSL/TLS

Um den Zugriff auf das System verschlüsselt über HTTPS zu ermöglichen wird eine NGINX reverse-proxy empfohlen.
Eine detaillierte Anleitung hierzu findet sich auf der Seite von [NGINX](https://www.nginx.com/blog/using-free-ssltls-certificates-from-lets-encrypt-with-nginx/).