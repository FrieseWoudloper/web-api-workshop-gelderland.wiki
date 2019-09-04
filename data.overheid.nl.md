data.overheid.nl is het open data portaal van de Nederlandse overheid. Het portaal bevat metadata van datasets van ministeries, provincies, gemeenten en andere overheidsorganisaties. Je kunt deze metadata doorzoeken en bekijken via de website, maar het kan óók met behulp van de API. (Onder de motorkap maakt de website ook gebruik van de API.)

De API is te raadplegen via:  https://data.overheid.nl/data/api/

Laten we om te beginnen een lijst opvragen met datasets in het portaal. CKAN heeft het over _packages_ in plaats van datasets. Onderstaand request retourneert de unieke id's van de eerste 10 datasets in het portaal.

https://data.overheid.nl/data/api/3/action/package_list?limit=10

In het resultaat staan vrij onherkenbare id's. Laten we van de eerste dataset de volledige metadata opvragen:

https://data.overheid.nl/data/api/3/action/package_show?id=01--bve-adressen-instellingen---ministerie-van-ocw





https://data.overheid.nl/data/api/3/action/package_search?q=Gelderland

In de _Overheid Web Metadata Standaard_ (OWMS) is voor iedere overheidsorganisatie een URI bepaalt. Met deze _Unique Resource Identifier_ kan een organisatie uniek geïndentificeerd worden, in lijn met de principes van linked data. [Hier](http://standaarden.overheid.nl/owms/terms/Provincie.html) vind je een overzicht van alle URI's van provincies.

data.overheid.nl maakt ook gebruik van deze URI's voor het identificeren van organisaties. Je maakt er bijvoorbeeld gebruik van wanneer je alleen de datasets wilt opvragen van de provincie Gelderland:

https://data.overheid.nl/data/api/3/action/package_search?q=publisher:'http://standaarden.overheid.nl/owms/terms/Gelderland'




