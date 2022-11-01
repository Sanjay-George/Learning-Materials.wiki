## JavaScript Promises
There are a million resources on what JS promises are. I am not gonna repeat them here. Just check out the [MDN docs here](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)

The point of this Wiki is to show the various ways to use JS promises, and specifically point out a way to make _parallel async calls_ with _partial failure handling_. This would be especially useful for API gateways, where calls to different microservices are to be made in parallel and in case some of the calls fail, the results from the remaining microservices need to be returned in a graceful manner. 

Let's get started!

## Async call
Let's create an async method `callService` (stupid name, I know). This async function will represent calls to different microservice endpoints from the API gateway. 

```js
 async function callService(id) {
  const timeouts = [3000, 2000, 5000, 4000, 0, 0,];

  return new Promise((resolve, reject) => {
    const i = Math.floor(Math.random() * timeouts.length);
    const timeout = timeouts[i % timeouts.length];

    setTimeout(() => {
      if (!timeout) {
        reject(JSON.stringify({ id: id, message: "Internal exception", status: 500, timeout: timeout }))
      }
      resolve(JSON.stringify({ id: id, message: "Success", status: 200, timeout: timeout }));
    }, timeout);
  });
}
``` 

The `timeouts` variable contains various timeout that we will use to simulate different time taken for each microservice response. We will use a timeout of 0 to simulate a failure in the call to a microservice.  

## Serial calls to promises

Assume the API gateway is supposed to make calls to 4 microservice endpoints and get corresponding results. If we `await` the calls one-by-one as shown below, the calls happen in series. 

```js
async function makeSeriesCalls(id) {
  console.log("making series calls for id: " + id);
  try {
    const res1 = await callService(id);
    const res2 = await callService(id);
    const res3 = await callService(id);
    const res4 = await callService(id);
    console.log(res1, res2, res3, res4);

  }
  catch (ex) {
    console.log(ex)
  }
  console.log("\ndone making series calls for id: " + id + "\n\n");
}
```
The program awaits the first promise to `fulfill` before calling the second one and so on. The total time taken for all 4 calls would be the sum of time taken for each call (well, maybe slightly more due to the event loop).

While awaiting, the program (main thread) may execute other programs. Let's simulate this by calling  

