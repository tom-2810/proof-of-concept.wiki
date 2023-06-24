# Schiphol Flight API

De opdrachtgever heeft mij verwezen naar hun Schiphol Flight API. https://www.schiphol.nl/en/developer-center/page/our-flight-api-explored/ .
Ik heb tijdens het analyseren alvast een blik geworpen op wat deze API bevat, maar was vrij snel begonnen met bouwen.
Om live data mogelijk te maken dacht ik Node en Socket.io nodig te hebben. Hiervoor ben ik even teruggegaan naar [my-first-chatroom](https://github.com/tom-2810/my-first-chatroom).
Samen met Socket.io stuur ik iedere 10 seconden vanuit de server (vernieuwde) data naar alle clients.
```js
setInterval(getFlights, 10000)
```

![image](https://github.com/tom-2810/proof-of-concept/assets/112861614/4690e9b3-41d4-498d-8883-c5dc8b5a3336)


# Kaart

Om een kaart mogelijk te maken heb ik meerdere opties bekeken. Mapbox leek mij een veel belovende oplossing, kijk maar naar dit voorbeeld: https://docs.mapbox.com/mapbox-gl-js/example/animate-point-along-route/ . Tijdens het account aanmaken kwam ik erachter dat Mapbox creditcard gegevens vereiste. Maar Leaflet was toegankelijker. https://leafletjs.com/ . Door de Quick start te volgen kon ik al een kaartje maken.

# IATA JSON

Helaas had de Schiphol Flight API geen gegevens over de vliegvelden, waardoor ik deze niet kon plaatsen op de map met lat en lon. Ik heb internet afgespurt naar een IATA bestand, waarin Airport afkorting, lat en lon waarden stond. Uiteindelijk had ik een `.csv` bestandje gevonden. Hier had ik nog niet eerder mee gewerkt en heb deze omgezet naar een `json` formaat.

# Server side JS -> Server side EJS -> Client side JS

Om de lat en lon waarden van een Airport client-side op de map te kunnen plaatsen heb ik deze vanuit de server-side meegegeven.
Van het server-side JS bestand geef ik deze gegevens door aan het server-side ejs bestand. Vervolgens kan de client uit het html bestand de gegevens halen en deze verwerken op de kaart via map.js.

```js
// IATA data over vlieghavens met hun coordinaten
import IATA from "./IATA.js";

let { departureAirportIATA } = request.query
  let { arrivalAirportIATA } = request.query

  const departureAirport = IATA.filter(obj => {
    return obj.iata === departureAirportIATA
  });

  const arrivalAirport = IATA.filter(obj => {
    return obj.iata === arrivalAirportIATA
  });

  const coordinates = {
    departureAirport: departureAirport[0],
    arrivalAirport: arrivalAirport[0]
  }
```
https://github.com/tom-2810/proof-of-concept/blob/7c529a50b1bf9dbcfca7578d5ae66d4fafbc3cdf/index.js#L30-L44
```ejs
<script>
    var departure = '<%- JSON.stringify(coordinates.departureAirport) %>'
    var arrival = '<%- JSON.stringify(coordinates.arrivalAirport) %>'
</script>
```
https://github.com/tom-2810/proof-of-concept/blob/7c529a50b1bf9dbcfca7578d5ae66d4fafbc3cdf/views/components/map.ejs#L4-L7
```js
let departureAirport = ''
let arrivalAirport = ''

const departureAirportCoordinates = [departureAirport.latitude, departureAirport.longitude]
const arrivalAirportCoordinates = [arrivalAirport.latitude, arrivalAirport.longitude]
```
https://github.com/tom-2810/proof-of-concept/blob/7c529a50b1bf9dbcfca7578d5ae66d4fafbc3cdf/public/scripts/map.js#L16-L17

# Responsive dashboard

Ik heb de website mobile first ontwikkeld. Hiervoor heb ik gekozen om de lijst vanuit links te voorschijn te laten komen, door middel van een switch. Zodra het scherm het mobile formaat overschrijd, verdwijnt deze switch en word de lijst naast de kaart geplaatst.

```css
@media only screen and (min-width: 880px) {
    .dashboard {
        display: grid;
        grid-template-columns: 1fr 1.9fr;
        width: 100%;
    }

    #list-map-switch {
        display: none;
    }
```
