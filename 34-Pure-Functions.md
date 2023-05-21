Pure function is a function that returns the same output if the same arguments are passed and has no side effects.


## 1. Pure Function
Pure functions should meet the below criteria
* It only depends on its input parameters and always returns the same output for a given set of input parameters 
* It does not have any side effects i.e modify any external state (modifying a global variable/DOM) or performing an I/O operation(database, logging to the console) 
* These rules are called **Deterministic** & **No side effects** respectively.

```js
function add(x, y) {
  return x + y;
}

console.log(add(2, 3)); //Always 5
console.log(add(12, 13)); //Always 25
```
* Pure functions are highly desirable in programming because they make code more predictable, easier to test, and less prone to bugs. 
* By minimizing side effects and external dependencies, pure functions contribute to code that is easier to understand, debug, and maintain. 
* They also enable benefits such as memoization, caching, and parallelization, which can lead to performance optimizations.
