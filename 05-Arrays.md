JavaScript arrays are used to store multiple values in a single variable.

## Array Declaration
We can assign the values directly to the array variable or we can first declare the array variable and later assign the values.
* let cars = ["Saab", "Volvo", "BMW"];
* let fruits = new Array("mango", "apple", "grape");
* let city=[];
* let movies=[3];
* Avoid using the new Array() approach as that's a bad practice.

## Array Length
<pre>
let names=["Anushka","Kareena","Katrina"]
let len= names.length;
console.log("Name count= "+len);
</pre>

## Array Index
The array index starts from zero [ 0 ] so if it has 3 elements then the index will be 0,1,2
<pre>
let movies=[3];
movies[0]="Frozen";
movies[1]="Harry Potter";
movies[2]="Kungfu Panda";
for (i=0;i<movies.length;i++)
console.log(movies[i]);
</pre>

## Print Array Elements
<pre>
let cars = ["Saab", "Volvo", "BMW"];
for (i=0;i<cars.length;i++)
console.log(cars[i]);
</pre>

<pre>
let fruits = new Array("mango", "apple", "grape");
for (i=0;i<fruits.length;i++)
console.log(fruits[i]);
console.log("First element="+ fruits[0]);
</pre>

<pre>
let city=[];
city[0]='Chennai';
city[1]='Bangalore';
city[2]='Hyderabad';
for(i=0;i<city.length;i++)
console.log(city[i]);
</pre>