De provincie Gelderland maakt voor het beschikbaar stellen van [Stateninformatie](https://stateninformatie.gelderland.nl) gebruik van software van NotuBiz.

Onderdeel hiervan is de NotuBiz API. Hiermee gaan we in dit deel van de workshop oefenen.

Het endpoint voor onze requests is: https://api.notubiz.nl

Met het volgende request vraag je alle overheidsorganisaties op die gebruik maken van de NotuBiz API:

https://api.notubiz.nl/organisations

Default krijg je het resultaat in XML, maar dat is slecht leesbaar. Met de query-parameter `format=json` geeft de API het resultaat in JSON terug:

https://api.notubiz.nl/organisations?format=json

Iedere organisatie heeft een uniek identificatienummer (id). 1769 het id van de provincie Gelderland. De gegevens van Gelderland vraag je op met het volgende request:

https://api.notubiz.nl/organisations/1769?format=json

De gremia van de Staten van Gelderland waarvoor NotuBiz is ingericht, vraag je op via:

https://api.notubiz.nl/organisations/1769/gremia?format=json

Een voorbeeld is de Commissie Ruimtelijke Ordening, Landelijk gebied en Wonen (RLW). In het resultaat van het vorige request kun je zien dat voor deze commissie `id=6300` heeft. Dat kun je ook verifiëren met het volgende request:

https://api.notubiz.nl/organisations/1769/gremia/6300?format=json


