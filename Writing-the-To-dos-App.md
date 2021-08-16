The files that describe what you are seeing in the front-end live in the `src` folder.
So let’s start by deleting all the files in the `src` folder. The front-end breaks immediately you do that. This is because React needs an index.js file present in the src folder. This file is the entry point.

Let’s create the file. In the `src` folder, create an `index.js` file and add the following code:

```js
import React from "react"
import ReactDOM from "react-dom"

const element = <h1>Hello from Create React App</h1>

ReactDOM.render(element, document.getElementById("root"))
```


Note: The import statement is an ES6 feature that allows us to bring in objects (React and ReactDOM) from their respective modules (react and react-dom).

A module is just a file that usually contains a class or library of functions. And create-react-app CLI have both files installed for us to use.








