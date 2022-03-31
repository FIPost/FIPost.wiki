# Docker MSSQL database exporteren
-	Heidisql
> > >o	HeidiSQL is gratis software en is gemakkelijk te leren. Met "Heidi" kunt u gegevens en structuren bekijken en bewerken van een van de databasesystemen MariaDB, MySQL, Microsoft SQL, PostgreSQL en SQLite. Met HeidiSQL kun je dus toegang krijgen tot de data binnen een Docker database. Vervolgens kun je queries uitvoeren om zo je data/database structuur aan te passen. De connectie wordt als volgt gemaakt:
-	Connectie
> > > o	De eerste stap is het downloaden van Heidisql https://www.heidisql.com/download.php

> > > o	Vervolgens zul je de database gegevens in moeten vullen. In ons geval is de username “sa”, de password “Your_password123”, de connectiepoort 1002 en de database type MSSQL. Ingevuld komt het er als volgt uit te zien:

![](https://github.com/FIPost/FIPost/blob/S622VJ/Feature/images/resources/pics/HeidiConnection.png)

> > > In de appsettings.development.json file van de locatieservice staan de connectie variabelen waaronder de username, password en connection port van de database. 

![](https://github.com/FIPost/FIPost/blob/S622VJ/Feature/images/resources/pics/Appsettings.png)
 
		Voordat de connectie kan plaatsvinden moet je de docker container runnen.

-	UI

![](https://github.com/FIPost/FIPost/blob/S622VJ/Feature/images/resources/pics/HeidiUI.png)

-	Exporteren

> > > o	Rechtermuisklik op de database dat geëxporteerd moet worden en linker muisklik op export database as SQL:

![](https://github.com/FIPost/FIPost/blob/S622VJ/Feature/images/resources/pics/HeidiExport.png)

> > > o	Vervolgens krijg je een venster waar je de files moet selecteren en de export instellingen moet configureren. Database moet op “create”, Table op “create”, Data op “insert” en filename naar eigen voorkeur met map selectie. Klik op export en je sql bestand is klaar.

![](https://github.com/FIPost/FIPost/blob/S622VJ/Feature/images/resources/pics/HeidiExportForm.png)
