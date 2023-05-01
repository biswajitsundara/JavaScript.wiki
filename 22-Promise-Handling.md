## What is Synchronous and Asynchronous

Synchronous code is executed in sequence – each statement waits for the previous statement to finish before executing. For example Java code languages are synchronous and it executes line by line.

Asynchronous code doesn't wait. If it calls a method and the statements are getting executed, it will not wait for the method to complete and start executing other methods. Java Script/ Type Script codes are asynchronous and it doesn't execute in sequence.

The asynchronous nature has a purpose, if we talk about web page rendering then asynchronous calls really help. Means it starts loading the components one after another but doesn't wait for one component to finish loading before starting to load another.

However when it comes to automation script design, it's a challenge. If the methods for page2 are invoked before executing the methods for page1 then the script is going to fail.

## Real world Example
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

## Promise Example
<pre>
const myPromise = new Promise((resolve,reject) =>{
    setTimeout(()=>{
       resolve("Data is back from the server");
    },3000);

    setTimeout(()=>{
        reject("Error while getting data from the server");
     },5000);
});

myPromise.then((response)=>{
    console.log(response)
}).catch((error)=>{
   console.log(error);
})
</pre>
If we run above code. It will print the message, Data is back..because it returns the value in 3s. To check the error step, if we decrease the time out value to 2000 from 5000 then it will be executed first and then it will print the message Error while getting..

Please the promise state will be either fulfilled or pending and it can't be both. note, once the promise object is returned, there's no further processing.

## Promise All
Let’s say we want many promises to execute in parallel and wait until all of them are ready. For instance, download several URLs in parallel and process the content once they are all done.

<b>Syntax:</b> let promise = Promise.all([...promises...]);

Promise.all takes an array of promises and returns a new promise. The new promise resolves when all listed promises are settled, and the array of their results becomes its result.

<pre>
const promiseNames = new Promise((resolve,reject) =>{
    setTimeout(()=>{
       resolve(["Kangna","Kapil","Kajol"]);
    },3000);

    setTimeout(()=>{
        reject("Error while getting data from the server");
     },5000);
});

const promiseSurnames = new Promise((resolve,reject) =>{
   setTimeout(()=>{
      resolve(["Ranaut","Sharma","Mukherjee"]);
   },3000);

   setTimeout(()=>{
       reject("Error while getting data from the server");
    },5000);
});

Promise.all([promiseNames,promiseSurnames]).then((data)=>{
   
   //Simply print the arrays
   console.log(data);

   //Use destructuring
   const [names, surnames] = data;
   for (let i=0;i&lt;names.length; i++){
      const name = names[i];
      const surname = surnames[i]; 
      console.log(`${name} ${surname}`);
   }
}).catch((error)=>{
    console.log(error);
})
</pre>
If we reduce the time out in the reject block in any one of the promises, it will fail the entire thing and the promise.all will return the error object

## Then
To make the calls sequential we can do method chaining and using `then` we can extract values from promises. Look at the example below.
<pre>
const getRandomUsers = ((numberOfUsers)=>{
    const fetchUsers = fetch(`https://randomuser.me/api/?results=${numberOfUsers}`);
    console.log(fetchUsers);
    fetchUsers.then((response)=>{
        response.json().then((randomusers)=>{
             console.log(JSON.stringify(randomusers));
             console.log(JSON.stringify(randomusers.results.length));

             randomusers.results.array.forEach(user => {
                 const {gender, email} = user;
                 console.log(`${gender} ${email}`);
             });
        })
    })
})

getRandomUsers(5);
</pre> 