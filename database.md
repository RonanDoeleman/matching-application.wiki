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

Vervolgens heb ik ge-hard-code dat alle potentiële matches mij hebben geliked met 'hasLiked: true'. Zo kan ik zelf uitkiezen welke personen bij mij passen en welke ik als een match zie.

Structuur: 

`id: Number `
`image: String `
`name: String `
`location: String `
`age: String `
`genres: [String] `
`favfestivals: [String] `
`bio: String `
`matches: [Number] `

MongoDB:

![Screenshot 2023-03-14 at 21 19 04](https://user-images.githubusercontent.com/56078226/225126921-14555503-e0b8-4fe0-8d91-4fc378bd625c.png)

matchSchema:

![Screenshot 2023-03-14 at 21 18 25](https://user-images.githubusercontent.com/56078226/225126954-def7e4cd-718d-4514-8059-3f420e1dcc00.png)

Output:

![Screenshot 2023-03-14 at 21 21 56](https://user-images.githubusercontent.com/56078226/225127383-95d8f87e-c195-4414-8b21-269a9f32178c.png)

