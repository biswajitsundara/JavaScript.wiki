A callback function is a function passed into another function as an argument
* which is then executed or called back at a later point in time
* The primary purpose of a callback function is to allow asynchronous or event-driven programming
* where certain code needs to be executed after the completion of a specific task or when an event occurs.

## 1. Callback Function
```js
function processData(data, callback) {
  var processedData = data + " processed";
  callback(processedData);
}

function displayData(data) {
  console.log("Data:", data);
}

processData("Input", displayData);
```
* The above code is a simple synchronous callback as it gets executed immediately.
* Call backs are often used after an asyncronous operation has completed. 
* For example the inside the `then()` block we use a callback function. 


## 2. Another Example
A callback is a function passed as an argument to another function.
```js
function myDisplayer(data) {
    console.log(data);
}
  
function myCalculator(num1, num2, myCallback) {
    let sum = num1 + num2;
    myCallback(sum);
}

myCalculator(5, 5, myDisplayer);
```
* Please note function parenthesis should not be used. don't use `myDisplayer()`

## 3. Inline Callback Function
* We can also write the callback function body while passing it.
```js
function myCalculator(num1, num2, myCallback) {
    let sum = num1 + num2;
    myCallback(sum);
}

myCalculator(5, 5, function (data){
    console.log(data);
});

// We can also use arrow function 
myCalculator(5, 5, (result)=>{
    console.log(result)
});
```