# Seznam věcí k implementaci
Poznámka k organizaci: Vyber si úkol, který ještě nemá nikdo rozpracovaný, a připiš do závorky svůj nick, aby i ostatní věděli, že se tím už někdo zabývá. Pokud je úkol hotov, přeškrtni jej (`~~hotový úkol~~`).

Příklad:
* [tuzticzka] **Sepsat na wiki seznam úkolů** - podrobněji rozsekat na dílčí úkoly co nejvíc věcí, které schází implementovat (přidej sem své nápady!)
* **~~založit Slack~~** - pro diskuzi mezi členy zapojené do vývoje

***
## Úkoly
* **Design**
  * co nejjednodušší vytvoření jízdy (odkaz z hlavní strany)
  * vyhledání jízdy (na jedné obrazovce: odkud, kam, datum, skrýt obsazené jízdy
  * mít dobře na očích aktuálně přihlášené/vypsané jízdy - na hlavní stránce
* **Ignore list** - Uživatel A vloží B do svého ignore listu - pokud řidič B vypíše jízdu, cestující A ji bude mít skrytou. Pokud řidič A vypíše jízdu, cestující B se na ni nebude moci přihlásit (bude ji mít skrytou by-default)
* **Přihlášení cestujícího na jízdu** - Cestující si zvolí úsek _odkud_ a _kam_ se chce ve zvolené jízdě svézt. Je třeba pohlídat, aby po celém úseku bylo pro něj volné místo (`models.py, JourneyWaypoints.free_seats`). Poslat potvrzovací mail se vším info k jízdě (řidič - jméno, telefon, email, cena za jeho přihlášený úsek, datum a čas odjezdu, auto: název, barva, příp. SPZ, textová poznámka k jízdě samotné)
* **Integrace map**
  * našeptávání města pro zadání místa (při vyhledávání jízdy, při vytváření jízdy)
  * vybrat providera (Mapy.cz, nebo některý z openstreet maps - třeba here.com?)
  * výpočet trasy, vzálenost, odhadovaná doba jízdy
  * vložit miniaturu trasy jako statický obrázek do výpisu jízd
* **E-mailová notifikace změn** ("Hlídat jízdu")
* **Poptávky** (jednorázově) - odkud, kam (`models.py, Waypoints`), datum, čas, poznámka
* **Pravidelné poptávky**