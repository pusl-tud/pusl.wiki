# Installation

### Datenbank

**pusl** verwendet MongoDB als Datenbankmanagementsystem (DBMS). Vor der Installation muss MongoDB installiert sein.
Eine Anleitung hierzu findet sich auf der Webseite von [MongoDB](https://docs.mongodb.com/manual/installation/).

### Executable

Die **pusl**-Executable-JAR befindet sich im Projektverzeichnis unter [install/pusl-1.0.0.jar](https://github.com/pusl-tud/pusl/blob/master/install/pusl-1.0.0.jar).
Befindet man sich im selben Verzeichnis wie die Datei, kann auf Unix-Systemen **pusl** direkt durch den Befehl  
`./pusl-1.0.0.jar` ausgeführt werden.

Wurden Veränderungen am Quellcode durchgeführt, kann eine neue Executable durch den Befehl  
`mvn clean package -Pproduction` erzeugt werden.

> Bevor die Executable ausgeführt werden kann muss möglicherweise erst eine Execute-Berechtigung für die Datei gesetzt werden  
`$ sudo chmod +x pusl-1.0.0.jar`

# SSL/TLS

Um den Zugriff auf das System verschlüsselt über HTTPS zu ermöglichen wird eine NGINX reverse-proxy empfohlen.
Eine detaillierte Anleitung hierzu findet sich auf der Seite von [NGINX](https://www.nginx.com/blog/using-free-ssltls-certificates-from-lets-encrypt-with-nginx/).