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

Dit is momenteel mijn js, grootste feedback hierop was dat ik er 1 functie van moest maken, dit is ook zeker het plan. Verder wil ik ook de een functie schrijven die de timout annuleert. 

## Testen


## Integreren 


