# 200 JavaScript Interview Questions and Answers

এই গাইডটি JavaScript Developer এবং React.js Frontend Developer interview preparation-এর জন্য তৈরি।

প্রতিটি প্রশ্নের উত্তর English-এ দেওয়া হয়েছে, যাতে তুমি সরাসরি interview-তে উত্তর দিতে পারো। গুরুত্বপূর্ণ প্রশ্নগুলোর সঙ্গে code example-ও থাকবে।

## Topics and distribution

| Part | Questions | Topics                                 |
| ---- | --------- | -------------------------------------- |
| 1    | 1–30      | JavaScript Fundamentals                |
| 2    | 31–60     | Variables, Data Types & Operators      |
| 3    | 61–90     | Functions, Scope & Closures            |
| 4    | 91–120    | Arrays, Objects & ES6                  |
| 5    | 121–150   | DOM, Events & Browser                  |
| 6    | 151–175   | Asynchronous JavaScript                |
| 7    | 176–200   | Advanced JavaScript & Practical Coding |

# JavaScript Interview Questions and Answers (200)

# Part 1: JavaScript Fundamentals (1–30)

### 1. What is JavaScript?

JavaScript is a high-level, dynamic programming language primarily used to create interactive and dynamic web applications. It runs in browsers and server-side environments such as Node.js.

### 2. What are the main features of JavaScript?

- Dynamic typing
- First-class functions
- Object-oriented programming
- Event-driven programming
- Asynchronous programming
- Prototype-based inheritance
- Closures
- DOM manipulation

### 3. Is JavaScript a compiled or interpreted language?

JavaScript is commonly described as an interpreted language, but modern engines use Just-In-Time (JIT) compilation to optimize execution.

### 4. What is ECMAScript?

ECMAScript is the standard specification on which JavaScript is based. ES6 (ES2015) introduced features such as `let`, `const`, arrow functions, classes, and modules.

### 5. What is the difference between JavaScript and ECMAScript?

ECMAScript defines the language specification. JavaScript is an implementation of that specification with additional host environment APIs.

### 6. What are the advantages of JavaScript?

- Runs in web browsers.
- Supports frontend and backend development.
- Has a large ecosystem.
- Supports asynchronous programming.
- Integrates with HTML and CSS.
- Supports reusable programming patterns.

### 7. What are the limitations of JavaScript?

JavaScript is dynamically typed, and certain programming errors may only appear at runtime. Its execution environment also introduces security and performance considerations.

### 8. Is JavaScript single-threaded?

JavaScript execution in a typical browser main thread is single-threaded. However, browsers support background operations through Web APIs and mechanisms such as Web Workers.

### 9. What is a statement in JavaScript?

A statement is an instruction that performs an operation.

```
let age = 25;
console.log(age);
```

### 10. What is an expression in JavaScript?

An expression is a piece of code that produces a value.

```
10 + 20

age > 18

'Hello' + ' World'
```

### 11. What are comments in JavaScript?

Comments are notes in code that are ignored during execution.

```
// Single-line comment

/*
Multi-line comment
*/
```

### 12. What is the difference between JavaScript and Java?

JavaScript is dynamically typed and commonly uses prototype-based inheritance. Java is statically typed and class-based. They are different programming languages.

### 13. What is strict mode?

Strict mode enables stricter parsing and error handling in JavaScript.

```
'use strict';

x = 10; // ReferenceError
```

### 14. What is the `console` object?

The console object provides methods for debugging and displaying information.

```
console.log('Hello');
console.error('Error');
console.warn('Warning');
console.table([{ name: 'Ali' }]);
```

### 15. What is `debugger` in JavaScript?

The `debugger` statement pauses execution when developer tools are open and debugging is supported.

```
let a = 10;

debugger;

console.log(a);
```

### 16. What is the difference between `alert()`, `prompt()`, and `confirm()`?

- `alert()` displays a message.
- `prompt()` asks the user for input.
- `confirm()` asks the user to confirm an action.

### 17. What is the `typeof` operator?

The `typeof` operator returns a string describing the type of a value.

```
typeof 10;        // "number"
typeof 'Hello';   // "string"
typeof true;      // "boolean"
typeof undefined; // "undefined"
typeof {};        // "object"
```

### 18. What is the difference between `null` and `undefined`?

`undefined` usually means a value has not been assigned. `null` represents an intentional absence of a value.

```
let a;
let b = null;

console.log(a); // undefined
console.log(b); // null
```

### 19. Why does `typeof null` return `"object"`?

This is a historical JavaScript behavior retained for backward compatibility. It does not mean null is an object.

### 20. What is NaN?

NaN means Not-a-Number. It represents an invalid numeric result.

```
console.log('hello' * 5); // NaN
```

### 21. How do you check whether a value is NaN?

Use `Number.isNaN()`.

```
console.log(Number.isNaN(NaN)); // true
console.log(Number.isNaN('hello')); // false
```

### 22. What is the difference between `isNaN()` and `Number.isNaN()`?

`isNaN()` converts its argument to a number before checking. `Number.isNaN()` checks whether the value itself is NaN without coercion.

### 23. What is type coercion?

Type coercion is the automatic or explicit conversion of one data type into another.

```
console.log('5' + 2); // "52"
console.log('5' - 2); // 3
```

### 24. What is explicit type conversion?

Explicit type conversion happens when developers manually convert a value.

```
Number('100');
String(100);
Boolean(1);
```

### 25. What is implicit type conversion?

