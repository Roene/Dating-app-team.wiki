# Topic Hash the passwords you store in the database

## Wat is password hashing?
Hashing voor wachtwoorden wordt gebruikt om deze veilig op te slaan. Als de gebruiker een wachtwoord invult als hij of zij een account aanmaakt wil je niet dat het wachtwoord gewoon zichtbaar is in de database als plain tekst zoals bijvoorbeeld `test1234`, want stel dat je database gehacked wordt dan heeft de hacker toegang tot alle accounts in de database. Hashing zorgt ervoor dat het wachtwoord wordt opgeslagen als een random string bijvoorbeeld `cc967ac33065d74f72590edd4f5491d5`. 
Als een gebruiker dan inlogt met een email en wachtwoord wordt de hash van het ingevulde wachtwoord vergeleken met de hash die in de database is opgeslagen, als deze overeen komen kun je inloggen. 

Maar dit lost helaas nog niet alles op. Hashes zijn terug te rekenen met de Rainbow Tables. Dat zijn grote databases met woorden en de hashes ervan, waarmee wordt gekeken of die hashes in de database voorkomen en op deze manier wordt het wachtwoord achterhaald. Daarom zijn is er Salt. Salt is een extra stukje informatie die gebruikt wordt om de wachtwoorden te hashen. Dit kan bijvoorbeeld zijn de email + wachtwoord, zo krijg je altijd een unieke hash in plaat van dezelfde. 

Natuurlijk is het ook altijd de verantwoordelijkheid van de gebruiker om een goed wachtwoord te kiezen met verschillende karakters, hoofdletters en speciale tekens. 

## Hash algoritmes 
**MD5**

**SHA-1**

**SHA-2**

**SHA-2**

## NPM packages

## Bronnen
* [Hoe werkt encryptie en hashing?](https://www.byte.nl/kennisbank/onderhoud/gegevens-beveiligen-met-encryptie-en-hashing) geraadpleegd op 30-3-2020