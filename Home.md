<img src="https://github.com/pusl-tud/pusl/blob/master/blob/logo/pusl_logo.png?raw=true" width="400">

# Willkommen im pusl Wiki

Hier finden Sie Informationen zur Benutzung, Administration und Entwicklung von **pusl**.

 * [Installation](https://github.com/pusl-tud/pusl/wiki/Installation)
 * [Datenbankschema](https://github.com/pusl-tud/pusl/wiki/Datenbankschema)
 * [Javadoc](https://pusl-tud.github.io/pusl/apidocs/)

# Benutzerhandbuch

## Institute verwalten
_(Superadmin)_

Um ein neues Institut anzulegen, klicken Sie auf _**Institute**_ auf der Sidebar. 

Auf dieser Seite können Sie bereits angelegte Institute durch einen Klick auf den Namen  bearbeiten, oder durch einen Klick auf das rote Kreuz löschen. Das Löschen müssen Sie durch die Eingabe des Instituts-Namen bestätigen. 

Durch einen Klick auf _**Neues Institut**_ können Sie ein neues Institut anlegen. Sie müssen nur den Namen des Instituts eingeben und speichern.


## Übungsschemas verwalten 
_(Superadmin, Admin)_

Um ein neues Übungsschema anzulegen, klicken Sie auf _**Übungsschemas**_ auf der Sidebar.
 
Auf dieser Seite können Sie bereits angelegte Übungsschemas durch einen Klick auf den Namen  bearbeiten, oder durch einen Klick auf das rote Kreuz löschen. Das Löschen müssen Sie durch die Eingabe des Übungsschema-Namens bestätigen. 

Durch einen Klick auf _**Neues Übungsschema**_ können Sie ein neues Übungsschema anlegen. Nun müssen Sie den Namen und zugehörigen Institute eingeben. Außerdem müssen Sie noch eine Standard Note auswählen die gespeichert wird, falls für eine Übung keine Note gespeichert wird.

Des Weiteren können Sie eine Token basierte Bewertung auswählen. In diesem Fall können Sie in dem neu erschienenen Feld Tokens hinzufügen, löschen und auswählen ob der Token von HIWI’s setzbar ist.


## Veranstaltungen verwalten 
_(Superadmin, Admin)_

Um eine neue Veranstaltung anzulegen, klicken Sie auf **_Veranstaltungen_** auf der Sidebar. 

Auf dieser Seite können Sie bereits angelegte Veranstaltungen durch einen Klick auf den Namen  bearbeiten, oder durch einen Klick auf das rote Kreuz löschen. Das Löschen müssen Sie durch die Eingabe des Veranstaltungs-Namen bestätigen. 

Durch einen Klick auf _**Neue Veranstaltung**_ können Sie eine neue Veranstaltung anlegen. Nun müssen Sie wieder den Namen und die zugehörigen Institute wählen. 

Unter dem Reiter **_Prüfungen_** können Sie durch eingeben von einem Prüfungsnamen und eines Übungsschemas neue Prüfungen/Übungen/Studienleistungen hinzufügen.

Unter dem Reiter _**Leistungen**_ können Sie Berechnungsregeln für Bonuspunkte, Endnoten etc. als JavaScript code eingeben.

Unter dem Reiter _**Zugriff**_ können Sie auswählen, welche HIWI’s Zugriff auf diese Veranstaltung haben sollen.


## Noten verwalten
(Superadmin, Admin, WIMI, HIWI)

Um neue Noten hinzuzufügen, klicken Sie auf **_Noten_** auf der Sidebar.

Nun sehen Sie Eingabefelder für alle Attribute (Matrikelnummer, Veranstaltung, Übung, Note und Abgabedatum) für eine Note. Diese können Sie ausfüllen und mit einem Klick auf   **_Note eintragen_** als neue Note Speichern.

Unter dem Reiter **_Einsehen_** können Sie sich alle gespeicherten Noten anzeigen lassen. Nun fungieren die Eingabefelder als Filterfunktionen. Es werden nur noch die Noten angezeigt, die die eingegebenen Filter erfüllen.

Mit dem Button **_Download Excel_** können Sie die aktuell angezeigten Noten als Excel-Liste herunterladen.

Durch einen Doppel-Klick auf eine Note, öffnet sich ein Dialog in dem Sie den Datensatz bearbeiten oder löschen können. 


## Noten Export
(Superadmin, Admin, WIMI)

Um berechnete Endnoten, Bonuspunkte oder ähnliches, von bestimmten Matrikelnummern herunterzuladen, klicken Sie auf **_Export_** auf der Sidebar.

Auf dieser Seite können Sie eine Veranstaltung und eine dazugehörige Berechnungsregel auswählen. Zusätzlich muss noch eine Excel-Liste mit den gewünschten Matrikelnummern hochgeladen werden.

Wenn Sie dies erledigt haben werden alle Matrikelnummern und die dazugehörigen, mit der gewählten Berechnungsregel, berechneten Werte angezeigt.

Mit einem Klick auf **_Download Excel_** können Sie diese Liste als Excel-Datei herunterladen.