Implicit conversion happens automatically during operations.

```
console.log('10' * 2); // 20
console.log('10' + 2); // "102"
```

### 26. What are truthy and falsy values?

Truthy values behave like true in Boolean contexts. Falsy values behave like false.

Falsy values include:

```
false
0
-0
0n
''
null
undefined
NaN
```

### 27. What is the difference between `==` and `===`?

`==` compares values after possible type conversion. `===` compares without type conversion.

```
5 == '5';  // true
5 === '5'; // false
```

### 28. What is the difference between `!=` and `!==`?

`!=` performs comparison with possible type conversion. `!==` performs strict comparison.

### 29. What is the ternary operator?

The ternary operator is a shorthand for conditional expressions.

```
const age = 20;

const result = age >= 18
  ? 'Adult'
  : 'Minor';
```

### 30. What is the difference between `break` and `continue`?

`break` terminates a loop or switch statement. `continue` skips the current loop iteration and proceeds to the next one.

---

# Part 2: Variables, Data Types and Operators (31–60)

### 31. What are variables in JavaScript?

Variables are named containers used to store values.

```
let name = 'Atiar';
const age = 25;
var city = 'Dhaka';
```

### 32. What is the difference between `var`, `let`, and `const`?

| var                                  | let                                | const                              |
| ------------------------------------ | ---------------------------------- | ---------------------------------- |
| Function scoped                      | Block scoped                       | Block scoped                       |
| Can be redeclared                    | Cannot be redeclared in same scope | Cannot be redeclared in same scope |
| Can be reassigned                    | Can be reassigned                  | Cannot be reassigned               |
| Hoisted and initialized as undefined | Hoisted but in TDZ                 | Hoisted but in TDZ                 |

### 33. What is scope in JavaScript?

Scope determines where a variable can be accessed.

Types:

- Global scope
- Function scope
- Block scope
- Module scope

### 34. What is global scope?

A variable declared outside functions and blocks may be accessible throughout its script or module, depending on how it is declared.

```
let name = 'Atiar';

function show() {
  console.log(name);
}
```

### 35. What is function scope?

Variables declared with `var` inside a function are accessible within that function.

```
function test() {
  var age = 25;
  console.log(age);
}
```

### 36. What is block scope?

Variables declared with `let` and `const` inside a block are accessible only within that block.

```
{
  let age = 25;
  const name = 'Ali';
}

// age is not accessible here
```

### 37. What is hoisting?

Hoisting describes how JavaScript processes declarations before executing code.

```
console.log(a); // undefined

var a = 10;
```

`let` and `const` are also hoisted but cannot be accessed before initialization.

### 38. What is the Temporal Dead Zone (TDZ)?

TDZ is the period between entering a scope and initializing a `let` or `const` variable. Accessing it during this period causes a ReferenceError.

```
console.log(age); // ReferenceError

let age = 25;
```

### 39. What are primitive data types in JavaScript?

JavaScript has seven primitive types:

1. String
2. Number
3. Boolean
4. Undefined
5. Null
6. Symbol
7. BigInt

### 40. What are non-primitive data types?

Objects are non-primitive values. Arrays, functions, dates, and many other structures are objects.

### 41. What is a String?

A string represents textual data.

```
let name = 'JavaScript';
```

### 42. What is a Number?

The Number type represents integer and floating-point numeric values.

```
let age = 25;
let price = 99.99;
```

### 43. What is BigInt?

BigInt represents integers larger than the safe integer range of Number.

```
const value = 12345678901234567890n;
```

### 44. What is Symbol?

Symbol creates a unique primitive value, often used as an object property key.

```
const id = Symbol('id');
```

### 45. What is an array?

An array is an ordered collection of values.

```
const fruits = ['Apple', 'Banana', 'Mango'];
```

### 46. What is an object?

An object stores data as key-value pairs.

```
const user = {
  name: 'Atiar',
  age: 25
};
```

### 47. What is the difference between primitive and reference values?

Primitive values are copied by value. Objects are assigned and passed using references to the same underlying object.

### 48. What is the difference between `const` and immutable data?

`const` prevents reassignment of a variable binding. It does not prevent modification of an object or array stored in that binding.

```
const user = { name: 'Ali' };

user.name = 'Rahim'; // Allowed
// user = {};        // Not allowed
```

### 49. What are arithmetic operators?

Arithmetic operators perform mathematical operations.

```
+  -  *  /  %  **  ++  --
```

### 50. What are comparison operators?

Comparison operators compare values and return Boolean results.

```
>  <  >=  <=  ==  ===  !=  !==
```

### 51. What are logical operators?

Logical operators combine or invert conditions.

```
&& // AND
|| // OR
!  // NOT
```

### 52. What is the nullish coalescing operator?

The `??` operator returns the right-hand value only when the left-hand value is null or undefined.

```
const name = null ?? 'Guest';

console.log(name); // Guest
```

### 53. What is optional chaining?

Optional chaining allows safe property access when an intermediate value may be null or undefined.

```
const user = {};

console.log(user.address?.city); // undefined
```

### 54. What is the difference between `||` and `??`?

`||` uses the right-hand value for any falsy left-hand value. `??` uses the right-hand value only for null or undefined.

```
0 || 10;  // 10
0 ?? 10;  // 0
```

### 55. What is the spread operator?

The spread operator expands iterable elements or enumerable object properties.

```
const a = [1, 2];
const b = [...a, 3, 4];

console.log(b); // [1, 2, 3, 4]
```

