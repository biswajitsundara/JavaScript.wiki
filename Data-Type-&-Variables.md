Java Script supports primitive data types - String, Number, Boolean & composite data types such as object, array, regular expression.

## Naming Conventions
* Name must start with a letter (a to z or A to Z), underscore( _ ), or dollar( $ ) sign.
* After first letter we can use digits (0 to 9), for example num1
* JavaScript variables are case sensitive, for example x and X are different variables.

## Variable Declaration
* Variables can be declared using let, const, var
* Now days `var` is not used and mostly `let` & `const` are used.
* We don't have to specify the data type while declaring the variables.
* We can assign any value to the variables, means let x can be assigned string or number etc.

## Difference between let, const, var
* var declarations are globally scoped or function scoped while let and const are block scoped.
* var variables can be updated and re-declared within its scope; let variables can be updated but not re-declared; const variables can neither be updated nor re-declared.
* They are all hoisted to the top of their scope. But while var variables are initialized with undefined, let and const variables are not initialized.
* While var and let can be declared without being initialized, const must be initialized during declaration.

## String Data Type
<pre>
//string values with single quote
let fname='Biswajit'
console.log(fname);

//string values with double quote
let lname="Sundara"
console.log(lname);

//when we have a single quote inside the string then use double quotes else it will error
let para="I've a pen"
console.log(para);

</pre>

## Usage of Back Ticks
Now a days back ticks are widely used. We can use $ symbol and the variable directly when we use back ticks. Look at the example below.
<pre>
let fname='Biswajit'
console.log("My name is" +fname);
console.log(`My name is ${fname}`);
</pre>






