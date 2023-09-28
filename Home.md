## Getting started with frontend

WIP

## Getting started with backend

IGNORE most of the folders in the `backend/`. Unless you want to build out a user interface (http://localhost) for the backend too. Laravel was designed to be either a standalone backend or a full stack web app.

Most of the work will be in the `backend/route` and `backend/database` folders.

### The `backend/route` folder

We're only going to use the `api.php` file, vast majority of the time.

`api.php` - used to create API routes. Routes created under this file will build on the api route `/api/{our_awesome_api_function}` like this `http://example.com/api/get_user`.

In a nutshell, 
- Routes are like website links. 
- Any `.php` files created under this folder, will create a new subpage link similar to `example.com/subpage`. E.g: `github.com/profile` or `google.com/images`. 
- Any html protocols created in those files will build on the file's route. 

### The `backend/database` folder


### Connect frontend and backend with API's

When creating an API, we need to use one of the HTML protocols. Keep in mind that the protocols are called from the user's perspective. For example, when a user navigates to `google.com`, they're sending a `GET` request to the server. When a user creates a new reddit post, they're sending a `POST` request to the server.

The 4 common HTML protocols you need to know:
- `GET` - gets data
- `POST` - creates data
- `PUT` - updates data
- `DELETE` - deletes data
- If you need to handle other HTML protocols, ask chatGPT for the rest or google it.

Courtsey of Professor Applebaum, here's a very simple hello world API showing how to create API's in 2 steps and call them from the frontend.

**1st, create an function to handle `GET` requests in the `api.php` file.**

```php
// api.php

Route::get('/hello', function () {
    return 'Hello, World from Laravel!';
});
```
- When the user navigates to http://localhost/api/hello, the user will send a `GET` request to our server. With the code below, in the `api.php`, our server will recognize `/api/hello` as a valid route and send the text "Hello, World from Laravel!" back to the user's browser and display it.
- Most of the time, we're going to be sending json data

**2nd, call the API from the frontend**

Call API using `fetch`:
```javascript
var requestOptions = {
  method: 'GET',
  headers: {
    "Accept": "text"
  },
  redirect: 'follow'
};

fetch("http://localhost/api/hello", requestOptions)
  .then(response => response.text())
  .then(result => {
    console.log(result)
    setHello(result)
  })
  .catch(error => console.log('error', error));
```

How to use `fetch` in a component:
```javascript
// MyComponent.js

import { useEffect, useState } from 'react'

function MyComponent() => {
  const [hello, setHello] = useState("");

  useEffect(() => {
    var requestOptions = {
      method: 'GET',
      headers: {
        "Accept": "text"
      },
      redirect: 'follow'
    };
    
    fetch("http://localhost/api/hello", requestOptions)
      .then(response => response.text())
      .then(result => {
        console.log(result)
        setHello(result)
      })
      .catch(error => console.log('error', error));
  }, []);

  return (
    <>
      {hello}
    </>
  )
}

export default MyComponent
```

### Test API's using React's testing library

```javascript
// App.test.js

```