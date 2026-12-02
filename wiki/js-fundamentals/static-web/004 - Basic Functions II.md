## Introduction

> ...to skip to a certain chapter, you can do so from the Help Center (bottom-right corner). However, this is discouraged as the course follows a carefully planned structure and many chapters build upon previous concepts.

Even if I'm cocky and I think I can get the general gist of the basics, I'm going to follow each of them step by step, each day.

Summary:

- Functions can have multiple parameters, they should be separated by a comma (and a space for readability)
- The argument is a value passed to a function. The argument becomes the parameter for that specific function call.
- The parameters of a function are only accessible inside that function (this concept is called variable scope).
- You can store/save the result of a function in a variable.

### Multiple Parameters

Functions can have 0 or more parameters.

`add(a, b)`
Note that even though we have 2 arguments, we will always have 1 output (result):

The `5` that is passed to triple in `triple(5)` is called an argument.

### Variable Scope

The parameters of a function are only accessible inside that function. That means from the opening { until the corresponding closing }.

This concept is called the scope of a variable.

```JS
function sum(x, y) {
    return x + y
}

let total = sum(10, 20)

```

If i'm understanding things right, you can label `x` and `y` whatever you want. `number1` and `number2` works too. hypotheticaly, `ping` and `pong` will work too.
