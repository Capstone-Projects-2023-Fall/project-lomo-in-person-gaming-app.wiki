This guide is meant to provide a general understand of how React works and start coding as quickly as possible.

To learn more about React, consult the React docs.

## The gist of frontend
- Uses Tailwind CSS to style the components. Refer to the [Tailwind CSS docs](https://tailwindcss.com/docs/installation) for css class names, ids, or [UI components](https://tailwindui.com/components?ref=sidebar) like buttons, forms, etc.
- Uses a http-request library to make HTTP API calls

This guide is meant to provide a general understand of how React works and start coding as quickly as possible.

To learn more about React, consult the [React docs](https://react.dev/).

## React concepts
- React is all about building reusable UI components. A component is a self-contained, independent piece of the user interface.
- React components are often written in JSX. JSX is a syntax extension for JavaScript that allows you to write HTML-like code within your JavaScript files.
- `App.js` is the main component. It acts similar to the main class in Java. All other components are child components to the `App.js`
- Parent component = the one importing the component
- Child component = the compontent imported

## React files and folders
- `src/` is the main folder for all the code
- new components `.js` files can be created in the `src/` folder or in the `components/` folder, but that's a convention decided by the frontend team
- import paths are usually relative to the location of the parent component, so if using the `components/` paths will need to be managed somehow

## Components
### Create a component
Create a component `.js` file with the same name as the function.

Variables are called 'Props' in React and can be defined in curly brackets. You can also set default props as well.

```jsx
// src/Greeting.js

import React from 'react';

const Greeting = ({firstName, lastName}) => {
    return (
        <div>
            <h1>Hello, {firstName} {lastName}!</h1>
        </div>
    );
};

Greeting.defaultProps = {
    firstName: "John",
    lastName: "Doe",
};

export default Greeting;
```

### Import component

Imports are relative to the location of the parent component.

To pass props into the component, just list them inside the component's tag.

```jsx
// src/HelloPage.js

import React from 'react';
import Greeting from './Greeting'; // import component

const HelloPage = () => {
    return (
        <div>
            <Greeting firstName="Jane" lastName="Doe" />
        </div>
    );
};

export default Greeting;
```

## Event Handling

Events are like when a user clicks a button. That button click needs to be handled.

In this example, when a button is clicked, it calls the function `handleClick()`, and it will display an alert saying 'Button clicked!'

```jsx
// src/Form.js

import React from 'react';

const Form = () => {
    function handleClick {
        alert('Button clicked!');
    }

    return(
        <button onClick={handleClick}>Click me</button>
    );
};

export default Form;
```

## Conditional rendering

Using if statements to render a specific component or different component depending on who's logged in.

```jsx
// src/Greeting.js

import React from 'react';

const Greeting = () => {
    const isLoggedIn = false;
    if (isLoggedIn) {
        return <h1>Welcome back!</h1>;
    } else {
        return <h1>Please sign up.</h1>;
    }
};

export default Greeting;
```

The terniary operator `{condition ? trueExpression : falseExpression}` can also be used in JSX.
```jsx
// src/Greeting.js

import React from 'react';

const Greeting = () => {
    const isLoggedIn = false;

    return(
        <div>
            {isLoggedIn ? <p>Welcome, User!</p> : <p>Please log in.</p>}
        </div>
    );
};

export default Greeting;
```

## State and API calls
State allows components to manage and update their own data. Unlike props, which are passed from parent to child and are read-only, state is mutable and controlled by the component itself.

`useState` and `useEffect` are two fundamental hooks in React that allow you to manage state and perform side effects in components.

### useState()
**`useState` is used to manage state in functional components. It returns an array with two elements: the current state value and a function to update it.**

In this example, we're using `useState` to maintain the `count` state, and when the button is clicked, it updates the state value in real-time.
```jsx
import React, { useState } from 'react';

const Counter = () => {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>Increment</button>
    </div>
  );
}

export default Counter;
```

### useEffect()
**`useEffect` is used to perform side effects in components. It takes two arguments: a function to run and an array of dependencies. The function runs when the component mounts and whenever any of the dependencies change.**

How to use in a component:
```jsx
import React, { useState } from 'react';

const MyComponent = () => {
    useEffect(() => {
        // code here
    }, []);

    return ();
}

export default Counter;
```

#### Dependency Array 
When you provide a dependency array as the second argument to useEffect, React will monitor the values in that array. If any of those values change between renders, React will re-run the code inside the useEffect.
```jsx
const [count, setCount] = useState(0);

useEffect(() => {
    // This code will run when the component mounts and whenever 'count' changes.
    console.log('Count has changed.');
}, [count]);

return (
    <div>
        <p>Count: {count}</p>
        <button onClick={() => setCount(count + 1)}>Increment</button>
    </div>
);
```

#### Handling State Changes

You can use useEffect to handle state changes and update the UI accordingly. For example, if you have a counter and you want to display a message when the count changes, you can put the code to update the message inside a useEffect that depends on the count state variable.
```jsx
const [count, setCount] = useState(0);
const [message, setMessage] = useState('');

useEffect(() => {
    // This code runs whenever 'count' changes
    setMessage(`Count is now: ${count}`);
}, [count]);

return(
    <div>{message}</div>
);
```

#### Performing Side Effects (API Calls)

Besides updating the UI, useEffect is commonly used for performing side effects like **making API requests**, setting up subscriptions, or manipulating the DOM. For example, you can use it to fetch data from an API and update the component's state with the received data.

All routes created in the `api.php` file will build on the `/api/` route. For example, the full '/hello' route will be https://localhost/api/hello. On the frontend, it will be called using only the subpage url `/api/hello`.
```jsx
// MyComponent.js

import { useEffect, useState } from 'react'

function MyComponent() => {
    const [hello, setHello] = useState("hello");

    useEffect(() => {
        // http request options 
        var requestOptions = {
            method: 'GET',
            headers: {
                "Accept": "application/json" // MUST SEND WITH THIS
            },
        };
        
        // call the API using fetch, a builtin http-request package
        // if we use a different http-request package, we can just use that
        // the point is that api calls must be in the useEffect() function
        fetch("http://localhost/api/hello", requestOptions)
            .then(response => response.json())
            .then(response => {
                let message = JSON.stringify(response.message);
                console.log(message);
                setHello(message);
            })
            .catch(error => console.log('error', error));
    }, []);

    return (
        <>
            {hello} // display the response
        </>
    )
}
export default MyComponent
```