### 56. What is the rest operator?

The rest operator collects multiple values into an array or object.

```
function sum(...numbers) {
  return numbers.reduce((a, b) => a + b, 0);
}

console.log(sum(1, 2, 3)); // 6
```

### 57. What is destructuring?

Destructuring extracts values from arrays or properties from objects.

```
const user = {
  name: 'Atiar',
  age: 25
};

const { name, age } = user;
```

### 58. What is template literal?

Template literals use backticks to create strings with interpolation and multiline support.

```
const name = 'Atiar';

console.log(`Hello ${name}`);
```

### 59. What is short-circuit evaluation?

Short-circuit evaluation means logical operators may stop evaluating when the result is already determined.

```
const isLoggedIn = true;

isLoggedIn && console.log('Welcome');
```

### 60. What is the difference between `in` and `hasOwn()`?

`in` checks whether a property exists on an object or its prototype chain. `Object.hasOwn()` checks only the object's own properties.

```
const user = { name: 'Ali' };

console.log('name' in user); // true
console.log(Object.hasOwn(user, 'name')); // true
```

---

# Part 3: Functions, Scope and Closures (61–90)

### 61. What is a function in JavaScript?

A function is a reusable block of code designed to perform a specific task.

```
function greet() {
  return 'Hello';
}
```

### 62. What is a function declaration?

A function declaration defines a named function.

```
function add(a, b) {
  return a + b;
}
```

### 63. What is a function expression?

A function expression stores a function in a variable.

```
const add = function(a, b) {
  return a + b;
};
```

### 64. What is an arrow function?

An arrow function is a concise function syntax introduced in ES6.

```
const add = (a, b) => a + b;
```

### 65. What is the difference between normal and arrow functions?

Arrow functions:

- Do not have their own `this`.
- Do not have their own `arguments`.
- Cannot be used as constructors.
- Cannot be used as generator functions.

Normal functions have their own `this` depending on how they are called.

### 66. What is a callback function?

A callback is a function passed to another function to be executed later or as part of an operation.

```
function greet(name, callback) {
  callback(name);
}

greet('Atiar', function(name) {
  console.log(`Hello ${name}`);
});
```

### 67. What is a higher-order function?

A higher-order function accepts a function as an argument, returns a function, or both.

```
function calculate(a, b, operation) {
  return operation(a, b);
}

const result = calculate(5, 3, (x, y) => x + y);
```

### 68. What is a first-class function?

A first-class function is a function that can be assigned to variables, passed as an argument, and returned from another function.

### 69. What is an anonymous function?

An anonymous function is a function without a name.

```
const greet = function() {
  console.log('Hello');
};
```

### 70. What is a named function expression?

It is a function expression that has its own name.

```
const factorial = function fact(n) {
  return n <= 1 ? 1 : n * fact(n - 1);
};
```

### 71. What is a pure function?

A pure function:

- Produces the same output for the same inputs.
- Has no observable side effects.

```
function add(a, b) {
  return a + b;
}
```

### 72. What is an impure function?

An impure function may modify external state or produce different results for the same arguments.

```
let total = 0;

function add(value) {
  total += value;
  return total;
}
```

### 73. What is a closure?

A closure is created when a function retains access to variables from its surrounding lexical scope, even after that outer function has finished executing.

```
function outer() {
  let count = 0;

  return function inner() {
    count++;
    return count;
  };
}

const counter = outer();

console.log(counter()); // 1
console.log(counter()); // 2
```

### 74. What are the practical uses of closures?

- Data privacy
- Function factories
- Counters
- Memoization
- Event handlers
- Maintaining state

### 75. What is lexical scope?

Lexical scope means variable accessibility is determined by where functions and blocks are written in the source code.

### 76. What is the scope chain?

The scope chain is the process JavaScript uses to search for a variable in the current lexical scope and its outer scopes.

### 77. What is the `this` keyword?

`this` refers to a value determined by how a function is called, with special rules for arrow functions, methods, and constructors.

### 78. What is `this` inside an arrow function?

An arrow function does not create its own `this`. It uses the `this` value from its surrounding lexical context.

### 79. What is the difference between `call()`, `apply()`, and `bind()`?

| Method  | Purpose                                                                      |
| ------- | ---------------------------------------------------------------------------- |
| call()  | Invokes a function with a specified `this` and separate arguments            |
| apply() | Invokes a function with a specified `this` and an array-like argument list   |
| bind()  | Returns a new function with a specified `this` and optional preset arguments |

```
function greet(city) {
  console.log(this.name, city);
}

const user = { name: 'Atiar' };

greet.call(user, 'Dhaka');
greet.apply(user, ['Dhaka']);

const newFunction = greet.bind(user, 'Dhaka');
newFunction();
```

### 80. What is function currying?

Currying transforms a function that takes multiple arguments into a sequence of functions, each taking one argument.

```
const add = a => b => c => a + b + c;

console.log(add(1)(2)(3)); // 6
```

### 81. What is function composition?

Function composition combines multiple functions so that the output of one becomes the input of another.

```
const double = x => x * 2;
const addFive = x => x + 5;

const result = addFive(double(10));

console.log(result); // 25
```

### 82. What is recursion?

Recursion occurs when a function calls itself until a base condition is reached.

```
function factorial(n) {
  if (n <= 1) return 1;

  return n * factorial(n - 1);
}

console.log(factorial(5)); // 120
```

