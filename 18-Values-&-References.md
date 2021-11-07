Javascript is always pass by value, but when a variable refers to an object (including arrays), the "value" is a reference to the object.

## Pass By Value (Primitive Types)
* Primitive data types like String, number, boolean, undefined, null
* When we assign to a variable, these create exact copies and doesn't store the reference
* So if we change anything after copying the variable, it doesn't impact anything 
* These primitive data types use stack, and the exact location of the data is stored in variables
* The stack memory has limited space so these small primitive types are stored that require less space in memory.
<pre>
let fname = "kareena";
console.log(fname);

let sname = fname;
console.log(sname);

fname = "katrina";
console.log(sname);
</pre>
* This will print 'kareena' 3 times
* Because sname didn't store the reference of fname
* So even fname changes, the value of sname will be same which was copied earlier

## Pass By Reference (Non Primitive Types)
* Non primitive data types such as Object and Arrays store reference.
* These data types use Heap memory and meant to store large volume of data
* So when we create the variable, it will create a pointer in memory and store the actual value at different place.
* So variable has the pointer and the pointer has the address of the data
* When we copy the variable, it will create another pointer and assign to the new variable however it will store the same address of the data
* When we change something in the data through variable1, it will reflect in variable2 also because both are pointing to same data
<pre>
let fperson={
  name:"Anushka",
  age:32,
  hobbies:['sports','cooking']
};
console.log(fperson);

let sperson=fperson;
fperson.name='Ananya';
console.log(sperson);
</pre>
* This will print print the object once with name 'Anushka'
* But the second time, it will print the name as 'Ananya'
* Though we are changing the name in first object, the value in second object will reflect the same
* Because here sperson variable has the reference of the data of fperson
* So if the data for the object fperson changes, it will reflect the changes on sperson also. 