# Sprint 5 - Fix The Flow

...The Final Sprint. :c

## Week 1

### Monday

### Tuesday - CSS DAY: Animations with a bit of JS

We played around with `@keyframes`, animation properties, and a bit of JS near the end.

#### Animaties

According to Val Head, Animations are nice to use to give...

- Information about something
- Feedback after doing something
- Illustrate the relation between elements / functions
- Gives character to one's brand identity
- Demands attention for something (like a notification, error, or some other required field)

There are a few CSS function values that I didn't know about. `sibling-index()` and `sibling-count()`, which simplifies animating elements that are siblings of one another. This wasn't always possible. You can use them with `calc()`, for example `calc( 1s / sibling-count()`

What i learned with CSS is that the order that you declare keyframes in doesn't matter. The example below is valid CSS.

```CSS
@keyframes {

    0% {
        scale:1;
    }

    50% {
        scale:1.5;
    }

    100% {
        scale:1;
    }
}
```

But the following example is also valid CSS.

```CSS
@keyframes {

    50% {
        scale:1.5;
    }

    0% {
        scale:1;
    }

    100% {
        scale:1;
    }
}
```

#### JS

I've noticed for most UI interactinos you'll always want to start your script with `querySelector` to find the element you want to add interaction to.

Sanne showed us that with `addEventListener("click", function)` you can register clicks from the user to add additional functions.

```JS

// const, var of let and whatever the value is

addEventListener("click", functionName)
addEventListener("dblclick", functionName)

function functionName() {
    constName.classList.add("class-name"); // adds a class
    constName.classList.remove("class-name"); // removes a class
    constName.classList.toggle("class-name"); // toggles a class
    constName.classList.replace("class-name"); // replaces a class
}
```

In a really outdated way, you. can use alert("message")

```JS

*********/
/* again */
/*********/

// STAP 1 - document.querySelector
// JOUW CODE HIER
// zoek de div in de tiende li op in het document
// zoek de button in de tiende li op in het document
// maak een nieuw audio object aan met:
// https://assets.codepen.io/274456/wiehieuw.m4a

const againButton = document.querySelector("li[aria-label='again'] button")
const againDiv = document.querySelector("li[aria-label='again'] div")
const wieuwSound = new Audio("https://assets.codepen.io/274456/wiehieuw.m4a")



// STAP 2 - addEventListener
// JOUW CODE HIER
// laat de button luisteren naar click
// voer dan de function 'goAgain' uit

againButton.addEventListener("click", goAgain)

// STAP 3 - function en classList
function goAgain() {
	// JOUW CODE HIER
	// voeg de class 'again' toe aan de div
	// play wieuw
    wieuwSound.play()
	againDiv.classList.add("again")

	// als de button klaar is met de animatie
	// de function 'resetAgain' uitvoeren
	againDiv.addEventListener("animationend", resetAgain)

	function resetAgain() {
		// JOUW CODE HIER
		// verwijder de class 'again' weer van de div
        againDiv.classList.remove("again")

	}
}
```
