_Warning: Tento navod plati pro Python 2, ale projekt je aktualne prepisovan do Pythonu 3! Viz [issue#3](https://github.com/jizdoteka/jizdoteka-web/issues/3)_

Nainstalovat pip a zavislosti

    aptitude install python-pip
    pip install -r requirements.txt

Spustit server

    ./manage.py runserver

Server nyni bezi na [[http://localhost:8000]]

Note by @KosiehBarter:
V pripade Fedory misto aptitute pouzijte yum / dnf.
Bude asi potreba pridat nejake repo (nejcasteji RPMFusion), ale v defaultu by to melo fungovat.
Jinak doporucuji Python3, staci napsat python3-pip (anebo vyhledat pres dnf-search).