### 83. What is a default parameter?

A default parameter provides a default value when an argument is omitted or undefined.

```
function greet(name = 'Guest') {
  return `Hello ${name}`;
}
```

### 84. What is the arguments object?

The `arguments` object is an array-like object available in non-arrow functions that contains the arguments passed to the function.

### 85. What is the difference between arguments and rest parameters?

`arguments` is an array-like object available in traditional functions. Rest parameters create a real array containing remaining arguments.

### 86. What is an IIFE?

IIFE stands for Immediately Invoked Function Expression. It is a function expression executed immediately after its definition.

```
(function() {
  console.log('Executed immediately');
})();
```

### 87. What is memoization?

Memoization is an optimization technique that caches previous function results.

```
function memoize(fn) {
  const cache = new Map();

  return function(n) {
    if (cache.has(n)) {
      return cache.get(n);
    }

    const result = fn(n);

    cache.set(n, result);

    return result;
  };
}

const square = memoize(n => n * n);

console.log(square(5)); // 25
```

### 88. What is a generator function?

A generator function can pause and resume execution using the `yield` keyword.

```
function* numbers() {
  yield 1;
  yield 2;
  yield 3;
}

const generator = numbers();

console.log(generator.next());
```

### 89. What is the difference between `return` and `yield`?

`return` ends function execution. `yield` pauses a generator and allows it to resume later.

### 90. What is tail recursion?

Tail recursion occurs when a recursive function's recursive call is its final operation. JavaScript engines are not required to optimize tail calls in general, so deep recursion may still cause stack overflow.

---

# Part 4: Arrays, Objects and ES6 (91–120)

### 91. What is the `map()` method?

`map()` creates a new array by transforming every element of an existing array.

```
const numbers = [1, 2, 3];

const result = numbers.map(n => n * 2);

console.log(result); // [2, 4, 6]
```

### 92. What is the `filter()` method?

`filter()` creates a new array containing elements that satisfy a condition.

```
const numbers = [1, 2, 3, 4];

const result = numbers.filter(n => n > 2);

console.log(result); // [3, 4]
```

### 93. What is the `reduce()` method?

`reduce()` processes array elements to produce a single accumulated result.

```
const numbers = [1, 2, 3, 4];

const total = numbers.reduce(
  (sum, n) => sum + n,
  0
);

console.log(total); // 10
```

### 94. What is the difference between map(), filter(), and reduce()?

| Method   | Purpose             | Return                |
| -------- | ------------------- | --------------------- |
| map()    | Transform elements  | New array             |
| filter() | Select elements     | New array             |
| reduce() | Accumulate elements | Any accumulated value |

### 95. What is the `forEach()` method?

`forEach()` executes a callback for each array element. It returns undefined and is not intended to create a transformed array.

### 96. What is the difference between `map()` and `forEach()`?

`map()` returns a new array. `forEach()` executes a callback for side effects and returns undefined.

### 97. What is the `find()` method?

`find()` returns the first element that satisfies a condition, or undefined if no element matches.

```
const users = [
  { id: 1, name: 'Ali' },
  { id: 2, name: 'Rahim' }
];

const user = users.find(u => u.id === 2);
```

### 98. What is the `findIndex()` method?

`findIndex()` returns the index of the first element that satisfies a condition, or -1 if none matches.

### 99. What is the `some()` method?

`some()` returns true if at least one array element satisfies the condition.

### 100. What is the `every()` method?

`every()` returns true if all array elements satisfy the condition.

### 101. What is the difference between `slice()` and `splice()`?

`slice()` returns a shallow copy of a selected portion without changing the original array. `splice()` changes the original array by adding, removing, or replacing elements.

### 102. What is the `push()` method?

`push()` adds one or more elements to the end of an array and returns the new length.

### 103. What is the `pop()` method?

`pop()` removes the last element from an array and returns it.

### 104. What is the `shift()` method?

`shift()` removes the first element of an array.

### 105. What is the `unshift()` method?

`unshift()` adds one or more elements to the beginning of an array.

### 106. What is the `sort()` method?

`sort()` sorts an array in place. By default, it sorts elements as strings.

```
const numbers = [10, 2, 30];

numbers.sort((a, b) => a - b);

console.log(numbers); // [2, 10, 30]
```

### 107. How do you remove duplicate values from an array?

```
const numbers = [1, 2, 2, 3, 3, 4];

const unique = [...new Set(numbers)];

console.log(unique); // [1, 2, 3, 4]
```

### 108. How do you find the maximum value in an array?

```
const numbers = [10, 50, 20, 80];

const max = Math.max(...numbers);

console.log(max); // 80
```

### 109. How do you reverse an array without modifying the original?

```
const numbers = [1, 2, 3];

const reversed = numbers.toReversed();

console.log(reversed); // [3, 2, 1]
```

For older environments, use `[...numbers].reverse()`.

### 110. How do you flatten a nested array?

```
const numbers = [1, [2, 3], [4, [5, 6]]];

const result = numbers.flat(Infinity);

console.log(result);
// [1, 2, 3, 4, 5, 6]
```

### 111. What is object destructuring?

```
const user = {
  name: 'Atiar',
  age: 25
};

const { name, age } = user;
```

It extracts object properties into variables.

### 112. What is Object.keys()?

`Object.keys()` returns an array of an object's own enumerable string property names.

### 113. What is Object.values()?

`Object.values()` returns an array of an object's own enumerable string property values.

### 114. What is Object.entries()?

