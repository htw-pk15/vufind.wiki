Um eine lokale Instanz von Swissbib zu erhalten, die die im Rahmen des Projekts linked.swissbib.ch erstellten Module enthält, muss die Basisinstallation angepasst werden.

Hierfür sollte vorab der eben verwendete Installationsordner gesichert werden (z.B. mit `cd /usr/local/vufind` in das Verzeichnis wechseln und dann den Ordner umbenennen: `sudo mv httpd /usr/local/vufind/httpd-old`).

Anschliessend kann dieses Repository (htw-pk15/vufind) geklont und konfiguriert werden:

* In das Verzeichnis `/usr/local/vufind` wechseln und dort erneut einen Ordner httpd anlegen (`mkdir httpd`) und die Berechtigungen anpassen (`sudo chown user:usergroup /usr/local/vufind/httpd`)  
* Nun wird das Repository in den eben erstellten Ordner geklont (`git clone https://github.com/htw-pk15/vufind.git /usr/local/vufind/httpd`)  
* In das Verzeichnis `/usr/local/vufind/httpd` wechseln und den Zugriff auf den Ordner log anpassen (`sudo chmod 777 log`)  
* In das Verzeichnis log wechseln (`cd log`)  
* Dort wird ein Log-File mit entsprechenden Berechtigungen angelegt (`touch swissbib.log; chmod 777 swissbib.log`)  
* Anschliessend in das Verzeichnis `/usr/local/vufind/httpd/local` wechseln  
* Dort wird ebenfalls ein Verzeichnis `log` angelegt (`mkdir log`). Anschliessend müssen die Zugriffsrechte für diesen und zwei weitere Ordner angepasst werden (`chmod 777 log cache languages`)  
* Die Konfigurationsdatei (`/usr/local/vufind/httpd/local/httpd-swissbib.conf`) der Basisinstallation in das entsprechende Zielverzeichnis der neuen Installation kopieren  
* `cd /usr/local/vufind/httpd/cli; ./createClassMapFiles.sh`
* In das Verzeichnis ~~`/httpd/local/util`~~ `/usr/local/vufind/httpd/util` wechseln und dort diesen Befehl ausführen (`php cssBuilder.php`)
* `sudo chown -R user:user /usr/local/vufind/httpd` (ggf. Berechtigungen auf eigenen User legen – wird für PHPStorm benötigt)
* Kopieren der Template-Datei `config.linked.template.ini` unter `/usr/local/vufind/httpd/local/config/vufind` (`sudo cp config.linked.template.ini config.ini`)  
* Anpassen der `config.ini` (z.B. `sudo nano config.ini`):
  * Abändern der Einträge `database` und `ils_encription_key`
  * Auskommentieren der Zeile `redirectProtocolWrapper`
* Anlegen der Datei `local/config/vufind/libadmin-groups.ini` (Inhalt von einer bestehenden Installation übernehmen.)
* Neustart Apache (`sudo service apache2 restart`)

Wenn alles geklappt hat, sollte die neue Installation mit dem Hinweis „Testsystem“ dann wieder unter http://localhost/sbrd zugreifbar sein.
