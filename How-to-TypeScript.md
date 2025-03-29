# How to TypeScript

TypeScript has mostly the same syntax as JavaScript and C. However, unlike C, TypeScript works almost like LIFO (Last In, First Out) on the stack call.

# Index

# Introduction

## How to compile TypeScript

You don't need to compile JavaScript, but TypeScript needs to be compiled into JavaScript. Yeah, I know. First I'll show what the root directory looks like:

```bash
.
├── hello.ts
├── node_modules
│   ├── [...]
├── package.json
├── package-lock.json
├── tests.js
├── tests.ts
└── tsconfig.json
```

The `hello.ts` is our TypeScript file containing our simple code that sends out a "hello world!" like this:

```TypeScript
function logMessage(): void {
	let hello: string = "hello world!";
	console.log(hello)
}

logMessage();
```

Remember the _LIFO_? Yeah, we need to call the functions after writing everything out. Savagery without a `main()`.

Now, in terminal we compile it doing the following:

```bash
$> npx tsc hello.ts
$> node hello.js | cat -e
hello world!$
```

The `npx` is the Node Package Handler, and `tsc` is the TypeScript compiler. After running everything, you compiled a program into a JavaScript file that looks **EXACTLY** like your code! Double the work yay:

```JavaScript
function logMessage() {
    var hello = "hello world!";
    console.log(hello);
}
logMessage();
```

## Common Options/Flags for `tsc`

1. `--outDir <directory>`: Specify an output directory for compiled files

```bash
$> npx tsc --outDir ./dist app.ts
```

2. `--watch` or `-w`: Watch mode - automatically recompile when files change

```bash
$> npx tsc --watch app.ts
``` 

3. `--project` or `-p`: Compile the project given the path to its configuration file

```
$> npx tsc --project ./tsconfig.json
``` 

4. `--noEmit`: Only check for errors without generating output files

```bash
$> npx tsc --noEmit app.ts
```

5. When you run `npx tsc` without specifying files, it looks for a `tsconfig.json` file and compiles your project according to those settings

## Make magic happen Mr. Magic Man!

To simplify, do the following first:

```bash
$> npm run dev
```

# What are interfaces?

Interfaces are like contracts. One may declare an interface that will declare a bunch of variables that don't have any value. The objective of it is to provide a common _interface_ for classes to follow a standard behavior.

In the below example it should become a bit clearer:

```TypeScript
interface User {
	name: string;
	id: number;
}
```

Our interface establishes that whichever variable/class that uses the interface will follow the structure of the interface:

```TypeScript
const user: User = {
	name: "Hayes",
	id: 0,
};
```

Here we followed the interface instructions and added `name` and `id`. Also, just like in C++ we are using inheritance to use the interface.

However, if we try to use something that is outside of our "contract":

```TypeScript
interface User {
	name: string;
	id: number;
}

const user: User = {
	username: "Hayes",
	id: 0,
};
```

In this case we will have the following error trying to compile:

```bash
Object literal may only specify known properties, and 'username' does not exist in type 'User'.
```

Now, classes seem to work differently in TypeScript/JavaScript than C++:

```TypeScript
class UserAccount {
	name: string;
	id: number;

	constructor(name: string, id: number) {
		this.name = name;
		this.id = id;
	}
}
```

# classes in TypeScript

Classes in CPP worked with `private`, `protected`, and `public` keywords to differentiate elements within a class:

```cpp
class Car
{
	private:
		uint32_t _speed;
		uint8_t _doors;
		uint8_t _wheels;
		std::string _engine;
		std::string _name;
	public:
		Car();
		~Car();

		const getEngines() const;
		const getWheels() const;
		const getDoors() const;
		const getSpeed() const;
		const getName() const;
		// [...]
};
```

The elements go as a list under the keywords, but in TypeScript/JavaScript:

```Typescript
class Car {
    private _speed: number;
    private _doors: number;
    private _wheels: number;
    private _engine: string;
    private _name: string;

	// this would be the public part. Everything is public by standard in TypeScript classes
    constructor() {
        // Initialize properties here
    }
    // TypeScript doesn't have destructors like C++
    // For cleanup, you might use a dispose pattern instead
    public dispose(): void {
        // Cleanup code here
    }

	// here we are using the public keyword
    public getEngines(): string {
        return this._engine;
    }

	// here we are not using the public keyword
	// both will end up being public because that is the standard.
    getWheels(): number {
        return this._wheels;
    }
    public getDoors(): number {
        return this._doors;
    }
    public getSpeed(): number {
        return this._speed;
    }
    public getName(): string {
        return this._name;
    }
    // [...]
```

## Destructors

Unlike CPP, TypeScript doesn't have destructors. If you **need**, you have to implement your own destructor with it's own name.

In CPP we had the following syntax for destructors:

```cpp
class Car {
	// [...]
	public:
		Car(); // constructor
		~Car(); // destructor
}
```

Whilst in TypeScript we named our own in the previous examples:

```typescript
class Car {
	// [...]
    constructor() {
		// initialize stuff here
	};
    public dispose(): void {
        // Cleanup code here
    }
    // [...]
```
