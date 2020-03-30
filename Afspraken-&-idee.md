# Team afspraken

## Code standaarden 
In ons project hebben wij een aantal code standaarden afgesproken. Zo zullen wij **geen** gebruik maken van een semicolon. 

Voor error afhandeling gaan wij gebruiken maken van try & catch. Dit zodat we geen callback hell krijgen.
```js
 try {
            await user.save()
            const token = await user.generateAuthToken()
            res.cookie('dating_token', token, {
                maxAge: (24*7) * 60 * 60 * 1000 // 7 days it is in milliseconds
            })
            res.redirect('/login')
        } catch (err) {
            res.status(400).send(err)
        }
```

Daarnaast gaan we onze index.js zo clean mogelijk houden door gebruik te maken van verschillende routes. Deze routes zijn terug te vinden in de map **routes**, de connectie naar de database staat in de map **db**, de request naar de API🐒 staat in de map **api** en de models voor Mongoose staan in de map **models**. 

Als template engine hebben we gekozen voor EJS. De keuze hiervoor was makkelijk aangezien wij hier alle 3 al eerder mee gewerkt hebben. 

## Javascript versie
Wij zullen als team gebruik maken van ES6 en hoger, zoals bijvoorbeeld het gebruik van _const & let_ in plaats van _var_. Ook maken wij gebruik van arrow functions zoals dit :
```js
.post('/login', async (req, res) => {
```

## Git Flow
Wij hebben als team besloten om op de master branch de live code te gaan zetten. Vanaf de development branch werken wij met verschillende branches. Deze branches zijn de feature branches, deze worden _feature/featurenaam_ genoemd. Als de feature klaar is maakt de desbetreffende persoon een pull request aan om de branch te mergen met de development branch. Deze moet altijd door 1 van de 2 andere teamleden gecontroleerd worden.

# Concepting

## Ons idee
De gebruiker kiest vanuit een lijst met 100 games die worden opgehaald uit een API, zijn of haar favoriete game. Op basis van favoriete game worden de gebruikers gematcht in de applicatie. 

## Functionaliteiten 
Dit zijn de functionaliteiten die wij in de applicatie willen hebben. Dit is op basis van de MoSCoW methode. Must, should, could en would have.

* De gebruiker moet kunnen registreren.**(M)**
  * Wachtwoorden moeten gehashed worden.**(M)**
  * Email in de database moet uniek zijn.**(M)**
  * De games moeten uit een API worden opgehaald.**(M)**
  * De gebruiker moet een foto kunnen uploaden.**(M)**
* De gebruiker moet kunnen inloggen met een email en wachtwoorden.**(M)**
* De gebruiker moet andere gebruikers kunnen zien die geregistreerd zijn.**(M)**
* De gebruiker moet zijn profiel kunnen aanpassen.**(M)**
* De gebruiker moet zijn profiel kunnen verwijderen.**(M)**
* De gebruiker moet kunnen uitloggen**(M)**
* De applicatie moet beveiligd zijn tegen brute force aanvallen.**(M)**
* De applicatie moet beveiligd zijn tegen Cross-site scripting.**(M)**
* Als de gebruiker niet is ingelogd mag deze bepaalde pagina's niet zien.**(S)**
* Er moet een dynamische filter zijn zodat de gebruiker kan zoeken in zijn of haar matches.**(C)**
* De gebruiker moet met 1 of meerdere personen kunnen chatten in de applicatie.**(W)**