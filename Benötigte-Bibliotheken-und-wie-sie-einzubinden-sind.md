Liste der Libs (zu finden im Ordner Libraries):

1. commons-fileupload-1.3.1.jar liegt bereits im lib-Ordner und muss nun noch dem Build Path des Projektes hinzugefügt werden über Properties -> Java Build Path -> Libraries -> Add external Jars
2. commons-io-2.4.jar und mysql connector müssen sowohl dem Build Path als auch dem Class Path des Servers hinzugefügt werden. Dies geschieht über Doppelklick auf den Tomcat Server im Server Tab und danach Klick auf Open launch configuration (blauer Link), zu Classpath und User Entries. 
3. Add External Jars und die benötigten Jars hinzufügen
4. Apply und OK