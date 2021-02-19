Java Script supports `primitive` data types - String, Number, Boolean & `composite` data types such as object, array, regular expression.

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

## Template Literals (Usage of Back Ticks)
Now a days back ticks are widely used. We can use $ symbol and the variable directly when we use back ticks. Look at the example below.
<pre>
let fname='Biswajit'
console.log("My name is" +fname);
console.log(`My name is ${fname}`);
</pre>

## Number Data Type
<pre>
let age=30
console.log(age);

let salary=33.33
console.log(salary);
</pre>

## Boolean Data Type
<pre>
let married=true
console.log(married);
</pre>

## Java Script Objects
We can group relevant values as an object and its really helpful.
<pre>
const person = {
    name: "Biswajit",
    age: 32,
    gender:"male"
};

console.log(person);  //sometimes it will return object so use JSON.stringify
console.log(JSON.stringify(person));
console.log(person.name);
console.log(Object.values(person));
</pre>
Nested Object
<pre>
let citizen = {
    name: "Priyanka",
    adhar: 56523134,
    address : {
       firstLine: "10 Park Street",
       stateCode: "IL",
       zipCode: "2130"
    }
};

console.log(citizen);
</pre>
