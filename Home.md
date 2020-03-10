---------

view/static_pages/root.html.erb
`<main id="root"></main>`
------

controllers/static_pages_controller.rb
`class StaticPagesController < ApplicationController`
  `def root; end`
`end`

-------
routes.rb
`static_pages#root`

----------
`npm init -y`
`npm install -s @babel/core @babel/preset-env @babel/preset-react babel-loader react react-dom webpack webpack-cli`

----------
webpack.config.js
```
`````const path = require('path');`````

`````module.exports = {`````
  `````mode: 'development',`````
  `````context: __dirname,`````
  `````entry: './frontend/test-project.jsx',`````
  `````output: {`````
    `````path: path.resolve(__dirname, 'app', 'assets', 'javascripts'),`````
    `````filename: 'bundle.js'`````
  `````},`````
  `````module: {`````
    `````rules: [`````
      `````{`````
        `````test: /\.jsx?$/,`````
        `````exclude: /(node_modules)/,`````
        `````use: {`````
          `````loader: 'babel-loader',`````
          `````query: {`````
            `````presets: ['@babel/env', '@babel/react']`````
          `````}`````
        `````},`````
      `````}`````
    `````]`````
  `````},`````
  `````devtool: 'source-map',`````
  `````resolve: {`````
    `````extensions: [".js", ".jsx", "*"]`````
  `````}`````
`````};`````
```
---------
frontend folder with entry file test-project.jsx

`import React from "react";`
`import ReactDOM from "react-dom";`
`import Root from "./components/root";`

`document.addEventListener("DOMContentLoaded", () => {`
  `const root = document.getElementById("root");`
  `ReactDOM.render(<Root />, root);`
`});`

----------

root.jsx

`import React from "react";`
`import { HashRouter, Route } from "react-router-dom";`
`import App from "./App";`

`const Root = () => (`
  `<HashRouter>`
    `<Route path="/" component={App}/>`
  `</HashRouter>`
`);`

`export default Root;`

-------

App.jsx

`import React from "react";`

`const App = () => (`
  `<div>`
    `<h1>Hello World</h1>`
  `</div>`
`);`

`export default App;`

------

`rails g model <modelname singular> <attribute:type> <attribute:type>`

------

`rails db:setup`

-----------

make sure postgres is running

----------

set up migrations, then:

`rails db:migrate`

---------

https://github.com/aschneit/kindbody_project
