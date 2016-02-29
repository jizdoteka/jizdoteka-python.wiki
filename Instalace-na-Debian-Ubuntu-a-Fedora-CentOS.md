Projekt je stavěn na Django 1.9 a pro jeho běh je nutné mít nainstalován `Python >= 3.4`.
***

1. Nainstalovat `pip`

  * Debian/Ubuntu
  ```
  aptitude install python3-pip
  ```
  * Fedora/CentOS: (třeba mít nainstalován [RPMFusion](http://rpmfusion.org/))
  ```
  dnf install python3-pip
  ```
* Nainstalovat závislosti
  ```
  pip3 install -r requirements.txt
  ```
* Spustit server
  ```
  ./manage.py runserver
  ```

* Pozn by @KosiehBarter: Fedora 23>= má v sobě Python3.4 by default.

Server nyní běží na [[http://localhost:8000]]