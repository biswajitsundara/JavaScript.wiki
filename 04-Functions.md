Java Script functions really help in achieving code re usability and ensuring modular design approach.

Java script functions can be categorized in five ways
1. Anonymous function
2. Regular function
3. Function expression
4. New function
5. Arrow function

# Anonymous Function
Anonymous function is the java script function that doesn't have a name.
* This is not recommended for regular use.
* The syntax of the function is
<pre>
function(){
}
</pre>
* This is useful when we pass a function as an argument to another function
<pre>
setTimeout(function () {  
    console.log('Execute later after 1 second')  
}, 1000);  
</pre>
* Immediate execution of the function
<pre>
(function() {  
    console.log('Hello');  
})();
</pre>


# Regular function
Regular function is the default way of writing the functions and is recommended to use.

### Basic function
Function starts with keyword `function` and followed by function `name`
<pre>
function display(){
    console.log('Hello');
}
</pre>
using the function name we can call it
<pre>display();</pre>

###  Functions with arguments
<pre>
function add(a,b){
    return a+b;
}

x=add(2,3);

console.log(x);
</pre>

# Function Expression
When the function is assigned to a constant/variable, it's called function expression.
* We can have named or anonymous function expression 
* Declared functions are `hoisted` but function expressions are not `hoisted`
* The declared functions will be available to the entire application
* However function expressions are available to the code below its initialization.

### Anonymous Function Expression
<pre>
const sum = function(a,b) {
    return a+b;
}

console.log(sum(2,3));
</pre>
### Named Function Expression
<pre>
const sum = function add(a,b) {
    return a+b;
}

console.log(sum(2,3));
</pre>

# New Function
Java script has a built in function constructor `Function()` 
<pre>
let addnum= new Function("a","b","return a+b");

console.log(addnum(4,5));
</pre>
It depends on the situation to create the functions this way. Usually functions are created other ways.

# Self Invoking Functions
* It doesn't require any calls to execute the function
* These are immediately invoked function
* It doesn't pollute the global scope and forgotten immediately after the execution.

<pre>
(function () {
    console.log('Hello');
  })();
</pre>

## Basic Arrow Functions
The arrow functions feature allows us to write functions that are less verbose.

<pre>
Let's say we have a function like this

product = function (a, b) 
{
  return a * b; 
}

let res = product(2, 3);

console.log(res);
</pre>

The same can be written using arrow functions. Just drop the keyword `functions` and introduce `=>` between the parameters and starting curly brace

<pre>
product = (a,b) =>{
    return a*b;
}

let res = product(2, 3);

console.log(res);
</pre>

## Arrow Function Examples

1. If we have **multiple argument** and a single statement in the function and that's a return statement. Then we can use this way
<pre>
product = (a,b) => a*b;

let res = product(2, 3);

console.log(res);
</pre>

2. If we have **single argument** and single return statement in the function then we can do this way

<pre>
increment = a => a+300;

let sal = increment(200);

console.log(sal);
</pre>

3. If we have **no argument** and single return statement in the function then we can do this way
<pre>
square= () => 2*2

let sq= square();

console.log(sq);
</pre>

## Default parameters
in Java Script we will have to provide all the arguments/parameters while calling the function. The missing values are assigned with `undefined`. If we use in any calculation then its going to end up with `NaN` etc. 

<b>Without default parameter</b>
<pre>
const annualSalary = (sal,bonus) =>{
   return sal+bonus;
}
//If we call this, it will print NaN
//console.log(annualSalary(2000)); 

//This will work fine
console.log(annualSalary(2000,500));
</pre>
<b>With default parameter</b>
<pre>
const annualSalary = (sal,bonus=0) =>{
    return sal+bonus;
 }
 console.log(annualSalary(2000));
 console.log(annualSalary(2000,500));
</pre>
<b>With default object parameter</b>
<pre>
const annualSalary = (sal,bonus={
    teamBonus: 0,
    employeeBonus: 0
}) =>{
    return sal+bonus.teamBonus+bonus.employeeBonus;
 }

 console.log(22000,{teamBonus:1000,employeeBonus:200});
</pre>