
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
So imagine for one moment that you need to parse some path values. With node we can use the path module. To 
import the path module. this is tipically done at the top of the file
```js
const path = require("path");
cossole.log(__dirname);

/*The Global Variable will display all the path with the file name*/
console.log(__filename);

/*To pull out the the file name we use the function basename from the path module*/
console.log('The file name is ${path.basename(_filename)}');
```

Finally lets take a look to see what else is available in in global writing the following loop inside the global object:
```js
for(let key in global){
 console.log(key);
}
```

## Handling argument variables with process.argv

## Working with standard input

## Using Stadndard Output

## Creating a delay with setTimeout

## Incorporating setInterval

## Reporting Progress with setInterval