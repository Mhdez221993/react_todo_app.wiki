 It is an XML like syntax extension to JavaScript that makes it easier and more intuitive to describe the UI.

The JSX code is passed to Babel (a JavaScript compiler) which will then convert it to plain JavaScript code that all browser can understand. This compiler also changes any JavaScript ES6 features into what the older browsers would recognize. For instance, it converts the const keyword to var.

Let’s see a quick demo.

![JSX code converted to js](https://ibaslogic.com/static/d3abdde34982bef3b7cd698307587ac7/8ff1e/babelrepl.png)

Take note of the following about the JSX

* You can use a valid JavaScript expression inside the JSX through curly braces, {}.
* In JSX, elements attributes, event handlers are always in camelCase. The few exceptions are aria-* and data-* attributes, which are lowercase.

Let’s render the React element inside of the real DOM for us to see.

```js
<script type="text/babel">
  const element = <h1>Hello from React</h1>; ReactDOM.render(element,
  document.getElementById("root"));
</script>
```

### What is happening?
The first argument of the render() method defines what you want to render while the second defines where you want to render it.


