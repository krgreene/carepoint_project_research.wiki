## What is React and why is it important?

React is a JavaScript library used to develop user interfaces. Interfaces built with React are interactive in that they change content on-the-fly in response to user interaction. This is achieved by dividing the interface into components and managing the state of each component. Components are re-rendered when their state changes to reflect the updated content. React manages the state of components in a virtual DOM data structure and only pushes changes to the browser DOM. Therefore, a webpage designed with React does not need to be refreshed to display fresh content.
React implements the View element of the MVC design pattern and is a good library for building single-page websites. 

Web development is simplified through JSX content which allows JavaScript to be mixed with HTML and therefore, styled with CSS. There are many packages available through `npm` and `yarn` package managers which can provide functionality or simplify development. Development for mobile platforms such as Android and iOS can be achieved by using React Native.

Sources:

https://www.c-sharpcorner.com/article/what-and-why-reactjs/
____
## Why use React functional components versus React Class components

Functional components typically result in less code which is easier to read. This is because class components make use of constructs which are not needed in functional components such as the class constructor, lifecycle methods (`componentDidMount()`, `componentDidUpdate()`, etc.), `render()` and method bindings (`this.handleClick.bind(this)`). Additionally, some anomalies may occur if the mutable nature of `this` is not considered.

With the introduction of hooks, functional components can now manage state and lifecycle with `useState()` and `useEffect()` respectively. There are other hooks available as well as the capability of creating custom hooks. The `useEffect()` hook can be triggered selectively on a specific state change by adding the state to the dependency array of the hook.

While class components may provide more functionality, functional components allow related code to be grouped within sub-functions rather than being separated within the various lifecycle methods. Several issues in React can be avoided by using functional components, leading to optimized code.

Sources:

https://reactjs.org

https://dev.to/danielleye/react-class-component-vs-function-component-with-hooks-13dg

____

## Methods for managing state in React apps
### The useState hook

Using functional components in React, initial state is declared through array destructuring of the `useState()` hook. 
```javascript
import React, { useState } from 'react'
...
const [username, setUsername] = useState('Visitor')
```
`useState()` accepts a default value as an argument. This can be a primitive or object. It returns the state variable and setter. The above statement can be used as many times as necessary to declare different state variables.

State is updated by using the setter, e.g. 
```javascript
setUsername('Ria')
```
This will cause the components depending on this state to re-render.
#
### Class components
In class components, state is declared in the constructor after `super`:

```javascript
constructor(props) {
    super(props)
    this.state = {
        username: 'Visitor'
    }
}
```
The state can be updated with `setState()`:
```javascript
this.setState({username: 'Ria'})
```
#
### About state management
Setting state is asynchronous, therefore, changes may not be immediately reflected in the state variable.

There are tools such as Redux, xState and React's Context API for managing state centrally, however, the need to manage state centrally will depend on program architecture and complexity. For simple programs, state can be kept within or close to the dependent components.

Sources:

https://reactjs.org

https://kentcdodds.com/blog/application-state-management-with-react

https://scotch.io/courses/getting-started-with-react/managing-state-of-a-component


