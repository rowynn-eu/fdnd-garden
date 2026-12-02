# Introduction

In the previous chapter I learned how to set a variable using `let` (which is also possible with `const`, so that it remeains the same, and cannot be altered, and `var` which is also a way to do it.)

Recap:

- The first time you define a variable, you have to define it with `let`.
- The next time you use that variable, you should NOT use `let` anymore. Directly use the variable by its name.
- `variable + 3` performs an operation that adds 3 to the variable. It does NOT modify the variable.
- Be careful of hardcoding. Do not replace `variable + 3` with a number because we want our code to work for any value given to variable.
- The + operator adds the 2 numbers on its left and right
- The * operator multiplies the 2 numbers on its left and right

## Lesson 1 - Basics

> `let` is only for declaration.

The first time you define a variable, you have to define it with let, however, the next time you use that variable, you should NOT use let anymore; here's an example:

```JS

let year = 2026
let next = year + 1
```

### Hardcoding

Hardcoding is defining another variable with an absolute value, such as the example below. You don't want to do this, because you already have a variable for the current year, why not just add +1 to the variable year, since you've declared it previously? That way you don't have to go back and change next to a new absolute value, you just need to change year, (which, when more advanced, you can call from the user with an API)

Especially since `next` is supposed to be an increment of + y, y being whatever value you want.

```JS
// is used to comment code

let year = 2026
let next = 2027
```

### Operators

Addition
`valueX + valueY`

Multiplication
`valueX * valueY`
