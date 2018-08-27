
_Táto stránka je aktuálne **zastaralá** a potrebuje aktualizáciu, aby opäť zodpovedala realite._

Prvým krokom pri vývoji nejakého projektu je príprava jeho prostredia u seba 
na lokálnom počítači. Toto zahŕňa samotný repozitár (adresár) projektu plus 
jeho závislosti (kód či nástroje tretích strán, používané pri vývoji/prevázdke).
Táto wiki stránka pojednáva o príprave popisovaného prostredia potrebného k 
vývoju projektu **Diggy's Helper fórum**.

# Získanie repozitára

Ako prvé si naklonujte Git repozitár dh projektu z adresy `ssh://git@github.com:Kubo2/diggyshelper.git` 
alebo alternatívne `https://github.com/Kubo2/diggyshelper.git` (ak ste tak už 
samozrejme **neurobili**). Nasledujúci kód príslušne upravte a spustite v bash-i/sh:

```bash
   $ # prepneme sa do adresára, kam chceme adresár projektu naklonovať
   $ cd ~/projekty # ~ sa rozvinie na cestu: C:/users/\[:uzivatel:]/projekty
   $ # naklonujeme repozitár z GitHubu do podadresára ./diggyshelper
   $ git clone git@github.com:Kubo2/diggyshelper.git
   $ # prepneme sa do čistého nového repozitára
   $ cd diggyshelper
```

(Ako je uvedené vyššie, tento krok je možné preskočiť, ak už u seba na lokálnom 
počítači máte adresár verzovaný Gitom (tj. je v ňom podadresár `.git`), ktorý 
obsahuje všetky súbory dh projektu.)

# Lokálny webový server

Aplikácia (serverová časť) dh projektu je napísaná v **jazyku PHP.** Preto je potrebné 
spúšťať ju cez PHP Interpret, ktorý je súčasťou webového servera (pr. **Apache**).

Najjednoduchšia cesta, akou je možné získať vlastné lokálne prostredie pre spúšťanie 
skriptov, na ktorých beží dh projekt, trvá doslova 30 sekúnd. Je ňou predpripravený 
balíček nesúci názov WampServer [(návod na inštaláciu)](http://jecas.cz/localhost).

IISkári možno ocenia návod na zavedenie [PHP pod IIS](http://zdrojak.cz/clanky/iis-7-pro-phpckare) 
(starší článok, ale infomrácie v ňom by mali byť stále platné).

---

Poslednou vecou, čo treba urobiť po inštalácii, je nejakým spôsobom zaistiť, aby 
bolo možné spúšťať dh-forum cez http://localhost/. To ide najjednoduchšie tak, 
že sa celý obsah repozitára (adresára projektu) umiestni do `C:\wamp\www` (čím 
sa vlastne http://localhost/ stane alternatívnou doménou pre dh projekt (zadaním 
 http://localhost do prehliadača by sa mala zobraziť hlavná stránka dh).
Druhá možnosť je namapovať nejakým symlinkom adresár repozitára pod koreň webu.

# Nastavenie databázy

Ďalej je potrebné nakonfigurovať pripojenie k databáze. Projekt používa databázu 
**MySQL**, ktorú je potrebné: 

 - buď [stiahnuť a nainštalovať](http://dev.mysql.com/downloads/), 
 - alebo, ak bola súčasťou balíku (WAMP | LAMP), zistiť informácie o jej umiestnení, 
   prístupových údajoch apod.

Po úspešnom zavedení databázového servera na vašom lokálnom počítači je potrebné 
**projektu (serverovej aplikácii)** poskytnúť potrebné údaje pre pripojenie 
k databázovému serveru + informáciu o názve (fyzickej) databáze. O by sa mal postarať 
súbor `web/.db.cfg` spracovávaný súborom `web/connect.php` používaným pre pripojenie 
aplikácie k databázovému serveru.

## `.db.cfg`

Súbor `web/.db.cfg` je obyčajný platný PHP skript, ktorý môže vykonávať akékoľvek 
operácie, no pri načítaní príkazom `require()` (alebo jeho obdobami) **musí** vrátiť 
pole.

Príklad najjednoduchšej verzie tohto súboru (pre defaultnú inštaláciu WAMPu, odkázanú 
vyššie):

```php
<?php
return array(
	'host' => 		'localhost',
	'user' => 		'root',
	'password' => 	NULL, // pre používateľa bez hesla
	'name' => 		'dh-dev',
);
?>
```

## nástroj _liquibase_

Následne sa už projekt dokáže pripojiť k reálnej databáze, je treba doplniť jej 
štruktúru (schému), akú vyžaduje náš projekt. To nie je problém urobiť automaticky 
využitím pribaleného nástroja **liquibase**, čo je systém pre správu zmien databázovej 
schémy.

> V adresári `liquibase/doc` je priložených niekoľko článkov ohľadom použitia tohto 
> nástroja, ktoré nie je na škodu si prečítať. (V prípade požiadavkov na doplnenie konkrétnejších 
> informácií priamo sem, mi prosím píšte na **kelerest123** at **gmail** dot **com**.)

Jedným z parametrov, ktoré je treba špecifikovať tomuto nástroju, je XML súbor s aktuálnym 
snímkom *štruktúry* databáze. Tento súbor je v koreňovom adresári repozitára a nazýva 
sa `database-state.xml`. (Pred spustením dotazov na databázu cez liquibase je dúfam jasné, 
že je potrebné ju najprv vytvoriť: `mysql> create database dh-dev;`)


