# Application Structure

## Data flow

De data die naar de server wordt gestuurd is het liken van een potentiële match. Deze wordt in de database onder de array naam "matches" gezet van het gebruikersprofiel. Potentiële matches die ik een dislike geef, worden in een andere array gezet genaamd "dislikes". Zo weet de server welke profielen wel of niet met mij matchen. De profielen die ik een dislike gegeven heb komen nu ook niet meer terug in de client-side.

## Routing

Om de applicatie overzichtelijk te houden is het belangrijk om een goede structuur te gebruiken. Dit zorgt ervoor dat je code overzichtelijk blijft en goed weet waar je welke data moet ophalen. Mijn Routing structuur ziet er als volgt uit.

<img width="260" alt="Screenshot 2023-03-15 at 20 15 29" src="https://user-images.githubusercontent.com/56078226/225418882-c6125d33-a81a-4712-929b-c1bd76f3c2c7.png">

Je ziet hierboven dat ik de server.js zo clean mogelijk heb proberen te houden. De javascript wordt geschreven in de de "routes" map onder de desbetreffende pagina naam. Zo is alle javascript voor de matches pagina geschreven in matches.js, en alle javascript voor de profile pagina in profile.js. 

Deze overzichtelijke routing voorkomt dat als je eenmaal veel code hebt je het overzicht gaat verliezen. De routing in mijn server.js file ziet er als volgt uit:

<img width="610" alt="Screenshot 2023-03-15 at 20 20 01" src="https://user-images.githubusercontent.com/56078226/225420136-6344bc8b-5493-4d24-bad1-69055d3e7027.png">

* How does the client / server flow work in your application?
* What data gets send form the client to the server? 
* What do you do with the data on the server? (clean / filter etc.)
* How did you structure your routes (did you mvc)?