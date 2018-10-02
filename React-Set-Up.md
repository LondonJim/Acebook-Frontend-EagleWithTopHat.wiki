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

## Create `Signup.js` in `src`
* Import in the Component class from React:
     * `import React, { Component } from "react";
* Create a Signup class:
 ```
class Signup extends Component {
  render() {
    return (
      <div className="form">
        <h3>Sign-up</h3>
        <form>
          <label for="name">Name:</label>
          <input type="text" name="name" required autofocus></input>
          <label for="email">Email:</label>
          <input type="email" name="email" required></input>
          <label for="password">Password:</label>
          <input type="password" name="password" required></input>
          <label for="passwordConfirmation">Confirm Password:</label>
          <input type="password" name="passwordConfirmation" required></input>
          <button type="submit">Sign-up</button>
        </form>
      </div>
    )
  }
  
}
```
* export the `Signup` class:
```
export default Signup;
```

## How does it all link together?
* In `index.js` the `ReactDOM.render` will look for something on the `document` that has an `id` of `root`, it will then input the `Signup` class into this element. 