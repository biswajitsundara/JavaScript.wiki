## 1. Call
* The `call` method is a built-in function that allows to invoke a function 
* and specify the value of this within that function explicitly.
* It is primarily used to borrow or reuse functions from other objects 
* and override the context in which they are executed.
* Syntax `functionName.call(thisArg, arg1, arg2, ...)`
* `functionName` is the function we want to execute
* `thisArg` - value to be passed as this parameter
* `arg1, arg2` are optional arguments passed to the function
```js
const person = {
  name: 'John',
  sayHello: function() {
    console.log(`Hello, ${this.name}!`);
  }
};

const anotherPerson = {
  name: 'Alice'
};

person.sayHello();  // Output: Hello, John!

person.sayHello.call(anotherPerson);  // Output: Hello, Alice!
```

## 2. Apply
* apply method is a built-in function that allows to invoke a function 
* and specify the value of this within that function explicitly
* This is similar to call method however differs in how it accepts arguments.
* Syntax - `functionName.apply(thisArg, [argsArray])`
* `functionName` is the function we want to execute
* `thisArg` - value to be passed as this parameter
* `[argsArray]` An array-like object or an iterable containing the arguments to be passed to the function.
```js
function greet(greeting, punctuation) {
  console.log(greeting + ' ' + this.name + punctuation);
}

const person = {
  name: 'John'
};

const args = ['Hello', '!'];
greet.apply(person, args);  // Output: Hello John!
```
* The call method directly takes one argument, however apply takes an array of arguments.
* Here we pass person object as the context for `thisArg` and the args array containing the arguments to be passed to `greet` function
* It allows to dynamically apply arguments without knowing the exact number of arguments in advance.
* In ES6 we can achieve the same using the spread operator (...) to expand an array of arguments directly when calling a function.
* Syntax `greet.call(person, ...args);`
* The choice between call or apply depends on whether you have the arguments as separate values or an array-like object.

## Notes
* The call, apply and bind methods provide control over the execution context of a function 
* and enable borrowing or manipulating functions in different ways.