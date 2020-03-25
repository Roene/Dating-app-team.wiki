# Security

## Validator.js

De NPM package Validator zorgt voor de controle van input in een formulier. Door de validatie kunnen geen schadelijke scripts als input worden ingestuurd.

## Eerste test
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

# Express-rate-limit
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