## What is Synchronous and Asynchronous

Synchronous code is executed in sequence – each statement waits for the previous statement to finish before executing. For example Java code languages are synchronous and it executes line by line.

Asynchronous code doesn't wait. If it calls a method and the statements are getting executed, it will not wait for the method to complete and start executing other methods. Java Script/ Type Script codes are asynchronous and it doesn't execute in sequence.

The asynchronous nature has a purpose, if we talk about web page rendering then asynchronous calls really help. Means it starts loading the components one after another but doesn't wait for one component to finish loading before starting to load another.

However when it comes to automation script design, it's a challenge. If the methods for page2 are invoked before executing the methods for page1 then the script is going to fail.

## Example
Let's say we send an http request to the server to process in five seconds. We can get into any of the below situations.
* Success - If we get the data back from the server
* Error - Oops the server encountered an error 
* Pending - The server couldn't fetch the data with the specified time


## What is Promise
Promise will ensure that the control doesn't move to another method before executing the current method. Promise is an object and the execution will not move further until the promise is resolved and it has two properties : `state` and `result`

* While a Promise object is `"pending"` (working) the result is `undefined`
* When a Promise object is `"fulfilled"` the result is a `value`
* When a Promise object is `"rejected"` the result is an `error object`

If the promise is fulfilled then we can use `.then()` to extract the value and if it's rejected then we can use `.catch()` to catch the error.
