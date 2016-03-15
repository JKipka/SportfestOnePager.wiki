Um die Datenhaltung zu simulieren brauchen wir eine MySQL Datenbank. Diese wird wie folgt aufgesetzt (bitte den vollkommen ungenügenden Datenbankentwurf außen vor lassen, dient einfach nur zum Daten ein- und auslesen):

1. XAMPP wie [hier] (http://praxistipps.chip.de/xampp-installieren-und-einrichten-ein-tutorial_32258) beschrieben installieren.
2. Den Apache-Webserver auf Port 88 umschieben. Dies geht über das XAMPP Control Panel und das Config File httpd.conf und die Zeile `Listen 80`. Hier die 80 durch 88 ersetzen.
3. Web-Server und MySQL Datenbank starten und am besten durch den Haken am linken Rand des Panels als Windows Service installieren, damit man sie nicht jedes Mal manuell einschalten muss.
4. Testen, ob Datenbank online ist mit [http://localhost:88/phpmyadmin/](http://localhost:88/phpmyadmin/)
5. Eine Datenbank mit dem EXAKTEN Namen `sportfest` anlegen.
6. Folgende Tabellen anlegen:
   `**50meterlauf **(ID serial, Vorname varchar, Nachname varchar, Geburtstag varchar, Zeit time, Verein varchar), `
   `**100meterlauf** (ID serial, Vorname varchar, Nachname varchar, Geburtstag varchar, Zeit time, Verein varchar), `
   `**weitsprung** (ID serial, Vorname varchar, Nachname varchar, Geburtstag varchar, Weite varchar, Verein varchar),`
   `**admins** (ID serial, username varchar, password varchar),`
   `**bilder** (ID serial, src varchar, beschr varchar),`
   `**texts** (ID serial, Header varchar, Content varchar),`
   `**termine** (Nummer serial, Beschreibung varchar, Jugendsparte varchar, Ort varchar, Datum date, Uhrzeit time)`

