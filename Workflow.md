
_Táto stránka je aktuálne **zastaralá** a potrebuje aktualizáciu, aby opäť zodpovedala realite._

[Git repozitár projektu **dh Forum**][2] využíva nižšie popísaný postup pri vydávaní nových verzií, interne nazvaný _(version) release cycle_.
S vydaním každej verzie sa spájajú dva kroky:

1. _Tagnutie verzie_, inak nazvané _vydanie verzie_, znamená, že špecifickej git revízií sa udelí jeden formálny a jeden neformálny názov, odlišujúci túto revíziu od predchádzajúcich tým, že ak sa použije jeden z týchto názvov, hovorí sa všeobecne o všetkých predchádzajúcich zmenách až po túto verziu
2. _Deploy verzie_, alebo _nasadenie do produkcie_, znamená, že daná verzia kódu sa začlení do vetvy `master` a táto sa nasadí na produkčný (verejne dostupný, oficiálny) server

Formálne názvy sú verziám udeľované podľa [semantic versioning][4], neformálne názvy metaforicky podľa charakteristickej vlastnosti danej verzie.

# Vetvy

Keďže repozitár projektu dh Forum je spravovaný [gitom][1], súčasťou bežného workflowu je aj vetvenie histórie. V oficiálnom GitHub repozitári sa používa nižšie popísaný systém vetiev pri postupovaní k ďalším verziám:

## vetva `master`

Na vetve `master` sa nachádza stabilná (_stable_) verzia projektu, ktorá je zároveň posledná oficiálne nasadená na [produkčný server][3] (ostrý server, na ktorom beží Diggy's Helper fórum).

Do vetvy `master` sa nepríjmajú nijaké priame zmeny npr. z pull-requestov, dopredu sa posúva iba začleňovaním vetiev `dh-*.*`. Do vetvy `master` nesmie byť priamo začlenená vetva `dev`.

## vetva `dev`

Na vetve `dev` prebieha väčšinou dlhodobejší vývoj, ktorý nie je naplánovaný do nejakej konkrétnej verzie. Nachádza sa na nej posledná vývojová verzia projektu. Ak je to potrebné, konkrétna vetva `dh-*.*` môže byť začlenená do vetvy `dev`.

## vetvy `dh-*.*`

Vetvy `dh-*.*` sú vetvy obsahujúce najmä zmeny špecifické pre konkrétnu verziu softvéru dh Forum. Vetvy sú rozdelené podľa `major.minor` verzie.

Všetky takéto vetvy vychádzajú z niektorého bodu v histórii vetvy `dev`. Menšie zmeny sú vždy vykonávané pre konkrétnu verziu a začleňované do konkrétnej vetvy `dh-*.*`.
Po každom vydaní novej verzie sa táto vetva začlení do `master` a vetva `master` sa nasadí na produkčný server.

## ostatné vetvy

Ďalšie vetvy môžu byť použité na vývoj, a začleňované do podľa uvedených pravidiel.


Vaše zmeny prosím posielajte ako **pull requesty oproti konkrétnej vetve `dh-*.*`** (npr. `dh-1.5` alebo `dh-2.0`). V prípade zmien nesúvisiach s verzovaním potom oproti vetve `dev`. V prípade konfliktov urobte prosím **rebase** oproti danej vetve.

[1]: https://git-scm.com
[2]: https://github.com/Kubo2/diggyshelper
[3]: https://diggyshelper.net
[4]: https://semver.org
