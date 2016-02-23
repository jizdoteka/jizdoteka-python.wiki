Projekt je stavěn na Django 1.9 a pro jeho běj je nutné mít nainstalován `Python >= 3.4`
***

1. Nainstalovat `pip`

  * ubuntu
  ```
  aptitude install python3-pip
  ```
  * fedora: (treba dodat RPMFusion)
  ```
  dnf install python3-pip
  ```
* Nainstalovat zavislosti
  ```
  pip3 install -r requirements.txt
  ```
* Spustit server
  ```
  ./manage.py runserver
  ```

* Pozn by @KosiehBarter: Fedora 23>= ma v sobe Python3.4 by default.

Server nyní běží na [[http://localhost:8000]]