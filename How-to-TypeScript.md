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

