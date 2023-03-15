# Database Structure

Om data uit de database te halen heb ik MongoDB gebruikt. Via MongoDB Atlas kan je gemakkelijk de database beheren.

Ik heb daarna een cluster aangemaakt, en daarin een database aangemaakt genaamd MatchingApplicationData. vervolgens heb ik een collectie genaamd MatchData gemaakt. Hierin staan alle potentiële matches voor mijn gebruikersprofiel. De MatchData profielen zijn opgebouwd als volgt:

* id (uniek)
* image
* name
* location
* age
* favgenres 
* favtracks
* favfestivals 
* bio
* Matches 
* Dislikes

Vervolgens heb ik ge-hard-code dat alle potentiële matches mij hebben geliked met 'hasLiked: true'. Zo kan ik zelf uitkiezen welke personen bij mij passen en welke ik als een match zie.

Structuur: 

`id: Number `
`image: String `
`name: String `
`location: String `
`age: String `
`favgenres: [String] `
`favtrack: String `
`favfestivals: [String] `
`bio: String `
`matches: [Number] `
`dislikes: [Number] `

MongoDB:

<img width="692" alt="Screenshot 2023-03-15 at 19 59 11" src="https://user-images.githubusercontent.com/56078226/225415323-61200afb-eecd-472c-86a2-aaf97570ebd5.png">

matchSchema:

<img width="718" alt="Screenshot 2023-03-15 at 19 59 33" src="https://user-images.githubusercontent.com/56078226/225415366-e9a4d4b6-4f7b-4d3e-b8a0-29d7af280143.png">

Output:

![Screenshot 2023-03-15 at 21 37 18](https://user-images.githubusercontent.com/56078226/225436198-93a96225-9281-46d1-94fc-568a0c342807.png)

