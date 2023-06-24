# Toegankelijkheid

Tijdens de briefing vroegen we of er bepaalde eisen waren en of toegankelijkheid hieronder viel. Deze vraag was erg relevant, omdat de website uit een lijst en kaart zou bestaan. Ischa gaf aan dat dit niet nodig was. Toch heb ik waar kon de toegankelijkheid proberen te waarborgen. Door semantiek, kleurcontrast en een `focus()` in te zetten. Ook heb ik de lijst-map switch met ARIA-expanded uitgebreid, zodat ook screenreaders een beter begrip hebben van dit vreemde element. Normaal ga ik niet met ARIA aan de haal, maar deze keer gebruik ik het ook als selector in mijn stylesheet, waardoor het als een directe functie fungeert.

```css
.dashboard #list-map-switch button[aria-expanded="true"] .bullet,
#list-map-switch a.map .bullet {
    transform: translateX(-1.5rem);
}
```

# JS disabled

Ik was begonnen met een JS diabled core functionaliteit voor de lijst-map switch. Daarnaast had ik aparte routes aangemaakt voor zowel de lijst als de map. Maar aangezien de map volledig client-side geladen wordt, zou er nog weinig overblijven van de website. 
Ook de vluchten zouden niet getoond worden, om dezelfde reden. Maar na gesproken te hebben met Krijn besefte ik dat ik vanuit de server-side in ieder geval een lijst kon meegeven. Deze vervolgens met een `forEach()` plaatsen in het ejs bestand. Hierdoor krijgt zelfs de gebruiker met een trage verbinding of zonder JS een lijst te zien.

# UI State

Om de gebruiker te helpen/informeren op bepaalde momenten heb ik een empty-state gemaakt. Zodra de gebruiker een niet-bestaande zoekopdracht ingevoerd, of de vluchten niet worden ingeladen, komt er een melding.