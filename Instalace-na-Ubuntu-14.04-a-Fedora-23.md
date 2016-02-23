Nainstalovat pip

* ubuntu:
```
aptitude install python3-pip
```

* fedora: (treba dodat RPMFusion)
```
dnf install python3-pip
```

Nainstalovat zavislosti
```
pip3 install -r requirements.txt
```
Spustit server

    ./manage.py runserver

Server nyni bezi na [[http://localhost:8000]]