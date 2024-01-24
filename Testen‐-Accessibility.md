
# Accessibility test
Toegankelijkheid is een belangrijk aspect van webdesign dat ervoor zorgt dat websites. voor iedereen bruikbaar zijn, inclusief met beperkingen. Dit vind ik zelf zeer belangrijk omdat je hele website draait om de uiteindelijke eindgebruiker en daarbij moet je ook rekening houden met gebruikers die beperkingen hebben. Hieronder lees je de stappen die ik heb genomen om de toegankelijkheid van mijn website te testen en verbeteren.


***

## Alt-teksten en semantische HTML
Een belangrijk onderdeel van toegankelijkheid op websites is het toevoegen van alternatieve teksten aan afbeeldingen. Dit is van belang voor gebruikers met visuele beperkingen. Alt-teksten verschijnen als een afbeelding niet kan worden geladen en worden voorgelezen door schermlezers, waardoor mensen met visuele beperkingen de context van afbeeldingen begrijpen.
* Hierbij is het belangrijk om te letten op hoe je je alt teksten verwoord. Probeer het zo duidelijk, specifiek en beschrijvend mogelijk te maken, maar niet te lang. 

> Dit is een voorbeeld van hoe ik het heb toegepast:
<img width="760" alt="Schermafbeelding 2024-01-23 om 22 00 55" src="https://github.com/Naddybs/the-startup-responsive-interactieve-website/assets/144009698/5630d08c-8468-48c4-afe1-21e8ddd74a81">

Hier ben ik achtergekomen bij het nakijken van mijn HTML via een `HTML validator tool`. Dat is niet het enige, het is ook van cruciaal belang voor toegankelijkheid dat de `structuur van je HTML semantisch `is. Dit is omdat semantische HTML helpt bij het creëren van een `betere gebruikerservaring` voor alle gebruikers, inclusief mensen met beperkingen. 

<img width="600" alt="Schermafbeelding 2024-01-22 om 15 12 40" src="https://github.com/Naddybs/the-startup-responsive-interactieve-website/assets/144009698/a63cf1e1-3b39-450a-a8a0-99a91aaabe83">

### Waarom is het van belang?

Het maakt de inhoud begrijpelijker door de juiste elementen te gebruiken met een bepaald specifiek doel dat duidelijk is zoals headers, articles etc. Ook wordt de inhoud navigeerbaarder, door semantische elementen te gebruiken als <nav> die helpen bij het identificeren van navigatiegedeelten op je website. Daarnaast gebruiken schermlezers de semantische structuur van de HTML om de inhoud van een pagina aan gebruikers voor te lezen. Hoe beter je HTML hoe beter het wordt geïnterpreteerd en gepresenteerd aan gebruikers door de schermlezers. Het draagt tot slot ook bij aan een betere SEO, waardoor zoekmachines de inhoud beter begrijpen en indexeren.
<img width="644" alt="Schermafbeelding 2024-01-23 om 23 34 27" src="https://github.com/Naddybs/the-startup-responsive-interactieve-website/assets/144009698/de5fcb09-4a5d-4c14-89d3-cf5ec60fd84f">

***



##  Lighthouse test
<img width="600" alt="Schermafbeelding 2024-01-22 om 16 03 19" src="https://github.com/Naddybs/the-startup-responsive-interactieve-website/assets/144009698/454f8401-2e39-46c9-bba9-1b236fd639d7">

Een lighthouse test is een tool die wordt gebruikt om de algehele prestaties, toegankelijkheid, SEO etc van een website te beoordelen. Het stelt ons in staat om potentiele problemen te identificeren en verhelpen, zodat de gebruikservaring wordt verbeterd. 


### Kleurcontrast
Uit mijn lighthouse test resultaten is gebleken dat er op bepaalde achtergronden en knoppen geen goede kleurcontrast verhouding zat. Dit kan problemen veroorzaken voor mensen met visuele beperkingen. Dit heb ik opgelost met de color analyzer tool, waarbij ik teksten heb aangepast en verschillende kleurcombinaties heb getest voor een beter resultaat.

> Lighthouse test issues

<img width="600" alt="Schermafbeelding 2024-01-22 om 16 05 48" src="https://github.com/Naddybs/the-startup-responsive-interactieve-website/assets/144009698/13b92481-03ac-4c5e-8b2d-f721c3b0efcb">

> color analyzer tool toepassing

<img width="600" alt="Schermafbeelding 2024-01-22 om 16 38 47" src="https://github.com/Naddybs/the-startup-responsive-interactieve-website/assets/144009698/cdf2b437-f793-4c26-962e-3cc8e78f38b6">


***

### Toetsenbord navigatie
Hoewel het gebruik van de tab-toets om door linkjes en knoppen te navigeren goed werkte, is het ook belangrijk om te zorgen voor een goede navigatie tussen de verschillende secties van de pagina met het toetsenbord.
> Dit is een feedback punt voor mezelf, ik wil hierin verbeteren en ervoor zorgen dat gebruikers in staat zijn om eenvoudig tussen secties heen te navigeren. Mogelijk op te lossen door buttons?

### Screenreader test
<img width="600" alt="Schermafbeelding 2024-01-22 om 17 55 49" src="https://github.com/Naddybs/the-startup-responsive-interactieve-website/assets/144009698/281a9813-a555-4278-8d0a-d75bcd7fc786">

## Lighthouse test Lifely officiele website

<img width="600" alt="Schermafbeelding 2024-01-23 om 23 42 07" src="https://github.com/Naddybs/the-startup-responsive-interactieve-website/assets/144009698/f14d2780-72c4-4d4d-ba04-60c8535b0546">

<img width="600" alt="Schermafbeelding 2024-01-23 om 23 41 39" src="https://github.com/Naddybs/the-startup-responsive-interactieve-website/assets/144009698/a7a21f69-c711-4080-9141-48f20a80e76b">

### Kleurcontrasten:
Wat mij is opgevallen uit de lighthouse test is dat lifely's huisstijl kleuren geen goede kleurcontrasten hebben als ze gecombineerd zijn. Vooral het rode, witte en het grijze, witte. Dat is niet handig aangezien het wel kenmerkend is voor het huismerk. Misschien dat ze alternatieve kleurtinten gebruiken dat wel goed samengaat en nog overeenkomt met de kleuren die ze hebben. Als je alleen al het grijze verandert naar zwart en de teksten zwart maakt zou het heel wat verschil maken.

### Labelen en buttons:

Toegankelijke knoppen zorgen ervoor dat iedereen je website effectief kan gebruiken. Voor mensen die gebruik maken van schermlezers, die tekst voorlezen, zijn goed ontworpen knoppen van belang. In dit geval is de knop van Lifely gelabeld als button en weet je niet wat de inhoud is van de knop.

Je kan dit verhelpen door simpelweg beschrijvende tekst te hebben op je knop. Wat nog beter is, is het gebruiken van een aria-label. Dit geeft namelijk een duidelijke beschrijving van wat de knop doet, waardoor mensen met visuele beperkingen, die gebruikmaken van screen-readers, de functionaliteit van de. knop kunnen begrijpen.

