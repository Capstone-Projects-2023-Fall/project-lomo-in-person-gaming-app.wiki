**This is both a cheatsheet and a knowledge speedrun** on the absolute bare minimum things that you need to know to get started.

**Bolded means required to know at "hello world" level.**

Unbolded means you can get away with knowing _very_ little to none and be completely fine. It just helps with understanding the tech a little bit more.

## React / getting started with frontend

Need to understand these:
- what react is
  - a static site generator (ssg) created by meta
- when to create components and when NOT to create components
  - no hard and fast rules. generally, you create a component so you don't repeat yourself or as a view container
- how react state works

Need to know how to do these:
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
- use react state: useState() and useEffect()
- unit testing in React
  - Jest for the components????
  - nock for the API stubbing???

## Docker

Need to understand these:
  - what a docker container is
    - a lightweight linux/windows "OS" that has "one" thing installed on it like just node or just python so that anyone can build on top of it without having to actually downloading node or python onto their machines or worry about compatibility issues and setup. the setup is just install docker and use it.
  - **what the sail command is**
    - remapping of docker commands to make it easier and faster to run docker commands in laravel
  - how docker-compose works
    - the equivalent of a makefile in C
    - you can use `docker run` to start a container with literally *multiple* lines of options OR put all of those options in a docker-compose.yml file and run `docker compose up` instead

Need to know how to do these:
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
  - use the laravel related command line tools with sail

## Laravel

Need to understand these:
- what Laravel is
  - a php framework that can be used as a standalone backend or a full stack web app
  - hailed as the thing that single-handedly saved php in the modern world
- what a backend is and its responsibilities
  - responsibilites: server, API, database, business logic/processing data, authentication and authorization, security, middleware, integration with external services, caching and optimization, logging and monitoring, deployment and scaling, testing
- **the important folders and files to focus on**
  - backend/routes/api.php
  - backend/database
  - backend/.env
- **HTML protocols**
  - `GET` - gets data from our servers for the user
  - `POST` - creates data
  - `PUT` - updates data
  - `DELETE` - deletes data

Need to know how to do these:
- **send/get data to/from the frontend**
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
- **send/get data to/from the database**
- unit testing in laravel?????????