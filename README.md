# Prime Number Checker Module

My solution to the freeCodeCamp **Back-End Development and APIs** certification project
[Build a Prime Number Checker Module](https://www.freecodecamp.org/learn/back-end-development-and-apis-v9/lab-prime-number-checker-module/lab-prime-number-checker-module).

A small CommonJS npm module that exports `isPrime(number)`, which returns `true` when the number is prime and `false` otherwise.

## Usage

```js
const { isPrime } = require("./index.js");

isPrime(97);  // true
isPrime(100); // false
isPrime(1);   // false
```

Non-integers, negative numbers, 0 and 1 all return `false`.

## How it was built

Built with the freeCodeCamp course runner (Local Setup, `freeCodeCamp/back-end-development-and-apis`); all project tests pass.
