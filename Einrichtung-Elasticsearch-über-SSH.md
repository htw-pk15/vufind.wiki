Folgenden Code ausführen:

    sudo wget XXX -O /root/.ssh/id_rsa
    sudo chmod 600 /root/.ssh/id_rsa
    sudo apt-get install autossh

Mit root-Rechten einen Editor starten:

    sudo gedit /etc/rc.local

Als **erste** aktive Zeile folgendes einfügen:

    /usr/bin/autossh -i /root/.ssh/id_rsa -f -M 0 -o "ServerAliveInterval 10" -o "ServerAliveCountMax 2" -o "StrictHostKeyChecking=no" -N -n -L 8080:sb-s2.swissbib.unibas.ch:8080 swissbib@sb-s2.swissbib.unibas.ch &

Neustarten.

Zusätzlich muss in der Datei local/config/vufind/config.ini der ```hosts[]=sb-s2.swissbib``` auskommentert und ```hosts[]=localhost:8080``` hinzugefügt werden:

    hosts[]=localhost:8080
    ;hosts[]=sb-s2.swissbib

Kontrolle: Zum Beispiel Folgendes im Browser eingeben:

    http://localhost/sbrd/Exploration/AuthorDetails?lookfor=http://data.swissbib.ch/person/dd86c0ec-541c-3191-8021-d309420b6832&type=AuthorForId