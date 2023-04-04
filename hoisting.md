# Hoisting

## Wat is hoisting?

Javascript wordt eigenlijk uitgevoerd in een aantal fasen. De compilatiefase en de uitvoeringsfase. Tijdens de compilatiefase wordt de code bekeken en alle variabele en functies vastgesteld. Tijdens deze fase worden de declaraties verplaatst naar "bovenkant" van hun eigen scope.

Hierdoor kunnen variabelen en functies al toegankelijk zijn voordat ze zijn gedeclareerd in de code. Hierdoor kunnen functies worden opgeroepen voordat ze in de code worden gedefinieerd. Dit is handig omdat je dan op een logische manier je functies kan plaatsen en hoeft dit niet per se bovenaan de code.

## Eigen ervaring

Zelf zat ik hier ook soms mee te worstelen, vooral bij het gebruiken van de client-side javascript code. Soms kreeg ik deze error:

<img width="636" alt="Screenshot 2023-04-04 at 23 15 14" src="https://user-images.githubusercontent.com/56078226/229925182-28f5fea0-5195-4b65-945f-c645fb5e8556.png">

Wat dit betekent is dat het document undefined is omdat ik op de server-side javascript zat te werken en hij dan niet het object kan vinden. Want dat is buiten de web pagina context. Later had ik door dat ik voor client-side javascript een andere file moest aanspreken om het te laten werken.