Modules are code blocks written in a file. This is a ES6 feature that lets the developer to break the code into meaningful code blocks in order to increase the maintainability and re usability.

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