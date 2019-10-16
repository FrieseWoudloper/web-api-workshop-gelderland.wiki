De provincie Gelderland maakt voor het beschikbaar stellen van [Stateninformatie](https://stateninformatie.gelderland.nl) gebruik van software van NotuBiz. Onderdeel hiervan is de NotuBiz API. Hiermee gaan we in dit deel van de workshop oefenen.

Het endpoint voor onze requests is: https://api.notubiz.nl

Met het volgende request vraag je alle overheidsorganisaties op die gebruik maken van de NotuBiz API:

https://api.notubiz.nl/organisations

Default krijg je het resultaat in XML, maar dat is slecht leesbaar. Met de query-parameter `format=json` geeft de API het resultaat in JSON terug:

https://api.notubiz.nl/organisations?format=json

:arrow_forward: Voer bovenstaand request uit. Hoeveel provincies maken er gebruik van NotuBiz software als we afgaan op het resultaat dat de API teruggeeft?

Iedere organisatie heeft een uniek identificatienummer (id). 1769 het id van de provincie Gelderland. De gegevens van Gelderland vraag je op met het volgende request:

https://api.notubiz.nl/organisations/1769?format=json

De gremia van de Staten van Gelderland waarvoor NotuBiz is ingericht, vraag je op via:

https://api.notubiz.nl/organisations/1769/gremia?format=json

:arrow_forward: Voor welke commissie wordt de afkorting BOC gebruikt? Wat is het id van deze commissie?

Een voorbeeld is de Commissie Ruimtelijke Ordening, Landelijk gebied en Wonen (RLW). In het resultaat van het vorige request kun je zien dat deze commissie `id=6300` heeft. Dat kun je ook verifiëren met het volgende request:

https://api.notubiz.nl/organisations/1769/gremia/6300?format=json

Onderstaand request retourneert een overzicht van alle bijeenkomsten van de commissie RWL in het eerste kwartaal van 2019. Omdat het al knap ingewikkeld wordt, splitsen we het request eerst even op:

Endpoint:
```
    https://api.notubiz.nl/events
```

Query parameters:
```
    organisation_id=1769
    gremia_ids[]=6300
    date_from=2019-01-01 00:00:00
    date_to=2019-04-01 00:00:00
    format=json
    version=1.10.8
    page=1  
```

Het request wordt dan:     
[https://api.notubiz.nl/events?organisation_id=1769&gremia_ids[]=6300&date_from=2019-01-01 00:00:00&date_to=2019-04-01 00:00:00&format=json&version=1.10.8&page=1](https://api.notubiz.nl/events?organisation_id=1769&gremia_ids[]=6300&date_from=2019-01-01%2000:00:00&date_to=2019-04-01%2000:00:00&format=json&version=1.10.8&page=1)

In het resultaat van het request kun je zien dat er twee commissievergaderingen waren in die periode, op 16 januari en 13 februari. De id's van de vergaderingen zijn respectievelijk 452286 en 452289. Met deze id's kun je aanvullende informatie opvragen.

![](https://github.com/FrieseWoudloper/web-api-workshop-gelderland/blob/master/img/notubiz-01.png)

Meer informatie over de commissievergadering op 13 februari vraag je op met dit request:

https://api.notubiz.nl/events/meetings/452289?format=json&version=1.10.8

In het antwoord op het request kun je de agendapunten terugvinden, bijvoorbeeld de _Subsidie handhaving en toezicht in natuurgebieden (PS2019-36)_. De downloadlinks van de documenten die bij het agendapunt horen, zijn ook opgenomen in het antwoord. De eerder genoemde subsidieregeling kun je bijvoorbeeld downloaden via https://api.notubiz.nl/document/7256893/2.

![](https://github.com/FrieseWoudloper/web-api-workshop-gelderland/blob/master/img/notubiz-02.png)

:arrow_forward: Wanneer was de laatste vergadering van de commissie BOC in 2019? Zijn er na die datum helemaal geen commissievergaderingen geweest?    
:arrow_forward: Wat stond er voor die dag op de agenda?     
:arrow_forward: Wat is de downloadlink voor het document dat hoort bij het agendapunt over de verlaging van de maximumsnelheid ingebracht door de Partij van de Dieren?

Waarom is de NotuBiz API nou handig?     
In de eerste plaats zorgt de API er voor dat de leverancier op een efficiënte manier dezelfde informatie en functionaliteit kan ontsluiten op verschillende platforms. De Stateninformatie is bijvoorbeeld niet alleen op de website, maar ook op via [apps](https://apps.apple.com/nl/developer/notubiz/id406316929) op de tablet en telefoon te raadplegen. Deze verschillende front end applicaties maken gebruik van dezelfde gegevens en services. Die zijn maar één keer ontwikkeld en worden maar één keer onderhouden.

Maar de API maakt meer mogelijk. Zo kun je de API gebruiken om documenten te selecteren en analyseren. Met machine learning (text mining) kun je op zoek gaan naar patronen in de teksten. Dit kan interessante, nieuwe inzichten opleveren.

Met de API is het ook heel eenvoudig (en relatief goedkoop) om mee te doen met [Open Stateninformatie](https://zoek.openstateninformatie.nl/#/). Open Stateninformatie is een initiatief van de provincies Flevoland, Limburg, Noord-Holland, Utrecht en Zuid-Holland samen met Open State Foundation. Via de website van Open Stateninformatie kunnen geïnteresseerden snel en eenvoudig stateninformatie van meerdere provincies doorzoeken. Omdat de provincie Gelderland haar Stateninformatie beschikbaar stelt via de NotuBiz API is aansluiten relatief eenvoudig. Er is namelijk al een standaardkoppeling voor de Notubiz API.

## Bonusmateriaal

:arrow_forward: Zoek op [OpenStateninformatie](https://zoek.openstateninformatie.nl/#/) naar het document _Mededeling m.b.t. beheer edelherten Oostvaardersplassen vanaf 1 januari 2020_.  

Open Stateninformatie kopieert periodiek de metadata en inhoud van documenten uit stateninformatiesystemen naar een eigen database. Hierbij wordt gebruik gemaakt van de API's van de stateninformatiesystemen, waaronder Notubiz. Open Stateninformatie maakt het mogelijk om niet alleen op de metadata, maar ook op de inhoud van documenten te zoeken.
 
Open Stateninformatie maakt niet alleen *gebruik* van API's, maar *publiceert* de gegevens ook weer via een API. We kunnen onze eigen applicatie bouwen op de stateninformatie van de aangesloten provincies gebruik makend van de [Open Stateninformatie API](https://github.com/ontola/ori-search/blob/master/docs.md)!

:arrow_forward:  Vraag de metadata en inhoud van het document _Mededeling m.b.t. beheer edelherten Oostvaardersplassen vanaf 1 januari 2020_ op via de Open Stateninformatie API. Dit doe je door in het overzicht met zoekresultaten voor het betreffende document te klikken op _Meer_ > _Data_.

![](https://github.com/FrieseWoudloper/web-api-workshop-gelderland/blob/master/img/notubiz-03.png)

Als we de metadata bekijken, zien we dat de informatie niet uit NotuBiz, maar uit Gemeente Oplossingen komt.

![](https://github.com/FrieseWoudloper/web-api-workshop-gelderland/blob/master/img/notubiz-04.png)

Het endpoint van de Gemeente Oplossingen API van Flevoland kunnen we afleiden uit de download URL van het gevonden document: https://stateninformatie.flevoland.nl/api/v2

In tegenstelling tot de NotuBiz API van Gelderland, is de documentatie van de Gemeente Oplossingen API van Flevoland online te raadplegen.

:arrow_forward: Bekijk de documentatie van de Gemeente Oplossingen API door op de URL van het endpoint te klikken.    
:arrow_forward: Probeer nu zelf met behulp van de documentatie een aantal bevragingen te doen op de Gemeente Oplossingen API van Flevoland. Kun je bijvoorbeeld de agenda van de ingelaste vergadering van Provinciale Staten op 18 september 2019 vinden en de bijbehorende stukken downloaden?






