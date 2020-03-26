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

Ook zullen wij gebruik gaan maken van arrow functions
```js
.post('/login', async (req, res) => {
```

Daarnaast gaan we onze index.js zo clean mogelijk houden door gebruik te maken van verschillende routes. Deze routes zijn terug te vinden in de map **routes**.

We hebben een master branch waarop we als we klaar zijn de live code zetten. Daarnaast hebben we een development branch, vanaf deze branch werken we en maken we de feature branches aan. De feature branches worden als volgt genoemd _feature/featurenaam_.

# Concept
De gebruiker kiest vanuit een lijst met 100 games die worden opgehaald uit een API, zijn of haar favoriete game. Op basis van favoriete game worden de gebruikers gematcht. 