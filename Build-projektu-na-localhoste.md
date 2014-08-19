Prvým krokom pri vývoji nejakého projektu je príprava jeho prostredia u seba na počítači. Toto zahŕňa samotný repozitár projektu plus závislosti (kód a/alebo aplikácie tretích strán). Táto wiki stránka pojednáva o príprave tohto prostredia pre vývoj projektu **dh Forum**.

## Prvý krok

Ako prvé si naklonujte Git repozitár projektu z adresy `ssh://git@github.com:Kubo2/diggyshelper.git` alebo alternatívne z `https://github.com/Kubo2/diggyshelper.git` (ak ste tak už samozrejme neurobili).

```bash
$ git clone git@github.com:Kubo2/diggyshelper.git
$ cd diggyshelper
```

## Webový server

Aplikácia projektu je napísaná v serverovom skriptovacom jazyku PHP. Preto je pred samotným vývojom a nasledovným testovaním nutné zriadiť si lokálny webový server s modulom pre spúšťanie PHP skriptov (návod pre [IIS](http://zdrojak.cz/clanky/iis-7-pro-phpckare) a [Apache](http://phpko.cz/sprava-serveru/instalace)). Následne treba ešte namapovať adresár projektu pod koreň webu, napríklad symlinkom.

## Nastavenie databázy

Ďalej je potrebné nakonfigurovať pripojenie k databáze. Projekt používa **databázu MySQL**, ktorú je potrebné [stiahnuť a nainštalovať](http://dev.mysql.com/downloads/) (ak, samozrejme, nebola súčasťou balíku, v ktorom ste inštalovali server tj. WAMP alebo LAMP).

Po úspešnom zavedení databázového servera na vašom lokálnom počítači je potrebné projektu určiť potrebné údaje pre pripojenie k databáze. O to sa postará súbor `web/.db.cfg` spracovávaný súborom `web/connect.php` používaným pre pripojenie k databázovému serveru.

### `.db.cfg`
Súbor `web/.db.cfg` je obyčajný PHP skript, ktorý môže vykonávať akékoľvek operácie v jeho kompetencii, no pri načítaní **musí** vrátiť pole s nasledovnou štruktúrou:
```php
array(4) {
	[host] => 'doména alebo ip adresa počítača, kde sídli MySQL (najčastejšie "localhost")'
	[user] => 'databázový používateľ npr. "root"'
	[password] => 'heslo k zadanému používateľovi; zadajte *null* v prípade užívateľa bez hesla'
	[name] => 'meno **existujúcej** databáze určenej pre vývoj dh-forum software'
}
```

### liquibase
Následne sa už projekt dokáže pripojiť k reálnej databáze, je treba doplniť jej štruktúru, aký vyžaduje projekt. To nie je problém urobiť automaticky využitím pribaleného nástroja **liquibase**, čo je systém pre správu zmien databázovej schémy. V adresári `liquibase/doc` je priložená kópia článku od pána @shameerc (anglicky), ktorá vám poskytne kompletnú nápovedu ohľadom použitia tohto nástroja.

Jedným z parametrov, ktoré je treba špecifikovať tomuto nástroju, je XML súbor s aktuálnym snímkom *štruktúry* databáze. Tento súbor je v koreňovom adresári repozitára a nazýva sa `database-state.xml`.


Zostáva už len pridať ručne nejaký základný obsah do databáze a vyvíjať a testovať.