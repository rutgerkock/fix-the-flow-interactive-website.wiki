## Analyseren
Het plan is om een interactieve manier om de app van de opdrachtgever te ontdekken, dit wil ik doen door verschillende knoppen en tekstboxen toe te voegen aan een screenshot van de app. Op deze manier kan de gebruiker de app leren kennen zonder een saaie tekst te lezen.


## Ontwerpen
Na overleg met de opdrachtgever tot de conclusie gekomen dat beide design een goede optie zijn, maak basisversies van beide (als mogelijk) en kijk daarna wat de voorkeur heeft.

Design 1:

![image](https://github.com/rutgerkock/fix-the-flow-interactive-website/assets/114153177/1d8eb2c4-eac2-435e-b7d9-d363a3240177)


Breakdown:

![20796B86-12C5-49E7-815E-C12AF155BCDF_4_5005_c](https://github.com/rutgerkock/fix-the-flow-wireflow/assets/114153177/d7d1650a-f8e6-4250-b881-9b33ccbcab04)


Ik ben begonnen met het screenshot in Figma, heb wat dingen nagebouwd zodat ik er meer mee kan, zoals de ton. Ik heb knoppen toegevoegd op het scherm en tekstboxen om iets te weten te komen. Totaal zijn het 3 interacties.

<img width="520" alt="Screenshot 2023-12-04 at 11 19 39" src="https://github.com/rutgerkock/fix-the-flow-wireflow/assets/114153177/8c560d66-4072-4a46-a7b4-dd8a0dcad817">

## Bouwen

Het uiteindelijke design is een combinatie geworden van de eerste 2 designs, zie: [rutgerkock/fix-the-flow-interactive-website](https://rutgerkock.github.io/fix-the-flow-interactive-website/#waarom2_section)
### Interactieve weergave voor de app
Ik ben begonnen met het screenshot plaatsen, en vervolgens de functionaliteit van de buttons te coderen. Dit heb ik eerst gedaan met ```button.style.opacity ``` maar dit bleek later minder handig te zijn. Ik ben dus geswitched naar ```button.toggle.classlist ``` wat beter werkte. Ik heb vervolgens de knoppen een styling gegeven en een positie. Daarna ging ik aan de slag met een animatie, met feedback van Berat ben ik gaan kijken naar een soort groei animatie, en gekomen tot: 
```css .

opacity {
    animation: grow2 0.3s forwards;
}

@keyframes grow2 {
    0% {
      min-width: 1rem;
      min-height: 1rem;
      color: transparent;
      border-radius: 50%;
    }
  
    100% {
      min-width: 11rem;
      min-height: 5rem;
      color: white;
      border-radius: 1rem;
    }
  }

```

### Feedback 08/12
Mooi dat je comments gebruikt voor je javascript, Feedback op je ontwerp:

Probeer nog het vinkje beter aan de huisstijl toe te passen.
Verder goed bezig!!


clear timeout, maak andere kleur, haal bijv. leeg button weg na gebruik, zijn de vinkjes nodig? maak een enkele functie die je kan aanroepen.


``` javascript
document.getElementById('btn1').addEventListener('click', function() {
    btn1.classList.toggle('opacity');
    if (btn1.classList.contains("viewed")) {
        btn1.classList.remove('viewed');
    } else {
    }
    /*clear timeout, maak andere kleur, haal bijv. leeg button weg na gebruik, zijn de vinkjes nodig? maak een enkele functie die je kan aanroepen.*/
    setTimeout(() => {
        btn1.classList.toggle('opacity');
        btn1.classList.add('viewed');
    }, 5000);
});
```

Dit is momenteel mijn js, grootste feedback hierop was dat ik er 1 functie van moest maken, dit is ook zeker het plan. Verder wil ik ook de een functie schrijven die de timout annuleert. 


### Wisselen van layout
Ik had de hele website gemaakt met flex, alles onder of naast elkaar zetten en een max-width geven. Ik kreeg hier later problemen mee in het responsive maken op verschillende schermformaten. Heb dus een middag opgeofferd om te wisselen naar een flex layout. Hiermee heb ik het nu voor elkaar met een paar Media Queries om makkelijk van layout te wisselen. Ook ben ik wat vertrouwder met grid gebruiken. 

```css
.parent {
    display: grid;
    grid-template-columns: repeat(5, 1fr);
    grid-template-rows: repeat(7, min-content);
    grid-column-gap: 0px;
    grid-row-gap: 0px;
}

.section1 { grid-area: 1 / 1 / 2 / 6; }
.section2 { grid-area: 2 / 1 / 3 / 6; }
.section3 { grid-area: 3 / 1 / 4 / 6; }
.section4 { grid-area: 5 / 1 / 6 / 6; }
.section5 { grid-area: 6 / 1 / 7 / 6; }
.section6 { grid-area: 7 / 1 / 8 / 6; }
.section7 { grid-area: 4 / 1 / 5 / 6; }

.section1, .section2, .section3, .section5, .section6, .section7 {
    padding: 0 8% 0 8%;
}

.section1, .section2, .section3, .section4, .section5, .section6 {
    padding-top: 4rem;
}
```

### Nieuwe app-preview
Een nieuwe om de app interactief weer te geven. Wat ik nu heb gedaan is dat ik afhankelijk van het minimale scherm formaat een animatie heb waar het telefoon "scherm" opzij schuift en een tekstblokje in beeld komt met een uitleg rondom die sectie van de app. Op het scherm zit een kleine ronde knop met een "pulse" animatie, waarmee de zojuist uitgelegde animatie in werking gezet wordt. Na de eerste klik op de knop wordt de pulse animatie stopgezet. 

```css
.button_phone {
    position: absolute;
    background-color: dodgerblue;
    z-index: 823;
    width: 2rem;
    height: 2rem;
    border-radius: 50%;
    border: none;
    cursor: pointer;    
    animation: pulse 1s infinite;
}

#button_phone_1 {
    left: 55%;
    top: 22%;
}

.button_phone.pulse {
    animation: none;
}

@keyframes pulse {
    0% {
        transform: scale(0.9);
    }
    50% {
        transform: scale(1.1);
    }
    100% {
        transform: scale(0.9);
    }
}

.toggle_phone {
    margin-left: -10rem;
}

#text_container.toggle_text {
    margin-left: -1rem;
}

```

## Testen
Taak:
De gebruiker gebruikt de knoppen om iets te weten te komen over de app.

Scenario:
Je hebt gehoord over bRain en overweegt te investeren, maar wil eerst meer te weten te komen over het product (De app), en probeert hier iets te over te vinden op hun website.

proef-test:
Pulse-animatie maakt het voldoende duidelijk dat er iets te vinden is achter de knop.

Gebruikerstest:
In eerste instantie de knop gemist. De website heeft uitgebreide informatie dus mistte niet per se iets, maar de knop is niet duidelijk genoeg. Idee: Maak de knop ietsje groter en voeg een mooie krul-pijl toe aan de pagina, onderaan de app-sectie. Hiermee zorg je dat de gebruiker na het lezen over de app, naar de interactieve preview gestuurd wordt, en dan door de pulserende knoppen op eigen iniatief op onderzoek gaat.

### Feedback Krijn

Zero state is uitstekend.

Verbeterpunten
> Gebruik voor de afbeeldingen op de startpagina of achtergrond afbeeldingen of responsive images. (Zie: [mdn.org](https://developer.mozilla.org/en-US/docs/Learn/HTML/Multimedia_and_embedding/Responsive_images)
> Gebruik geen tabindex
> Form inputs moeten volledige border hebben

## Integreren 
De pagina staat live op GitHub pages


## Feedback, Feedforward en progressive disclosure

### Feedforward
Op mijn webpagina gebruik ik feedforward om duidelijk te maken dat een button een functie heeft. Ik doe dit met een pulserend effect om aan te geven dat de knop niet statisch is, maar een functie heeft. 

![image](https://github.com/rutgerkock/fix-the-flow-interactive-website/assets/114153177/e0c38a94-f1d1-4959-bc3d-a9bd8fed6589)


### Feedback
Nadat de gebruiker de tekstwolk heeft geopend stopt de button met het pulserende effect waardoor het duidelijk wordt dat die tekstwolk bekeken en gesloten is.

![image](https://github.com/rutgerkock/fix-the-flow-interactive-website/assets/114153177/0a456f9f-1197-4fc8-9d00-b8c239178fda)

### Progressive Disclosure
De gebruiker krijgt pas meer opties te zien nadat deze uitgeklapt worden.

![image](https://github.com/rutgerkock/fix-the-flow-interactive-website/assets/114153177/09bf8985-169b-4751-8cb9-bf50c2b02094)
![image](https://github.com/rutgerkock/fix-the-flow-interactive-website/assets/114153177/4f58da7f-8c13-4d85-a759-2f7615504088)


### Feedback
Ziet er goed uit, zelfde als vorige feedback, maak het effect groter/uitgebreider/duidelijker zodat het beter zichtbaar is. En het duidelijker is dat er meer informatie achter de interactie zit.


## Zero State

Wat is er?

Er is een pagina met informatie over het besparen van regenwater. Je kan meer informatie vinden door middel van artikelen en er is een formulier die je kan invullen om meer informatie te krijgen over bRain.

Waar ben je?

Ik heb op de hoofdpagina van de website. Het is een onepage website.

Waar kan je naartoe?

Je kan naar de verschilende kopjes met informatie over bRain, je kan naar verschillende artikelen en je kan naar een formulier.