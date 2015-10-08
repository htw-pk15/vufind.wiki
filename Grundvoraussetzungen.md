Bevor mit der Installation von Vufind begonnen werden kann, müssen zunächst die hierfür erforderlichen Module installiert und konfiguriert werden. In der nachfolgenden Beschreibung wird für Installationen die Paketverwaltung aptitude genutzt.

* Installation aptitude (sudo apt-get install aptitude)
* Installation Apache-Webserver (sudo aptitude install apache2)
* Installation Tomcat (sudo aptitude install tomcat7)
* Installation MySQL (sudo aptitude install mysql-server 5.6) - Hinweis: unbedingt Root-Passwort merken!
* Installation PHP (sudo aptitude install php5) sowie zusätzliche Pakete (sudo aptitude install php5-mysql php5-curl)
* Aktivierung Rewrite-Engine (sudo a2enmod rewrite; sudo a2enmod proxy; sudo a2enmod proxy_http), anschliessend Apache neu starten (sudo service apache2 restart)