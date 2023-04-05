# Scope

## Wat is de Scope?

De scope in javascript is eigenlijk de toegankelijkheid en de zichtbaarheid van functies en variabelen binnen je code. Het bepaald het gebied waar zij in gebruikt kunnen worden. Je hebt eigenlijk twee soorten Scope. De globale en de lokale. De globale scope kan over het hele .js bestand gebruikt worden, terwijl de lokale scope verwijst naar de bruikbaarheid van functies en variabelen binnen een bepaalde functie of codeblok. 

Variabelen die gedeclareerd zijn met `var` hebben een functiescope, wat betekent dat ze alleen bruikbaar zijn binnen de functie waarin ze worden gedeclareerd.

Variabelen die zijn gedeclareerd met `let` en `const` hebben block scope. Dit betekend dat ze  bruikbaar zijn binnen het codeblok waarin ze zijn gedeclareerd zoals een loop of conditional statement.

## Voorbeeld Block Scope
Hier zie je dat als je `let` gebruikt je één globale variabele hebt `human` en een andere lokale `werewolf` binnen de conditionele statement. Hierdoor krijg je de gewenste output.

![Screenshot 2023-04-05 at 17 10 38](https://user-images.githubusercontent.com/56078226/230125068-dc6f029a-c141-439a-8e02-7850fadc6c85.png)

## Voorbeeld Function Scope
Hier zie je dat de de globale variabele `var species = human` wordt overschreden en je dezelfde output krijgt. 

![Screenshot 2023-04-05 at 17 10 49](https://user-images.githubusercontent.com/56078226/230125033-b2161f5c-5acc-4075-8659-bb79beca4704.png)

# Bronnen
* https://www.digitalocean.com/community/tutorials/understanding-variables-scope-hoisting-in-javascript
* https://www.w3schools.com/js/js_scope.asp#:~:text=Scope%20determines%20the%20accessibility%20of,different%20parts%20of%20the%20code.
