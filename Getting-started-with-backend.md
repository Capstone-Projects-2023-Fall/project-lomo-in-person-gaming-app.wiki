IGNORE most of the folders in the `backend/`. Unless you want to build out a user interface (http://localhost) for the backend too. Laravel was designed to be either a standalone backend or a full stack web app.

Most of the work will be in the `backend/route` and `backend/database` folders.

## Folders and files

### `backend/route` folder

We're only going to use the `api.php` file, vast majority of the time.

`api.php` - Routes created under this file will build on the api route `/api/{our_awesome_api}` like this `http://example.com/api/get_user`.

In a nutshell, 
- Routes are like website links. 
- Any `.php` files created under this folder, will create a new subpage link similar to `example.com/subpage`. E.g: `github.com/profile` or `google.com/images`. 
- Any html protocols created in those files will build on the file's route. 

### `backend/database` folder


## Create API's

When creating an API, we need to use one of the HTML protocols. Keep in mind that the protocols are called from the user's perspective. For example, when a user navigates to `google.com`, their browser sends a `GET` request to the server. When a user creates a new reddit post, their browser sends a `POST` request to the server.

The 4 common HTML protocols you need to know:
- `GET` - gets data
- `POST` - creates data
- `PUT` - updates data
- `DELETE` - deletes data
- If you need to handle other HTML protocols, ask chatGPT for the rest or google it.

Courtesy of Professor Applebaum, here's a very simple hello world API showing how to create API's in 2 steps and call them from the frontend.

### 1. create a function to handle `GET` requests

Start the laravel server.

```php
// api.php

Route::get('/hello', function () {
    return 'Hello, World from Laravel!';
});
```
- When the user navigates to http://localhost/api/hello, a `GET` request is sent to our server. Our server will receive the request, recognize `/api/hello` as a valid route and send the text "Hello, World from Laravel!" back to the user's browser and display it.
- Most of the time, we're going to be sending json data

### 2. call the API from the frontend

**Call API using `fetch`:**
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

**Call API from in a component:**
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

## Test API's in React

Idk how to do this yet, but I have a few leads:
- use an API stubbing library to test API's because it's API library blind, so we can switch between fetch, axios, unfetch without having to rewrite our test cases again
- a [recommended(https://www.anthonygonzales.dev/blog/how-to-test-data-fetching-components.html] library is nock because it's lightweight, portable, and well documented

```javascript
// App.test.js

```

## Authentication for login / Middleware

Idk how to do this, but I have a few leads and a code example:
- research Laravel Sanctum
- understand what middleware is because that's what Laravel Sanctum is.
- according to chatGPT, "Middleware components are used to intercept and process requests and responses before they reach the main application logic. Middleware can handle tasks like request logging, compression, and CORS (Cross-Origin Resource Sharing) headers."

```php
// api.php

Route::middleware('auth:sanctum')->get('/user', function (Request $request) {
    return $request->user();
});
```