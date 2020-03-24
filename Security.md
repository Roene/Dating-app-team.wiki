# Validator.js

De NPM package Validator zorgt voor de controle van input in een formulier. Door de validatie kunnen geen schadelijke scripts als input worden ingestuurd.

## Eerste test
'NPM install validator --save'

In de functie voor het registreren van een gebruiker:
`       
const validator = require('validator')
 //First testing with validator`
        `if (validator.isEmail(user.email)){`
          `console.log("this is an email")`
        `}else {`
          `console.log("this is not an email")`
        `}`