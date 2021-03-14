<p align="center">
  <a href="https://docs.microsoft.com/pt-br/windows/wsl/install-win10">
    <img src="https://raw.githubusercontent.com/robertomorel/robertomorel/master/src/assets/react.png" width="400" alt="WSL2 + Docker" />
  </a>
</p>


<h2 align="center">
React JS
</h2>

<p align="center">
A JavaScript library for building user interfaces
</p>

<div align="center">
<img alt="React JS" src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB"/>
</div>

## Overview

Click [here](https://reactjs.org/docs/getting-started.html) and follow the official doc for a more complete overview.

## Requirements
- [VS Code](https://code.visualstudio.com/download)
- [NodeJS](https://nodejs.org/en/download/)
- [Yarn](https://classic.yarnpkg.com/en/docs/install)

## Getting started

#### 1. First things first
- Create a file to your project
- Open VSCode from it

#### 2. Create the "package.json" file
- Run the command below in the terminal
```sh
yarn init -y
```
- The result should be something like this
```js
{
  "name": "react-environment",
  "version": "1.0.0",
  "main": "index.js",
  "license": "MIT"
}
```

#### 3. Installing libraries 
###### React
- Run the command `yarn add react` in the terminal
- This command will add 
    - The prop "dependencies.react" in the "package.json" file
    - "yarn.lock" file
    - "node_module" folder

###### React DOM
- Run the command `yarn add react-dom` in the terminal
- It is the way that React have to work at the web browsers
- DOM is the element tree of our entire application
    - It's the HTML converted on an object(JS) syntax
- This command will add the prop "dependencies.react-dom" in the "package.json" file

#### 4. Create the "src" folder
- This folder is where’ll put all code of the app

#### 5. Create the "public" folder
- To put all public files, such as "index.html", "favicon.ico", "robot.txt", etc
    - Any file to need to be externally accessed

---------------
_*In the end of this section, your "package.json" file should be like this:*_
```js
{
  "name": "react-environment",
  "version": "1.0.0",
  "main": "index.js",
  "license": "MIT",
  "dependencies": {
    "react": "^16.13.1",
    "react-dom": "^16.13.1"
  }
}
```

## Let's create some files and folders, shall we?

#### 1. File: _src/styles/global.scss_
```js
/* Put your global CSS here */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font: Arial, Helvetice, sans-serif;
  background: #333;
  color: #fff;

  h1 {
    font-size: 80px;
  }
}
```

#### 2. File: _src/App.jsx_
```js
import './styles/global.scss';

export function App() {
  return <h1>Initiate your application here!</h1>
}
```

#### 3. File: _src/index.jsx_
```js
import { render } from 'react-dom';
import { App } from './App';

// Note: the id root was declared in the "public/index.html" file
// This code will render the "<h1>Test</h1>" inside the HTML
render(<App />, document.getElementById('root'))
```

#### 4. File: _public/index.jsx_
```js
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>React Simple Template</title>
</head>
<body>
    <div id="root">
        <!-- All react application will be here!!! -->
    </div>
    <!-- This tag <script> will insert in the DOM the result of the bundle script-->
    <!--<script src="../dist/bundle.js"></script>-->
</body>
</html>
```

#### 5. Folder: _dist_

## [Babel](https://babeljs.io/docs/en/)
Babel is a toolchain that is mainly used to convert ECMAScript 2015+ code into a backwards compatible version of JavaScript in current and older browsers or environments. Here are the main things Babel can do for you:

> Transform syntax

> Used to convert the code recognized by any old/or new web browser

> Polyfill features that are missing in your target environment (through @babel/polyfill)

> Source code transformations (codemods)

#### 1. Installing the packages
- Run the code below in the terminal
```sh
yarn add @babel/core @babel/cli @babel/preset-env @babel/preset-react babel-loader -D
```

    ✔️ Babel Code: babel library 
    ✔️ Babel CLI: is to execute babel on a command line 
        - Ex: run `yarn babel -h`
    ✔️ Babel/Preset Env: is to identify the application environment to convert the code the best way as possible 
    ✔️ Babel/Preset React: is to make the JS files understand HTML commands inside it 
    ✔️ Babel Loader: integration between babel and webpack 

#### 2. Create the "babel.config.js" file
- Insert the code below
```js
module.exports = {
    presets: [
        '@babel/preset-env',
        '@babel/preset-react'
    ],
}
```

## [Webpack](https://webpack.js.org/)
At its core, webpack is a static module bundler for modern JavaScript applications. When webpack processes your application, it internally builds a dependency graph which maps every module your project needs and generates one or more bundles.

> This file stipulates a series of configurations to tell the application how it must treat any different type of file imported by the JS codes (loaders), like .json, .sass, .cjs, etc

> Transform all imported files to be readable for the browsers

> Work side by side with "Babel"

#### 1. NODE_ENV - Environment File
- On Windows
    - Run the command `yarn add cross-env -D`
- On Linux or MAC
    - Run the command `NODE_ENV=production yarn webpack` in the terminal    
- In the "package.json" file, insert this piece of code:  
```js
"scripts": {
    "dev": "webpack serve",
    "build": "cross-env NODE_ENV=production webpack"
},
```  

#### 2. Installing the packages
```sh
yarn add webpack webpack-cli webpack-dev-server html-webpack-plugin -D
```

    ✔️ Webpack: babel library  
    ✔️ Webpack CLI: is to execute webpack on a command line   
    ✔️ HTML Webpack Plugin: is to inform the template that will be used to generate the HTML
    ✔️ Webpack Dev Server: is to create a hot-reload and make the "webpack" observe all changes done in the public "folder" 

```sh
yarn add style-loader css-loader -D
```
- Loaders to make the webpack decode .css files

```sh
yarn add node-sass sass-loader -D
```
- Loader to make the webpack decode .sass|scss files

```sh
yarn add -D @pmmmwh/react-refresh-webpack-plugin react-refresh
```
- Webpack plugin to enable "Fast Refresh" (also previously known as Hot Reloading) for React components.
- Click [here](https://github.com/pmmmwh/react-refresh-webpack-plugin/) to know more!

#### 3. Create the "webpack.config.js" file
- Insert the code below
```js
const path = require('path');
const HtmlWebpackPlugin = require('html-webpack-plugin');
const ReactRefreshWebpackPlugin = require('@pmmmwh/react-refresh-webpack-plugin');

const isDevelopment = process.env.NODE_ENV !== 'production';

module.exports = {
    mode: isDevelopment ? 'development' : 'production',

    devtool: isDevelopment ? 'eval-source-map' : 'source-map',

    entry: path.resolve(__dirname, 'src', 'index.jsx'),

    output: {
        path: path.resolve(__dirname, 'dist'),
        filename: 'bundle.js'
    },

    resolve: {
        extensions: ['.js', '.jsx'],
    },

    plugins: [
        isDevelopment && new ReactRefreshWebpackPlugin(),
        new HtmlWebpackPlugin({
            template: path.resolve(__dirname, 'public', 'index.html')
        })
    ].filter(Boolean),

    devServer: {
        contentBase: path.resolve(__dirname, 'public'),
        hot: true,
    },

    module: {
        rules: [
            {
                test: /\.(js|jsx)$/, 
                exclude: /node_modules/,
                use: {
                    loader: 'babel-loader',
                    options: {
                        plugins: [
                            isDevelopment && require.resolve('react-refresh/babel')
                        ].filter(Boolean)
                    }
                }
            },
            {
                test: /\.(css|sass|scss)$/,
                exclude: /node_modules/,
                use: [ 'style-loader', 'css-loader', 'sass-loader' ]
            }
        ]
    }
};
```
- [x] Mode: The webpack model at that time
- [x] Devtool: Source Map: a way to visualise the application original code, even so the bundle.js is so unreadable
    - Pros: whether there is any error, it will be highlighted with a more direct position (line, column)
- [x] Entry: Entry file
- [x] Outpup: Output file that will be generated
- [x] Resolve: By default, this file reads JS files, but should read JSX files too
- [x] Plugin: The template that will be used to generate the HTML
- [x] DevServer: To create a hot-reload, to make the "webpack" observe all changes done in the public "folder"
- [x] Module: How the application will behave considering each type of file

---------------
_*In the end of this section, your "package.json" file should be like this:*_

<i>Not necessarily with the same versions</i> 😅
```js
{
  "name": "react-environment",
  "version": "1.0.0",
  "main": "index.js",
  "license": "MIT",
  "dependencies": {
    "react": "^16.13.1",
    "react-dom": "^16.13.1"
  },
  "scripts": {
    "dev": "webpack serve",
    "build": "cross-env NODE_ENV=production webpack"
  },
  "devDependencies": {
    "@babel/cli": "^7.13.10",
    "@babel/core": "^7.13.10",
    "@babel/preset-env": "^7.13.10",
    "@babel/preset-react": "^7.12.13",
    "babel-loader": "^8.2.2",
    "cross-env": "^7.0.3",
    "css-loader": "^5.1.2",
    "html-webpack-plugin": "^5.3.1",
    "node-sass": "^5.0.0",
    "sass": "^1.32.8",
    "sass-loader": "^11.0.1",
    "style-loader": "^2.0.0",
    "webpack": "^5.25.0",
    "webpack-cli": "^4.5.0",
    "webpack-dev-server": "^3.11.2"
  }
}
```

## Running the project
In order to run all you´ve be doing so far, just use the command: `yarn dev`

## Babel vs Webpack: What are the differences?
Babel: Use next generation JavaScript, today. Babel will turn your ES6+ code into ES5 friendly code, so you can start using it right now without waiting for browser support; Webpack: A bundler for javascript and friends. A bundler for javascript and friends. Packs many modules into a few bundled assets. Code Splitting allows to load parts for the application on demand. Through "loaders" modules can be CommonJs, AMD, ES6 modules, CSS, Images, JSON, Coffeescript, LESS, ... and your custom stuff.

Babel can be classified as a tool in the "JavaScript Compilers" category, while Webpack is grouped under "JS Build Tools / JS Task Runners".

"Modern Javascript works with all browsers", "Open source" and "Integration with lots of tools" are the key factors why developers consider Babel; whereas "Most powerful bundler", "Built-in dev server with livereload" and "Can handle all types of assets" are the primary reasons why Webpack is favored.

Babel and Webpack are both open source tools. It seems that Webpack with 49.5K GitHub stars and 6.22K forks on GitHub has more adoption than Babel with 33.5K GitHub stars and 3.57K GitHub forks.

<br />
<div align="center">
<i>LET ME KNOW IF YOU UNDERSTOOD IT ALL, OK?!</i>😉
<br />
<a href="https://github.com/robertomorel/react-environment">
Click to check this whole project out
</a>
</div>

<br />
<h4 align="center">
Congratz!!! At this point you should be good to go 🚀
</h4>

<hr>

## Docs

- [React JS](https://pt-br.reactjs.org/) 
- [Babel](https://babeljs.io/docs/en/)
- [Webpack](https://webpack.js.org/)

## About me

Well guys, lets talk 🤗

[Github](https://github.com/robertomorel)

[LinkedIn](https://www.linkedin.com/in/roberto-morel-6b9065193/)

