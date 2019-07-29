PDOK ontsluit de volgende basisregistraties via een REST API:
* Basisregistratie Adressen en Gebouwen (BAG),
* Basisregistratie Kadaster (BRK),
* Basisregistratie Topografie (BRT).

Met de REST API's kun je bijvoorbeeld alle objecten binnen een bepaald gebied en historie opvragen. Dat is functionaliteit die LocatieServer niet heeft. 

De REST API's ontsluiten ook andere type objecten dan LocatieServer, bijvoorbeeld panden, functionele gebieden en inrichtingselementen.

Er zijn geen kosten verbonden aan het gebruik van de REST API's, maar je hebt wel een _token_ nodig. Een token kun je gratis aanvragen via Dataplatform@kadaster.nl.

Een token is een autorisatiecode. Voor een geldig request, moet de token in de request header worden meegestuurd.

Header parameter:
```
    X-Api-Key:    vul hier het token in 
```` 

In deze workshop besteden we verder geen aandacht aan de PDOK REST API's. PDOK heeft echter uitstekende documentatie en voorbeelden, waarmee je snel zelf aan de slag kunt:

* BAG REST API [documentatie](https://www.pdok.nl/restful-api?articleid=1948911) en [voorbeelden in Postman](https://app.getpostman.com/run-collection/83b03ea0cf19e5c1edb0),
* BRK REST API [documentatie](https://www.pdok.nl/restful-api?articleid=1949811) en [voorbeelden in Postman](https://app.getpostman.com/run-collection/36570d24a7d530b74f08),
* BRT REST API [documentatie](https://brt.basisregistraties.overheid.nl/restful-api?articleid=1930029) en [voorbeelden in Postman](https://app.getpostman.com/run-collection/303dd233bef728dfea71).

Mocht je hiermee tijdens de workshop willen experimenteren en heb je nog geen token, dan is er een tijdelijk token beschikbaar.



