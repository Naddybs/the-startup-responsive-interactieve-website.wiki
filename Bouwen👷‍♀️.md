# Bouwfase versie 1

## Principes en conventies

***

### Code conventies
`Inspringen;` 

* het gebruik van consistente layout, en het inspringen van de code om de structuur ervan duidelijk te maken. Dus bijvoorbeeld 2 spaties om de code leesbaar te houden.

<details><summary>Voorbeeld toepassing</summary>
<img width="600" alt="Schermafbeelding 2024-01-24 om 03 26 29" src="https://github.com/Naddybs/the-startup-responsive-interactieve-website/assets/144009698/eb7e3834-4e65-4f7a-8e00-439314307123">

</details>

`Namen van classes en ID's;` 

* Duidelijke en beschrijvende namen aan mijn HTML-elementen geven om de structuur van mijn pagina gemakkelijker te begrijpen. Bijvoorbeeld, de kop van mijn pagina aangeven met een 'Header'

<details><summary>voorbeeld toepassing</summary>
<img width="600" alt="Schermafbeelding 2024-01-24 om 03 30 11" src="https://github.com/Naddybs/the-startup-responsive-interactieve-website/assets/144009698/72e76f2a-c28d-4838-b838-260acd59009b">

</details>
`Scheiding HTML en CSS;` 

* De CSS en HTML code gescheiden houden van elkaar. Dit maakt het gemakkelijker om wijzigingen aan te brengen en maakt je code overzichtelijker.

<details><summary>voorbeeld toepassing</summary>
<img width="600" alt="Schermafbeelding 2024-01-24 om 03 34 26" src="https://github.com/Naddybs/the-startup-responsive-interactieve-website/assets/144009698/89d32824-a371-4485-9902-785d43f345e0">
</details>

`Alt-tekst voor afbeeldingen;`
* Voor toegankelijkheid voeg je altijd een Alt-tekst toe aan afbeeldingen om de inhoud of betekenis ervan te beschrijven.
<details>
<img width="600" alt="Schermafbeelding 2024-01-24 om 03 37 17" src="https://github.com/Naddybs/the-startup-responsive-interactieve-website/assets/144009698/9cb3a8d2-5b06-4f86-af0a-f3a88488e096">
<summary>voorbeeld toepassing</summary>

</details>

`Comments;` 
* Voeg commentaar toe aan de code om te verklaren/uit te leggen wat het doet. Dit helpt jou en andere om je code te begrijpen.
<details><summary>voorbeeld toepassing</summary>
<img width="600" alt="Schermafbeelding 2024-01-24 om 03 40 50" src="https://github.com/Naddybs/the-startup-responsive-interactieve-website/assets/144009698/9075ece2-b7e4-4ca9-b51b-f9731e92f728">

</details>

***

### Interactie en JavaScript
De oorspronkelijke interactie die ik wilde implementeren was het scrollen naar een bepaalde sctie van de pagina via een button. Echter werd mij uitgelegd dat dit ook via een link kan met behulp van css. Ik had dit geprobeerd, alleen was de scroll animatie niet te zien. Ik heb er dur toch voor gekozen om dit met behulp van JavaScript te proberen. Het idee was dus om een Java interactie te implementeren waarmee bij het klikken op een knop een soepele scroll animatie wordt geactiveerd. Hiermee kan de gebruiker gemakkelijk navigeren naar het hoofddoel van de pagina, namelijk het inplannen van een afspraak.

_Code breakdown:_

```JavaScript

// scroll to contact section (voor elke browser)
document.querySelector('.appointment-button')
    .addEventListener('click', function() {
        const contactSection = document.getElementsByClassName('contact')[0];
        contactSection.scrollIntoView({ behavior: 'smooth' });
    });
```

1. Ik heb eerst de button met de class ".appointment-button" geselecteerd.
2. Vervolgens heb ik een eventListener toegevoegd aan de knop, die reageert op het klikken van de knop. Zodra er dus op de knop wordt geklikt wordt de interactie geactiveerd.
3. Daarna wordt de section geselecteerd die ik wil weergeven na het klikken op de knop. De sectie wordt geselecteerd aan de hand van de class 'contact'.
4. Tot slot zorgt de laatste regel code voor een soepele scroll animatie naar de geselecteerde section. De { behavior: 'smooth' } voegt een vloeiende overgang toe in plaats van een sprong naar de section.

