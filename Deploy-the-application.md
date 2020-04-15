Aangezien ik mijn individuele opdracht uiteindelijk online wist te krijgen met Heroku dacht ik dat het met deze applicatie ook wel te doen was. Dat was helaas niet het geval. 

# Heroku
Ik was eerder tegen het probleem aangelopen bij mijn individuele project dat de .env gegevens niet uitgelezen konden worden. Deze gegevens moeten bij **Settings** en dan bij **config vars** worden meegegeven. Nu liep ik met het deployen van deze app tegen het probleem dat Heroku hoofdletter gevoelig is. In de map **models** hadden wij een bestand _User.js_, deze werd in het bestand **routes/user.js** ingeladen op de volgende manier :
```js 
const User = require('../models/user')
```
Maar Heroku kon dit niet uitlezen dus moest het bestand _User.js_ worden aangepast naar _user.js_, probleem opgelost. Vervolgens liep ik tegen een ander probleem op. Omdat wij afbeeldingen online uploaden via Google cloud heb je een json bestand met daarin configuratie gegevens. Deze gegevens kon je niet meegeven in de config vars want dan kreeg je de volgende error als je een account wilde registeren : 
```
2020-04-14T14:40:53.370477+00:00 app[web.1]: Error: Could not authenticate request
2020-04-14T14:40:53.370493+00:00 app[web.1]: ENOENT: no such file or directory, open '/app/{
type": "service_account",
  "project_id": "",
  "private_key_id": "",
  "private_key": "=\n-----END PRIVATE KEY-----\n",
  "client_email": "",
  "client_id": "",
  "auth_uri": "",
  "token_uri": "",
  "auth_provider_x509_cert_url": "",
  "client_x509_cert_url": ""
}
2020-04-14T14:40:53.370500+00:00 app[web.1]: at /app/node_modules/gcs-resumable-upload/build/src/index.js:235:19
2020-04-14T14:40:53.370501+00:00 app[web.1]: at /app/node_modules/google-auto-auth/index.js:27:9
2020-04-14T14:40:53.370501+00:00 app[web.1]: at /app/node_modules/google-auto-auth/index.js:233:9
```
Ik had mijn probleem op [stackoverflow](https://stackoverflow.com/questions/61207152/access-json-file-heroku/61207636#61207636) gezet maar daar kreeg ik maar 1 antwoord op. Dit [antwoord](https://stackoverflow.com/questions/47446480/how-to-use-google-api-credentials-json-on-heroku) heb ik ook geprobeerd maar toen kreeg ik de volgende error : 
```
Error: You have to specify credentials key file for Google Cloud Storage to work.
```
Deployen op Heroku lukte dus niet.

# Zeit
Vervolgens ben ik gaan kijken naar Zeit. Daar had je Integrations waar onder andere Google Cloud bij zat en waar je de json file in kon zetten. Dit heb ik ook geprobeerd maar dit werkte helaas niet. Ik kreeg hier namelijk de volgende error : 
```
16:06:03.738  
Error: You have to specify project id for Google Cloud Storage to work.
16:06:03.738  
    at new MulterGoogleCloudStorage (/zeit/393afeac/node_modules/multer-google-storage/lib/index.js:51:19)
16:06:03.738  
    at Object.storageEngine (/zeit/393afeac/node_modules/multer-google-storage/lib/index.js:73:12)
16:06:03.738  
    at Object.<anonymous> (/zeit/393afeac/routes/user.js:12:32)
16:06:03.738  
    at Module._compile (internal/modules/cjs/loader.js:955:30)
16:06:03.738  
    at Object.Module._extensions..js (internal/modules/cjs/loader.js:991:10)
16:06:03.738  
    at Module.load (internal/modules/cjs/loader.js:811:32)
16:06:03.738  
    at Function.Module._load (internal/modules/cjs/loader.js:723:14)
16:06:03.738  
    at Module.require (internal/modules/cjs/loader.js:848:19)
16:06:03.738  
    at require (internal/modules/cjs/helpers.js:74:18)
16:06:03.738  
    at Object.<anonymous> (/zeit/393afeac/index.js:10:19)
16:06:03.738  
    at Module._compile (internal/modules/cjs/loader.js:955:30)
16:06:03.738  
    at Object.Module._extensions..js (internal/modules/cjs/loader.js:991:10)
16:06:03.738  
    at Module.load (internal/modules/cjs/loader.js:811:32)
16:06:03.738  
    at Function.Module._load (internal/modules/cjs/loader.js:723:14)
16:06:03.738  
    at Function.Module.runMain (internal/modules/cjs/loader.js:1043:10)
16:06:03.738  
    at internal/main/run_main_module.js:17:11
```
Hierop heb ik op Google even op gezocht maar ik kon helaas geen antwoord vinden. Deployen via Zeit ging dus ook niet. 

# Google cloud
Vervolgens ben ik nog even gaan Googlen op `node js app google cloud deploy`. Hierdoor kwam ik op de volgende [website](https://cloud.google.com/appengine/docs/standard/nodejs/building-app/deploying-web-service). Daar heb ik eerst de stappen 1 & 3 gevolgd van _Before you begin_. Vervolgens heb via de CMD van Windows de stappen om te deployen geprobeerd en dit werkte!

Nadeel was wel dat ik moest deployen via de CMD in plaats van Bash omdat gcloud cli hier niet in werkte, dus moest ik even mijn weg vinden in de CMD van windows. Maar verder ging het deployen eigenlijk best wel soepel en duurde alleen de installatie van de Google Cloud SDK het langste. 

De dating applicatie is [hier](https://dating-app-273812.ew.r.appspot.com/login) terug te vinden. _(Side node het kan zijn dat je de melding "Te veel request vanuit dit adres" te zien krijg. Waar dit door komt durf ik niet te zeggen)_