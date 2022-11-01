## JavaScript Promises
There are a million resources on what JS promises are. I am not gonna repeat them here. Just check out the [MDN docs here](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)

The point of this Wiki is to show the various ways to use JS promises, and specifically point out a way to make _parallel async calls_ with _partial failure handling_. This would be especially useful for API gateways, where calls to different microservices are to be made in parallel and in case some of the calls fail, the results from the remaining microservices need to be returned in a graceful manner. 

Let's get started!

## Async function to simulate microservice calls
Let's create an async method `callService` (stupid name, I know). This async function will represent calls to different microservice endpoints from the API gateway. 

```js
 async function callService(id) {
  const timeouts = [3000, 2000, 5000, 4000, 0, 0];

  return new Promise((resolve, reject) => {
    const i = Math.floor(Math.random() * timeouts.length);
    const timeout = timeouts[i % timeouts.length];

    setTimeout(() => {
      if (!timeout) {
        reject(JSON.stringify({ id: id, message: "Internal exception", status: 500, timeout: timeout }))
      }
      resolve(JSON.stringify({ id: id, message: "The call was successfull", status: 200, timeout: timeout }));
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
    // simulate calls to 4 microservice endpoints
    const res1 = await callService(id);
    const res2 = await callService(id);
    const res3 = await callService(id);
    const res4 = await callService(id);
    console.log(res1, res2, res3, res4);
  }
  catch (ex) {
    console.error(ex)
  }
  console.log("\ndone making series calls for id: " + id + "\n");
}
```
The program awaits the first promise to `fulfill` before calling the second one and so on. **The total time taken for all 4 calls would be the sum of time taken for each call** (well, maybe slightly more due to the event loop). Also, note that if one of the 4 calls `reject`, then all calls below it won't be made, since the execution will go into the `catch` block. This can be fixed by refactoring the code (use a `for` loop and add `try catch` inside). 

While awaiting, the program (main thread) may execute other programs. Let's simulate this by calling `makeSeriesCalls()` 3 times from the global context. 

```js
// simulate calling API gateway from client web server 3 times
makeSeriesCalls(1);
makeSeriesCalls(2);
makeSeriesCalls(3);
``` 
### Output
One possible output is as follows:
```
making series calls for id: 1
making series calls for id: 2
making series calls for id: 3

{"id":3,"message":"Internal exception","status":500,"timeout":0}
done making series calls for id: 3

{"id":1,"message":"Internal exception","status":500,"timeout":0}
done making series calls for id: 1

{"id":2,"message":"The call was successfull","status":200,"timeout":4000} 
{"id":2,"message":"The call was successfull","status":200,"timeout":2000} 
{"id":2,"message":"The call was successfull","status":200,"timeout":2000} 
{"id":2,"message":"The call was successfull","status":200,"timeout":5000}
done making series calls for id: 2
```
The important part to note is that the successful call, ie. call #2, returned the result after 13s, which is the sum of time taken for each call. The calls #3 and #1 returned internal exception because one of the inner calls to the microservice failed, and we didn't implement partial failure handling. Well, this is not desired in an API gateway. We would wanna call the microservices in parallel. 


## Parallel calls using `Promise.all()`
In order to make parallel calls, we can use `Promise.all()`. It is one of the promise methods that allows [concurrency. Read more at MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise#promise_concurrency)

```js
async function makeParallelCalls(id) {
  console.log("making parallel calls for id: " + id);
  try {
    // simulate 4 parallel calls 
    const [res1, res2, res3, res4] = await Promise.all(
      [
        callService(id),
        callService(id),
        callService(id),
        callService(id),
      ]
    )
    console.log(res1, res2, res3, res4);
  }
  catch (ex) {
    console.log(ex)
  }
  console.log("\ndone making parallel calls for id: " + id + "\n");
}
```
`Promise.all()` [[MDN Link](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/all)] takes an iterable of promises and returns a single promise, which resolves when all of the promises resolve, and rejects if one of them reject. So, if one of the calls rejects, we don't get the result for any of the calls, which means there is no support for partial failure handling. **The total time taken for all 4 calls, assuming none of them reject, will be the time taken for the slowest call (maximum timeout)**
```js
// simulate calling API gateway from client web server 3 times
makeParallelCalls(1);
makeParallelCalls(2);
makeParallelCalls(3);
``` 

### Output 
One possible output is shown below:
```
making parallel calls for id: 1
making parallel calls for id: 2
making parallel calls for id: 3

{"id":3,"message":"Internal exception","status":500,"timeout":0}
done making parallel calls for id: 3

{"id":2,"message":"The call was successfull","status":200,"timeout":3000}
{"id":2,"message":"The call was successfull","status":200,"timeout":3000} 
{"id":2,"message":"The call was successfull","status":200,"timeout":2000} 
{"id":2,"message":"The call was successfull","status":200,"timeout":4000} // slowest
done making parallel calls for id: 2

{"id":1,"message":"The call was successfull","status":200,"timeout":5000} // slowest
{"id":1,"message":"The call was successfull","status":200,"timeout":4000} 
{"id":1,"message":"The call was successfull","status":200,"timeout":5000} // slowest
{"id":1,"message":"The call was successfull","status":200,"timeout":3000}
done making parallel calls for id: 1
```
Calls #3 fails immediately due to one of the microservice calls getting rejected. Call #2 resolves after 4 seconds (which is the most time taken by a microservice call within call #2) and call #1 resolves after 5 seconds (same reason).

Hence, by using `Promise.all()` we are able to make parallel calls and reduce the overall time for making async calls, but we aren't able to handle partial failures gracefully.

## Parallel calls using `Promise.allSettled()`

## Aside: Parallelism and single-threaded JS
JS is single-threaded. So concurrent execution of processes just seem concurrent, they aren't really. It's just a quick switch between different processes, which is at the core of async programming. If you really want parallel execution in JS, use [worker threads](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API).

