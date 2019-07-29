## Suggest service voor interactief zoeken

De suggest service geeft ons de mogelijkheid om de gebruikersvriendelijkheid van web applicaties te verbeteren. Met de service kunnen we een gebruiker die een zoekterm intypt namelijk interactief suggesties geven. In onderstaande afbeelding zien we een voorbeeld. 

![](https://github.com/FrieseWoudloper/web-api-workshop/blob/master/img/pdok-11.png)

:arrow_forward: Open de [PDOK-viewer](https://www.pdok.nl/viewer/) en probeer het zelf uit met een willekeurige zoekopdracht.

## Suggesties bij het zoeken naar een adres

Laten we opnieuw op zoek gaan naar _Sint Jansstraat 4 Groningen_, maar ditmaal met behulp van de suggest service.

Query parameters:
``` 
    q:     Jan
```

Request:     
[https://geodata.nationaalgeoregister.nl/locatieserver/v3/suggest?q=Jan](https://geodata.nationaalgeoregister.nl/locatieserver/v3/suggest?q=Jan)

In het zoekresultaat zien we woonplaatsen en wegen staan. We kunnen dezelfde parameters als bij de free service gebruiken om nauwkeuriger aan te geven wat voor type objecten we terug willen krijgen.

We kunnen bijvoorbeeld alleen zoeken op adressen:

Query parameters:
``` 
    q:     Jan
    fq:    type:adres
```

Request:     
[https://geodata.nationaalgeoregister.nl/locatieserver/v3/suggest?q=Jan&fq=type:adres](https://geodata.nationaalgeoregister.nl/locatieserver/v3/suggest?q=Jan&fq=type:adres)

Het is ook mogelijk om alleen te zoeken op adressen binnen de stad Groningen:

Query parameters:
``` 
    q:     Sint Jan 4 AND woonplaatsnaam:Groningen
    fq:    type:adres
```

Request:     
[https://geodata.nationaalgeoregister.nl/locatieserver/v3/suggest?q=Sint Jan 4 AND woonplaatsnaam:Groningen&fq=type:adres](https://geodata.nationaalgeoregister.nl/locatieserver/v3/suggest?q=Sint%20Jan%204%20AND%20woonplaatsnaam:Groningen&fq=type:adres)

We kunnen in ons request alle parameters gebruiken die we eerder ook zagen bij de free service. De zoekresultaten zijn echter veel beknopter dan bij de free service. Ieder resultaat bevat een identificatienummer waarmee je detailinformatie over het gevonden object kunt opvragen bij de lookup service.

![](https://github.com/FrieseWoudloper/web-api-workshop/blob/master/img/pdok-13.png) 

## Detailinformatie opvragen met de lookup service

De suggest service en lookup service worden eigenlijk altijd samen gebruikt. Zodra de gebruiker een keuze heeft gemaakt uit de lijst met suggesties van de suggest service, halen we met de lookup service de detailinformatie van het object op.

Query parameters:
``` 
    ID:     adr-ddd2067f9f58de177db654e421cee64c
```

Request:     
[https://geodata.nationaalgeoregister.nl/locatieserver/v3/lookup?id=adr-ddd2067f9f58de177db654e421cee64c](https://geodata.nationaalgeoregister.nl/locatieserver/v3/lookup?id=adr-ddd2067f9f58de177db654e421cee64c)

De lookup service geeft ons alle informatie terug die we nodig hebben! 

# Toepassingen van de suggest en lookup service

Er zijn veel voorbeelden van websites en software die gebruik maken van de suggest en lookup service:

* [PDOK viewer](https://www.pdok.nl/viewer/)
* [BAG viewer](https://bagviewer.kadaster.nl/lvbag/bag-viewer)
* [Ruimtelijkeplannen.nl](https://www.ruimtelijkeplannen.nl/viewer)
* [Kadaster Webwinkel](https://www.kadaster.nl/winkel)
* [Staatsbosbeheer op de kaart](https://kaart.staatsbosbeheer.nl/#/52.16/5.39/3)
* [InfraCAD plugin voor AutoCAD](https://www.cadaccent.nl/infracad) van CADAccent
* [Bodeminformatiesysteem Squit iBIS](https://roxit.nl/producten/squit-ibis) van Roxit
* [GeoWeb](https://geoweb.software/) van Sweco
* Plugin voor het _Find_ menu in ArcGIS Deskop van Sweco
* [Angular implementatie van LocatieServer](https://github.com/geogap/angular-locatieserver-geocoder) beschikbaar gesteld onder een open source licentie door Geogap en onder andere gebruikt in de [Ondergrondviewer](https://ondergrondviewer.nl/)
* [nlgeocoder package](https://cran.r-project.org/web/packages/nlgeocoder/index.html) voor R

De workshop repository bevat voorbeeldcode van [Niene Boeijen](http://www.github.com/nieneb) voor het interactief zoeken op woonplaats met de suggest en lookup service.   
  
:arrow_forward: Probeer de [voorbeeldcode](https://github.com/FrieseWoudloper/web-api-workshop/tree/master/viewer) van Niene zelf uit.

:arrow_right: Ga door naar het deel over de [[PDOK REST API's]].