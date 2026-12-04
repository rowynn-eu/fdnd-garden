## Introduction

We'll be making a caculator app.

Jad explains we have everything we need to make a calculator (which I agree with), and why we're using JavaScript.

His explanation is neat, but for me it's because it's going to be required for my career.

One thing that is worth noting down is...

> Java and JavaScript are not similar at all. The only similarity is the fact that both of them contain the word Java.

I truly did think prior to this that they had at least _something_ in common, but they don't.

Recap so far:

- Define a variable. Example: let year = 2020
- Use an existing variable. Example: year (assuming it was already defined)
- Use functions to reuse logic in your code. For example ,the function sum that we defined
- Using return inside a function which represents the result of the function
- Using the following operators to do mathematical computations: + - * /

### Import / Export

Je kan functions exporteren, en die keyword zorgt ervoor dat je het kan exporteren en importeren in een andere bestand.

```JS
// index.js
import {sum, subtract, multiply, divide} from "./calculator.js"



// calculator.js
export function sum(a, b) {
return a + b
}

export function subtract(a, b) {
return a - b
}

export function multiply(a, b) {
return a * b
}

export function divide(a, b) {
return a / b
}
```
