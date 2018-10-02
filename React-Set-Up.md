## Install NodeJS
[NodeJS](https://nodejs.org/en/)

## Install Create React App
`npm install -g create-react-app`

## Create project folder
`create-react-app <app-name>`
Then `cd` into your newly created folder. 

## Getting rid of stuff you don't need.
* Delete all files in `src` and `public` folders. 

## Create your html file
* Add a html file in `public/` called `index.html`
* Add all the usual HTML headers and footers. 
* Add a `<div>` with an `id` of `root`. 

## Create `index.js` in `src/`
```
import React from "react";
import ReactDOM from "react-dom";
import Signup from "./Signup";

ReactDOM.render(
  <Signup/>,
  document.getElementById("root")
);
```