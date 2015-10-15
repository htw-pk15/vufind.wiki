Um Swissbib lokal nutzen zu können, ist zunächst eine Basis-Installation erforderlich. Dies kann mittels eines von der UB Basel erstellten Deployment-Skript durchgeführt werden.

Zuvor müssen allerdings noch einige Vorarbeiten geleistet werden:  
1. Installation weiterer PHP-Module (sudo aptitude install php5-dev php-pear php5-json php5-mcrypt php5-xsl php5-intl php5-gd php5-gd php-codesniffer)  
2. Installation des default Java JDK (sudo aptitude -y install default-jdk)  
3. Anlegen eines fixen Verzeichnisses für Vufind und Rechtevergabe (der Pfad wird für das Deployment-Skript benötigt) (cd /usr/local; mkdir vufind; cd vufind; mkdir httpd; chown user:usergroup /usr/local/vufind/httpd; chmod 777 /usr/local/vufind/httpd)

Anschliessend kann das Repository für die lokale Installation geklont und das Deployment-Skript ausgeführt werden:
* git clone https://github.com/swissbib/setupLocalSwissbib.git /usr/local/vufind/httpd
* In das Verzeichnis /usr/local/vufind/httpd/bin wechseln und dort das Deployment-Skript ausführen (./deploy.local.vf.swissbib.instances.sh)
* Anlegen eines symbolischen Links in /etc/apache2/conf-enabled (sudo ln -s /usr/local/vufind/httpd/local/httpd-swissbib.conf httpd-swissbib.conf)
* Ausführen der MySQL-Skripte im Ordner /usr/local/vufind/httpd/bin (mysql --user=root -p < swissbib_vufind.sql; mysql --user=root -p < createAndGrantUser.sql)
* Neustart von Apache (sudo service apache2 restart)

Wenn alles geklappt hat, kann unter http://localhost/sbrd die lokale Instanz von Swissbib aufgerufen werden.