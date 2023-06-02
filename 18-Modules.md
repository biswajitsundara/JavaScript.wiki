Module is a self-contained unit of code that encapsulates related functions, variables, classes, or objects.
* It allows you to organize and separate the code into reusable and maintainable units.
* Usually modules are code blocks written in a file.
* Modules have their own scope, meaning the variables and functions defined within a module are not accessible outside unless explicitly exported. 
* Conversely, other modules can import and use the exported elements from a module.
* JavaScript modules are supported natively in modern browsers and in Node.js, starting from version 12.
* The ES6 module syntax introduced the `import` and `export` statements, which are used to import and export elements between modules. 

## 1. Basic Example
Keep the below code into two separate files and run the `main.js`
```js
// module.js
export const PI = 3.14159;

export function calculateArea(radius) {
  return PI * radius * radius;
}

// main.js
import { PI, calculateArea } from './module.js';

console.log(PI); // Output: 3.14159
console.log(calculateArea(5)); // Output: 78.53975
```

## 2. Debugging
If we encounter the error `SyntaxError: Cannot use import statement outside a module`
* That means it's not supporting ES6 module systems. 
* Go to `package.json` and add `"type":"module",`
* Or don't use the import/export 
```js
//module.js
exports.PI = 3.14159;

exports.calculateArea = function(radius) {
  return exports.PI * radius * radius;
};

//main.js
const { PI, calculateArea } = require('./module.js');

console.log(PI); // Output: 3.14159
console.log(calculateArea(5)); // Output: 78.53975
```

## 3. Export
* The import and export statements are used to control the module system
* To make variables, functions, or classes available to other modules, you can use the export keyword.

### Default Export:
* We can `export` a single element as the default export. 
* Only one default export is allowed per module. 
```js
// module.js
export default function add(a, b) {
  return a + b;
}

// main.js
import customAdd from './module.js';

console.log(customAdd(2, 3)); // Output: 5
```

## calculator.js
Let's say we have a file `calculator.js`
<pre>
export const add=(a,b)=>{
    return a+b;
}

export const sub=(a,b)=>{
    return a+b;
}

export const mul=(a,b)=>{
    return a*b;
}

export const pi=3.14;
</pre>

## scientific.js
We have another file `scientific.js`
<pre>
export const message = () =>{
    return "scientific calculator";
}
</pre>
## calculate.js
Now we can reuse the modules in the main file `calculate.js`
<pre>
import * as Calculator from './calculator.js';
import {message} from './scientific.js';

console.log(Calculator.add(2,2));
console.log(Calculator.sub(3,1));
console.log(Calculator.pi);
console.log(message());
</pre> 

## Notes
* ES6 modules are not supported by default in Node.js
* In the `package.json` file mention `"type": "module"`
* Or while running the file add experimental option `node --experimental-modules calculate.js`