Ik heb hiermee een soepele overgangsanimatie kunnen bereiken door het gebruiken van Java.

***

### Custom properties + DRY CSS
Voor de implementatie van de code heb ik gebruik gemaakt van custom properties om de consistentie van de code te verbeteren. De code is ontworpen met behulp van fundamentele principes van het web, waarbij ik aandacht heb besteed aan de structuur en herbruikbaarheid van de code.
Herbruikbare waarden en stijlen worden centraal gedefinieerd in de root, wat zorgt voor consistentie en het is makkelijker te onderhouden, want je kan hiermee makkelijker wijzigingen aanbrengen.

```CSS
@import url(header.css);
@import url(main.css);

@font-face {
    font-family: "Aktiv Grotesk1";
    src: url("../assets/Font/AktivGrotesk_Rg.ttf");
}

@font-face {
    font-family: "Aktiv Gotesk2";
    src: url("../assets/Font/AktivGrotesk_Bd.ttf");
}

@font-face {
    font-family: "Aktiv Grotesk3";
    src: url("../assets/Font/AktivGrotesk_Lt.ttf");
}

:root {
    --background-gray: #f6f6f4;
    --primary-gray20: #eaeae6;
    --primary-gray50: #c6c5bd;
    --primary-gray70: #9b9a92;
    --primary-gray99: #3c3b34;
    --accent-red: #ff6b6b;
}
```
Hier heb ik CSS variabelen gedefinieerd binnen de :root pseudo class. Deze variabelen bevatten herbruikbare kleurwaarden die in de hele stylesheet kunnen worden gebruikt. 


```CSS
.design-sprint-card{
    background-color: var(--accent-red);
    border: 3px solid var(--primary-gray20);
    border-radius: .5em;
    box-shadow:  0 5px 15px rgba(31, 22, 22, 0.565);
    margin: 2em;
```
Hier wordtbijvoorbeeld de achtergrondkleur van de card ingesteld op de eerder gedefinieerde custom property, "--accent-red". Dit zorgt voor een consistente kleurstijl door het hele project.
***

### @MediaQueries

Responsiveness gaat over het maken van websites die zich aanpassen aan verschillende schermformaten, zoals die van mobiele telefoons, tablets en desktopcomputers. Het doel hierbij is om de website er op alle apparaten goed uit te laten zien en goed te laten werken, zodat mensen een goede gemakkelijke ervaring hebben, ongeacht welk apparaat ze gebruiken.

Voor dit project ben ik begonnen met het bouwen van de website aan de hand van een mobiele schermformaat. Maar omdat niet alle schermen hetzelfde zijn en de content hierdoor veranderd, heb ik breakpoints toegevoegd.

```CSS
/* schermcontent tussen 600px en 768px */
@media screen and (min-width: 601px) and (max-width: 768px) {
    .design-sprint-steps ul li {
        right: 18em;
    }
    .design-sprint-steps ul li article {
        width: 500px;
        padding: 2rem;
    }
    .design-sprint-steps ul li:nth-child(even) article {
        left: 2.5em;
    }
}
```
In dit voorbeeld laat ik zien hoe media queries ervoor kunnen zorgen dat de website kan veranderen aan de hand van verschillende schermformaten. 

1. Als het scherm tussen de 600 en 768 pixels breed is, verander dan -->
_Verplaats sommige stappen naar rechts, maak articles breder en voeg wat ruimte toe aan bepaalde articles._
```CSS
/* schermcontent tussen 769px en 1024px */
@media screen and (min-width: 769px) and (max-width: 1024px) {
    .design-sprint-steps ul li {
        right: 0;
    }
    .design-sprint-steps ul li article {
        width: 300px;
    }
    .design-sprint-steps ul li:nth-child(odd) article {
        left: 40px;
    }
    .design-sprint-steps ul li:nth-child(even) article {
        left: -375px;
    }
}
```
Als het scherm tussen de 769 en 1024 pixels breed is, verander dan -->
Zet sommige stappen weer op hun plek, maak articles smaller, en verschuif specifieke articles naar links of rechts.