`Object.entries()` returns an array containing key-value pairs.

```
const user = {
  name: 'Ali',
  age: 25
};

console.log(Object.entries(user));
```

### 115. What is Object.assign()?

`Object.assign()` copies enumerable own properties from source objects into a target object.

```
const user = { name: 'Ali' };

const updated = Object.assign({}, user, {
  age: 25
});
```

### 116. What is Object.freeze()?

`Object.freeze()` prevents adding, removing, or changing an object's own properties. It is shallow, so nested objects are not automatically frozen.

### 117. What is Object.seal()?

`Object.seal()` prevents adding or removing properties, but existing writable properties can still be changed.

### 118. What is JSON?

JSON stands for JavaScript Object Notation. It is a text format used for exchanging structured data.

### 119. What is the difference between JSON.stringify() and JSON.parse()?

`JSON.stringify()` converts a JavaScript value into a JSON string. `JSON.parse()` converts valid JSON text into a JavaScript value.

```
const user = { name: 'Ali' };

const json = JSON.stringify(user);

const object = JSON.parse(json);
```

### 120. What is the difference between shallow copy and deep copy?

A shallow copy duplicates the top-level structure but shares nested references.

A deep copy duplicates nested structures as well.

```
const user = {
  name: 'Ali',
  address: {
    city: 'Dhaka'
  }
};

const shallow = { ...user };

const deep = structuredClone(user);
```

---

# Part 5: DOM, Events and Browser (121–150)

### 121. What is DOM?

DOM stands for Document Object Model. It represents an HTML document as a tree of objects that JavaScript can access and modify.

### 122. What is DOM manipulation?

DOM manipulation means changing HTML elements, attributes, styles, or content using JavaScript.

### 123. How do you select an element by ID?

```
const element = document.getElementById('title');
```

### 124. What is querySelector()?

`querySelector()` returns the first element matching a CSS selector.

```
const element = document.querySelector('.container');
```

### 125. What is querySelectorAll()?

`querySelectorAll()` returns a static NodeList containing all elements matching a CSS selector.

### 126. What is the difference between innerHTML and textContent?

`innerHTML` reads or sets HTML markup. `textContent` reads or sets text content without interpreting it as HTML.

### 127. What is createElement()?

`document.createElement()` creates a new HTML element.

```
const div = document.createElement('div');
div.textContent = 'Hello';
```

### 128. What is appendChild()?

`appendChild()` adds a node as the last child of a parent element.

### 129. What is removeChild()?

`removeChild()` removes a specified child node from its parent.

### 130. What is classList?

`classList` provides methods for managing CSS classes on an element.

```
element.classList.add('active');
element.classList.remove('active');
element.classList.toggle('active');
element.classList.contains('active');
```

### 131. What is an event in JavaScript?

An event is an action or occurrence detected by the browser, such as a click, key press, form submission, or page load.

### 132. What is addEventListener()?

It attaches an event handler to an element.

```
button.addEventListener('click', () => {
  console.log('Clicked');
});
```

### 133. What is event bubbling?

Event bubbling means an event propagates from the target element upward through its ancestors.

### 134. What is event capturing?

Event capturing is the propagation phase where an event travels from outer ancestors toward the target element.

### 135. What is event delegation?

Event delegation means attaching one event listener to a parent element to handle events from its child elements.

```
document
  .querySelector('#list')
  .addEventListener('click', (event) => {
    if (event.target.matches('li')) {
      console.log(event.target.textContent);
    }
  });
```

### 136. What is stopPropagation()?

`stopPropagation()` stops an event from continuing through the propagation path.

### 137. What is preventDefault()?

`preventDefault()` prevents an event's default browser behavior.

### 138. What is the difference between target and currentTarget?

`target` identifies the element where the event originated. `currentTarget` identifies the element whose event listener is currently executing.

### 139. What is the difference between localStorage and sessionStorage?

| localStorage                     | sessionStorage            |
| -------------------------------- | ------------------------- |
| Persists across browser sessions | Limited to a page session |
| Shared by same-origin tabs       | Separate for each tab     |
| Stores string values             | Stores string values      |

### 140. What are cookies?

Cookies are small pieces of data stored by the browser and commonly sent to the server with matching HTTP requests, depending on their attributes.

### 141. What is the difference between cookies and localStorage?

Cookies can be automatically sent with matching HTTP requests. localStorage is accessible through JavaScript and is not automatically included in requests.

### 142. What is BOM?

BOM stands for Browser Object Model. It provides browser-related objects such as `window`, `location`, `history`, and `navigator`.

### 143. What is the window object?

The `window` object represents the browser window and provides access to browser APIs and the global environment.

### 144. What is the document object?

The `document` object represents the loaded HTML document and provides APIs for accessing and modifying the DOM.

### 145. What is setTimeout()?

`setTimeout()` schedules a callback to run after a minimum specified delay.

```
setTimeout(() => {
  console.log('Hello');
}, 1000);
```

### 146. What is setInterval()?

`setInterval()` repeatedly schedules a callback with a specified delay between scheduling attempts.

```
const timer = setInterval(() => {
  console.log('Running');
}, 1000);
```

### 147. What is clearTimeout()?

`clearTimeout()` cancels a timeout scheduled using `setTimeout()`.

### 148. What is clearInterval()?

`clearInterval()` cancels a repeated callback scheduled using `setInterval()`.

### 149. What is the difference between setTimeout() and setInterval()?

