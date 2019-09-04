data.overheid.nl is het open data portaal van de Nederlandse overheid. Het portaal bevat metadata van datasets van ministeries, provincies, gemeenten en andere overheidsorganisaties. Je kunt deze metadata doorzoeken en bekijken via de website, maar het kan óók met behulp van de API. (Onder de motorkap maakt de website ook gebruik van de API.)

De API is te raadplegen via:  https://data.overheid.nl/data/api/

Laten we om te beginnen een lijst opvragen met datasets in het portaal. CKAN heeft het over _packages_ in plaats van datasets. Onderstaand request retourneert de unieke id's van de eerste 10 datasets in het portaal.

https://data.overheid.nl/data/api/3/action/package_list?limit=10

In het resultaat staan vrij onherkenbare id's. Laten we van de eerste dataset de volledige metadata opvragen:

https://data.overheid.nl/data/api/3/action/package_show?id=01--bve-adressen-instellingen---ministerie-van-ocw

Hoeveel datasets stelt de provincie Gelderland eigenlijk beschikbaar via data.overheid.nl?     
Deze vraag is eenvoudig te beantwoorden met behulp van de API. Laten we om te beginnen eens zoeken op trefwoord.

https://data.overheid.nl/data/api/3/action/package_search?q=Gelderland

De _Overheid Web Metadata Standaard_ (OWMS) bevat voor iedere overheidsorganisatie een URI. Met deze _Unique Resource Identifier_ is uniek voor iedere organisatie. Dit is in lijn met de principes van linked data. [Hier](http://standaarden.overheid.nl/owms/terms/Provincie.html) vind je een overzicht van de URI's van alle provincies.

data.overheid.nl maakt ook gebruik van deze URI's voor het identificeren van organisaties. Je hebt zo'n URI bijvoorbeeld nodig, wanneer je alleen de datasets wilt opvragen van de provincie Gelderland:

https://data.overheid.nl/data/api/3/action/package_search?q=publisher:'http://standaarden.overheid.nl/owms/terms/Gelderland'

Hoeveel datasets van Gelderland?
https://data.overheid.nl/data/api/3/action/package_search?q=publisher:'http://standaarden.overheid.nl/owms/terms/Gelderland'&rows=0

Niet alleen totaal, maar ook per thema enz.

Hoe komen die datasets van Gelderland eigenlijk op data.overheid.nl terecht?    
Verreweg de meeste datasets zijn geautomatiseerd overgenomen uit het _Nationaal Georegister_ (NGR). Iedere nacht _harvest_ data.overheid.nl namelijk het NGR.     

Datasets zijn voorzien van tags om het zoeken makkelijker te maken. Je kunt een request doen om alle tags op te halen:
https://data.overheid.nl/data/api/3/action//tag_list

Nu kun je de zoekopdracht verder uitbreiden door bijvoorbeeld alleen te zoeken naar datasets met een specifieke tag:
https://data.overheid.nl/data/api/3/action/package_search?q=publisher:'http://standaarden.overheid.nl/owms/terms/Gelderland'+fq='tags:windenergie'


Dit werkt 
https://data.overheid.nl/data/api/3/action/package_search?facet.field=[%22tags%22]&facet.limit=10&rows=0





