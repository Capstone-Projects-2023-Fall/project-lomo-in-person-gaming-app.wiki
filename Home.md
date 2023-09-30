This is both a cheatsheet and a knowledge speedrun.

## React
Know how to do these:
- **create a component**
    ```javascript
    // src/MyComponent.js 
    function MyComponent() = {
      return (
        <>
          <div>Hello world!</div>
          <p>Good night world!</p>
        </>
      )
    }
    export module default MyComponent
    ```
- **import a component**
    ```javascript
    // src/OtherComponent.js
    import './MyComponent.js'

    function OtherComponent() => {
      return(
        <>
          <MyComponent />
          <p>Hello from Other Component!</p>
        </>
      )
    }
    export module default OtherComponent
    ```

## Laravel

Understand these:
- **the important folders and files to focus on**
  - backend/routes/api.php
    - to create the API's between the server and the frontend and the database
  - backend/app/Http
    - to create the API's between the database and the server
  - backend/database
    - to create the API's between the database and the server
  - backend/.env
    - to setup the database env variables
- **HTML protocols**
  - `GET` - gets data
  - `POST` - creates data
  - `PUT` - updates data
  - `DELETE` - deletes data

Know how to do these:
- use the laravel related command line tools with sail
  - remap `.vendor/bin/sail` to just `sail` by adding `alias sail="./vendor/bin/sail"` to your `~/.zshrc` file or `~/.bashrc` file
  - if you see any laravel guides online executing commands on laravel, prefix them with sail to install them inside the docker container
  - common examples:
    ```shell
    # make sure you're in the backend/ folder for sail to work!
    php -> sail php
    php artisan -> sail artisan
    composer -> sail composer
    node -> sail node
    npm -> sail npm
    ```
- **send/get data to/from the frontend**
  - IMPORTANT! THIS IS A PUBLIC API EXAMPLE. WE NEED TO DO A PRIVATE API USING MIDDLEWARE.
    ```php
    // api.php

    Route::get('/hello',function (){
      return 'Hello, World from Laravel!';
    });
    ```

    ```javascript
    // MyComponent.js

    import { useEffect, useState } from 'react'

    function MyComponent() => {
      const [hello, setHello] = useState("");

      // call the API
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
            setHello(result) // save the response from the server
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
- **test API's**
  - go to the browser and enter the API route: http://localhost/api/hello
  - `curl http://localhost/api/hello`
  - use the desktop version of postman
  - use a React API testing library to make sure that it works on the frontend
- **send/get data to/from the database**


## Docker

Understand these:
  - **what the sail command is**
    - remapping of docker commands to make it easier and faster to run docker commands in laravel
  - how docker-compose works
    - the equivalent of a makefile in C
    - you can use `docker run` to start a container with literally *multiple* lines of options OR put all of those options in a docker-compose.yml file and run `docker compose up` instead

Know how to do these:
  - **start/stop a docker container**
    - `-d` option means in detached mode so you can keep using your terminal
    - command line:
       ```shell
       # sail commands
       sail up -d
       sail down -d

       # docker commands
       docker compose up -d
       docker compose down -d
       ```
    - from docker desktop under the "containers" tab