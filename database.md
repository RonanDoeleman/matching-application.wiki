# Database Structure

Om data uit de database te halen heb ik MongoDB gebruikt. Via MongoDB Atlas kan je gemakkelijk de database beheren.

Ik heb daarna een cluster aangemaakt, en daarin een database aangemaakt genaamd MatchingApplicationData. vervolgens heb ik een collectie genaamd MatchData gemaakt. Hierin staan alle potentiële matches voor mijn gebruikersprofiel. De MatchData profielen zijn opgebouwd als volgt:

* id (uniek)
* image
* name
* location
* age
* genres 
* favfestivals 
* bio
* Matches 

Vervolgens heb ik ge-hard-code dat alle potentiële matches mij hebben geliked met 'hasLiked: true'. Zo kan ik zelf uitkiezen welke personen bij mij passen en ik als een match zie.

Structuur: 

`
`id: Number `
`image: String `
`name: String `
`location: String `
`age: String `
`genres: [String] `
`favfestivals: [String] `
`bio: String `
`matches: [Number] `
`

* What data types are you using based on your input fields?
* How did you structure your database (datamodel)?
* What does the document structure look like in MongoDB?
* Did you use multiple collections?

It can be helpful to visualize the database with diagrams or screenshots of your cluster.