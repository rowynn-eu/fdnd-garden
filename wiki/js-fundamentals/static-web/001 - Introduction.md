# Introduction

This is the introduction to programming course. It's very short, each Chapter has a short lesson, with some being exercises while others are theory.

## Lesson 1 - Basics

Below is a summary of this lesson.

- Programming is the art of writing instructions to the computer such that it achieves your desired task.
- Learning programming is a process of making mistakes and learning from them
- Do NOT get discouraged when you can't solve a challenge.
- A variable is used to store information so that you can use it and manipulate it later on.
- let age = 21 creates an age variable that is 21.

### Basics

> Programming is the art of writing instructions to the computer such that it achieves your desired task.

> We want to say this loud and clear, learning programming is a process of making mistakes and learning from them. Do NOT get discouraged when you can't solve a challenge.

## Lesson 2 - Variables

- let is a keyword that we use to create a new variable
- It is then followed by the name of the variable
- Then followed by the equal sign = which assigns it (or gives it a value)
- Then followed by the value of the variable.
- Make sure to give descriptive names for your variables.

### Variables

> A variable is used to store information so that you can use it and manipulate it later on.

In JS, they are defined as...

```JS
let variable = value

let age = 23

let height = 175

let temperature = -5
```

> **let** is a keyword that we use to tell the computer that we want to create a new variable.

> Notice that defining a variable looks more or less like this: let NAME = VALUE

> The let keyword must be written in lowercase. Other variations won't work.

#### Naming Variables

You will have multiple variables later on, so it's important to give each one a descriptive name.

> The let keyword must be written in lowercase. Other variations won't work.

> The value of the variable (however) is a number that our variable will hold. This can be changed and manipulated later on.

## Thoughts

This first chapter was straightforward and pretty easy.

I'm not sure why let doesn't show up in later JS examples and why const is used instead.

A quick AI overview from duckduckgo states

> In JavaScript, const is used for variables that should not be reassigned after declaration, while let is used for variables that can be reassigned within their scope. Both const and let are block-scoped, meaning they are only accessible within the nearest curly braces {}, unlike var which is function-scoped.

eeksforgeeks states however..

> **var**: Declares variables with function or global scope and allows re-declaration and updates within the same scope.
> **let**: Declares variables with block scope, allowing updates but not re-declaration within the same block.
> **const**: Declares block-scoped variables that cannot be reassigned after their initial assignment.