`setTimeout()` schedules one callback. `setInterval()` schedules repeated callbacks until cancelled.

### 150. What is requestAnimationFrame()?

`requestAnimationFrame()` schedules a callback before the browser's next repaint. It is useful for smooth animations.

---

# Part 6: Asynchronous JavaScript (151–175)

### 151. What is synchronous JavaScript?

Synchronous code executes sequentially. Each operation normally completes before the next statement executes.

### 152. What is asynchronous JavaScript?

Asynchronous JavaScript allows certain operations to complete later without blocking the current execution flow.

### 153. What is the event loop?

The event loop coordinates JavaScript execution with queued tasks and asynchronous callbacks.

### 154. What is the call stack?

The call stack tracks the functions currently being executed.

### 155. What is the callback queue?

The callback queue, commonly referring to the task queue, stores tasks waiting for execution when the call stack becomes available.

### 156. What is a microtask queue?

The microtask queue stores jobs such as Promise reactions. Microtasks are processed at specific checkpoints, generally before the next task.

### 157. What is a Promise?

A Promise represents the eventual completion or failure of an asynchronous operation.

It has three states:

- Pending
- Fulfilled
- Rejected

### 158. How do you create a Promise?

```
const promise = new Promise((resolve, reject) => {
  const success = true;

  if (success) {
    resolve('Success');
  } else {
    reject('Failed');
  }
});
```

### 159. What is then()?

`then()` registers callbacks to handle a fulfilled Promise and optionally a rejected Promise.

```
promise.then(result => {
  console.log(result);
});
```

### 160. What is catch()?

`catch()` handles Promise rejection.

```
promise.catch(error => {
  console.error(error);
});
```

### 161. What is finally()?

`finally()` registers a callback that executes after a Promise settles, regardless of whether it fulfilled or rejected.

```
promise.finally(() => {
  console.log('Completed');
});
```

### 162. What is async/await?

`async/await` provides syntax for writing Promise-based asynchronous code in a more readable style.

```
async function getUsers() {
  const response = await fetch('/api/users');

  return response.json();
}
```

### 163. What does an async function return?

An async function always returns a Promise. A returned value becomes the fulfillment value of that Promise.

### 164. What does await do?

`await` pauses execution of the surrounding async function until the awaited Promise settles. It does not block the entire JavaScript thread.

### 165. What is Promise.all()?

`Promise.all()` waits for all input Promises to fulfill. It rejects when one of them rejects.

```
const results = await Promise.all([
  fetch('/api/users'),
  fetch('/api/products')
]);
```

### 166. What is Promise.allSettled()?

`Promise.allSettled()` waits for all input Promises to settle and returns their individual outcomes.

### 167. What is Promise.race()?

`Promise.race()` settles with the result of the first input Promise to settle.

### 168. What is Promise.any()?

`Promise.any()` fulfills with the first fulfilled input Promise. It rejects with AggregateError if all input Promises reject.

### 169. What is callback hell?

Callback hell occurs when callbacks become deeply nested, making asynchronous code difficult to read and maintain.

### 170. How do you avoid callback hell?

Use:

- Promises
- Async/await
- Smaller reusable functions
- Proper error handling

### 171. What is fetch()?

Fetch is a browser API used to make HTTP requests and returns a Promise.

```
const response = await fetch('/api/users');
const data = await response.json();
```

### 172. Does fetch() reject when the server returns HTTP 404?

No. Fetch normally fulfills with a Response object for HTTP error statuses. Check `response.ok` or `response.status` to handle these cases.

### 173. How do you handle errors using async/await?

```
async function getData() {
  try {
    const response = await fetch('/api/users');

    if (!response.ok) {
      throw new Error('Request failed');
    }

    const data = await response.json();

    console.log(data);
  } catch (error) {
    console.error(error);
  }
}
```

### 174. What is AbortController?

AbortController allows cancellation of supported asynchronous operations, including Fetch requests.

```
const controller = new AbortController();

fetch('/api/users', {
  signal: controller.signal
});

controller.abort();
```

### 175. What is debouncing and throttling?

**Debouncing:** Executes a function after a period of inactivity.

**Throttling:** Limits how frequently a function can execute over a period of time.

Common uses include search inputs, scroll events, and resize events.

---

# Part 7: Advanced JavaScript and Practical Coding (176–200)

### 176. What is prototype in JavaScript?

A prototype is an object from which another object can inherit properties and methods.

### 177. What is prototypal inheritance?

Prototypal inheritance allows an object to access properties and methods from another object through its prototype chain.

```
const animal = {
  speak() {
    console.log('Animal sound');
  }
};

const dog = Object.create(animal);

dog.speak();
```

### 178. What is a prototype chain?

The prototype chain is the sequence of linked prototype objects JavaScript searches when resolving a property.

### 179. What are classes in JavaScript?

Classes provide syntax for creating objects and implementing inheritance using JavaScript's prototype system.

```
class User {
  constructor(name) {
    this.name = name;
  }

  greet() {
    return `Hello ${this.name}`;
  }
}

const user = new User('Atiar');
```

### 180. What is a constructor?

A constructor is a function or class method used to initialize a newly created object.

### 181. What is inheritance in JavaScript?

Inheritance allows a class to extend another class and reuse its functionality.

```
class Animal {
  speak() {
    console.log('Sound');
  }
}

class Dog extends Animal {
  bark() {
    console.log('Bark');
  }
}
```

### 182. What is the super keyword?

