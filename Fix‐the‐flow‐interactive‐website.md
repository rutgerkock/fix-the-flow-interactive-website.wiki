## Analyseren


## Ontwerpen


## Bouwen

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


Dit is momenteel mijn js, grootste feedback hierop was dat ik er 1 functie van moest maken, dit is ook zeker het plan. Verder wil ik ook de een functie schrijven die de timout annuleert. 

## Testen


## Integreren 


