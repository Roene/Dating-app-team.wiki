# Topic: Hash the passwords you store in the database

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
Op NPM heb je verschillende packages om wachtwoorden te hashen, als je zoekt op de term password hash krijg je 13 pagina's met resultaten terug: [password hash](https://www.npmjs.com/search?q=password%20hash).

Er zijn 3 bekendere packages die gebruikt worden voor het hashen. 

[Argon2](https://www.npmjs.com/package/argon2)
Argon 2 is een moderne ASIC-resistente en GPU-resistente veilige sleutelafleidingsfunctie. Het heeft een betere weerstand tegen het kraken van wachtwoorden (indien correct geconfigureerd) dan PBKDF2, Bcrypt en Scrypt (voor vergelijkbare configuratieparameters voor CPU- en RAM-gebruik). Waar ik eerder tegen aanliep met het gebruik van Argon2 is dat ik het niet geïnstalleerd kreeg op Bash on Ubuntu On Windows. 
[Argon2 Github](https://github.com/ranisalt/node-argon2)

[Scrypt](https://www.npmjs.com/package/scrypt)
Scrypt is een sterke cryptografische sleutelafleidingsfunctie (KDF). Het is geheugenintensief en ontworpen om GPU-, ASIC- en FPGA-aanvallen (zeer efficiënte hardware voor het kraken van wachtwoorden) te voorkomen
[Scrypt Github](https://github.com/barrysteyn/node-scrypt)

[Bcrypt](https://www.npmjs.com/package/bcrypt)
Bcrypt is een andere cryptografische KDF-functie, ouder dan Scrypt, en is minder resistent tegen ASIC- en GPU-aanvallen. Het biedt configureerbare iteraties, maar gebruikt constant geheugen, dus het is gemakkelijker om hardwareversnelde wachtwoordkrakers te bouwen.
[Bcrypt Github](https://github.com/kelektiv/node.bcrypt.js)

### Mijn keuze
Ik heb gekozen om gebruik te maken van bcrypt. Ondanks dat bcrypt ouder is wordt het wel nog steeds als meest gebruikt van deze 3 packages. Dat is zowel op de GitHub te zien als bij de wekelijkse downloads op NPM. Ook voor het configureren is bcrypt redelijk eenvoudig te configureren. Verschillende andere bronnen raden ook bcrypt aan, als je googled op `nodejs password hashing` dan kom je op de 1e pagina vrijwel alleen maar bcrypt tegen. Op basis van het gebruik en de community heb ik dus de keuze gemaakt. In combinatie met wat mijn teamgenoot Jelmer doet voor de security zou onze applicatie goed beveiligd moeten zijn.

## Bronnen
* [Hoe werkt encryptie en hashing?](https://www.byte.nl/kennisbank/onderhoud/gegevens-beveiligen-met-encryptie-en-hashing) geraadpleegd op 30-3-2020.
* [Algoritmes](https://www.sslcertificaten.nl/support/Terminologie/Algoritmes) geraadpleegd op 30-3-2020.
* [Practical Cryptography for Developers](https://cryptobook.nakov.com/mac-and-key-derivation/bcrypt) geraadpleegd op 30-3-2020