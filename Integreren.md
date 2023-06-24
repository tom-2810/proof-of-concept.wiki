# Deploying

Ik heb de [Schiphol Watchtower](https://schiphol-watchtower.adaptable.app/) app gedeployd via [Adaptable](https://adaptable.io/).

# Node-fetch

Later kreeg ik een `service unavailable` melding, nadat ik een fetch had gepushed naar mijn repo. Eerst dacht ik dat dit lag aan Adaptable, dus had ik mijn app ook op [Railway](https://railway.app/) gezet. Helaas kreeg ik hier ook een foutmelding, daarentegen kon ik inzien waar de fout ontstond. Na wat onderzoek te doen begreep ik dat het aan de fetch lag. Blijkbaar heeft Node versies lager dan 18.0 een `import fetch from 'node-fetch';` nodig. Waarschijnlijk waren deze diensten gebaseerd op een eerdere Node versie.

# Port fallback

Om de hosting niet verplicht te stellen aan mijn localhost port geef ik een optie mee. `const port = process.env.PORT || 8000`, als er dus geen port nummer word aangegeven, valt het terug op het door mij bepaalde port nummer, `8000` in dit geval.