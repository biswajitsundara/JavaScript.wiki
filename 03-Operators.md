## Arithmetic Operators
Java script supports the arithmetic operators - 
<pre>
Addition (+), Subtraction (-), Multiplication (*), Division (/), 

Modulus/Remainder (%), Increment (++), Decrement (--)</pre>


## Comparison Operators
Java script supports the comparison operators 
<pre>
Equal to (=), Identical(===), Not equal to (!=), Not Identical (!===), 

Greater than (&gt;), Less than (&lt;), Greater than equal to (&gt;=), 

Less than Equal (&lt;=) </pre>

## Logical Operators
<pre>AND(&&), OR (||), Not (!)</pre>

## Assignment Operator
The assignment operator is (=) we can combine the arithmetic operators with assign operator also E.g += will first add and then assign the value.
<pre>
let a=10;
a+=20;
This will first add 20 to the value of a and then assign the whole value. 
So the value of a= 30
</pre>

## Ternary Operator
Using this operator we can check in line conditions. This improves the verbose and reduces the boiler plate code. Please note, if we have multiple lines of code in If or Else block then this approach can't be used. This is helpful if we have single statements within If /Else blocks.
<pre>
Syntax - (expression) ? value if true: value if false
</pre>

<pre>
Let's say we have to check this
if(a>b)
{
    console.log('a is greater than b')
}
else
{
    console.log('b is greater than a');
}
</pre>

<pre>
The same thing can be easily done using ternary operator

(a>b) ? console.log('a is greater than b') : console.log('b is greater than a');
</pre>

## Yield Operator

* yield operator helps to pause and resume a function in any time asynchronously
* Also it helps to return value from a generator function.

<pre>
function* process() 
{
    console.log('Start process 1');
    console.log('Pause process2 until call next()');

    yield;

    console.log('Resumed process2');
    console.log('Pause process3 until call next()');

    yield;

    console.log('Resumed process3');
    console.log('End of the process function');
}

let _process = process();
_process.next();

//We will have to write _process.next() every time to execute the code block as yield pauses the execution 
and resumes only when we make a call using the next method.
</pre>

<pre>
function *squareGen(x) 
{
    let i;
    let j;
    for (i = 2; i < x; i++) 
    {
        yield i*i;
    }
}

let gen = squareGen(5);

console.log(gen.next().value);
console.log(gen.next().value);
console.log(gen.next().value);

//This returns the generated value from the function however not all at the same time
we will have to use the next().value to execute and fetch the value. 
</pre>

## Difference between == and ===
== means equal and returns true if values match however === means identical and will return true only if values & data types both match.
<pre>
function equal()
{
   let a=10;
   let b="10";

   if(a==b)
   {
       console.log('equals');
   }
}

function identical()
{
   let a=10;
   let b="10";

   if(a===b)
   {
       console.log('identical');
   }
   else
   {
    console.log('not identical');
   }
}
equal();
identical();
</pre>
So you will see it will print equals and not identical because even though the values are same, one is number and another one is string data type.