JavaScript functions do not wait for one function to complete the execution before moving to another. In the below example, it fires the function myFirst() but doesn't wait for the function to complete. It will print `Good Bye` first and then after one second it will print `Hello`. Now that's a problem, during run time we don't know which function will complete first and if it executes another function we might not get the expected result.

Consider a scenario where we are saving a document before its edited completely, or showing the result of a calculation before all parameters are fetched. We need `synchronization` to solve the problem and `call back` is one way to make this happen.
<pre>
function myFirst() {
    setTimeout(()=>{
       console.log('Hello');
    }, 1000);
  }
  
  function mySecond() {
    console.log('Good Bye');
  }

  myFirst();
  mySecond();
</pre>

## CallBack
A callback is a function passed as an argument to another function.
<pre>
function myDisplayer(some) {
    console.log(some);
}
  
function myCalculator(num1, num2, myCallback) {
    let sum = num1 + num2;
    myCallback(sum);
}

//This is one way of passing the function
myCalculator(5, 5, function (some){
     console.log(some);
 });

//This is another way of passing the function
//Please note function parenthesis should not be used. don't use `myDisplayer()`
myCalculator(5, 5, myDisplayer);
</pre>