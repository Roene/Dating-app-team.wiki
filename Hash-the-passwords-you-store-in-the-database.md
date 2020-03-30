# Topic Hash the passwords you store in the database

## Wat is password hashing?
Hashing voor wachtwoorden wordt gebruikt om deze veilig op te slaan. Als de gebruiker een wachtwoord invult als hij of zij een account aanmaakt wil je niet dat het wachtwoord gewoon zichtbaar is in de database als plain tekst zoals bijvoorbeeld `test1234`, want stel dat je database gehacked wordt dan heeft de hacker toegang tot alle accounts in de database. Hashing zorgt ervoor dat het wachtwoord wordt opgeslagen als een random string bijvoorbeeld `cc967ac33065d74f72590edd4f5491d5`. 
Als een gebruiker dan inlogt met een email en wachtwoord wordt de hash van het ingevulde wachtwoord vergeleken met de hash die in de database is opgeslagen, als deze overeen komen kun je inloggen. 

Maar dit lost helaas nog niet alles op. Hashes zijn terug te rekenen met de Rainbow Tables. Dat zijn grote databases met woorden en de hashes ervan, waarmee wordt gekeken of die hashes in de database voorkomen en op deze manier wordt het wachtwoord achterhaald. Daarom zijn is er Salt. Salt is een extra stukje informatie die gebruikt wordt om de wachtwoorden te hashen. Dit kan bijvoorbeeld zijn de email + wachtwoord, zo krijg je altijd een unieke hash in plaat van dezelfde. 

Natuurlijk is het ook altijd de verantwoordelijkheid van de gebruiker om een goed wachtwoord te kiezen met verschillende karakters, hoofdletters en speciale tekens. 

## Hash algoritmes 
### Wat is een algoritme
Een algoritme is een serie instructies voor het uitvoeren van een berekening, waarbij de invoer na een bepaald aantal stappen een bepaalde uitvoer heeft. Een metafoor hiervoor is een recept: met een aantal ingrediënten maak je een gerecht, de beschrijving die de bereidingswijze uitlegt is hierbij het algoritme.

### Verschillende algoritmes
Er zijn verschillende hash algoritmes, hieronder staan de bekendste : 

**MD5**
Komt uit 1991 en wordt veel gebruikt om de integriteit van bestanden te controleren. In 1996 werd er een fout ontdekt, dit was geen ernstige fout maar vanaf toen is er wel aangeraden om SHA-1 te gebruiken.

**SHA-1**
Komt uit 1995 en is een cryptografische hashfunctie en ontworpen door de National Security Agency (NSA). In totaal zijn er 4 SHA algoritmes. SHA-0 was te kwetsbaar en is vervangen door SHA-1. SHA-1 is het meest gebruikte SHA algoritme. In theorie is SHA-1 te met voldoende rekenkracht te kraken, daarom zal SHA-1 in de toekomst niet meer bruikbaar zijn omdat de rekenkracht van de computers hard groeit. 

**SHA-2**
In 2005 zijn er een aantal beveiligingsgebreken gevonden SHA-1. Daarom werd de roep naar een verbeterd algoritme groter, SHA-2 werd in het leven gebracht. SHA-2 is op sommige punten te vergelijken met SHA-1. Vanaf 2017 support Microsoft ook geen SHA-1 SSL certificaten meer. 

**SHA-3**
SHA-3 komt uit 2012 en is niet uitgekomen met de bedoeling om SHA-2 te vervangen omdat er nog geen succesvolle aanvallen zijn uitgevoerd. Wel was er vraag naar een andere hashfunctie en dat is SHA-3 geworden. 

## NPM packages

## Bronnen
* [Hoe werkt encryptie en hashing?](https://www.byte.nl/kennisbank/onderhoud/gegevens-beveiligen-met-encryptie-en-hashing) geraadpleegd op 30-3-2020
* https://www.sslcertificaten.nl/support/Terminologie/Algoritmes