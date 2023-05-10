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

## 4. Callback with Asynchronous call
* The below code simulates a API call where the data is fetched with a delay of 2 seconds
* And then the callback function is called.
```js
function fetchData(url, callback) {
    setTimeout(function() {
      let data = { message: 'Data retrieved successfully' };
      callback(null, data);
    }, 2000); 
  }
  
  function processData(error, data) {
    if (error) {
      console.error('Error:', error);
    } else {
      console.log('Data:', data);
    }
  }
  
 fetchData('https://api.example.com/data', processData);
```
* This demonstrates how callback functions help solve the asynchronous nature of the API request. 
* Instead of blocking and waiting for the response, the code continues to execute, allowing other tasks to run. 
* Once the data is ready, the callback function is called, and the appropriate action can be taken. 
* This approach enables non-blocking and efficient execution of code in JavaScript.