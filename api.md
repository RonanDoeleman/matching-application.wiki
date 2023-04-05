# API's

# Web Audio API
Ik vond het eerst lastig om te bepalen wat nou een goede api zou zijn om te implementeren in mijn applicatie. Maar na de docent te hebben gesproken kwam de Web Audio Api naar voren. Dit is een Web API die audio kan controleren en manipuleren. Denk hierbij aan audio effecten toevoegen, audio visualisaties maken en verschillende audio sources kan aanroepen.

Deze API paste goed bij mijn concept omdat ik voor elke gebruiker een favoriete nummer heb toegevoegd aan zijn/haar profiel. Voor het gebruikersprofiel op de profielpagina heb ik vervolgens de API toegepast zodat je de audio kan manipuleren van het favoriete nummer.

# Spotify API
Een andere API die ik zou kunnen gaan gebruiken is de Spotify API. Alleen vielen de functionaliteiten tegen. Je kan namelijk geen nummers uit de api data halen omdat deze niet public zijn. Wel kan je een Spotify account connecten zodat deze zichtbaar zou zijn voor andere gebruikers. Via hier konden zij dan door navigeren naar de Spotify website zelf en het profiel kunnen bekijken en zien waar hun potentiële match naar luisterd. 

Uiteindelijk heb toch gekozen om de Web Audio API te gebruiken.

# Waar liep ik tegen aan?
De documentatie op de website was redelijk straight forward. Alleen zoals bij veel dingen met javascript loop je al snel tegen dingen aan. één van die dingen was dat chrome tegenwoordig Audio Context blokeerd. Omdat sommige (spam) websites vaak ongewild gelijk audio gaan afspelen zonder dat de gebruiker enige interactie met de website heeft gehad. Dat is deze error:

![Screenshot 2023-04-04 at 23 33 45](https://user-images.githubusercontent.com/56078226/229930710-a0496a51-7dc2-4fe0-895e-4a131c104a2a.png)

Dit betekend dus dat de gebruiker eerst een gesture moet uitvoeren voordat de audio wordt afgespeeld. Zoals op een play-button gebruiken. Het lukte daarom bij mij eerst niet om de audio te manipuleren omdat ik geen Audio Context kon aanmaken.

# Hoe werkt de API?
De Web Audio API werkt met audio grafieken. Een audio grafiek is opgebouwd uit Nodes. Deze kan je manipuleren door bijvoorbeeld ze verder uit elkaar te zetten, waardoor de audio langzamer gaat, of juist dichterbij, zodat de audio sneller gaat. 

Audio manipuleren gaat zo:

- Stap 1:
Creeër een Audio Context
`const audioContext = new AudioContext();`


- Stap 2:
Pak de audio file uit de .ejs en maak een variabele aan
`const audioElement = document.querySelector("audio");`

- Stap 3:
Stop de file in de context
`const track = audioContext.createMediaElementSource(audioElement);`

- Stap 4: 
Connect de audio grafiek met de bestemming (nodes)
`track.connect(audioContext.destination);`

- Stap 5:
manipuleer de sound door bijvoorbeeld het geluid harder te maken met:
`const gainNode = audioContext.createGain();`

Visualisatie:

![Screenshot 2023-04-04 at 23 49 37](https://user-images.githubusercontent.com/56078226/229930736-ea444874-b9dd-44cb-af8e-1c914d6f259f.png)


# Bronnen
* https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API
* https://github.com/aws/amazon-chime-sdk-js/issues/1744
* https://developer.chrome.com/blog/autoplay/#webaudio