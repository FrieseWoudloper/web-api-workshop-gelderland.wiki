## Zoeken op adres

Laten we beginnen met een simpele bevraging: zoeken op _Sint Jansstraat 4 Groningen_. 

De waarde van de parameter `q` bevat de tekst waarop we willen zoeken. In dit geval het adres van het provinciehuis in Groningen.

Query parameters:
``` 
    q:     Sint Jansstraat 4 Groningen
```

Request:     
[https://geodata.nationaalgeoregister.nl/locatieserver/v3/free?q=Sint Jansstraat 4 Groningen](https://geodata.nationaalgeoregister.nl/locatieserver/v3/free?q=Sint%20Jansstraat%204%20Groningen)

:arrow_forward: Stuur bovenstaand request naar LocatieServer en bekijk het antwoord dat je terugkrijgt. @@ Ik wist niet waar ik dit specifiek moest plaatsen maar de de Locatieserver documentatie link, rechts op het scherm werkt niet. Verder is het een misschien een idee om de hele hoofdstuk meer Gelderland orientated te maken maar dat hebben jullie waarschijnlijk al overwogen. Verder wou ik ook zeggen dat ik mij afvroeg of de locatieserver standaard een beperking heeft van 10 resultaten?

Het eerste zoekresultaat is:

![](https://github.com/FrieseWoudloper/web-api-workshop/blob/master/img/pdok-01.png)

Om het iets overzichtelijker te maken, beperken we het aantal attributen in de uitvoer met de parameter `fl` en het aantal rijen met `rows`. @@ Wellicht dat je het verschil kunt uitleggen tussen fl en fq

Query parameters:
``` 
    q:     Sint Jansstraat 4 Groningen
    fl:    weergavenaam, type'
    rows:  5
```

Request:     
[https://geodata.nationaalgeoregister.nl/locatieserver/v3/free?q=Sint Jansstraat 4 Groningen&fl=weergavenaam, type&rows=5](https://geodata.nationaalgeoregister.nl/locatieserver/v3/free?q=Sint%20Jansstraat%204%20Groningen&fl=weergavenaam,%20type&rows=5)

:arrow_forward: Wat valt je op aan de zoekresultaten die je terugkrijgt? 

LocatieServer heeft vijf zoekresultaten teruggestuurd. Ieder resultaat heeft een score. Het resultaat met de hoogste score staat bovenaan. Het is een weg, en niet het adres waar we naar op zoek waren! Dat verschijnt pas als derde in de lijst. Hoe kan dat?

LocatieServer zoekt in meerdere bronregistraties op verschillende objecttypes. Als we - zoals in ons voorbeeld - niet specifiek aangeven in welke `bron` we willen zoeken of op welk `type`, kunnen we allerlei soorten objecten terugkrijgen.

Geldige waarden voor `bron` zijn:

* `BAG`: Basisregistratie Adressen en Gebouwen,
* `NWB`: Nationaal Wegen Bestand,
* `BAG/NWB`: BAG openbare ruimtes die gekoppeld zijn met NWB wegen,
* `DKK`: Digitale Kadastrale Kaart,
* `Bestuurlijke Grenzen`, @@ Dit mist een beschrijving
* `CBS`: Centraal Bureau voor de Statistiek,
* `HWH`: Het Waterschapshuis.

Geldige waarden voor `type` zijn:

* `provincie`,
* `gemeente`,
* `woonplaats`,
* `weg`,
* `postcode`,
* `adres`,
* `perceel`,
* `hectometerpaal`,
* `wijk`,
* `buurt`,
* `waterschapsgrens`,
* `appartementsrecht`.

Naast adressen komen er in ons zoekresultaat ook wegen en postcodes voor.

![](https://github.com/FrieseWoudloper/web-api-workshop/blob/master/img/pdok-02.png)

Met `fq` kunnen we een filter opgeven. Het standaard filter is `type:(gemeente OR woonplaats OR weg OR postcode OR adres)`. LocatieServer zoekt standaard dus naar gemeenten, woonplaatsen, wegen, postcodes en adressen. Door het filter aan te passen, kunnen we afdwingen dat LocatieServer alleen adressen teruggeeft in het zoekresultaat.

Query parameters:
``` 
    q:     Sint Jansstraat 4 Groningen 
    fl:    weergavenaam, buurtnaam, wijknaam, gemeentenaam, provincienaam, type, score
    fq:    type:adres AND bron:BAG
    rows:  1 
```

Request:     
[https://geodata.nationaalgeoregister.nl/locatieserver/v3/free?q=Sint Jansstraat 4 Groningen&fl=weergavenaam, buurtnaam, wijknaam, gemeentenaam, provincienaam, type, score&fq=type:adres AND bron:BAG&rows=1](https://geodata.nationaalgeoregister.nl/locatieserver/v3/free?q=Sint%20Jansstraat%204%20Groningen&fl=weergavenaam,%20buurtnaam,%20wijknaam,%20gemeentenaam,%20provincienaam,%20type,%20score&fq=type:adres%20AND%20bron:BAG&rows=1)

We kunnen `bron:BAG` ook weglaten. Dat maakt voor het zoekresultaat niet uit. De adressen die LocatieServer teruggeeft, komen namelijk per definitie uit de BAG.

## Geometrie 

Wat zijn de coördinaten van het adres dat LocatieServer heeft gevonden? Hiervoor raadplegen we het attribuut `centroide_ll` of `centroide_rd`. 

`centroide_ll` bevat een punt in het WGS84 coördinatenstelsel, `centroide_rd` in RD New. De geometrie is in [Well-Known Text (WKT)](https://en.wikipedia.org/wiki/Well-known_text_representation_of_geometry) formaat. 

Query parameters:
``` 
    q:     Sint Jansstraat 4 Groningen 
    fl:    weergavenaam, centroide_ll, centroide_rd, type
    fq:    type:adres
    rows:  1 
```

Request:     
[https://geodata.nationaalgeoregister.nl/locatieserver/v3/free?q=Sint Jansstraat 4 Groningen&fl=weergavenaam, centroide_ll, centroide_rd, type&fq=type:adres&rows=1](https://geodata.nationaalgeoregister.nl/locatieserver/v3/free?q=Sint%20Jansstraat%204%20Groningen&fl=weergavenaam,%20centroide_ll,%20centroide_rd,%20type&fq=type:adres&rows=1)

:arrow_forward: Kopieer de waarde van `centroide_ll` naar de [OpenStreetMap WKT Playground](https://clydedacruz.github.io/openstreetmap-wkt-playground/)    
:arrow_forward: Verifieer of we de juiste coördinaten terug hebben gekregen.

![](https://github.com/FrieseWoudloper/web-api-workshop/blob/master/img/pdok-14.png)

LocatieServer retourneert standaard alleen een centroïde. We kunnen echter ook de volledige geometrie opvragen. Voor woonplaatsen krijg je dan een vlak, en voor wegen een lijn. 

Query parameters:
``` 
    q:     Sint Jansstraat Groningen 
    fl:    weergavenaam, centroide_ll, centroide_rd, geometrie_ll, geometrie_rd, type
    fq:    type:weg
    rows:  1 
```

Request:     
[https://geodata.nationaalgeoregister.nl/locatieserver/v3/free?q=Sint Jansstraat Groningen&fl=weergavenaam, centroide_ll, centroide_rd, geometrie_ll, geometrie_rd, type&fq=type:weg&rows=1](https://geodata.nationaalgeoregister.nl/locatieserver/v3/free?q=Sint%20Jansstraat%20Groningen&fl=weergavenaam,%20centroide_ll,%20centroide_rd,%20geometrie_ll,%20geometrie_rd,%20type&fq=type:weg&rows=1)

:arrow_forward: Check de ligging van de Sint Jansstraat in [OpenStreetMap WKT Playground](https://clydedacruz.github.io/openstreetmap-wkt-playground/).

## Zoekresultaten vinden zonder exacte match

LocatieServer vindt ook resultaten zonder _exacte_ match, zoals in onderstaand voorbeeld. 

Query parameters:
``` 
    q:     St Jansstr 4 Groningen 
    fq:    type:adres
    rows:  1 
```

Request:     
[https://geodata.nationaalgeoregister.nl/locatieserver/v3/free?q=St Jansstr 4 Groningen&fq=type:adres&rows=1](https://geodata.nationaalgeoregister.nl/locatieserver/v3/free?q=St%20Jansstr%204%20Groningen&fq=type:adres&rows=1)

De score van het eerste zoekresultaat daalt weliswaar van 35.6 naar 29.31, maar ondanks dat de straatnaam is afgekort, vinden we nog steeds het juiste adres. 

## Zoeken op basis van postcode en huisnummer

We kunnen ook naar een adres zoeken op basis van postcode en huisnummer.

Query parameters:
``` 
    q:     9712JN 4 
    fl:    *
    fq:    type:adres
    rows:  1 
```

Request:     
[https://geodata.nationaalgeoregister.nl/locatieserver/v3/free?q=9712JN 4&fl=*&fq=type:adres&rows=1](https://geodata.nationaalgeoregister.nl/locatieserver/v3/free?q=9712JN%204&fl=*&fq=type:adres&rows=1)

## Zoeken binnen één provincie

Is er eigenlijk ook in Sint Jansstraat in Gelderland? Laten we dat eens uitzoeken.

Om aan te geven dat we alleen resultaten in Gelderland willen, breiden we de waarde van `q` uit met `provincienaam:Gelderland`.

Met `fq=type:weg` geven we aan dat we alleen op zoek zijn naar wegen.

Query parameters:
``` 
    q:     Sint Jansstraat AND provincienaam:Gelderland
    fl:    weergavenaam, type, provincienaam, score
    fq:    type:weg
```

Request:    
[https://geodata.nationaalgeoregister.nl/locatieserver/v3/free?q=Sint Jansstraat AND provincienaam:Gelderland&fl=weergavenaam, type, provincienaam, score&fq=type:weg](https://geodata.nationaalgeoregister.nl/locatieserver/v3/free?q=Sint%20Jansstraat%20AND%20provincienaam:Gelderland&fl=weergavenaam,%20type,%20provincienaam,%20score&type:weg)

Dit gaat niet goed! We krijgen weliswaar zoekresultaten terug, maar die liggen in Noord-Holland. Wat is er aan de hand?     
    
LocatieServer negeert het koppelteken in Gelderland en beperkt de zoekopdracht tot provincies met _Zuid_ <u>of</u> _Holland_ in de naam! Dit voorkomen we door de provincienaam tussen aanhalingstekens te plaatsen. @@ Dit hele gedeelte is niet meer van toepassing omdat Gelderland wel Jansstraat (zonder Sint) een aantal keren heeft.

Query parameters:
``` 
    q:     Sint Jansstraat AND provincienaam:"Gelderland"
    fl:    weergavenaam, type, provincienaam, score
    fq:    type:weg
```

Request:    
[https://geodata.nationaalgeoregister.nl/locatieserver/v3/free?q=Sint Jansstraat AND provincienaam:"Gelderland"&fl=weergavenaam, type, provincienaam, score&fq=type:weg](https://geodata.nationaalgeoregister.nl/locatieserver/v3/free?q=Sint%20Jansstraat%20AND%20provincienaam:%22Gelderland%22&fl=weergavenaam,%20type,%20provincienaam,%20score&fq=type:weg)

Er is dus géén Sint Jansstraat in Gelderland.

:arrow_forward: Probeer zelf uit te zoeken hoe vaak de woonplaatsnaam _Winsum_ voorkomt in Nederland.     
:arrow_forward: In welke provincie(s) ligt Winsum?     
:arrow_forward: Maak een request om alle gemeenten in de provincie Gelderland op te vragen.

## Zoeken met behulp van synoniemen

LocatieServer negeert leestekens, diakrieten en hoofdletters. Straatnamen kunnen worden ingekort en postcodes mogen wel of geen spatie hebben, het maakt LocatieServer niet uit. 

LocatieServer heeft nog meer handigheidjes. Voor een aantal woonplaatsen kent LocatieServer bijvoorbeeld synoniemen.

Query parameters:
``` 
    q:     woonplaatsnaam:"Den Bosch"
    fl:    weergavenaam, type
    fq:    type:woonplaats
```

Request:    
[https://geodata.nationaalgeoregister.nl/locatieserver/v3/free?q=woonplaatsnaam:"Den Bosch"&fl=weergavenaam, type&fq=type:woonplaats](https://geodata.nationaalgeoregister.nl/locatieserver/v3/free?q=woonplaatsnaam:%22Den%20Bosch%22&fq=type:woonplaats)

LocatieServer weet dus dat met _Den Bosch_ en _'s-Hertogenbosch_ dezelfde woonplaats wordt bedoeld.

:arrow_forward: Probeer nu zelf de woonplaatscode en coördinaten van Gelderlandplein 1 in Den Haag op te vragen uit de BAG. @@ Idem Dit hele gedeelte moet query en al bijgewerkt worden, inclusief de Postman request. De zin zou ik hetzelfde houden alleen ipv Den haag zet je dan Eindhoven neer en vervang je oude query in Postman met dit: https://geodata.nationaalgeoregister.nl/locatieserver/v3/free?q=straatnaam="Gelderlandplein" AND huis_nlt=1&fl=weergavenaam, type, woonplaatscode, centroide_ll&bron=bag

## Zoeken naar objecten in de buurt

We kunnen ook zoeken naar objecten in de buurt van een specifieke locatie, bijvoorbeeld naar de dichtstbijzijnde hectometerpaal. De hectometerpalen komen uit het Nationaal Wegen Bestand (NWB). De locatie specificeren we met `lat`en `lon`. 

In onderstaand voorbeeld zijn we op zoek naar een hectometerpaal langs de A7 vlak voor de stad Groningen.

Query parameters:
``` 
    fq:    type:hectometerpaal
    lat:   53.197
    lon:   6.525
    fl:    bron, hectometernummer, wegnummer, weergavenaam
    rows:  1
```

Request:    
[https://geodata.nationaalgeoregister.nl/locatieserver/v3/free?fq=type:hectometerpaal&lat=53.197&lon=6.525&fl=bron, hectometernummer, wegnummer, weergavenaam&rows=1](https://geodata.nationaalgeoregister.nl/locatieserver/v3/free?fq=type:hectometerpaal&lat=53.197&lon=6.525&fl=bron,%20hectometernummer,%20wegnummer,%20weergavenaam&rows=1)

:arrow_forward: Verifieer op [HMpaal.nl](http://www.HMpaal.nl) of we de juiste hectometerpaal hebben gevonden.
>Let op: het hectometerpunt in het zoekresultaat is uitgedrukt als het aantal _hectometers_ vanaf het (fictieve) nulpunt. In ons geval is dat knooppunt Zaandam. Op HMpaal.nl moeten we het aantal _kilometers_ vanaf het nulpunt opgeven! @@ Maak duidelijk dit je hier in het query resultaat een komma voor het laatste getal moet toevoegen voordat je het gebruikt voor HMpaal.nl. Heb je trouwens express de locatie gekozen van de Rijks ict Noord meetup? :)

![](https://github.com/FrieseWoudloper/web-api-workshop/blob/master/img/pdok-06.png)

   
:arrow_forward: Vraag de tien wegen op die het dichtst bij het Binnenhof liggen (`lat=52.080`, `lon=4.313`). @@ dit komt op meerdere plaatsen in de workshop voor maar ik heb er vaak last van dat ik denk dat mijn queries kloppen en dan kijk ik naar Postman en dan snap ik eigenlijk niet waarom mijn query niet werkt. hier is het bv deze query: https://geodata.nationaalgeoregister.nl/locatieserver/v3/free?fq=type:weg&lat=52.080&lon=4.313&fl=bron,%20wegnummer,%20weergavenaam&rows=1

![](https://upload.wikimedia.org/wikipedia/commons/thumb/e/e4/Guicciardini_Binnenhof.jpg/800px-Guicciardini_Binnenhof.jpg)    
_Het Binnenhof, circa 1600, door Lodovico Guicciardini._

> Sinds vorig jaar heeft LocatieServer ook een _reverse_ geocoder. We kunnen de laatste twee vragen ook hiermee beantwoorden. Het zoekresultaat bevat dan ook de afstand van het punt tot het gevonden object. Meer informatie over de reverse geocoder vind je in de [API documentatie](http://geodata.nationaalgeoregister.nl/locatieserver/revgeo).

## Toepassingen van de free service

Voorbeelden van het gebruik van de free service van LocatieServer:
* [PDOK BAG Geocoder plugin](http://plugins.qgis.org/plugins/pdokbaggeocoder/) voor QGIS
* [PDOK services plugin](https://plugins.qgis.org/plugins/pdokservicesplugin/) voor QGIS
* [PDOKLocatieServer template](https://hub.safe.com/templates/pdoklocatiserver) voor FME Desktop van [Itay Bar-on](https://www.linkedin.com/in/etlsolution/)
* [Excel-bestand voor geocoderen](https://www.pleio.nl/file/download/57897511) van [Jeroen Baltussen](https://www.linkedin.com/in/jeroenbaltussen/)
* [Excel E-Maps PDOK](https://www.element.nl/2017/08/17/pdok-kaart-excel-e-maps/)
* [nlgeocoder package](https://cran.r-project.org/web/packages/nlgeocoder/index.html) voor R


:arrow_right: Ga door naar het deel over de [[suggest en lookup]] services van LocatieServer.