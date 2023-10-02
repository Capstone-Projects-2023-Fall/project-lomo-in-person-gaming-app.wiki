Read as much as or as little as you want. This guide is meant to provide a general understand of how the backend works and start coding as quickly as possible.

**The docker container must be running to develop anything on the backend! It doesn't have to be running all of the time, but it needs to be running to start the server and run commands!** To understand more about docker and the docker commands, checkout the **Docker** section.

## The high level gist of how the backend works

**The purpose of the backend is to move data between the frontend and the database.** The backend is the middleman for those two.

**Laravel follows the Model-View-Controller (MVC) pattern. A combination of HTTP requests and WebSockets will be used to move data between frontend and database.**
- MVC pattern
  - The Model refers to the database. These files can read and write to the database.
  - The View refers to the frontend.
  - The Controller is the middleman that moves data between the model/database and the view/controller. For example, it receives data from the frontend, processes it, then sends it to the database.
- API's built with predefined HTTP requests are called RESTful API's.
  - Predefined CRUD HTTP requests:
    - GET - gets data
    - POST - creates data
    - PUT - updates data
    - DELETE - deletes data

**How to move data in backend:**
1. [API routes are used to connect frontend and backend together by creating url links.](#1-api-routes)
2. [Controller classes are used to connect backend and databases together.](#2-controllers)
3. [Model classes are used to connect database and backend together.](#3-models)
4. [WebSockets are used to push real-time changes to all users without having to refresh the page.](#4-websockets)
    - WebSockets are defined by 2 classes: 
      - Broadcast Events: called from the Controller class to trigger the event; used to define what data will be sent through the WebSocket
      - Event Listeners: automatically called from the Broadcast Event; used to define which WebSocket channel to send the data through

**Data flow:**
```mermaid
sequenceDiagram

actor User
participant Frontend
participant API Routes
participant Controller
participant Model
participant WebSockets
```

## 1. API routes
### Concepts 
- Routes are basically subpage urls. For example, `/images` is a subpage route for `google.com/images`.
- API routes are links that are specifically used for sending data to and from the server and requires authentication to access the link/route.
- API routes must be routed through middleware to make them private.
    - Laravel has a builtin middleware called Laravel Sanctum.

### Files and folders
- `routes/api.php`: creates routes to send and receive data from the backend
    - Routes created in this file will build on top of the `/api/` route. Example:
        ```php
        // full route: http://example.com/api/hello
        Route::get('/hello', function (){
            return 'Hello, World from Laravel!';
        });
        ```
- Controller folder `app/Http/Controllers/`: defines methods on how to process the data and sends it to either the frontend or to the database


### Code example with hello world

**Route syntax:**
```php
Route::<httpRequest>('/url', functionToHandleData())
```

Courtesy of Professor Applebaum. This simple API creates a hello world route and displays it on the frontend. The route is public and doesn't use any middleware.

1. Define a public route in the backend
    ```php
    // api.php

    Route::get('/hello', function (){
        return 'Hello world from Laravel!';
    });
    ```
2. Test the API (various methods to do so)
    - Go to http://localhost/api/hello in the browser
    - Run `curl http://localhost/api/hello`
    - Use the _Desktop_ version of Postman
    - Test the API with an API testing library, nock, in React
3. Call the route from a component in the frontend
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

## 2. Controllers
### Concepts
- Each controller class is a collection of methods that handles and process data from a specific route. Then sends that data to either the frontend or the database.

### Files and folders
- Controller files are in the `app/Http/Controllers` folder.
    - Boilerplate controller files are autogenerated with the `php artisan make:controller` command. 
- The methods are called from the `routes/api.php` file.
    - The `Route::resource` route automatically defines all CRUD routes and methods in the Controller class and maps each of the routes to its corresponding 'resource' methods autogenerated by the `php artisan make:controller` command using the `--resource` flag.
        - GET /resource: Maps to the index method, which displays a list of resource items.
        - GET /resource/create: Maps to the create method, which displays a form to create a new resource item.
        - POST /resource: Maps to the store method, which processes the submission of the create form to store a new resource item.
        - GET /resource/{resource}: Maps to the show method, which displays the details of a specific resource item.
        - GET /resource/{resource}/edit: Maps to the edit method, which displays a form to edit an existing resource item.
        - PUT /resource/{resource}: Maps to the update method, which processes the submission of the edit form to update an existing resource item.
        - DELETE /resource/{resource}: Maps to the destroy method, which handles the deletion of a specific resource item.

### Code example with hello world
This simple API route displays hello world, but calls the method from a controller. The route is public and doesn't use any middleware.

1. Generate a boilerplate Controller file with the `php artisan` command **in the docker container** (use sail or docker command)
    ```shell
    # using the sail command
    sail artisan make:controller HelloController

    # using the docker command
    docker exec -it backend-laravel.test-1 php artisan make:controller HelloController
    ```
2. Inside the `app/Http/Controllers/HelloController.php` file, create a method to display "Hello, World" to the frontend
    ```php
    // HelloController.php
    
    <?php

    namespace App\Http\Controllers;

    use Illuminate\Http\Request;

    class HelloController extends Controller
    {
        // display hello world as a json object
        public function show() {
            $data = [
                'message' => 'Hello, World from HelloController class'
            ];
            return response()->json($data);
        }
    }
    ```
3. Define API routes for hello and map them to the methdos in the `HelloController`
    ```php
    // api.php
    use App\Http\Controllers\HelloController;

    Route::get('/hello', [HelloController::class, 'show']);
    ```
4. Test the API


## 3. Models
### Concepts
- Models are responsible for interacting with the database, such as retrieving data, updating records, or creating new records. 
- When getting data from the database, Models will also convert the database's data type into php data types.
- All models have `protected fillable = []` which lists all the fields in the database table.
- All models have getter and setter methods for each field in the database table.

### Files and folders
- `app/Models` folder contains all of the Model files.
    - The `php artisan make:model` command generates boilerplate Model classes.
- `app/Http/Controllers`. Controllers send and receive data from the Model classes.

### Code examples with a blog post

## 4. WebSockets


## Docker

### Concepts
- The `docker compose` command is the equivalent of a makefile in C
    - You can use docker run to start a container with literally multiple lines of options OR put all of those options in a docker-compose.yml file and run docker compose up instead.

### Docker commands
#### Start/stop container
- use Docker Desktop. Go to the "containers" tab, click the start/stop button next to the container called 'backend' or 'laravel.test-1'
- use the command line:
```bash
# start container
sail up -d
docker compose up -d

# stop container
sail down
docker compose down
```

#### Show a list of running containers
```bash
docker ps
```

#### Show a list of ALL containers, both running and stopped
```bash
docker ps -a
```

#### Get container id and container name
1. Run `docker ps -a` to show all containers
2. Find the container name or container id for the specific container you want to reference and copy it

#### Access the docker container's command line
```bash
docker exec -it sh
```

`sh` means shell. You can now access all of the laravel files inside of the docker container and run the usual shell commands. You can also run all the laravel related commands without the `docker exec -it` or `sail` prefix.

For example:
```bash
docker exec -it sh
php --version
```


### Execute Laravel commands in docker
#### Execute `php` commands
`php` is the programming language that laravel uses.

```bash
php <command> # original command without docker
sail php <command> # laravel sail's shorthand command
docker exec -it <container-name> php <command> # docker command
```

#### Execute `php artisan` commands
`php artisan` is a code generator command specifically for Laravel. It generates boilerplate templates for files in laravel. For example, you can create a boiler plate template for a Controller file using `php artisan make:controller UserController`. It will automatically create a file called `UserController.php` in the `app/Http/Controller` folder.

```bash
php artisan <command> # original command without docker
sail artisan <command> # laravel sail's shorthand command
docker exec -it <container-name> php artisan <command> # docker command
```

#### Execute `composer` commands
`composer` is a dependency manager library for php similar to how npm is used to manage node libraries.

```bash
composer <command> # original command without docker
sail composer <command> # laravel sail's shorthand command
docker exec -it <container-name> composer <command> # docker command
```