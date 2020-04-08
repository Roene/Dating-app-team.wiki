# Documentatie voor gebruik externe API
_Bronnen:_
* The Coding Train (2019, May 17). _Working With Data & APIs in Javascript_ [Video series]. Youtube. https://www.youtube.com/watch?v=wxbQP1LMZsw&list=PLRqwX-V7Uu6YxDKpFzf_2D84p0cyk4T7X
* IGDB API Documentation. (n.d.). Retrieved March 24, 2020, from https://api-docs.igdb.com/

## Mogelijke API's voor games
* [RAWG Video Games Database API](https://api.rawg.io/docs/)
* [Chicken Coop API](https://rapidapi.com/valkiki/api/chicken-coop)
* [Internet Game Database (IGDB)](https://www.igdb.com/)
* [SteamWeb API](https://steamcommunity.com/dev?l=dutch) 

### Opvallende punten over de API's
* Geen documentatie beschikbaar
_In het geval van [Chicken Coop API](https://rapidapi.com/valkiki/api/chicken-coop) is er geen officiële documentatie beschikbaar. Het enige waar je het mee kan doen is wat aangeboden wordt via [Rapid API](https://rapidapi.com/)._
&nbsp;
&nbsp;
  
* Niet alle API's leveren daadwerkelijk games op
_In het geval van de SteamWeb API kan leveren alle endpoints data op die niet persé iets vertelt over de games._
![SteamWeb Endpoints](https://imgur.com/kI6TyXE.png)
&nbsp;
&nbsp;
* Veel API's zijn gericht op één game
_Deze API's leveren dus allerlei informatie over de game waar ze van zijn. In het geval van Pokemon, zouden ze dus informatie beschikbaar geven over de pokemon die er zijn, aanvallen, waar je ze kunt vinden, etc._
![API list](https://imgur.com/D5aii2Z.png)
&nbsp;
&nbsp;
* Onduidelijke documentatie
_Dit was het geval bij RAWG. Het was een complete API, die gericht was op games en informatie over games beschikbaar stellen. Het probleem was dat de documentatie matig was. Er ontbrak een duidelijk voorbeeld van het gebruik van de API en de calls. Alle voorbeelden die ik kon vinden hadden enkel placeholders._
![Voorbeeld RAWG documentatie](https://imgur.com/KOB8mvr.png)
&nbsp;

## Keuze van API || IGDB API
De gekozen API is uiteindelijk die van [IGDB](https://www.igdb.com/) geworden. Deze API biedt ontzettend veel mogelijkheden qua endpoiints en dus data. Daarnaast is de [documentatie](https://api-docs.igdb.com/#about) enorm volledig. 

### SETUPS
De documentatie biedt voorbeelden op get requests op te stellen. Er is een voorbeeld voor een POSTMAN setup, met daarnaast verschillende queries die je kan opstellen om zo de gewenste data te vinden. 
&nbsp;
![POSTMAN setup](https://imgur.com/bevdnCH.png)

Hetzelfde geldt voor wanneer je kijkt naar het toepassen van de verschillende endpoints. Er worden voorbeelden gegeven van hoe je in verschillende toepassingen gebruik kan maken van de API. 
![AXIOS SETUP](https://imgur.com/NsMEN9g.png)
&nbsp;

#### AXIOS
De API maakt gebruik van [Axios](https://www.npmjs.com/package/axios) om een verbinding te creeëren tussen de applicatie en hun server. Axios is een NPM pakket om http requests te sturen vanaf node.js applicaties. Het doet in dit geval hetzelfde werk als `unirest` en `request` voor node.js. Het handelt http requests volgens de Promise principe en verandert data automatisch naar JSON. 

Het gebruik van Axios is ontzettend makkelijk. Veel makkelijker dan gebruik maken van native http requests in node.js of zelfs het gebruik van `request` & `unirest`. Dit is ook een van de redenen dat ik deze API ben gaan proberen. Voor toekomstig gebruik en verdere ontwikkeling lijkt het erg geschikt. 