# Security

## Owasp
Owasp is een organisatie die zich richt op application security.   
Owasp in eigen woorden: "The Open Web Application Security Project (OWASP) is a nonprofit foundation that works to improve the security of software."

Owasp is een bron van informatie over onveiligheden met verschillende code, zo ook NodeJS. Wanneer je werkt aan de veiligheid van een app of website is [Owasp](https://www.owasp.org) een goed punt om te beginnen. Hier vind je namelijk de laatst bij hun bekende onveiligheden en die van het verleden. Daarnaast biedt het tools, trainingen en is er een community actief om informatie van te winnen.

Voor de beveiliging van onze website hebben we een aantal packages gebruikt om veel voorkomende security flaws dicht te timmeren.   

+ [Express-rate-limiter](https://github.com/Roene/Dating-app-team/wiki/Security#express-rate-limit) om het aantal verzoeken per IP--adres te reduceren
+ [Helmet](https://github.com/Roene/Dating-app-team/wiki/Security#helmet) om de headers in te stellen en/of te verbergen
+ [Validator.js](https://github.com/Roene/Dating-app-team/wiki/Security#validatorjs) om input te valideren op juiste opbouw.

## Linked-In Learning 

Om te beginnen met de beveiliging heb ik de volgende online cursus gevolgd:

NodeJS security  
Emmanual Henri  
Released: August 31, 2018  

Dit gaf mij handvatten om te beginnen met de beveiliging van onze site. Onder andere de volgende onderwerpen kwamen aan bod:  

+ Cross site scripting
+ DOS
+ Server-side injection  

## Express-rate-limit
[NPM package Express-rate-limit](https://www.npmjs.com/package/express-rate-limit)  
Voor het voorkomen van een DOS aanval is met het NPM-pakket express-rate-limit een maximum aantal requests gesteld. Het aantal staat zoals in het voorbeeld hieronder op 100 per 15 minuten voor alle requests. We zouden dit nog uit kunnen bouwen naar aantal specifieke request, als aantal accountregistraties per tijdsperiode.

```Javascript
const rateLimit     = require("express-rate-limit")
const limiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100, //Limit to 100 each IP adres
  message: "Teveel request vanaf dit adres"
})
```

Note voor deployment: 
```javascript
// Enable if you're behind a reverse proxy (Heroku, Bluemix, AWS ELB, Nginx, etc)
// see https://expressjs.com/en/guide/behind-proxies.html
// app.set('trust proxy', 1)
```

## Helmet
[NPM Package Helmet](https://github.com/helmetjs/helmet)  

Helmet helpt bij de beveiliging van de server. Wij hebben Helmet ingezet om HTTP-headers aan te passen. Helmet past als default de volgende headers aan:

+ dnsPrefetchControl
+ frameguard
+ hidePoweredBy
+ hsts
+ ieNoOpen
+ noSniff
+ xssFilter

Daarnaast hebben we de volgende headers aangepast:
+ featurePolicy
+ referrerPolicy 

### Voorbeeld Http-headers

`X-Powered-By : Express` is verwijderd uit de headers. Dit is om te voorkomen dat ongewenste gasten een Express-specifieke aanval kunnen plegen. Door deze header te verbergen geef je niet meteen cadeau dat je website is gebouwd met Express.

### featurePolicy

Met de featurePolicy-header worden de sensoren in je computer toegestaan of juist geweigerd. Zo hebben we de camera en de microfoon zo ingesteld dat enkel onze server deze eventueel kan gebruiken ('self'). Wie weet wordt dit nog een onderdeel van de site. B.v. Geolocation, midi, usb, gyroscope hebben we nu geen aanleiding toe dat deze gebruikt gaan worden en zijn uitgezet om te gebruiken. Self en None betekent ook dat een derde partij geen gebruik kan maken van deze features, mochten we een derde partij nodig hebben voor ons verdienmodel (b.v. adds).

```Javascript
.use(helmet.featurePolicy({
    features: {
      camera: ["'self'"],
      geolocation: ["'none'"],
      midi: ["'none'"],
      usb: ["'none'"],
      magnetometer: ["'none'"],
      pictureInPicture: ["'self'"],
      accelerometer: ["'none'"],
      gyroscope: ["'none'"],
      microphone: ["'self'"]
    }
```

### referrerPolicy
Bron: [referrer-policy-header](https://www.w3.org/TR/referrer-policy/#referrer-policy-header)      
_In de volgende alinea gaan we ervan uit dat onze URL Aite.nl wordt._  
De referrerPolicy geeft een volgende website aan waar je vandaan komt. Als ik in Aite.nl naar wikipedia ga. Dan ziet de server van wikipedia `Referer: Aite.nl`. Dit is niet altijd gewenst en helemaal niet wanneer de ID's of andere waarden in de URL worden meegegeven. 

Onze referrerPolicy is gezet naar: strict-origin-when-cross-origin. Dit zorgt ervoor dat enkel Aite.nl wordt getoond aan betrouwbare domeinen. Deze wordt gecontroleerd met een TLS protocol.

```javascript
  .use(helmet.referrerPolicy({
    policy: 'strict-origin-when-cross-origin'
  }))
```

## Validator.js
[NPM package Validator](https://www.npmjs.com/package/validator)  
De NPM package Validator zorgt voor de controle van input in een formulier. Door de validatie kunnen geen schadelijke scripts als input worden ingestuurd.

### Eerste test
'NPM install validator --save'

In de functie voor het registreren van een gebruiker:  

```javascript
const validator = require('validator')
//First testing with validator
if (validator.isEmail(user.email)){
console.log("this is an email")
} else {
console.log("this is not an email")
}
```

Bovenstaande code is een voorbeeld van het controleren van een waarde. Op dit moment i.v.m. tijd is deze validator niet verder uitgewerkt. Het is wel werkend en er zou eventueel een feedbackloop kunnen worden geïntegreerd op het registreerformulier. Het formulier controleert nu aan de voorzijde met `type=email` of een email is ingevuld. Dit is via de inspector gemakkelijk aan te passen, waardoor andere waarden in te vullen zijn. Door validator uit te werken kan de gegeven input worden gecontroleerd op verschillende waarde-eigenschappen.