`super` is used to call a parent class constructor or access parent class methods.

```
class Animal {
  constructor(name) {
    this.name = name;
  }
}

class Dog extends Animal {
  constructor(name, age) {
    super(name);
    this.age = age;
  }
}
```

### 183. What is static in JavaScript?

A static method belongs to the class itself rather than its instances.

```
class MathHelper {
  static add(a, b) {
    return a + b;
  }
}

console.log(MathHelper.add(2, 3));
```

### 184. What are getters and setters?

Getters and setters allow controlled access to object properties.

```
const user = {
  firstName: 'Atiar',
  lastName: 'Rahman',

  get fullName() {
    return `${this.firstName} ${this.lastName}`;
  }
};

console.log(user.fullName);
```

### 185. What is encapsulation?

Encapsulation means grouping data and related operations together while controlling access to internal implementation details.

JavaScript supports private class fields using `#`.

```
class BankAccount {
  #balance = 0;

  deposit(amount) {
    if (amount > 0) {
      this.#balance += amount;
    }
  }

  getBalance() {
    return this.#balance;
  }
}
```

### 186. What is abstraction?

Abstraction means exposing essential functionality while hiding unnecessary implementation details.

### 187. What is polymorphism?

Polymorphism allows different objects to provide different implementations of the same interface or method name.

### 188. What is the difference between Map and Object?

| Map                                | Object                             |
| ---------------------------------- | ---------------------------------- |
| Keys can be any value              | Keys are strings or symbols        |
| Has a size property                | No built-in size property          |
| Iterable directly                  | Not directly iterable by default   |
| Designed for key-value collections | General-purpose structured objects |

### 189. What is Set in JavaScript?

Set is a collection of unique values.

```
const numbers = new Set([1, 2, 2, 3]);

console.log([...numbers]); // [1, 2, 3]
```

### 190. What is WeakMap?

WeakMap is a collection of key-value pairs whose keys must be objects or non-registered symbols. Object keys are weakly held, allowing garbage collection when otherwise unreachable.

### 191. What is garbage collection?

Garbage collection is the automatic process of reclaiming memory that is no longer reachable or needed by a program.

### 192. What is memory leak?

A memory leak occurs when memory that is no longer needed remains reachable and cannot be reclaimed.

Common causes include:

- Unremoved event listeners
- Unreleased timers
- Unnecessary global references
- Unbounded caches

### 193. What is ES Module?

ES Modules provide a standard system for organizing JavaScript code into reusable files using import and export.

```
// math.js
export function add(a, b) {
  return a + b;
}

// app.js
import { add } from './math.js';

console.log(add(2, 3));
```

### 194. What is the difference between named and default exports?

Named exports:

```
export const name = 'Atiar';

export function greet() {}
```

Import:

```
import { name, greet } from './user.js';
```

Default export:

```
export default function App() {}
```

Import:

```
import App from './App.js';
```

### 195. What is the difference between synchronous and asynchronous execution?

Synchronous execution proceeds sequentially and blocks subsequent code in the same execution flow until an operation finishes. Asynchronous execution allows completion to be handled later without blocking the entire JavaScript thread.

### 196. How do you check whether a property exists in an object?

```
const user = {
  name: 'Atiar'
};

console.log(Object.hasOwn(user, 'name')); // true
```

### 197. How do you clone an object?

```
const user = {
  name: 'Ali',
  age: 25
};

const clonedUser = structuredClone(user);
```

For supported data types, `structuredClone()` creates a deep clone.

### 198. How do you merge two objects?

```
const user = {
  name: 'Ali'
};

const details = {
  age: 25,
  city: 'Dhaka'
};

const result = {
  ...user,
  ...details
};
```

### 199. What is XSS in JavaScript?

XSS stands for Cross-Site Scripting. It is a security vulnerability where malicious scripts are injected into a webpage and executed in another user's browser.

Prevention includes:

- Avoid unsafe HTML injection.
- Sanitize untrusted HTML.
- Use safe DOM APIs.
- Apply an appropriate Content Security Policy.
- Validate and encode output correctly.

### 200. What is the difference between JavaScript and TypeScript?

JavaScript is a dynamically typed programming language. TypeScript is a superset of JavaScript that adds static type checking and additional language features. TypeScript is generally compiled or transpiled into JavaScript.

---

# Bonus: 20 Most Important JavaScript Coding Problems

These coding problems are especially useful for practical technical interviews.

### 1. Reverse a string

```
function reverseString(str) {
  return str.split('').reverse().join('');
}

console.log(reverseString('hello'));
// olleh
```

### 2. Check palindrome

```
function isPalindrome(str) {
  const reversed = str.split('').reverse().join('');

  return str === reversed;
}

console.log(isPalindrome('madam'));
// true
```

### 3. Find the largest number

```
function largest(arr) {
  return Math.max(...arr);
}

console.log(largest([10, 20, 50, 30]));
// 50
```

### 4. Find the smallest number

```
function smallest(arr) {
  return Math.min(...arr);
}

console.log(smallest([10, 20, 5, 30]));
// 5
```

### 5. Find duplicate values

```
function duplicates(arr) {
  return arr.filter(
    (value, index) => arr.indexOf(value) !== index
  );
}

console.log(duplicates([1, 2, 2, 3, 3]));
// [2, 3]
```

### 6. Remove duplicates

```
function removeDuplicates(arr) {
  return [...new Set(arr)];
}

console.log(removeDuplicates([1, 2, 2, 3]));
// [1, 2, 3]
```

