# Opdrachtgever

![schiphol_logo](https://github.com/tom-2810/proof-of-concept/assets/112861614/375d0cef-b96c-48f5-8d73-f392ae194132)

Mijn opdrachtgever voor de komende drie weken is Schiphol.

https://www.schiphol.nl/nl/

## Contactgegevens

Contactpersoon: Ischa Gast

Directe communicatie met de opdrachtgever verloopt via een Teams groepschat.

# Briefing vragen

* Zijn er toegankelijkheidseisen? **Nee**
* Wat zijn uw contactgegevens? **Teams groepschat**
* Wat is de doelgroep? **Reizigers op Schiphol die vertrek en aankomst tijden willen inzien van een vlucht**
* Wat is de opdracht? **Maak een kaart waar aankomst en vertrek tijden op te vinden zijn. Laat je leiden door de uitstraling van https://www.schiphol.nl/nl/**


# Opdracht

Maak een dashboard, in de vorm van een kaart, met vluchten van en naar Schiphol.

# Debriefing

```
Debriefing Schiphol

Contactgegevens:
Schiphol airport
1118 AX Schiphol
Amsterdam

Contactpersoon: Ischa Gast
Datum aanvraag: 05/06/2023
Datum oplevering: 22/06/2023

Projectleden:
1. Tolga
2. Joëlle Verspeek
3. Tom Poortman

Achtergrondinformatie:
Schiphol is een belangrijke luchthaven van Nederland in de buurt van Amsterdam. Het is een internationale
luchthaven met duizenden dagelijkse vluchten die vertrekken en aankomen.Tot slot is Schiphol een knooppunt
voor zowel passagiers- vrachtvervoer en speelt een belangrijke rol in het internationale luchtverkeer.
Opdracht omschrijving:
Front-end applicatie te ontwikkelen waarbij de vertrekkende of aankomende vluchten van Schiphol op een kaart
worden weergegeven. Het doel van deze opdracht is om jullie vaardigheden op het gebied van front-end
ontwikkeling te versterken en ervaring op te doen met het werken met externe API's.

Aanleiding:
In sprint 12: Proof of concept hebben wij de opdracht gekregen een data driven online concept te ontwerpen. Op
05/06/2023 zijn wij onderverdeeld onder verschillende opdrachtgevers. Het is aan de projectleden alles toe te
passen wat zij in het schooljaar hebben geleerd.

Doelgroep:
- Mensen die gebruik maken van vluchten in/uitgaan van Schiphol Airport
- Kennis/vrienden/familie die up to date willen blijven waar hun relatie zich bevindt in zijn/haar reis

Doelstellingen:
Reizigers kunnen door middel van een kaart vluchten inzien die van en naar Schiphol gaan. Dit maakt de data
visueel, waardoor de eindgebruiker makkelijker vluchten en bijbehorende data kan zoeken/vinden. Dit in
combinatie met hun huidige API.

Planning:
De oplevering van het project is 22/06/2023. Als er nog behoefte is aan een tussentijdse meeting, zal dit via
teams door gecommuniceerd worden.

Eisen:
Probeer zoveel mogelijk de huidige huisstijl te behouden van Schiphol. Hiervoor hebben we een repository gekregen
waar veel uit te halen valt: https://github.com/IschaGast/Sprint12-POC-Schiphol

Randvoorwaarden:
- Er wordt geen content geleverd.
- Applicatie wordt gemaakt met Node, Express, EJS, HTML, CSS en JS.
- Er zijn geen teamleden om aan te stellen, opdracht wordt individueel gemaakt.
Relatie met andere projecten:
Losstaand project heeft geen verband met de officiële Schiphol website.
```

# Ideeëngeneratie

## Brainstorm

* _**Google kaart**_ met _**pin's**_.
* _**Live wereldbol**_ waarop ingezoomd kan worden.
* _**Neppe (3D) wereld bol**_ als welkom scherm. Gaat snel draaien met laden, vergroot, wolken vliegen langs en kaart word getoond.
* Vertrek en aankomst _**cards van vluchten**_.
* _**Aparte pagina's**_ voor vlucht _**cards**_ en _**kaart**_.
* Knop om te _**switchen tussen**_ vlucht _**cards overzicht**_ en live _**kaart**_.
* _**Filter**_ en _**sorteer**_ systeem.

## Inspiratie

In de [README van de opdrachtgever](https://github.com/tom-2810/Sprint12-POC-Schiphol#techniek) staan wat bronnen ter inspiratie.

### Flightradar24

[Flightradar24](https://www.flightradar24.com/) is de bekendste vluchten tracker. Hiermee zie je op een kaart alle toestellen die op dat moment vliegen, vertrekken of landen. Je kan onder meer filteren op Airport, zoals AMS (Amsterdam Schiphol Airport).

![image](https://github.com/tom-2810/proof-of-concept/assets/112861614/b33ae41f-7e66-4346-9845-743aabfe2a0b)

![image](https://github.com/tom-2810/proof-of-concept/assets/112861614/19435902-1f8e-44ff-b199-72aae96c4f43)

### Omgevingsinfoschiphol

Met [Omgevingsinfoschiphol](https://omgevingsinfoschiphol.nl/) kan je ook kiezen voor Google Maps (Sateliet).

![image](https://github.com/tom-2810/proof-of-concept/assets/112861614/3bcfe45e-dfe5-4b64-aa74-7ca7464372ef)

## Morphological Chart

Een morfologische grafiek is een hulpmiddel dat een grote kwalitatieve ontwerpruimte vertegenwoordigt. Deze grafieken geven een overzicht van de functies die zijn geïdentificeerd voor het ontwerpprobleem en de middelen (oplossingen) die elke functie kunnen uitvoeren. Door één middel voor elke functie te combineren, ontstaat een potentiële geïntegreerde conceptuele ontwerpoplossing. ( [clemson.edu](https://tigerprints.clemson.edu/cgi/viewcontent.cgi?article=1274&context=all_theses#:~:text=A%20morphological%20chart%20is%20a,potential%20integrated%20conceptual%20design%20solution) PDF ), aldus Google Translate.
Ook heeft deze [YouTube video](https://www.youtube.com/watch?v=sO4R8yCF2iw) mij een beter begrip gegevens van Morfologische Schema's.