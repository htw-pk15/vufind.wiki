Im Rahmen des Projektkurses arbeiten wir mit der IDE PhpStorm ([PhpStorm](https://www.jetbrains.com/phpstorm/)). Auf der virtuellen Maschine, die für die Kursteilnehmer/-innen vorbereitet wurde, ist in PhpStorm bereits ein Projekt vorbereitet, welches den Zugriff sowie die Bearbeitung des Quellcodes von linked.swissbib bzw. Vufind ermöglicht.

Für die Einrichtung des Projekts wurde die Option "Create new project from existing files" genutzt. Im nächsten Dialog ist die Option "Source files are in a local directory, no Web server is yet configured" auszuwählen. Als Projektverzeichnis wird der Pfad /usr/local/vufind genutzt (in der Filestruktur diesen Ordner markieren und anschliessend über die Schaltfläche "Project Root" bestätigen und mit "Finish" den Prozess abschliessen).

**Debugging einrichten** 

* sudo aptitude install php5-xdebug  
* sudo nano /etc/php5/apache2/php.ini  
* folgenden Block am Ende der Datei einfügen:  
[Xdebug]
zend_extension=/usr/lib/php5/20121212/xdebug.so  
xdebug.remote_enable=1  
xdebug.remote_port=9000  
xdebug.profiler_enable=0  
xdebug.profiler_output_dir="/tmp/xdebug"  
xdebug.profiler_output_dir="trace%s"  
xdebug.remote_handler="dbgp"  
xdebug.remote_mode=req  
* anschliessend den Webserver neu starten, um die Änderung zu aktivieren (sudo restart apache2 service)
* zum Abschluss muss noch die Konfiguration in PhpStorm angepasst werden (um die Änderungen vornehmen zu können muss mindestens eine Datei in der IDE geöffnet sein): "Run - edit configuration"; dann über das "+"-Symbol eine neue Konfiguration einrichten (PHP Web application); bei Server "localhost" eintragen und bei "Start URL" /sbrd  