### 7. Find the sum of array elements

```
function arraySum(arr) {
  return arr.reduce((sum, n) => sum + n, 0);
}

console.log(arraySum([1, 2, 3, 4]));
// 10
```

### 8. Find even numbers

```
function evenNumbers(arr) {
  return arr.filter(n => n % 2 === 0);
}

console.log(evenNumbers([1, 2, 3, 4, 5, 6]));
// [2, 4, 6]
```

### 9. Find odd numbers

```
function oddNumbers(arr) {
  return arr.filter(n => n % 2 !== 0);
}

console.log(oddNumbers([1, 2, 3, 4, 5]));
// [1, 3, 5]
```

### 10. Count vowels

```
function countVowels(str) {
  return (str.match(/[aeiou]/gi) || []).length;
}

console.log(countVowels('javascript'));
// 3
```

### 11. Find factorial

```
function factorial(n) {
  if (n < 0) return undefined;

  let result = 1;

  for (let i = 2; i <= n; i++) {
    result *= i;
  }

  return result;
}

console.log(factorial(5));
// 120
```

### 12. Generate Fibonacci sequence

```
function fibonacci(n) {
  const result = [];

  let a = 0;
  let b = 1;

  for (let i = 0; i < n; i++) {
    result.push(a);

    [a, b] = [b, a + b];
  }

  return result;
}

console.log(fibonacci(7));
// [0, 1, 1, 2, 3, 5, 8]
```

### 13. Capitalize the first letter

```
function capitalize(str) {
  if (!str) return '';

  return str[0].toUpperCase() + str.slice(1);
}

console.log(capitalize('javascript'));
// Javascript
```

### 14. Count character frequency

```
function frequency(str) {
  const result = {};

  for (const char of str) {
    result[char] = (result[char] || 0) + 1;
  }

  return result;
}

console.log(frequency('hello'));
// { h: 1, e: 1, l: 2, o: 1 }
```

### 15. Find the second-largest unique number

```
function secondLargest(arr) {
  const unique = [...new Set(arr)]
    .sort((a, b) => b - a);

  return unique.length >= 2 ? unique[1] : null;
}

console.log(secondLargest([10, 20, 30, 30, 40]));
// 30
```

### 16. Check whether two strings are anagrams

```
function isAnagram(str1, str2) {
  const normalize = str =>
    str.toLowerCase().split('').sort().join('');

  return normalize(str1) === normalize(str2);
}

console.log(isAnagram('listen', 'silent'));
// true
```

### 17. Flatten a nested array

```
function flattenArray(arr) {
  return arr.flat(Infinity);
}

console.log(flattenArray([1, [2, [3, 4]]]));
// [1, 2, 3, 4]
```

### 18. Find the missing number

Assumption: The array contains distinct numbers from 1 to n, with exactly one number missing.

```
function missingNumber(arr, n) {
  const expected = n * (n + 1) / 2;

  const actual = arr.reduce(
    (sum, num) => sum + num,
    0
  );

  return expected - actual;
}

console.log(missingNumber([1, 2, 4, 5], 5));
// 3
```

### 19. Check prime number

```
function isPrime(n) {
  if (n < 2) return false;

  for (let i = 2; i <= Math.sqrt(n); i++) {
    if (n % i === 0) return false;
  }

  return true;
}

console.log(isPrime(7));
// true
```

### 20. Find common elements between two arrays

```
function commonElements(arr1, arr2) {
  const secondSet = new Set(arr2);

  return [...new Set(arr1)].filter(
    item => secondSet.has(item)
  );
}

console.log(
  commonElements([1, 2, 3, 4], [3, 4, 5, 6])
);
// [3, 4]
```

---

# Final JavaScript Interview Preparation Checklist

| Priority  | Topics                        |
| --------- | ----------------------------- |
| Very High | var, let, const               |
| Very High | Hoisting and TDZ              |
| Very High | Scope and Closure             |
| Very High | this, call, apply, bind       |
| Very High | Array methods                 |
| Very High | Promise and async/await       |
| Very High | Event loop                    |
| Very High | map, filter, reduce           |
| High      | Spread and Rest               |
| High      | Destructuring                 |
| High      | DOM manipulation              |
| High      | Event bubbling and delegation |
| High      | Prototype and inheritance     |
| High      | Object and Array methods      |
| High      | Fetch API and error handling  |
| Medium    | Generator and IIFE            |
| Medium    | WeakMap and WeakSet           |
| Medium    | Garbage collection            |
| Medium    | Modules                       |
| Medium    | Debouncing and throttling     |

## How to prepare for JavaScript interviews

1. Learn the concept and explain it in your own words.
2. Write code without looking at examples.
3. Understand the output of each code snippet.
4. Practice array and string problems.
5. Understand asynchronous JavaScript deeply.
6. Build small projects using JavaScript.
7. Practice explaining your code during mock interviews.

**Important:** For React development, JavaScript fundamentals are essential. Give extra attention to closures, array methods, destructuring, promises, async/await, event loop, and immutability.

## Suggested study order

Since your target includes React and Django REST Framework development, I recommend this sequence:

1. JavaScript fundamentals and ES6.
2. Functions, closures and array methods.
3. Promise, async/await and event loop.
4. DOM and browser events.
5. API integration with Fetch and Axios.
6. Advanced JavaScript coding problems.
7. React integration projects.

This will give you a strong foundation for frontend developer interviews.

----
