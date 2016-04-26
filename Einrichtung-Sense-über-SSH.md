# Einmaliges Einrichten

Folgenden Code ausführen:

    sudo wget XXX -O /root/.ssh/id_rsa
    sudo chmod 600 /root/.ssh/id_rsa
    sudo apt-get install autossh


    sudo sed -i -e '$i autossh -i /root/.ssh/id_rsa -f -M 0 -o "ServerAliveInterval 10" -o "ServerAliveCountMax 2" -o "StrictHostKeyChecking=no" -N -n -L 5601:localhost:5601 swissbib@sb-s2.swissbib.unibas.ch &\n' /etc/rc.local # http://stackoverflow.com/a/17612421

Auszuführen: `/usr/bin/autossh -i /root/.ssh/id_rsa -f -M 0 -o "ServerAliveInterval 10" -o "ServerAliveCountMax 2" -o "StrictHostKeyChecking=no" -N -n -L 5601:localhost:5601 swissbib@sb-s2.swissbib.unibas.ch &`

Und neustarten!

Kontrolle: Folgendes im Browser eingeben:

    http://localhost:5601/app/sense