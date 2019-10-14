In deze workshop gaan we aan de slag met gegevens uit de [Landbouw directory](https://gisserver.gelderland.nl/services/rest/services/Landbouw).     

Als je hierin kijkt zul je vier _services_ zien staan.  Hierin kunnen meerdere kaartlagen of _layers_ staan. In de beschrijving van een service kun je zien tot welke _layers_ de service toegang verleent. 


:arrow_forward: Bekijk welke layers er in de landbouw services staan: https://gisserver.gelderland.nl/services/rest/services/Landbouw

Laten we aan de slag gaan met deze gegevens.

In deze oefening gaan we de layer met gegevens over de  emissiepunt stallen  bevragen. In deze layer staan gegevens per stal volgens het Rav (Regeling ammoniak en veehouderij) van Rijkswaterstaat.

Hierin vinden we de emissiefactoren voor de berekening van de ammoniakemissie van een dierenverblijf, inclusief de emissie van de mest die in het dierenverblijf aanwezig is. 

Meer infomatie over Rav:

* https://zoek.officielebekendmakingen.nl/stcrt-2017-69963.html
* https://www.infomil.nl/onderwerpen/landbouw/stalsystemen/emissiefactoren-per/

In de [Lb_Veehouderij_emissiepunt](https://gisserver.gelderland.nl/services/rest/services/Landbouw/Lb_Veehouderij_emissiepunt/MapServer) mapservice zit maar één layer met de layer ID: 0.

:arrow_forward: Verifieer het ID en vind de naam van de layer, door de URL van Lb_Veehouderij_emissiepunt MapServer te openen. 


We willen alleen maar gegevens opvragen, en geen wijzigingen doorvoeren. We willen een query doen. De _operation_ die we willen uitvoeren is een `query`.


De URL voor onze requests wordt dan uiteindelijk:     
https://gisserver.gelderland.nl/services/rest/services/Landbouw/Lb_Veehouderij_emissiepunt/MapServer/0/query
> Merk op de dat de URL van Veehouderij emissiepunten service is uitgebreid met het ID van de laag en de operation die we op deze laag willen uitvoeren!


Voor een geldig request, moeten we aan de URL ook nog query parameters toevoegen. 

Hierna volgt een aantal voorbeelden van requests. Je kunt de requests in de browser, maar ook in Postman uitvoeren.


## Gegevens opvragen

Met ons eerste request vragen we de attributen van de eerste 25 _features_ in de layer op. Een feature is een object, vergelijkbaar met een rij in een tabel.

De geometrie willen we in GeoJSON formaat. GeoJSON is een handig, omdat veel software er standaard ondersteuning voor biedt. Dat scheelt een hoop gedoe met ingewikkelde conversies.

Voor deze bevraging breiden we de request URL uit met vijf parameters: `where`, `outFields`, `geometryPrecision`, `resultRecordCount` en `f`.

Met de `where` parameter kunnen we features filteren. De parameter is verplicht. Als we alle features willen, geven we de waarde `1=1` op. 

Attributen selecteren we met de `outFields` parameter. Met een wildcard (`*`) krijgen we alle attributen.

Met `geometryPrecision` bepalen we het aantal decimalen van de geometrie. Door deze waarde kleiner te maken, bijvoorbeeld 5, krijgen we een minder groot bestand terug. De default waarde is 15. Dit komt neer op een precisie hoger dan 110 microns! Dit is [behoorlijke overkill](https://gis.stackexchange.com/questions/8650/measuring-accuracy-of-latitude-and-longitude). Het is daarom een goede gewoonte de `geometryPrecision` wat omlaag te schroeven.  

We beperken het aantal features in het antwoord van de service met `resultRecordCount`.

De `f` parameter gebruiken we voor het specificeren van het formaat waarin de service de gegevens retourneert. Geldige waarden zijn bijvoorbeeld `html`, `json` en `geojson`.

Query parameters:    

```
    where:                 1=1	
    outFields:             *
    geometryPrecision      5 
    resultRecordCount      25
    f:                     geojson
```

Het request wordt dan:    
[https://gisserver.gelderland.nl/services/rest/services/Landbouw/Lb_Veehouderij_emissiepunt/MapServer/0/query?where=1=1&outFields=*&geometryPrecision=5&resultRecordCount=25&f=geojson](https://gisserver.gelderland.nl/services/rest/services/Landbouw/Lb_Veehouderij_emissiepunt/MapServer/0/query?where=1=1&outFields=*&geometryPrecision=5&resultRecordCount=25&f=geojson)

> De URL van een request heeft een vaste structuur: de URL van de service uitgebreid met het layer id en de operation (meestal query), dan een vraagteken gevolgd door de query parameters met hun waarden. Wanneer er meerdere query parameters zijn, worden ze gescheiden door een ampersand (&).

:arrow_forward: Vraag de emissiegegevens van de eerste 25 stallen in de dataset op.

:arrow_forward: Kopieer de GeoJSON die de service retourneert naar http://geojson.io en bekijk het resultaat.  

> We hebben de eerste 25 stallen in de dataset opgevraagd, maar in de kaart zien we minder dan 25 markers. Hoe kan dat?    
> Open het tabblad _Table_ op geojson.io en bekijk de gegevens in de kolommen `adres`, `dieraantal` en `herkomst_xy`.    
> Als locatie van de stal wordt meestal het middelpunt van het bedrijf genomen. Een bedrijf heeft vaak meer dan één stal. Die stallen komen in de kaart op elkaar te liggen. geojson.io is maar een hele simpele kaartviewer en kan daar niet goed mee overweg. Als je op een marker klikt, krijg je alleen de informatie van de laatste stal in de dataset op die locatie te zien. 

## Rav code, dieraantallen en emissiefactoren per stal

Stel dat we alleen maar een overzicht willen hebben van de emissiefactoren en dieraantallen per stal en helemaal niet geïnteresseerd zijn in de andere attributen, ook niet de geometrie. Wat wordt dan het request? 

We gebruiken de `outFields` parameter om aan te geven in welke attributen we geïnteresseerd zijn. 

In de response op het vorige request kunnen we nagaan welke attributen de layer heeft. We kunnen ook de [beschrijving van de layer](https://gisserver.gelderland.nl/services/rest/services/Landbouw/Lb_Veehouderij_emissiepunt/MapServer/0) in de services directory raadplegen.

Door voor de parameter `returnGeometry` de waarde `false` te specificeren, geven we aan dat we geen geometrie willen. Ook kunnen we dan de parameter `geometryPrecision` weer weghalen.

Voor de parameter `f` kiezen we in dit geval `json` of `pjson`. In beide gevallen krijg je hetzelfde JSON bestand. `pjson` staat echter voor 'pretty' JSON en is beter leesbaar.

Query parameters:
```
    where:             1=1    
    outFields:	       ravcode_orig,omschrijving_stalsysteem,dieraantal,nh3_factor,nge_factor	
    returnGeometry:    false	
    f:                 pjson
```
Request:    
[https://gisserver.gelderland.nl/services/rest/services/Landbouw/Lb_Veehouderij_emissiepunt/MapServer/0/query?where=1=1&outFields=ravcode_orig,omschrijving_stalsysteem,dieraantal,nh3_factor,nge_factor&f=pjson&returnGeometry=false](https://gisserver.gelderland.nl/services/rest/services/Landbouw/Lb_Veehouderij_emissiepunt/MapServer/0/query?where=1=1&outFields=ravcode_orig,omschrijving_stalsysteem,dieraantal,nh3_factor,nge_factor&f=pjson&returnGeometry=false)

:arrow_forward: Vraag de Rav informatie per stal op. 

> Zoek ook eens een paar Rav codes op in de lijst van Rijkswaterstaat https://www.infomil.nl/onderwerpen/landbouw/stalsystemen/emissiefactoren-per/

## Heel veel kippen & kuikens!?

Alle stallen van Gelderland samen, zijn heel veel features! Laten we onze vraag eens wat scherper gaan stellen. Welke stallen hebben meer dan 10.000 dieren? 
We kunnen ons vorige request uitbreiden met het dieraantal dat hoger ligt dan 10.000. 

Query parameters:
```
    where:             dieraantal > 10000    
    outFields:	       ravcode_orig,omschrijving_stalsysteem,dieraantal,nh3_factor,nge_factor	
    returnGeometry:    false
    f:                 pjson
```

Request: 
[https://gisserver.gelderland.nl/services/rest/services/Landbouw/Lb_Veehouderij_emissiepunt/MapServer/0/query?where=dieraantal > 10000&outFields=ravcode_orig,omschrijving_stalsysteem,dieraantal,nh3_factor,nge_factor&f=pjson&returnGeometry=false](https://gisserver.gelderland.nl/services/rest/services/Landbouw/Lb_Veehouderij_emissiepunt/MapServer/0/query?where=dieraantal%20%3E%2010000&outFields=ravcode_orig,omschrijving_stalsysteem,dieraantal,nh3_factor,nge_factor&f=pjson&returnGeometry=false)

:arrow_forward: Vraag de stallen op met meer dan 10000 dieren! 

> Welke dieren worden er in deze aantallen gehouden? Zoek de Rav code op. 

## Top 3 grootse stallen 

Welke stallen hebben het meeste dieren, en in welke plaats en gemeente staan deze stallen. We kunnen dit in twee stappen achterhalen: 
1. Sorteer de dataset aflopend op dieraantal.
1. Selecteer alleen de eerste drie rijen.

Met de `orderByFields` parameter geven we aan op welk attribuut we willen sorteren. Dat kan oplopend (`ASC`) of aflopend (`DESC`).    

Het aantal rijen dat de service retourneert, beperken we met de parameter `resultRecordCount`.    

Query parameters:
```
    where:             1=1
    outFields: 	       gemeente,plaats,dieraantal,ravcode_orig,omschrijving_stalsysteem
    returnGeometry:    false
    orderByFields:     dieraantal DESC
    resultRecordCount: 3
    f:	               pjson
```	
Request:    
[https://gisserver.gelderland.nl/services/rest/services/Landbouw/Lb_Veehouderij_emissiepunt/MapServer/0/query?where=1=1&f=pjson&outFields=gemeente,plaats,dieraantal,ravcode_orig,omschrijving_stalsysteem&returnGeometry=false&orderByFields=dieraantal DESC&resultRecordCount=3](https://gisserver.gelderland.nl/services/rest/services/Landbouw/Lb_Veehouderij_emissiepunt/MapServer/0/query?where=1=1&f=pjson&outFields=gemeente,plaats,dieraantal,ravcode_orig,omschrijving_stalsysteem&returnGeometry=false&orderByFields=dieraantal%20DESC&resultRecordCount=3)


:arrow_forward: Bepaal de top 3 met de meeste dieren per stal.

:arrow_forward: Pas het request zo aan dat je het gehele adres van de stal kan achterhalen. Tip: Breid de `outFields` uit.  

## Top 3 meeste uitstoot ammoniak & fijnstof

Het aantal dieren zegt natuurlijk nog niet zo veel. Zoals je ziet hebben de vleeskuikens (Rav code E5.10) veel minder uitstoot in ammoniak per dier dan bijvoorbeeld één koe: 

| Rav Code | dier | ammoniak | 	geur | 	fijnstof |
|-------   |------| ---------|-------|-----------|
| E5.10 | Vleeskuiken overdekte uitloop | 	0,035 | 	0,33 	| 22 |
| A1.2 |  Melk koe  loopstal | 0,2 	| niet vastgesteld | 	148 |

Laten we de top 3 gaan opvragen van stallen met de meeste fijnstof en meeste ammoniak uitstoot. Dit betekend dat we het dieraantal maal de factor van fijnstof uitstoot moeten pakken. Als we naar de service omschrijving kijken dan zien we dat het attribuut `fijnstofem_factor` en `nge_factor` ook beschikbaar zijn. 

Dit worden twee requests, één voor fijnstof en één voor ammoniak. 

Query parameters:    
```
    where:             1=1
    outFields: 	       gemeente,plaats,dieraantal,ravcode_orig,omschrijving_stalsysteem
    returnGeometry:    false
    orderByFields:     dieraantal * fijnstofem_factor DESC
    resultRecordCount: 3
    f:	               pjson
```	

Request: 
[https://gisserver.gelderland.nl/services/rest/services/Landbouw/Lb_Veehouderij_emissiepunt/MapServer/0/query?where=1=1&f=pjson&outFields=gemeente,plaats,ravcode_orig,dieraantal,fijnstofem_factor,omschrijving_stalsysteem&returnGeometry=false&orderByFields=dieraantal * fijnstofem_factor DESC&resultRecordCount=3](https://gisserver.gelderland.nl/services/rest/services/Landbouw/Lb_Veehouderij_emissiepunt/MapServer/0/query?where=1=1&f=pjson&outFields=gemeente,plaats,ravcode_orig,dieraantal,fijnstofem_factor,omschrijving_stalsysteem&returnGeometry=false&orderByFields=dieraantal%20*%20fijnstofem_factor%20DESC&resultRecordCount=3)

:arrow_forward: Vraag de 3 stallen met de meeste fijnstof uitstoot op. 

:arrow_forward: Verander nu zelf het request om de top 3 met de meeste ammoniak uitstoot op te vragen. 

> Zie je het verschil in diersoort? 

## Paarden, diercategorie K

Stel je bent alleen geïnteresseerd in paarden. Hoe vragen we deze gegevens op maar dan alleen voor paardenstallen? 

De Rav code voor paarden begin met de letter K. We moeten dus in het veld met Rav code de tekst doorzoeken of deze begint met de letter K. We gebruiken de `where` parameter om een filter op te zetten. 

Een tekst doorzoeken of matchen heet een `string function`. 

Als we zouden zeggen: `ravcode_orig = 'K'` dan krijgen we 0 resultaten terug. Omdat de Rav code niet precies alleen de letter 'K' is, maar veel langer. Een `=` vergelijking moet precies matchen aan allebeide kanten van het teken. 

In plaats daarvan kunnen we gebruiken: `ravcode_orig LIKE 'K%'`. Met `LIKE` doen we een gedeeltelijke match en de `%` is een `wildcard`. Na de letter 'K' mag er alles staan: één karakter, honderd karakters of geen karakter. 

Zou je precies Rav codes willen zoeken die 3 karakters lang zijn dan kan je de wildcard: `_` gebruiken. `_` staat voor presies één karakter. De filter wordt dan `racvode_orig LIKE 'K___' `

Query parameters: 

```
    where:             ravcode_orig LIKE 'K%'
    outFields: 	       gemeente,plaats,dieraantal,ravcode_orig,omschrijving_stalsysteem
    returnGeometry:    false
    f:	               pjson
```	

Request:
[https://gisserver.gelderland.nl/services/rest/services/Landbouw/Lb_Veehouderij_emissiepunt/MapServer/0/query?outFields=ravtabel_org,ravcode_orig,omschrijving_stalsysteem,dieraantal,nh3_factor,nge_factor&f=pjson&returnGeometry=false&where=ravcode_orig LIKE 'K%'](https://gisserver.gelderland.nl/services/rest/services/Landbouw/Lb_Veehouderij_emissiepunt/MapServer/0/query?outFields=ravtabel_org,ravcode_orig,omschrijving_stalsysteem,dieraantal,nh3_factor,nge_factor&f=pjson&returnGeometry=false&where=ravcode_orig%20LIKE%20%27K%%27)

:arrow_forward: Vraag alle stallen op met paarden. 


## Totaal aantal paarden in Gelderland 

Hoeveel paarden zijn er in totaal in Gelderland? Ook deze vraag kunnen we beantwoorden met één enkel request. Hierbij maken we gebruik van de parameter `outStatistics`.


Met de parameter `outStatistics` kun je statistieken opvragen. Per statistiek geven we aan:
* het type statistiek (bijvoorbeeld `max`, `count` of `sum`), 
* het attribuut waarvoor de statistiek berekend moet worden en 
* het attribuut waarin het resultaat van de berekening opgeslagen wordt.

Query parameters:    
```
    where:              ravcode_orig LIKE 'K%'
    outStatistics:      [{"statisticType":"sum",       
                         "onStatisticField":"dieraantal",      
                         "outStatisticFieldName":"tot_aantal_paarden"}]
    f:                  pjson
```	

Request:
[https://gisserver.gelderland.nl/services/rest/services/Landbouw/Lb_Veehouderij_emissiepunt/MapServer/0/query?where=ravcode_orig LIKE 'K%'&outStatistics=[{"statisticType":"sum","onStatisticField":"dieraantal","outStatisticFieldName":"tot_aantal_paarden"}]&f=pjson](https://gisserver.gelderland.nl/services/rest/services/Landbouw/Lb_Veehouderij_emissiepunt/MapServer/0/query?where=ravcode_orig%20LIKE%20%27K%%27&outStatistics=[{%22statisticType%22:%22sum%22,%22onStatisticField%22:%22dieraantal%22,%22outStatisticFieldName%22:%22tot_aantal_paarden%22}]&f=pjson) 

:arrow_forward: Vraag het totaal aantal paarden in Gelderland op. 

>Het request wordt al best lang en knap ingewikkeld! Als je de bevragingen nog niet in Postman uitvoert, kun je dat vanaf dit punt misschien beter wel doen. 

## Geometrie in RD New 

Wanneer we `f=geojson` specificeren, wordt geometrie automatisch in het WGS84 (EPSG:4326) coördinatenstelsel geretourneerd. 

We kunnen een ander coördinatenstelsel opgeven met de `outSR` parameter, bijvoorbeeld het [Rijksdriehoekstel](https://nl.wikipedia.org/wiki/Rijksdriehoeksco%C3%B6rdinaten). Als parameterwaarde geven we dan de EPSG-code van het Rijksdriehoekstel op (EPSG:28992).    

Query parameters:    
```
    where:             ravcode_orig LIKE 'K%'
    outSR:             28992
    returnGeometry:    true
    f:                 geojson
    geometryPrecision  5
```	
Request:    
[https://gisserver.gelderland.nl/services/rest/services/Landbouw/Lb_Veehouderij_emissiepunt/MapServer/0/query?outFields=ravtabel_org,ravcode_orig,omschrijving_stalsysteem,dieraantal,nh3_factor,nge_factor&f=geojson&returnGeometry=true&where=ravcode_orig LIKE 'K%'&geometryPrecision=5&outSR=28992](https://gisserver.gelderland.nl/services/rest/services/Landbouw/Lb_Veehouderij_emissiepunt/MapServer/0/query?outFields=ravtabel_org,ravcode_orig,omschrijving_stalsysteem,dieraantal,nh3_factor,nge_factor&f=geojson&returnGeometry=true&where=ravcode_orig%20LIKE%20%27K%%27&geometryPrecision=5&outSR=28992)

:arrow_forward: Vraag de punt locaties van paarden stallen op in  Rijksdriehoekscoördinaten.

In deze oefening hebben we gezien dat het vrij eenvoudig is met de ArcGIS REST API - als je maar weet hoe je het request moet samenstellen.

In de volgende oefening maken we het iets ingewikkelder.     
:arrow_right: Ga door naar [[Verkeers Ongevallen]].