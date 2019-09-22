data.overheid.nl is het open data portaal van de Nederlandse overheid. Het portaal bevat metadata van datasets van ministeries, provincies, gemeenten en andere overheidsorganisaties. Je kunt deze metadata doorzoeken en bekijken via de website, maar het kan óók met behulp van de API. 

De basis URL van de API voor de requests in deze workshop is:  
```
    https://data.overheid.nl/data/api/3/action
```

Laten we om te beginnen een lijst opvragen met datasets in het portaal. CKAN heeft het over _packages_ in plaats van datasets. Het opvragen van een lijst met datasets doe je met `packages_list`. Onderstaand request retourneert de unieke id's van de eerste 10 datasets in het portaal.

Action:    
```
    package_list
```

Query parameter:    
```
    limit=10	
```

Het request wordt dan:    
[https://data.overheid.nl/data/api/3/action/package_list?limit=10](https://data.overheid.nl/data/api/3/action/package_list?limit=10)

:arrow_forward: Vraag een lijst met de eerste 10 datasets van data.overheid.nl op. 

In het resultaat staan vrij onherkenbare id's. Laten we van de eerste dataset de volledige metadata opvragen:

Action:
```
   package_show
```

Query parameter:    
```
    id=01--bve-adressen-instellingen---ministerie-van-ocw
```

Request:    
https://data.overheid.nl/data/api/3/action/package_show?id=01--bve-adressen-instellingen---ministerie-van-ocw

:arrow_forward: Voer bovenstaand request uit en scroll in de response naar beneden. Daar zie je `notes` staan. Lees de omschrijving die er achter staat. Welke gegevens bevat deze dataset?

Hoeveel datasets stelt de provincie Gelderland eigenlijk beschikbaar via data.overheid.nl?     
Deze vraag is eenvoudig te beantwoorden met behulp van de API. Laten we om te beginnen eens zoeken op trefwoord.

Action:
```
   package_search
```

Query parameter:    
```
    q=Gelderland
```

Request:    
https://data.overheid.nl/data/api/3/action/package_search?q=Gelderland

:arrow_forward: Voer het request uit. Zoek naar het eerste voorkomen van de `count` in de response. In de waarde van deze key staat het aantal datasets waarin het trefwoord Gelderland voorkomt in de metadata.

:arrow_forward: Wie heeft deze datasets gepubliceerd? Zijn ze allemaal afkomstig van de provincie Gelderland? Om deze vraag te beantwoorden kun je de inhoud van `facet_publisher` in de response bekijken.

![](https://github.com/FrieseWoudloper/web-api-workshop-gelderland/blob/master/img/donl-01.png)

Hoe vraag je alléén de datasets op die gepubliceerd zijn door de provincie Gelderland? 

De _Overheid Web Metadata Standaard_ (OWMS) bevat voor iedere overheidsorganisatie een URI. Deze _Unique Resource Identifier_ is uniek voor iedere organisatie. Dit is overeenkomstig de principes van linked data. [Hier](http://standaarden.overheid.nl/owms/terms/Provincie.html) vind je een overzicht van de URI's van alle provincies.

data.overheid.nl maakt ook gebruik van deze URI's voor het identificeren van organisaties. Je hebt zo'n URI bijvoorbeeld nodig, wanneer je alleen de datasets wilt opvragen afkomstig van de provincie Gelderland.

Action:
```
   package_search
```

Query parameter:    
```
    q=publisher:"http://standaarden.overheid.nl/owms/terms/Gelderland"
```

Request:       
https://data.overheid.nl/data/api/3/action/package_search?q=publisher:"http://standaarden.overheid.nl/owms/terms/Gelderland"

:arrow_forward: Voer bovenstaand request uit. Bepaal het aantal datasets gepubliceerd door de provincie Gelderland door door de waarde van `count` in de response op te zoeken.

Nu kun je de zoekopdracht verder uitbreiden, bijvoorbeeld op een combinatie van organisatie én trefwoord zoeken:

Action:
```
   package_search
```

Query parameter:    
```
    q=windenergie+publisher:"http://standaarden.overheid.nl/owms/terms/Gelderland"
```

Request:    
https://data.overheid.nl/data/api/3/action/package_search?q=windenergie+publisher:"http://standaarden.overheid.nl/owms/terms/Gelderland"

:arrow_forward: Hoeveel datasets publiceert Gelderland die te maken hebben met windenergie?

Hoe komen de datasets van Gelderland eigenlijk op data.overheid.nl terecht? 
   
Verreweg de meeste datasets zijn overgenomen uit het _Nationaal Georegister_ (NGR). Dit proces is geautomatiseerd en heet 'harvesten'. data.overheid.nl harvest iedere nacht datasets uit het NGR. Alleen de metadata die voldoet aan de kwaliteitscriteria van data.overheid.nl, wordt gekopieerd.

:arrow_forward: Hoeveel datasets publiceert Gelderland in het NGR? Raadpleeg voor het antwoord [deze link](http://www.nationaalgeoregister.nl/geonetwork/srv/dut/catalog.search#/search?facet.q=orgName%2FProvincie%2520Gelderland&resultType=details&sortBy=relevance&fast=index&_content_type=json&from=1&to=50).     
:arrow_forward: Controleer of de dataset [Verkeer- Intensiteit vrachtverkeer, Provincie Gelderland](http://www.nationaalgeoregister.nl/geonetwork/srv/dut/catalog.search#/metadata/d4b36ce4-c208-489e-828a-72d465d97dfe?tab=generall) ook vindbaar is via [data.overheid.nl](http://data.overheid.nl) Wat is hier aan de hand? 
> In de metadata zie je dat het brontype gelijk is aan 'series'. Dit is volgens data.overheid.nl geen toegestane waarde. Vandaar dat de dataset niet overgenomen wordt. Het is de enige dataset van Gelderland met dit brontype. Wellicht is het beter om brontype aan te passen naar 'Dataset'.
   
> Op GitHub vind je een ruwe, eerste versie van een [FME workspace voor het vergelijken van NGR en data.overheid.nl](https://github.com/FrieseWoudloper/FME_workspaces/tree/master/vergelijking_ngr_donl). De workspace maakt ook gebruik van de CKAN API.

Het aantal datasets in het NGR is lager dan dat op data.overheid.nl. Dat is niet vreemd. Het is namelijk ook mogelijk om via de beheerpagina's van data.overheid.nl handmatig metadata in te voeren. Dat is handig voor niet-geografische datasets. Gelderland doet dat bijvoorbeeld voor het [Statistisch Zakboek Gelderland Economie & Arbeidsmarkt](https://data.overheid.nl/data/dataset/statistisch-zakboek-gelderland-economie-arbeidsmarkt).

Welke datasets van de provincie Gelderland op data.overheid.nl staan níet in het NGR?    
Door `-organization:"nationaal-georegister"` toe te voegen aan de query parameter, sluit je datasets uit het NGR uit.

Action:
```
   package_search
```

Query parameter:    
```
    q=publisher:"http://standaarden.overheid.nl/owms/terms/Gelderland"-organization:"nationaal-georegister"
```

Request:     
[https://data.overheid.nl/data/api/3/action/package_search?q=publisher:"http://standaarden.overheid.nl/owms/terms/Gelderland"-organization:"nationaal-georegister"](https://data.overheid.nl/data/api/3/action/package_search?q=publisher:"http://standaarden.overheid.nl/owms/terms/Gelderland"-organization:"nationaal-georegister")

Je kunt dus datasets publiceren op data.overheid via het NGR en handmatig via de beheerpagina's van data.overheid.nl. Maar er is ook nog een derde manier: via de CKAN API.

Het toevoegen van een dataset gaat via de API doe je met de action `package_create`. Tot nu toe hebben we alleen `GET` requests gedaan. Daarmee kun je gegevens opvragen. Maar voor het toevoegen moet je een `POST` request doen.

Daarnaast heb je een authenticatiesleutel nodig. Die kun je aanvragen bij [KOOP](https://data.overheid.nl/ondersteuning/algemeen/contact). De authenticatiesleutel moet je meegeven in de header van je request. 

Informatie over de dataset, bijvoorbeeld titel en licentie, voeg je toe aan de body van het request. 

Het toevoegen van datasets via de CKAN API is vooral handig wanneer je een eigen open data portaal hebt waaraan je regelmatig nieuwe datasets toevoegt. Als je wilt dat die datasets ook vindbaar zijn via data.overheid.nl, maar je het geen zin in dubbel werk, gebruik dan de API. De provincies Utrecht, Fryslân en Zuid-Holland publiceren maken hier bijvoorbeeld gebruik voor de datasets die zij via [Dataplatform](https://www.dataplatform.nl/organisaties-2018) publiceren. 

Een ander voordeel is, dat je niet alleen metadata, maar ook de brondata kunt uploaden naar data.overheid.nl, bijvoorbeeld een CSV-bestand. Dit wordt dan gehost door data.overheid.nl. 

Meer informatie over het toevoegen van datasets via de API:
* [Creëren en bijwerken van een dataset op data.overheid.nl](https://ckanext-dcatdonl.readthedocs.io/en/latest/usage-creationandupdating.html)
* [Postman collectie met voorbeeldrequests](https://www.getpostman.com/collections/c54a66d658d1dec274bb)
* [CKAN API documentatie](https://docs.ckan.org)
* Handig om POST requests uit te proberen: [demo.ckan.org](https://demo.ckan.org/)












