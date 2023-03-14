# Templating

## EJS vs Handlebars

Voor de template heb ik gekeken naar EJS en Handlebars. Beide zijn templating engines waarbij je variabele kan laten tonen als een HTML pagina wat de gebruiker ziet. Uiteindelijk heb ik gekozen voor EJS omdat dit erg lijkt op normale HTML, wat makkelijk te shrijven is. Je gebruikt de simpele syntax <% EJS %> dit combineer je met vanilla JS en bam je kan een template met dynamische data laten zien aan de gebruiker. 

Qua snelheid is EJS ook veel sneller dan Handlebars, namelijk 4258 Requests per second voor EJS en "maar" 2618 requests per second voor Handlebars. Ook is de Request Latency een stuk langer, 92ms tegenover 149ms voor Handlebars. Dit met het feit dat EJS lijkt op HTML maakt het dat ik hiervoor gekozen heb.

## Hoe gebruik je EJS?

1. Installeer EJS

`npm install ejs@3.1.6`

2. Voeg EJS toe 

`app.set("view engine", "ejs")`

# Bronnen
* https://www.codementor.io/@kishandevaliya/why-use-ejs-template-engine-with-expressjs-instead-of-handlebars-15tc0hiefq
