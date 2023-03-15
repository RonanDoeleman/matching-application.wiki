# Mongoose

Ik heb de package mongoose gebruikt voor mijn Object Data Modeling (ODM). Dit is een library voor MongoDB wat ik een overzichterlijke manier vond om mijn data in te delen. Mongoose werkt met Schema's dit is een overzichtelijke manier om de data uit de database vorm te geven. Elk Schema is gelinkt met een MongoDB collectie, in mijn geval de collectie 'MatchesData'. Hierin kan je de vorm van de documenten in de database bepalen. Dat ziet er zo uit:

<img width="618" alt="Screenshot 2023-03-15 at 19 59 33" src="https://user-images.githubusercontent.com/56078226/225422419-9f6665e2-42d9-4eb1-8fa0-d28d8f2593c5.png">

Dit zijn een aantal voordelen van Mongoose:

1. Makkelijkere data management (goed en overzichtelijk te organiseren)
2. Je kan data uit verschillende collecties gemakkelijk samenvoegen
3. Veel flexibiliteit bij de interactie van de data (van simpel tot complexe query's)
4. Makkelijk te integreren met Node.js frameworks en libraries

Ik vond de syntax van het schrijven van Mongoose erg fijn werken. Ik had het gevoel dat ik mijn data makkelijk kon managen op een gestructureerde en consistente manier. Wel moet ik zeggen dat natuurlijk nu alleen mijn data heb gebruikt uit de database. Later bij het teamproject moeten we veel meer data gaan ophalen uit verschillende collecties en die vorm geven. Maar ik denk dat de Schema's hierbij goed gaan helpen.

In principe helpt Mongoose alleen met het makkelijker begrijpen van MongoDB en het schrijven hiervan. En omdat we in dit project alleen gaan werken met Node.js en MongoDB leek het mij een goede en fijne manier.

# Bronnen
* https://mongoosejs.com/docs/guide.html
* https://www.mongodb.com/developer/languages/javascript/mongoose-versus-nodejs-driver/
