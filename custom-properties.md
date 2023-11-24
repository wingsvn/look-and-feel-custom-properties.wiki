# analyseren
Ik heb de opdracht gelezen en de bijbehorende artikel doorgenomen. Ik heb eerst terug gekeken naar de living styleguide en hierbij gelet op waar ik custom properties op zou kunnen toepassen. Ik heb voor het element button gekozen, omdat je hier een vaste styling aan gekoppeld kan worden.

# ontwerpen

Ik wilde het toch een twist geven en heb er dus voor gekozen om iets te maken buiten de living styleguide. Wel ben ik bij OBA gebleven met het design. Ik heb een ontwerp om de button heen gemaakt. Namelijk een lidmaatschap overzicht, met als button dat je lid kan worden. Dit is van nagebootst van een al bestaand design binnen de OBA-website. In het ontwerp komen niet alleen een vaste styling van de buttons voor maar ook het vaste kleuren palet van OBA. Hier kan ik goed de custom properties op toepassen.

<img width="200" alt="image" src="https://github.com/wingsvn/look-and-feel-custom-properties/assets/144009709/248b0ea6-a178-4a79-b2bb-520d2bc5a10e">

# bouwen
## css custom properties

Er zijn 6 kleuren en 2 fonts die terug komen in het ontwerp. Verder is er een duidelijke styling voor de button en container, namelijk vaste waardes voor de border, width, height en padding. Omdat deze properties steeds terug komen, heb ik in de custom properties een indeling gemaakt van het kleurenpalet, de fonts en de styling. 


```CSS
:root {
    /* colors */
    --body-color: #E4E9F7;
    --background-color: #fff;
    --text-color: #000;
    --primairy-color: #707070;
    --secundairy-color: #e30614;
    --tertiary-color: #c8c8c8;

    /* fonts */
    --title-size: 2rem;
    --label-size: 1.5rem;
    --text-size: 1rem;
    --button-size: 1rem;
    --title-font: arial, sans-serif;
    --text-font: helvetica, sans-serif;
    
    /* styling */
    --container-border: 0.1rem solid var(--tertiary-color);
    --container-width: 15rem;
    --container-height: 20rem;

    --label-padding: 0.1rem;

    --button-padding: 1rem;
    --button-border: none;
    --button-border-radius: 2rem;
    --button-width: 6rem;
```

Het ontwerp bestaat uit 3 containers, oftewel lidmaatschappen , met 2 verschillende stylen. Op de 2 containers en buttons met dezelfde styling heb ik op de elementen custom properties toegepast. Voor het ene ontwerp dat anders is van de rest, heb ik waar nodig aparte (nieuwe) code voor geschreven.

## css structuur

Als laatst ben ik nog een keer door mijn code heen gegaan om te kijken naar de structuur van mijn code. Dit houdt in: Geen dubbele code, maar zoveel mogelijk DRY en met shortcuts. Een duidelijke naamgeving, simpele namen die goed te refereren zijn naar elkaar. Code op juiste volgorde zoals die in html staan. Genoeg en consistente ademruimte. Dit allemaal zodat het niet alleen overzichtelijker is voor mezelf maar ook voor iemand die mijn code moet gebruiken.

```
css
 --container-border: 0.1rem solid var(--tertiary-color);
```

<img width="600" alt="image" src="https://github.com/wingsvn/look-and-feel-custom-properties/assets/144009709/ed4d3faf-ed00-4c0e-b7e9-60c05b8f661f">
