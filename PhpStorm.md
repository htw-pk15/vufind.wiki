Im Rahmen des Projektkurses arbeiten wir mit der IDE PhpStorm ([PhpStorm](https://www.jetbrains.com/phpstorm/)). Auf der virtuellen Maschine, die für die Kursteilnehmer/-innen vorbereitet wurde, ist in PhpStorm bereits ein Projekt vorbereitet, welches den Zugriff sowie die Bearbeitung des Quellcodes von linked.swissbib bzw. Vufind ermöglicht.

## Projekt einrichten

Für die Einrichtung des Projekts wurde die Option "Create new project from existing files" genutzt. Im nächsten Dialog ist die Option "Source files are in a local directory, no Web server is yet configured" auszuwählen. Als Projektverzeichnis wird der Pfad /usr/local/vufind genutzt (in der Filestruktur diesen Ordner markieren und anschliessend über die Schaltfläche "Project Root" bestätigen und mit "Finish" den Prozess abschliessen).

## Debugging einrichten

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

## Debugging verwenden

Mittels Debugger lässt sich der Programmfluss nachvollziehen indem ein Programm Zeile für Zeile abgearbeitet wird. Variablen-Inhalte können dabei angezeigt werden. So ist es einfach nachzuvollziehen, was das Programm gerade macht und ob sich evtl. ein Überlegungsfehler eingeschlichen hat und sich das Programm entsprechend anders verhält, als man erwartet hätte.

### Breakpoints setzen

Breakpoints (Anhalte-Punkte) sind Zeilenmarkierungen, welche dem Debugger vorgeben, an welcher Stelle im Programm er anhalten soll, damit die folgenden Schritte Zeile für Zeile analysiert werden können. Ein Breakpoint wird gesetzt, indem man einen Einfachklick rechts der Zeilennummer gemacht wird. Nicht alle Zeilen können als Breakpoint verwendet werden, z.B. Zeilen mit Kommentar können nicht entsprechend angewählt werden.

Wenn man den Programmfluss ganz von Beginn weg mitverfolgen will, setzt man einen Breakpoint in der Datei httpd/public/index.php , da dort die Einstiegsstelle für den PHP Interpreter ist.

### Debugging starten

Um das Debugging zu starten setzt man mindestens einen Breakpoint und klickt danach den grünen Käfer(Bug) Knopf oben rechts. Es öffnet sich ein Browser-Fenster, welches unsere Applikation zeigt. Je nachdem, wann genau im Code angehalten wird, kann es aber auch sein, dass nichts oder nicht alles angezeigt wird, da die Stelle im Code, welche den Seiteninhalt ausgibt, noch nicht erreicht wurde.

### Programmfluss steuern

Um den Programmfluss steuern zu können verwenden wir das Teilfenster, welches nach dem Drücken des Debugging-Knopfs unten in PhpStorm neu eingeblendet wurde. In der zweitobersten Zeile (graue Zeile) befinden sich mehrere Buttons:

- Step over (zur nächsten Zeile weitergehen)
- Step into (wie step over, aber bei Auftreten einer Funktion deren Zeilen anzeigen)
- Step out (Funktion verlassen)

Desweiteren gibt es am linken Rand des Debug-Menüs weitere hilfreiche Buttons:

- Grünes Dreieck: Das Programm weiterlaufen lassen (bis zum nächsten Breakpoint, sofern einer gesetzt wurde)
- Rotes Quadrat: Das Programm, bzw. das Debuggen stoppen.

### Variableninhalte anzeigen

Interessiert man sich nun für Werte bestimmter Variablen, kann eine entsprechende Watch definiert werden. Dies geschieht in der rechten Hälfte des Debug-Windows. Es wird ein Variablenname angegeben und der Wert der entsprechenden Variable wird dann angezeigt.

## Nützliche Hinweise zur Bedienung

Zur Definition einer Funktion/Klasse springen: Funktion/Klasse markieren und `Ctrl-b`

Aufspüren, von wo aus eine Funktion aufgerufen wird: `Ctrl-Alt-h`