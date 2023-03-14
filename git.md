# Version Control

Version Control is als het waren een systeem voor het beheren van verschillende versies code over tijd. Je begrijpt natuurlijk wel dat code veel verschillende versies heeft naarmate een project vordert. Hierbij is het belangrijk om alle code die je schrijft op een efficiente manier te kunnen beheren. Git is hierbij de belangrijkste versiebeheer methode. 

De meeste applicaties worden gebouwd door grote teams die aan allerlei verschillende componenten van de site tegelijk werken op verschillende computers. Het is dan van belang dat iedereen met de laatste geupdate versie werkt van de applicatie. Deze versie wordt doormiddel van git gezet op github. Je kan met de "pull" request deze laatste versie van de applicatie lokaal op jouw computer "clonen". Als je dan wijzigingen aanbrengt in de code om dingen te testen hoef je niet bang te zijn dat de gehele applicatie op zijn gat komt te liggen, omdat elke versie code wordt opgeslagen zodra jij deze pusht naar de main (master) branche. Als je een eerdere versie van de code wil terughalen kan dit gemakkelijk.

Nieuwe code toevoegen aan de applicatie doe je gemakkelijk in 4 stappen. Ik gebruik zelf Visual Studio Code omdat deze editor eigenlijk alles bevat wat je als developer nodig hebt.

1. Je bekijkt de wijzigingen die je hebt gemaakt in je code editor. 
2. Je staged de wijzigingen en voegt hierbij een commit message (wat je hebt veranderd/toegevoegd)
3. Je commit de wijzigingen.
4. Je pusht de nieuwe code naar github

Na deze 4 stappen staat de nieuwste versie van je code op github en kunnen andere devolopers waar je mee samenwerkt deze versie ook gebruiken. Zo is je hele team weer up-to-date!

![Image Version Control](https://git-scm.com/book/en/v2/images/distributed.png)

# Hoe gebruik ik github?

Ik zelf heb eerst geëxperimenteerd met de commandline. Zelf had ik hier nog nooit echt mee gewerkt. Ik vond het iets te robotachtig aanvoelen dus uiteindelijk heb ik de ingebouwde versie van Visual Studio Code gebruikt. Deze ziet er zo uit:

![Image Visual Studio Code](https://previews.dropbox.com/p/thumb/AB1udJoQh647ohoPwtzH8J0A4qP8gk72lIFwp0WGK9RfnjuAcQ8_22mn3VS7Y7iHfXY3pXn3hqUutPl7N1VZE7INtwXq0RbA56r9jIP-rE1kUuN1MJUpC1MS6WOJR0hDYx0f3Y49xAQkz2_KgeC26LLkv3esuG8Sttl7JZv_JO_TLkukYDwmZXmnbNlqxPJMA00WTOsW4e8fu8WmiRhBkydlOaa6ih0NjI1YaKT6i6BY9A_gC4ZG5F2Isb2Pg1WlULPrEP7_OH7DK-3HXOALOQ9SSVXwDznJNgGHXmg2JwfJM01ekpuiT1xSTDR2dp7xsRu9spV8sbTAdpNgZ0sqfIDx6P7bsO62awceDTYdPOGfxB_pnBUoY9B4CD5JzT_PsCkMkI9VdbcbFR8PD0Tif_Pa/p.png)

Elke keer als ik begon met coderen pullde ik mijn repository naar Visual Studio Code. Zo had ik de laatste versie. Na het toevoegen/wijzigen van code maakte ik een commit aan, typte een commit message met de veranderingen. En vervolgens pushde ik mijn code naar github zelf.

Ik deed dit ongeveer nadat ik een "substantieel" deel van mijn code had toegevoegd/gewijzigd. Vaak deed ik dit meerdere keren per (3/4 keer). Zo was ik er zeker van dat als iets mis ging ik gemakkelijk weer de code kon terughalen.

# Bronnen
* https://git-scm.com/book/en/v2/Getting-Started-About-Version-Control