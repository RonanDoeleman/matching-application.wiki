# Version Control

Version Control is als het waren een systeem voor het beheren van verschillende versies code over tijd. Je begrijpt natuurlijk wel dat code veel verschillende versies heeft naarmate een project vordert. Hierbij is het belangrijk om alle code die je schrijft op een efficiente manier te kunnen beheren. Git is hierbij de belangrijkste versiebeheer methode. 

De meeste applicaties worden gebouwd door grote teams die aan allerlei verschillende componenten van de site tegelijk werken op verschillende computers. Het is dan van belang dat iedereen met de laatste geupdate versie werkt van de applicatie. Deze versie wordt doormiddel van git gezet op github. Je kan met de "pull" request deze laatste versie van de applicatie lokaal op jouw computer "clonen". Als je dan wijzigingen aanbrengt in de code om dingen te testen hoef je niet bang te zijn dat de gehele applicatie op zijn gat komt te liggen, omdat elke versie code wordt opgeslagen zodra jij deze pusht naar de main (master) branche. Als je een eerdere versie van de code wil terughalen kan dit gemakkelijk.

Nieuwe code toevoegen aan de applicatie doe je gemakkelijk in 4 stappen. Ik gebruik zelf Visual Studio Code omdat deze editor eigenlijk alles bevat wat je als developer nodig hebt.

1. Je bekijkt de wijzigingen die je hebt gemaakt in je code editor. 
2. Je staged de wijzigingen en voegt hierbij een commit message (wat je hebt veranderd/toegevoegd)
3. Je commit de wijzigingen.
4. Je pusht de nieuwe code naar github

Na deze 4 stappen staat de nieuwste versie van je code op github en kunnen andere devolopers waar je mee samenwerkt deze versie ook gebruiken. Zo is je hele team weer up-to-date!

![Test image](https://www.dropbox.com/s/0j5buag8tpk02uf/distributed.png?dl=0)

# Hoe gebruik ik github?

Ik zelf heb eerst geëxperimenteerd met de commandline. Zelf had ik hier nog nooit echt mee gewerkt. Ik vond het iets te robotachtig aanvoelen dus uiteindelijk heb ik de ingebouwde versie van Visual Studio Code gebruikt. Deze ziet er zo uit:

![<img src="Screenshot 2023-03-14 at 16.18.14.png">](https://camo.githubusercontent.com/a1c99090324003c4f0a548827996dc718d39ee1ca901c7af063657a4833b8576/68747470733a2f2f692e6962622e636f2f6733645133706a2f53636865726d61666265656c64696e672d323032312d30352d31392d6f6d2d30332d35362d31372e706e67)

Elke keer als ik begon met coderen pullde ik mijn repository naar Visual Studio Code. Zo had ik de laatste versie. Na het toevoegen/wijzigen van code maakte ik een commit aan, typte een commit message met de veranderingen. En vervolgens pushde ik mijn code naar github zelf.

Ik deed dit ongeveer nadat ik een "substantieel" deel van mijn code had toegevoegd/gewijzigd. Vaak deed ik dit meerdere keren per (3/4 keer). Zo was ik er zeker van dat als iets mis ging ik gemakkelijk weer de code kon terughalen.

# Bronnen
* https://git-scm.com/book/en/v2/Getting-Started-About-Version-Control