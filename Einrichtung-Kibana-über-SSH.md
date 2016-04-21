Einmaliges Einrichten:

    wget XXX -O ~/.ssh/id_rsa
    chmod 600 ~/.ssh/id_rsa
    sudo apt-get install autossh

    sudo sed -i -e '$i nohup autossh -M 0 -o "ServerAliveInterval 10" -o "ServerAliveCountMax 2" -L 5601:localhost:5601 swissbib@sb-s2.swissbib.unibas.ch &\n' /etc/rc.local # http://stackoverflow.com/a/17612421
