# I Owe U (IOU)

Promises in TypeScript/JavaScript are asynchronous operations, metaphorically similar to an "IOU". Mainly, they are objects representing value that might not be available yet; they get their values after the promise is completed (or not). A promise consists of three states:

1. Pending: initial states;
2. Fulfilled: operation completed successfully;
3. Rejected: operation failed.

## Example

```TypeScript
// Creating a promise
const myPromise = new Promise<string>((resolve, reject) => {
  // Simulating an async operation (like a network request)
  setTimeout(() => {
    const success = true;
    
    if (success) {
      resolve("Operation successful!");  // Fulfill the promise
    } else {
      reject(new Error("Operation failed!")); // Reject the promise
    }
  }, 1000);
});

// Using the promise
myPromise
  .then((result) => {
    console.log(result);  // Successful case
  })
  .catch((error) => {
    console.error(error); // Error case
  });
```

## Crunching the code into smaller pieces

```TypeScript
const myPromise = new Promise<string>((resolve, reject) => {
```

- `new Promise<string>` is creating a new promise object that will eventually resolve to a string value. The `<string>` is TypeScript's generic type annotation.
- `(resolve, reject) => {` this is the promise constructor that takes a function (executor) with two parameters:
    - `resolve` a function to call when the operation succeeds
    - `reject` a function to call when the operation fails

```TypeScript
  setTimeout(() => {
    const success = true;
    
    if (success) {
      resolve("Operation successful!");  // Fulfill the promise
    } else {
      reject(new Error("Operation failed!")); // Reject the promise
    }
  }, 1000);
```

- `setTimeout(() => {...}, 1000}` this simulates an asynchronous operation that takes 1 second (1000 miliseconds) to complete;
- `const success = true;` this is a flag that determines if our operation succeeds or fails. It is hardcoded to `true` in this example;
- The if-else block:
    - if success is true
    - if success is false
