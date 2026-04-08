
## Inspecting the Global Objects
Open VS Code and and create a file call `global.js` inside we need to write the following command:
```js
console.log("Hello World");
```
The open the console and navigate to the direcotry of your file and run the file with the following lines:
```bash
node global.js
```
With this we create our hello world in NodeJs. Something that we need to highlight is the global namespace `global.console.log`. 
The global object in Node is like the window object in the browser. With the difference is that every new file that we create will have
its own scope of these variables. 
```js
let hello = "Hello world from Node.Js";
console.log(global.hello);
```
The advantage to use NodeJs is that languaje will be inside so we use all the syntax from Javascript:
```js
let hello = "Hello World fomr Node.js";
let justNode = hello.slide(17);
console.log('Who let the ${justNode} out?');
```

## Using the Require Function

## Handling argument variables with process.argv

## Working with standard input

## Using Stadndard Output

## Creating a delay with setTimeout

## Incorporating setInterval

## Reporting Progress with setInterval