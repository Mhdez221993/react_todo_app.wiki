To install and use `create-react-app` CLI, you will need to have `Nodejs` installed on your computer to have access to its `npm` (node package manager) tool.

```bash
DESKTOP-PQ4V1HS:~/development$  npx create-react-app react-todo-app
```

This creates a project folder called react-todo-app and includes all of the starter files.

``` bash
react-todo-app
    ├── node_modules
    ├── public
    │    ├── favicon.ico
    │    ├── index.html
    │    ├── logo192.png
    │    ├── logo512.png
    │    ├── manifest.json
    │    └── robots.txt
    ├── src
    │    ├── App.css
    │    ├── App.js
    │    ├── App.test.js
    │    ├── index.css
    │    ├── index.js
    │    ├── logo.svg
    │    ├── reportWebVitals.js
    │    └── setupTest.js
    ├── .gitignore
    ├── package.json
    ├── README.md
    └── yarn.lock
```


Let’s have a quick look inside the project folder.

* The `node_modules` folder contains all the third-party libraries as well as React itself.

* The `index.html` in the public folder is similar to the one we created earlier. It also has a div container element where your entire application will appear.

* The `src` folder contains the working files. One of them is the `index.js` which will serve as the entry point to our application.

* Lastly, the `package.json` contains information about your app. It has some dependencies of libraries that are currently installed and if you install other packages, they will be listed as well.


