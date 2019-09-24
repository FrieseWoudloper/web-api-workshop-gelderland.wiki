In het volgende deel van de workshop zijn we op zoek naar informatie over ongevallen in Gelderland. Ook hiervoor kunnen we een van de GIS services raadplegen, namelijk het ongevallen archief.
 
De request URL is als volgt opgebouwd: `[URL service]/[layer ID]/[operation]`.     

De service waar informatie over de ongevallen te vinden is staat in https://gisserver.gelderland.nl/services/rest/services/Infra 

> Zie je dat we nu in een ander deel van de services directory zitten?

:arrow_forward: Zoek in de service beschrijving naar de service InVkMo_Ongevallen_Archief en noteer welke laag ID er beschikbaar is. 


We willen alleen maar gegevens opvragen, niets wijzigen. Vandaar dat we voor `operation` opnieuw de waarde `query` kiezen.

:arrow_forward: Bedenk wat de volledige request URL is voor het bevragen van de layer met ongevallen.

We hebben nu de request URL achterhaald. Nu de juiste query parameters nog!    

>Je kunt ook de ArcGIS REST API documentatie raadplegen voor meer informatie over de [beschikbare query parameters](https://developers.arcgis.com/rest/services-reference/query-feature-service-layer-.htm#GUID-62EE7495-8688-4BD0-B433-89F7E4476673).

## Attribuutgegevens in JSON 

Laten we beginnen met een eenvoudig request: Vraag alle attribuutgegevens op in JSON formaat.
We gebruiken ook de `returnDistinctValues` parameter hier om enkel unieke features output te krijgen. 

Query parameters:    

```
    where:             1=1 	
    outFields:         *
    returnGeometry:    false
    f:                 pjson
    returnDistinctValues: true	
```
Request:
[https://gisserver.gelderland.nl/services/rest/services/Infra/InVkMo_Ongevallen_Archief/MapServer/0/query?where=1=1&outFields=*&returnGeometry=false&f=pjson&returnDistinctValues=true](https://gisserver.gelderland.nl/services/rest/services/Infra/InVkMo_Ongevallen_Archief/MapServer/0/query?where=1=1&outFields=*&returnGeometry=false&f=pjson&returnDistinctValues=true)

Tot zo ver niets nieuws onder de zon. Of toch wel?   

:arrow_forward: Ga naar het einde van het JSON bestand om te zien hoeveel ongevallen er zijn geweest in Gelderland. 


Daar zie je staan:

```
    "exceededTransferLimit": true
```

Merk bovendien op dat voor het laatste ongeval in het JSON bestand geldt: `OBJECTID = 1000`.


Wat is er aan de hand?     
Er is een limiet aan het aantal features dat de ongevallen service per request teruggeeft. In dit geval is dat 1000. Het antwoord van de server bevat dus niet alle features in de layer!     
Wat is dan het totaal aantal features in de layer?   

# Totaal aantal ongevallen

Met `returnCountOnly=true` vragen we het aantal features op dat voldoet aan de query die we hebben gespecificeerd in ons request. We krijgen dan maar één getal terug, en niet de features zelf.

Query parameters:    

```
    where:             1=1 	
    returnCountOnly:   true
    f:                 pjson	
```

request:
[https://gisserver.gelderland.nl/services/rest/services/Infra/InVkMo_Ongevallen_Archief/MapServer/0/query?where=1=1&returnCountOnly=true&f=pjson](https://gisserver.gelderland.nl/services/rest/services/Infra/InVkMo_Ongevallen_Archief/MapServer/0/query?where=1=1&returnCountOnly=true&f=pjson)

Er zijn méér dan 500.000 ongevallen geregistreerd! 

Hoe kunnen we dan alle features opvragen als de service er nooit meer dan 1000 per request retourneert?     

Dat doen we door _paginering_ toe te passen: we maken meerdere requests, waarmee we steeds een ander deel van de features in de layer opvragen, totdat we ze allemaal hebben.


## Paginering

Voor paginering maken we gebruik van de parameters `orderByFields`, `resultOffset` en `recordCount`.   

Met `orderByFields` sorteren we de features op `OBJECTID`. Dit is de standaardinstelling. We kunnen de parameter dus ook weglaten.    

Daarna geven we met `resultOffset` aan wat het volgnummer is van de eerste feature die opgehaald moet worden.    

Met `recordCount` specificeren we hoeveel features het request maximaal retourneert. Bij paginering is dit meestal gelijk aan het maximum aantal features dat de service retourneert.

Laten we nu een request samenstellen dat de volgende batch ophaalt uit de layer met grote daken. Het gaat om de daken met `OBJECTID=1001` tot en met `OBJECTID=2000`.


Query parameters:    

```
    where:             1=1 	
    outFields:         *
    returnGeometry:    false
    orderByFields:     OBJECTID
    resultOffset:      1000
    recordCount:       1000
    f:                 pjson	
```

request:
[https://gisserver.gelderland.nl/services/rest/services/Infra/InVkMo_Ongevallen_Archief/MapServer/0/query?where=1=1&f=pjson&outFields=*&returnGeometry=false&orderByFields=OBJECTID&resultOffset=1000&recordCount=1000](https://gisserver.gelderland.nl/services/rest/services/Infra/InVkMo_Ongevallen_Archief/MapServer/0/query?where=1=1&f=pjson&outFields=*&returnGeometry=false&orderByFields=OBJECTID&resultOffset=1000&recordCount=1000)


:arrow_forward: Voer bovenstaand request uit en vraag de tweede batch van duizend ongevallen in de layer op.

:arrow_forward: Verifieer dat voor het eerste ongeval in het geretourneerde JSON bestand geldt: `OBJECTID = 1001`.

:arrow_forward: Achterhaal de waarde van `exceededTransferLimit` in het antwoord van de server. Wat kun je hieruit afleiden?

`exceededTransferLimit=true` betekent dat we nog niet bij de laatste feature zijn. Als we `resultOffset` steeds met 1000 ophogen, vragen we pas bij `resultoffset=19000` de laatste feature op. Het key-value pair `exceededTransferLimit=true` komt dan niet meer voor in het JSON bestand dat de service retourneert. @@ Dit tekst klopt niet. Als er 514404 features in totaal zijn dan moet resultOffset op 513404 staan.

>Ontwikkelaars kunnen hier slim gebruik van maken. Door te checken op de aanwezigheid van `exceededTransferLimit=true` in het antwoord van de service, kunnen ze snel en eenvoudig vaststellen of er meer requests nodig zijn om alle features op te halen die voldoen aan de query.

:arrow_forward: Pas de waarden van de query parameters in het laatste request aan, zodat de laatste 500 features uit de layer worden opgehaald.     

:arrow_forward: Komt de key `exceededTransferLimit` nog voor in het antwoord van de service?

## Eerste en laatste ongeval

Wat is het eerste en laatste ongeval dat staat geregistreerd?

Query parameters:    

```
    where:             1=1 	
    outStatistics:     [{"statisticType":"max", 
                         "onStatisticField":"datum", 
                         "outStatisticFieldName":"laatste"},
                        {"statisticType":"min", 
                         "onStatisticField":"datum", 
                         "outStatisticFieldName":"eerste"}]
    f:                 pjson	
```
request:
[https://gisserver.gelderland.nl/services/rest/services/Infra/InVkMo_Ongevallen_Archief/MapServer/0/query?where=1=1&f=pjson&outStatistics=[{"statisticType":"max", "onStatisticField":"datum","outStatisticFieldName":"laatste"},{"statisticType":"min", "onStatisticField":"datum", "outStatisticFieldName":"eerste"}]](https://gisserver.gelderland.nl/services/rest/services/Infra/InVkMo_Ongevallen_Archief/MapServer/0/query?where=1=1&f=pjson&outStatistics=[{%22statisticType%22:%22max%22,%22onStatisticField%22:%22datum%22,%22outStatisticFieldName%22:%22laatste%22},{%22statisticType%22:%22min%22,%22onStatisticField%22:%22datum%22,%22outStatisticFieldName%22:%22eerste%22}])

## Aantal ongevallen per gemeente 

Met de parameter `outStatistics` kun je aangeven dat je een telling (`count`) op een bepaald attribuut wilt. `OBJECTID` is een verplicht attribuut. Het is altijd gevuld en daarom geschikt om onze telling op te baseren.    

Door in `groupByFieldsForStatistics` het attribuut `gemeente` op te nemen, geeft de service een telling per gemeente terug.     

Query parameters:    
```
    where:                      1=1
    outStatistics:              [{"statisticType":"count",       
                                 "onStatisticField":"OBJECTID",      
                                 "outStatisticFieldName":"aantal_ongevallen"}]
    groupByFieldsForStatistics: gemeente				 
    f:                          pjson
```	
request:
[https://gisserver.gelderland.nl/services/rest/services/Infra/InVkMo_Ongevallen_Archief/MapServer/0/query?where=1=1&f=pjson&outStatistics=[
{"statisticType":"count", "onStatisticField":"OBJECTID", "outStatisticFieldName":"aantal_ongevallen"}]&groupByFieldsForStatistics=gemeente 
](https://gisserver.gelderland.nl/services/rest/services/Infra/InVkMo_Ongevallen_Archief/MapServer/0/query?where=1=1&f=pjson&outStatistics=%20[{%22statisticType%22:%22sum%22,%22onStatisticField%22:%22slachtoffers%22,%22outStatisticFieldName%22:%22aantal_slachtoffers%22}]&groupByFieldsForStatistics=gemeente) @@ De link lijkt aantal ongelukken te tonen maar als je erop klikt (en ook hier in edit kijkt, gaat het om een request die de aantal slachtoffers naar voren haalt.

:arrow_forward: Bepaal het aantal ongevallen per gemeente door bovenstaand request uit te voeren.

:arrow_forward: Pas het request aan, zodat het  aantal slachtoffers per gemeente opgevraagd wordt.
<!-- 

 [{"statisticType":"sum",       
"onStatisticField":"slachtoffers",      
"outStatisticFieldName":"aantal_slachtoffers"}] -->
## Op welke dag van de week de meeste ongevallen?

Het request van de vorige keer kunnen we snel aanpassen om bijvoorbeeld het aantal ongevallen per dag van de week te bekijken, of bij welke weg beheerder de meeste ongevallen gebeuren. 

:arrow_forward: Pas het vorige request aan met `dag` en `beheerder` 

:arrow_forward: Zijn er nog meer atributen die je intersant lijken om te onderzoeken? Kijk goed naar de layer beschrijving om er achter te komen wat er allemaal mogelijk is. 

https://gisserver.gelderland.nl/services/rest/services/Infra/InVkMo_Ongevallen_Archief/MapServer/0

:arrow_forward: Pas het request aan zodat je alleen de ongevallen mee telt waarbij dodelijke slachtoffers zijn gevallen. Hint: Dit doe je door een filter toe te voegen bij `where` 

## Aantal slachtoffers binnen één kilometer van het Provinciehuis. 

Hoeveel slachtoffers zijn er gevallen in het verkeer binnen een straal van één kilometer van het provinciehuis?

Ook dit is een voorbeeld van een ruimtelijke analyse die we met een request kunnen laten uitvoeren.

We specificeren de locatie van het provinciehuis met behulp van de parameters `geometryType`, `geometry` en `inSR`.

De straal van de cirkel waarbinnen we willen zoeken, geven we op in de parameterwaarde voor `distance`. 

`units` bevat de eenheid waarin de straal is gedefinieerd. In ons voorbeeld zijn dat meters.


Query parameters:    
```
    where:                      1=1
    geometryType:               esriGeometryPoint
    geometry:                   5.909874, 51.977101 
    inSR:                       4326
    distance:                   1000
    units:                      esriSRUnit_Meter
    f:                          geojson
```
request:
[https://gisserver.gelderland.nl/services/rest/services/Infra/InVkMo_Ongevallen_Archief/MapServer/0/query?where=1=1&geometryType=esriGeometryPoint&f=geojson&geometry=5.9098,51.9771&inSR=4326&distance=1000&units=esriSRUnit_Meter](https://gisserver.gelderland.nl/services/rest/services/Infra/InVkMo_Ongevallen_Archief/MapServer/0/query?where=1=1&geometryType=esriGeometryPoint&f=geojson&geometry=5.9098,51.9771&inSR=4326&distance=1000&units=esriSRUnit_Meter)


:arrow_forward: Voer bovenstaand request uit en controleer het resultaat op de website http://geojson.io.


Tot zover het deel van de workshop over de ArcGIS REST API. Tot nu toe hebben we de API alleen gebruikt voor het opvragen van gegevens en het uitvoeren van eenvoudige analyses. Maar de API kan veel meer. We kunnen ook gegevens wijzigen, meer complexe analyses uitvoeren, locaties geocoderen en beheertaken uitvoeren. Raadpleeg voor meer informatie de [ArcGIS REST API documentatie](https://developers.arcgis.com/documentation/core-concepts/rest-api/).

:arrow_right: Ga door naar het volgende onderdeel van de workshop over de [[PDOK LocatieServer]].