# Linters & Formatters

## Wat is een Linter?

Een linter is een statische code-anlyseer tool die fouten, bugs, opmaakfouten en foutieve constructies kan markeren in jouw code. Dit is super handig voor het vinden van de oorzaak waarom jouw code soms niet werkt. Ook is het een manier waardoor, als je het goed insteld, het lijkt alsof een applicatie is geschreven door één persoon. Dit zorgt ervoor dat het netjes en overzichtelijk blijft en bugs en errors sneller opgelost kunnen worden. Linters werken automatisch dus als het eenmaal is ingesteld, helpt hij je altijd. Zelf heb ik ESLint gebruikt omdat dit de meest bekende is van allemaal. Je kan hem volledig naar eigen wens instellen zodat hij je alleen wijst op bepaalde dingen, maar voor mij waren de standaard instellingen genoeg.

Hieronder zijn een aantal voordelen opgesomd:

1. Minder fouten in productie
2. Leesbare en consistente code
3. Objectieve meting van de code kwaliteit
4. Veiligere code
5. Het leert (met name) nieuwe Developers over code kwaliteit.

<img width="844" alt="Screenshot 2023-03-14 at 18 16 00" src="https://user-images.githubusercontent.com/56078226/225089061-5bbfd826-9d9a-4911-8a32-975757a42cd5.png">

Hierboven is een voorbeeld van een Linter. Je ziet dat hij aangeeft dat ik removeMatchButton heb aangemaakt maar hem nergens vervolgens niet gebruik. 

## Wat is een Formatter?

Als je code schrijft moet je op veel dingen letten, zoals spaties, indenten, tabs, semi-columns ; en ga zo maar door. Een formatter helpt je om je code consistent en overzichtelijk te maken. Zo is het fijner om in de omgeving te werken en is het makkelijker om fouten te vinden. Zelf heb ik als formatter standaard 'Beautify' gebruikt.

## Hoe gebruik ik het?

Bij mij staat ESLint standaard aan in Visual Studio Code. Je kan hem ook handmatig installeren, dit doe je zo.

1. npm install eslint --save-dev
2. ./node_modules/.bin/eslint --init
3. ./node_modules/.bin/eslint/jouwbestand.js

# Bronnen
* https://eslint.org/docs/latest/use/getting-started
* https://medium.com/@ryconoclast/why-you-should-use-a-code-formatter-4f02dd40db14
* 