Read as much as or as little as you want. 

This guide is meant to provide a general understand of how the backend works and start coding as quickly as possible.

For Docker commands and Laravel commands, check out the **Docker Laravel Command** guide.

For MongoDb data type conversion to PHP, check out the **MongoDB database** guide.

## The high level gist of how the backend works

**The purpose of the backend is to move data between the frontend and the database.** The backend is the middleman for those two. And most, if not all, of the work in the backend is to create API routes, handle data, get or set data from the database, send or receive data to the frontend using HTTP Requests and/or WebSocket channels.

**Laravel is an MVC framework, so it uses the Model-View-Controller (MVC) pattern. A combination of HTTP requests and WebSockets will be used to move data between frontend and database.**
- MVC pattern
  - The Model refers to the database. These files can read and write to the database.
  - The View refers to the frontend.
  - The Controller is the middleman that moves data between the model/database and the view/controller. It handles and processes HTTP requests. For example, it receives data from the frontend, processes it, then sends it to the database.
- HTTP requests:
    - GET - gets data
    - POST - creates data
    - PATCH - updates some data
    - PUT - updates data
    - DELETE - deletes data

**Laravel's expected data flow:**
```mermaid
sequenceDiagram
    participant component as React Component
    participant api as api.php
    participant controller as Controller
    participant model as Model
    participant database as Database
    participant event as Broadcast Event
    participant listener as Event Listener

    component->>api: calls api route
    api->>controller: calls method handle the request
    controller->>model: creates new object of the model class
    controller->>database: calls methods to interact with db
    controller->>event: calls event
    event->>listener: automatically calls handle()
    listener->>component: broadcasts changes through websocket channel
```
**IMPORTANT!**
- The laravel docker container MUST be running to RUN COMMANDS. Otherwise, it doesn't need to be running all the time, unless you want it to.
- To run laravel commands, it must be done inside the docker container.
  - Either use the `sail` commands or the `docker` commands to run laravel commands
  - Or enter the docker container's terminal to run laravel commands
  - Refer to the Docker and Laravel commands guide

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
- Controller folder `app/Http/Controllers/`: defines methods on how to process the data and sends it to the database.


### Code example with hello world

**Route syntax:**
```php
// public route
Route::<httpRequest>('/url', functionToHandleData())
```

Courtesy of Professor Applebaum. This simple API creates a hello world route and displays it on the frontend. The route is public and doesn't use any middleware.

1. Define a public route in the backend
    ```php
    // api.php

    Route::get('/hello', function (){
        return response()->json(['message': 'Hello world from Laravel!']);
    });
    ```
2. Test the API (various methods to do so)
    - Go to http://localhost/api/hello in the browser
    - Run `curl http://localhost/api/hello`
    - Use the _Desktop_ version of Postman
3. Call the route from a component in React
    ```jsx
    // MyComponent.js

    import { useEffect, useState } from 'react'

    function MyComponent() => {
        const [hello, setHello] = useState("");

        useEffect(() => {
            // http request options 
            var requestOptions = {
                method: 'GET',
                headers: {
                    "Accept": "application/json"
                },
                redirect: 'follow'
            };
            
            // call the API using fetch, a builtin http-request package
            // but if we use a different package, we can just use that
            // the point is that api calls must be in the useEffect() function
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
        - PUT / PATCH /resource/{resource}: Maps to the update method, which processes the submission of the edit form to update an existing resource item.
        - DELETE /resource/{resource}: Maps to the destroy method, which handles the deletion of a specific resource item.

### Code example with hello world
This simple API route displays hello world, but calls the method from a controller. The route is public and doesn't use any middleware.

1. Generate a boilerplate Controller file with the `php artisan` command **in the docker container**
   1. Using the sail command: run `sail artisan make:controller HelloController`
   2. Using the docker command: run `docker exec -it backend-laravel.test-1 php artisan make:controller HelloController`
   3. Using container's terminal: run `php artisan make:controller HelloController`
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
3. Define API routes for hello and map them to the methods in the `HelloController`
    ```php
    // api.php
    use App\Http\Controllers\HelloController;

    Route::get('/hello', [HelloController::class, 'show']);
    ```
4. Test the API (various methods to do so)
    - Go to http://localhost/api/hello in the browser
    - Run `curl http://localhost/api/hello`
    - Use the _Desktop_ version of Postman


## 3. Models
### Concepts
- Models are responsible for interacting with the database, such as retrieving data, updating records, or creating new records. 
- When getting data from the database, Models will also convert the database's data type into php data types.
- All models already have `protected fillable = []` which lists all the fields in the database table.
- All models need getter and setter methods for each field in the database table to retrieve and send data to the database.

### Files and folders
- `app/Models` folder contains all of the Model files.
    - `php artisan make:model` command generates boilerplate Model classes
    - Naming convention: uses the singular form of the database table name to automatically connect to the database
      - For example, if you have a `User.php` model, Laravel will, by default, assume that it corresponds to a "users" table in the database.
- `app/Http/Controllers`. Controllers create an object instance of the Model class to send data to the database.

### Code example with a tweet

## 4. WebSockets

