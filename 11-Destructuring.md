The destructuring assignment is a JavaScript expression that unpacks values from arrays or objects, into distinct variables.

## Without Array Destructuring
Lets say we have an array and we need to assign values to variables.
<pre>
const names = ["Kareena","Deepika","Alia","Priyanka"];
const kareena = names[0];
const deepika = names[1];
console.log(`${kareena} & ${deepika}`);
</pre>

## Array Destructuring
Please note here, in the second line the `kareena` & `deepika` are simply variable names and we can give any name.
<pre>
const names = ["Kareena","Deepika","Alia","Priyanka"];
const [kareena,deepika] = names;
console.log(`${kareena} & ${deepika}`);
</pre>

## Fetch selected values
Let's say we have four elements in an array and we want to fetch only first and fourth elements.
<pre>
const names = ["Kareena","Deepika","Alia","Priyanka"];
const[kar, , ,pri] = names;
console.log(`${kar} & ${pri}`);
</pre>

## Along with spread operator
Let's say we need to assign couple of names to variables and rest of the names to an array
<pre>
const names = ["Kareena","Deepika","Alia","Priyanka"];
const [kar,deep,...restOfNames] = names;
console.log(`${kar} & ${deep}`); 
console.log(restOfNames);
</pre>

## Without Object Destructuring
<pre>

const actress = {
    fname: "Aishwarya",
    surname: "Rai",
    gender: "female",
    address:{
       state : "Maharashtra", 
       country: "India",
         location:{
            building:"jalsa",
            street:"Andheri west"
         }  
    }
}

const fname = actress.fname;
const gender = actress.gender;
const state = actress.address.state;
const building = actress.address.location.building;

console.log(fname);
console.log(gender);
console.log(state);
console.log(building);
</pre>

## Object Destructuring
<pre>
const {fname, gender} = actress;
console.log(fname);
console.log(gender);
</pre>

## Extracting Nested Object Values
<pre>

const {fname, gender, address: {country : thecountry}, 
                      address: {location: { building: thebuilding}} 
                      } = actress;
console.log(fname);
console.log(gender);
console.log(thecountry);
console.log(thebuilding);
</pre>