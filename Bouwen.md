# Schiphol Flight API

De opdrachtgever heeft mij verwezen naar hun Schiphol Flight API. https://www.schiphol.nl/en/developer-center/page/our-flight-api-explored/ .
Ik heb tijdens het analyseren alvast een blik geworpen op wat deze API bevat, maar was vrij snel begonnen met bouwen.
Om live data mogelijk te maken dacht ik Node en Socket.io nodig te hebben. Hiervoor ben ik even teruggegaan naar [my-first-chatroom](https://github.com/tom-2810/my-first-chatroom).

# Kaart

Om een kaart mogelijk te maken heb ik meerdere opties bekeken. Mapbox leek mij een veel belovende oplossing, kijk maar naar dit voorbeeld: https://docs.mapbox.com/mapbox-gl-js/example/animate-point-along-route/ . Tijdens het account aanmaken kwam ik erachter dat Mapbox creditcard gegevens vereiste. Maar Leaflet was toegankelijker. https://leafletjs.com/ . Door de quickstart te volgen kon ik al een kaartje maken.

# IATA JSON

Helaas had de Schiphol Flight API geen gegevens over de vliegvelden, waardoor ik deze niet kon plaatsen op de map met lat en lon. Ik heb internet afgespurt naar een IATA bestand, waarin Airport afkorting, lat en lon waarden stond. Uiteindelijk had ik een `.csv` bestandje gevonden. Hier had ik nog niet eerder mee gewerkt en heb deze omgezet naar een JSON formaat.

# Server side JS -> Server side EJS -> Client side JS

Om de lat en lon waarden van een Airport client-side op de map te kunnen plaatsen heb ik deze vanuit de server-side meegegeven.
Van het server-side JS bestand geef ik deze gegevens door aan het server-side ejs bestand. Vervolgens kan de client uit het html bestand de gegevens halen en deze verwerken op de kaart via map.js.

# Responsive dashboard

Ik heb de website mobile first ontwikkeld. Hiervoor heb ik gekozen om de lijst vanuit links te voorschijn te laten komen, door middel van een switch. Zodra het scherm het mobile formaat overschrijd, verdwijnt deze switch en word de lijst naast de kaart geplaatst.

