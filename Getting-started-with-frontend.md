Read as much as or as little as you want. 

This guide is meant to provide a general understand of how React works and start coding as quickly as possible.

To learn more about React, consult the React docs.

## The gist of frontend
- Uses ReactJS to build out the frontend
- Uses TailwindCSS to style the components. Refer to the TailwindCSS docs for css class names, ids, or pre-built UI components like buttons, forms, etc.
- Uses _____, an http-request library to make HTTP API calls
- Uses Laravel Echo, a WebSocket library, to make send and receive data through the Laravel WebSocket

## Concepts
- React is all about building reusable UI components. A component is a self-contained, independent piece of the user interface.
- React components are often written in JSX. JSX is a syntax extension for JavaScript that allows you to write HTML-like code within your JavaScript files.
- `App.js` is the main component. It acts similar to the main class in Java. All other components are child components to the `App.js`
- Parent component = the one importing the component
- Child component = the compontent imported

## File and folders
- `src/` is the main folder for all the code
- new components `.js` files can be created in the `src/` folder or in the `components/` folder, but that's a convention decided by the frontend team
- import paths are usually relative to the location of the parent component, so if using the `components/` paths will need to be managed somehow

## Code examples
### Components
**Create a component `.js` file with the same name as the function:**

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

**Import your component into another component:**

```jsx
// src/HelloPage.js

import React from 'react';
import Greeting from './Greeting'; // imports are relative to the location of the parent component

const HelloPage = () => {
    return (
        <div>
            <Greeting firstName="Jane" lastName="Doe" />
        </div>
    );
};

export default Greeting;
```

### Event handling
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

### Conditional rendering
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

```jsx
// src/Greeting.js

import React from 'react';

const Greeting = () => {
    const isLoggedIn = false;

    return(
        <div>
            <!-- (condition ? trueExpression : falseExpression) -->
            {isLoggedIn ? <p>Welcome, User!</p> : <p>Please log in.</p>}
        </div>
    );
};

export default Greeting;
```

## State
