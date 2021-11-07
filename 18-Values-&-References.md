Javascript is always pass by value, but when a variable refers to an object (including arrays), the "value" is a reference to the object.

## Primitive Types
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
