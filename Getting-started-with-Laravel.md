Read as much as or as little as you want. 

This guide is meant to provide a general understand of how the backend works and start coding as quickly as possible.

**For Docker commands and Laravel commands, check out the Docker Laravel Command guide.**

**For MongoDb data type conversion to PHP, check out the MongoDB database guide.**

## The gist of backend
- purpose of backend is to receive data from the frontend and send to it the database and return data to the frontend
- uses Laravel as the API backend
- uses WebSockets to push real-time changes
  - needs to pick WebSocket library that can be supported by Laravel and React. checkout the [Laravel WebSocket doc](https://laravel.com/docs/10.x/broadcasting) for options
- uses Middleware to create private API routes
  - needs to choose between Laravel Sanctum (basic authetication for SPA's) or Laravel Passport (uses OAuth2, industry grade authentication, built to have the API be used by 3rd parties)

## Concepts
- Laravel is an MVC framework, so it follows and uses the MVC pattern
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

## Files and folders
- `routes/api.php`: creates routes to receive data from the backend
    - Routes created in this file will build on top of the `/api/` route. Example:
        ```php
        // full route: http://example.com/api/hello
        Route::get('/hello', function (){
            return 'Hello, World from Laravel!';
        });
        ```
- `app/Http/Controllers/`: Controllers defines methods on how to process the data and sends it to the database. Each method is associated with a specific route.
- `app/Models/`: Models interact with the database
  - Naming convention: the singular form of the table
  - the model class will know which database table to use based on the model name. For the `Book` class, the table `books` will be used.
- `database/migrations/`: ???? might need this to interact with the database as well. it stores the schemas for each table in the database.
- `app/Event/`: triggers websocket event
- `app/Listener/`: sends data through websocket when event is triggered
- `app/Providers/EventServiceProvider.php`: a file to register events and event listeners so that Laravel can use them and recognize them
- And more to be discovered

## Resource links
- [Laravel Routing doc](https://laravel.com/docs/10.x/routing)
- [Laravel Controller doc](https://laravel.com/docs/10.x/controllers)
- [Laravel Model doc](https://laravel.com/docs/10.x/eloquent)
  - [MongoDB documentation for Laravel Models](https://github.com/mongodb/laravel-mongodb)
- [Laravel WebSocket doc](https://laravel.com/docs/10.x/broadcasting)
  - [Laravel Event and Event Listener docs](https://laravel.com/docs/10.x/events)
- [Laravel Sanctum docs](https://laravel.com/docs/10.x/sanctum)

## Code

### Generate files with `php artisan make` command

We can use the `php artisan` commands to generate boilerplate files in Laravel.

**Generate 3 files at once: Models, Migration, and Controllers**
```bash
php artisan make:model ModelName -mc
```
- `-m` = make migration using model name
- `-c` = make controller using model name

Example files generated with ModelName = User:
- Model: User
- Controller: UserController
- Migration: create_users_table

**Generate models only**
```bash
php artisan make:model ModelName
```

**Generate controllers only**
```bash
php artisan make:controller ControllerName --resource
```
- `--resource`: generates skeletons of all the CRUD methods for you. without the option, it just generates the boilerplate file

**Generate events and event listeners**

For more info, read the [Laravel event and event listener docs](https://laravel.com/docs/10.x/events)

First, add listeners and events to the `app/Providers/EventServiceProvider` file, then use the `event:generate` Artisan command. 

This command will generate any events or listeners that are listed in your EventServiceProvider that do not already exist:

```bash
php artisan event:generate
```

### API routes
- Routes are basically subpage urls. For example, `/images` is a subpage route for `google.com/images`.
- API routes are links that are specifically used for sending data to and from the server and requires authentication to access the link/route.
- API routes must be routed through middleware to make them private.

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
        const [hello, setHello] = useState("hello");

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
            // when using a different package, we can just use that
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

### Route resource

The `Route::resource()` method automatically defines all the CRUD routes and methods in the Controller class and maps each of the routes to its corresponding 'resource' methods.

Read more about the `Route::resource()` method and usage in the [Laravel controller docs](https://laravel.com/docs/10.x/controllers)

**The route and method mappings:**
- GET /resource: Maps to the index method, which displays a list of resource items.
- GET /resource/create: Maps to the create method, which displays a form to create a new resource item.
- POST /resource: Maps to the store method, which processes the submission of the create form to store a new resource item.
- GET /resource/{resource}: Maps to the show method, which displays the details of a specific resource item.
- GET /resource/{resource}/edit: Maps to the edit method, which displays a form to edit an existing resource item.
- PUT / PATCH /resource/{resource}: Maps to the update method, which processes the submission of the edit form to update an existing resource item.
- DELETE /resource/{resource}: Maps to the destroy method, which handles the deletion of a specific resource item.

**Usage example**

Creates a route for each method in the BeaconController class except for the 'edit' and 'create' methods.
```php
use App\Http\Controller\BeaconController;

Route::resource('beacons', BeaconController::class, [
    'except': ['edit', 'create']
]);
```

### Controllers
        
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