Java Script functions really help in achieving code re usability and ensuring modular design approach.

## Basic function
Function starts with keyword `'function'`
<pre>function display()
{
    console.log('Hello');
}
</pre>
using the function name we can call it
<pre>display();</pre>

## Functions with arguments
<pre>
function add(a,b)
{
    return a+b;
}

x=add(2,3);

console.log(x);
</pre>

## New Function
<pre>
let addnum= new Function("a","b","return a+b");

console.log(addnum(4,5));
</pre>