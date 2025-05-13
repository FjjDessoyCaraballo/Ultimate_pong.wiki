## I Owe U (IOU)

Promises in TypeScript/JavaScript are asynchronous operations, metaphorically similar to an "IOU". Mainly, they are objects representing value that might not be available yet; they get their values after the promise is completed (or not). A promise consists of three states:

1. Pending: initial states;
2. Fulfilled: operation completed successfully;
3. Rejected: operation failed.

![image](https://github.com/user-attachments/assets/32cf373c-efe5-4d87-bb93-fcee3ff4aeef)

### Example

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

### Crunching the code into smaller pieces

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
    - if `success` is true, we call `resolve("Operation successful!")` which:
        - Changes the promise state from "pending" to "fulfilled"
        - Sets the promise result to the string "Operation successful!"
    - if `success` is false, we call `reject(new Error ("Operation failed!"))` which:
        - Changes the promise state from "pending" to "rejected"
        - Sets the promise error to a new Error object with the message "Operation failed!"

```TypeScript
// using the promise
myPromise
    .then((result) => {
      console.log(result); // handles successful case
})
    .catch((error) => {
      console.error(error); // handles error case
});
```

### The Flow of Execution

1. The promise is created and its executor function runs immediately.
2. Inside the executor, `setTimeout` schedules a function to run after 1 second.
3. The promise is now in the "pending" state.
4. The code continues, attaching `.then()` and `.catch()` handlers.
5. After 1 second, the timeout callback executes.
6. Since `success` is true, `resolve("Operation successful!")` is called.
7. This triggers the `.then()` callback, which logs "Operation successful!".
8. If `success` had been false, the `.catch()` callback would have executed instead.

___
**Source**: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise
