# Co chceme, aby Jízdoteka uměla?

1. **vyhledání** dostupné **trasy** z A do C, přes B
* **možnost přihlásit se i na úsek** B do C, ale upřednostnit (otázka řazení výsledků) ve výpisu trasy, které vedou B do C přímo
* **nechat zcela na řidiči**, jakou **cenu** si říct za trasu i úsek, minimální cena je obecně naprostý nesmysl. 0Kč je taky zcela validní cena.
* možnost označit **mezizastávky** jako **pouze výstupní**, aby se nenabízely trasy např. na nělik km.

  > **Příklad**: Trasa Ostrava - Brno (Ostrava - Olomouc - Brno, Zvonařka - Brno, Semilasso). Obě zastávky v Brně by byly "pouze pro výstup", protože po městě řidič nechce nikoho nového vozit, ale je ochotný vysadit cestující na více místech, která má po cestě.
  V praxi by to pak fungovalo tak, že pokud cestující hledá trasu z A do B a někdo z řidičů má místo B označené jako výstupní, tuto jízdu mu to nenabídne (nebo se zobrazí nějak odlišně, nebo přes zatržítko "Zobrazit včetně..." aby se mohl s řidičem případně domluvit.
* **propojit Poptávky z Jízdami**: Pokud se cestující přihlásit na jízdu zhruba odpovídající poptávce (nebo na dotaz), skrýt tuto poptávku pro ostatní řidiče, protože již není potřeba.
* **přihlášení/registrace** skrze email/Facebook/MojeID/Google
* Možnost nějak **intuitivně zadat poptávku** jízdy: BlaBla momentálně nabízí jen "emailová upozornění" na trasu, přičemž u nich požaduje opětovně zadat email (který už dávno zná) a datum (které by se v prvé řadě mělo zadávat už během vyhledávání). Kdyby po vyhledání trasy existovalo tlačítko na vytvoření "poptávky", která by se zobrazila řidičům při zadávání jízd, dost by to oběma straném usnadnilo plánování cest. (Toto měl i starý Jízdomat, akorát na to bylo separátní tlačítko na liště.)
* **Statistiky obvyklých tras/doby**: když vím, že za týden chci jet z destinace A do destinace B, často nevím, zda se spoléhat na spolujízdu, nebo hledat jiný druh dopravy: vzhledem k tomu, že řidiči zadávají nabídky často tak den dva předem. Myslím, že by hodně pomohlo zavést jakousi "statistiku", tedy při vyhledávání hodně dopředu ukázat uživateli informaci typu "pro trasu A -> B, pátek, 14:00 - 16:00, běžně evidujeme 4 jízdy; tento termín potává dalších 7 uživatelů" -- tedy, vím o dost přesněji, na čem jsem (přesný formát, jak by se to dalo ukazovat, by se asi musel ještě doladit). Stejně tak by statistika o poptávanosti termínu (nejen zadané poptávky, ale i samotná vyhledání) mohla být užitečná řidičům pro plánování jízd.
* **Separovat zadávání trasy a zadávání míst**, kde jsou řidiči ochotni **nakládat/vykládat**. (Viz BlaBlaCar a jeho "úseky" jako odstrašující příklad.) Případně nechat možnost, že je řidič ochoten nabrat/vyložit lidi po domluvě kdekoliv (ve stylu BlaBlaCaru "max N minut zajížďka"). To by eliminovalo uživatelům z menších měst magii typu "Jedu z města A do města B; žádné jízdy neexistují, a tedy musím vyzkoušet vyhledat cesty z různých větších měst do B, které vedou přes A" -- toto by udělalo automaticky, a bylo by možné i vyfiltrovat řidiče, kteří budou ochotní zastavit.
* **"Oficiální" nakládací/vykládací místa** - možnost komunitně ve wiki-stylu zadávat (typicky hlavně ve velkých městech) místa pro nakládání/vykládání lidí: tedy by vznikla databáze míst, která vyhovují jak cestujícím, tak řidičům (dobrá dostupnost autem i MHD). Samozřejmě by nebylo povinné je využívat, ale mohlo by to usnadnit lidem domlouvání.
* **Možnost** dohodnout **převozu** nejen lidí, ale i třeba **věcí** ("zapoměl jsem doma knížku, co potřebuju vrátit do školy")
* **spojovat spolujízdy** (Brno - Praha, Praha - Liberec), pokud tam vychází nějaký rozumný čas na přestup
* **export** jízd do Google **kalendáře**
* **hodnocení** jízdy
* **blacklist** řidičů - z pohledu cestujících ("s řidičem X už bych víckrát nechtěl jet")

***
Podněty výše pochází z hlav těchto lidí (snad jsem na nikoho nezapoměl):
* Martin Pavlásek
* Jan Pokorný
* Lukáš Smelík

Added by Karel Valek - napady od ridice spolujizdy
* doba pred odjezdem moc kratka
* ** Jde o funkci, ktera se bude ridice ptat, jestli pojede, nebo ne. Puvodne jsem to planoval den pred jizdou, nicmene doba je kratka a tim padem bude potreba vice casu - min. 3 dny pred odjezdem.
* opakovani: urcity interval
* ** Jak moc, jestli jednou za tyden, jednou za mesic, atd.
* verejne vzkazy
* ** Tady bych to moc nerozepisoval, v podstate stejne, jako u Jizdomatu.
* cela konverzace
* ** Poucit se z chyby BlaBlaCaru a udelat konverzaci verejne, tzn jako u Jizdomatu.
* otevrit profil po uskutecneni spolujizdy
* ** Pro dohledani cestujiciho, v pripade, ze si neco zapomnel v aute a jinak kontakt na dalsi spolujizdu - ?
* Moznost zmenit cas odjezdu
* ** vyhnout se chyby Blabla a umoznit zmenu casu odjezdu