# Sprint 5 - Fix The Flow

...The Final Sprint. :c

## Week 1

### Monday - Sprint Planning

dude was there even something worth writing down? i'm not sure! Something about Wireflows and Wireframes again, but I'm already familiar with those concepts.

I think what sucks is that I've already done most UI work in previous sprints, so figuring out what I can make that is presentable as 'evidence' for the endterm is going to be difficult and tedious...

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

### Wednesday - UI Events w/ Joost Faber

I learned some cool things today.

Joost Faber was showing a demo on how to make a toggle class script in JS, and did a live demo. It was very low stakes and simple, as it was the following...

```JS
const b = document.querySelector(button)
const p = document.querySelector(p)

b.addEventListener("click", t)

function t() {
    p.classList.toggle("visible")
}
```

---

Some things I learned from the workshop that are handy...

- console.log($0) to log the currently selected element
- anonymous functions
- arrow functions

> An anonymous function is a function without a function name. Only function expressions can be anonymous, function declarations must have a name:

```JS
// Anonymous function created as a function expression
(function () {})

// Anonymous function created as an arrow function
() => {};
```

An example showcasing arrow functions.

```JS
add(a, b) => a + b
```

```JS
function add(a, b){
    return a + b
}
```

---

### Friday

Today was a nerd talk, that was interesting.

I learned that...

- `const` = `constant`
- functions without a name are called `anonymous functions`
- functions that are reliant on an event listener are `callback functions`
- parameters are a kind of `variable`
- `document` and `classList` are objects. It's what makes JS an object oriented programming language.
- You can recognize functions by their paranthesis. `()`. They always have them, and JS has a bunch of built in functions, like addEventListener.
- querySelectorAll is a function that pulls a static NodeList that represents a list of elements.
- scope = were a variable can be called upon, it can only live inside where it is declared. So, putting it at the root of the js file outside of any function, means all functions within that file can use that variable, but if you declare it inside of a function, or the curly brackets, it can only live inside that 'body' of the function.

> The Element method querySelectorAll() returns a static (not live) NodeList representing a list of elements matching the specified group of selectors which are descendants of the element on which the method was called.

## Week 2

### Monday

`console.log(event)` or any othe parameter gives you all the information you could need. i'm pretty sure i learned it last friday too but i forgot about it.

it's golden.

### Tuesday

learned how to make cool fake cubes with conic-gradient together with Sanne! :3

```CSS
background-image: conic-gradient(from 90deg at 0.5em 0.5em, transparent 90deg, #0002 0 225deg, #0001 0);
```

i also had an interview with a bunch of students and an introspective conversation about AI use with Sanne. he believes there are plenty of ambitious students here, but i'm not sure. i think a lot of the less ambitious ones will want to team up with them in order to be able to get away with less work.

### Wednesday

change event is waarschijnlijk het best om de setCustomValidity schoon te maken
setCustomValidity moet je weghalen

- // op de fieldset change event delegation (mdn)(
- // event delegation zetten op de field event alle events die hier op nbinnen komen wil ik hier opvangen, later uitzoeken waar die klik vandaan komt
- // krijn zegt het is oud en shitty, en developer unfriendly

another interview today

### Week 3

### Monday

I skipped class because I wasn't feeling well. The AI doomspiral is getting to me.

I read the workshop that was scheduled for today and taught by Berat, and I've learned about a few new terms regarding navigation and labels:

- Labels are important and every UI element needs one. (Something I already knew.)
- There are two types of labels, a 'Straatnaambordje' (streetsign), and a 'Wegwijzer' (Guiding Label)
- A streetsign label says what it is. Such as 'Search' or 'Menu'. It's a form of feedback.
- A guiding label shows where you can go towards, such as a greyed out 'Movies & More' button. This is feedforward.
