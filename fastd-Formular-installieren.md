# Setup

Vorausgesetzt werden die Pakete: 

* git
* php + expect commandline tool

Um das Formular zu installieren, cloned man einfach das Git-Repositoy mit

    git clone https://github.com/freifunkMUC/fastd-key-formular.git
    cd fastd-key-formular
    git clone git@46.149.18.17:~/fastd-keys.git keys 

Die Passwort-Datei Passwort.sh.template ist mit dem aktuellen Git-Passwort zu versehen und nach Passwort.sh zu kopieren.

Da wir inzwischen auf ssh-pblic-key-auth umgestellt haben, ist zusätzlich noch der ssh-key