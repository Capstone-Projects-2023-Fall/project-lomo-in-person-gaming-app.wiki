Read as much as or as little as you want. 

This guide is meant to provide a general understand of how the backend works and start coding as quickly as possible.

**For Docker commands and Laravel commands, check out the Docker Laravel Command guide.**

**For MongoDb data type conversion to PHP, check out the MongoDB database guide.**

## The gist of backend
- purpose of backend is to receive data from the frontend and send to it the database and return data to the frontend
- uses Laravel as the API backend
- uses WebSockets to push real-time changes
  - needs to pick WebSocket library that can be supported by Laravel and React. checkout the [Laravel WebSocket doc](https://laravel.com/docs/10.x/broadcasting) for options
- uses the Laravel Sanctum middleware to create private API routes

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
- API routes:
  - Routes are basically subpage urls. For example, `/images` is a subpage route for `google.com/images`.
  - API routes are links that are specifically used for sending data to and from the server and requires authentication to access the link/route.
  - API routes must be routed through middleware to make them private, called "authenticating routes/API's"

## Files and folders
- `routes/api.php`: creates routes to receive data from the backend
    - Routes created in this file will build on top of the `/api/` route. Example: http:/localhost/api/hello
        ```php
        // full route: http://localhost/api/hello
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
- `app/tests/Feature`: all the feature test files
- And more to be discovered


## Resource links
- [Laravel Routing doc](https://laravel.com/docs/10.x/routing)
- [Laravel Controller doc](https://laravel.com/docs/10.x/controllers)
- [Laravel Model doc](https://laravel.com/docs/10.x/eloquent)
  - [MongoDB documentation for Laravel Models](https://github.com/mongodb/laravel-mongodb)
- [Laravel WebSocket doc](https://laravel.com/docs/10.x/broadcasting)
  - [Laravel Event and Event Listener docs](https://laravel.com/docs/10.x/events)
- [Laravel Sanctum docs to authenticate API routes](https://laravel.com/docs/10.x/sanctum)
- [Laravel Testing docs](https://laravel.com/docs/10.x/testing)

## Code

### Generate files and run tests

We don't actually need to manually create any files in Laravel. We can use the `php artisan` commands to generate boilerplate files in Laravel.

**Generate 3 files at once: Models, Migration, and Controllers**
```bash
php artisan -mrc make:model ModelName
```
- `-m` = make migration using model name
- `-c` = make controller using model name and connect it to the model class
- `-r` = add CRUD methods to the controller class

Example files generated with ModelName = User:
- Model: User
- Controller: UserController with CRUD functions and automatically connects the User model file
- Migration: create_users_table

**Generate FEATURE tests**

Feature test files will be generated in the `app/tests/Feature/` folder.

```bash
php artisan make:test FeatureTestName
```

**Run ALL tests in Laravel**

```bash
php artisan test
```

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

### Calling API's

**Route syntax:**
```php
// public route
Route::<httpRequest>('/url', functionToHandleData())
```

Courtesy of Professor Applebaum. This simple API creates a hello world route and displays it on the frontend. The route is public and doesn't use any middleware.

**Define a public route in the backend**

I've already created the `/api/hello` GET route, so you can test it if you want to.

```php
// api.php

Route::get('/hello', function (){
    return response()->json(['message': 'Hello world from Laravel!']);
});
```

**Test the GET API request (various methods to do so)**
  - Go to http://localhost/api/hello in the browser
  - Run `curl http://localhost/api/hello`
  - Use the _Desktop_ version of Postman
  - Call route from a component in React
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

### Models, Controllers, and Routes together
This simple API example will get user from the database and create user and insert it to the database. 

**Disclaimers:**
- this is a PUBLIC route and is not authenticated.
- the `save()` and `find()` methods won't work until the database is configured to accept data from Laravel.
- individual routes were created in the example, but we're going to be using mass created routes using `Route::resource()`.


**Generate all MVC files and connect them together:**
```bash
php artisan -mrc make:model User
```

**Create a GET and POST API route for the user:**
```php
// routes/api.php
use App\Http\Controllers\UserController;

Route::get('/users/{id}', [UserController::class, 'show']);
Route::post('/users', [UserController::class, 'store']);
```

**Handle the data in the Controller file:**
```php
// UserController.php

use App\Models\User;

class UserController extends Controller
{
    /**
    * Display the specified User.
    */
    public function show($id) {
        // uses the builtin Laravel 'find()' function to find and get the user data from the database
        // this part of the code doesn't work yet
        $user = User::find($id); 

        // returns the data, and a 200 status code
        return response()->json(['data' => $user], 200); 
    }

    /**
    * Store a newly created User in storage.
    */
    public function store(Request $request) {
        // validates that the JSON data actually has all the required fields
        // for more validation rules, check the Laravel Validation docs
        $request->validate([
            'email' => 'required',
            'password' => 'required'
        ]);

        // creates an object instance of the User model and insert the JSON data into the object
        $user = new User()
        $user->name = $request->name;
        $user->email = $request->email;
        $user->password = $request->password;

        // builtin Laravel function to save into the database
        // this part of the code doesn't work yet
        $user->save(); 

        // returns the user that was just created and a 201 status code
        return response()->json(['data' => $user], 201); 
    }
}
```

**Add the User fields to the Model file**

Models have a specific naming convention to allow automagic connection to the database, otherwise we'll have to explicitly specify which table to use. Model names are singular; database table names are plural. 

For example, if the model name is "User", then it will automagically connect to the "users" table in the database.

```php
// User.php

/**
    * The attributes that are mass assignable.
    *
    * @var array<int, string>
    */
protected $fillable = [
    'name',
    'email',
    'password',
];
```

**Test the API**
  - Use the _Desktop_ version of Postman or `curl` to test POST and GET requests
  - Localhost url: http://localhost/api/users


### Route resource (mass create routes)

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

### Testing
Please refer to the [Laravel testing docs](https://laravel.com/docs/10.x/testing) on how to test. This test is specifically under the "[HTTP tests section of the Laravel testing docs](https://laravel.com/docs/10.x/http-tests)".

Feature tests will be testing the [Use Cases](https://capstone-projects-2023-fall.github.io/project-lomo-in-person-gaming-app/docs/requirements/use-case-descriptions) listed in the LOMO docusaurus, and they will also be listed in the LOMO miro board.

**To run tests:**
```bash
php artisan test

# using the sail command
sail artisan test 

# using the docker command
docker exec -it backend-laravel.test-1 php artisan test 
```

**To create tests:**

Find the feature test to see if it's already created under `app/tests/Feature`. Otherwise, generate a new test using `php artisan make:test FeatureTestName`.

```php
// CreateBeaconTest.php

class CreateBeaconTest extends TestCase
{
    /**
     * Tests the post request to the '/api/beacons' route to create a new beacon.
     * Should return success status code 201 for successful resource creation.
     */
    public function test_post_request_returns_successful_response(): void
    {
        // sending dummy JSON data to the /api/beacons route
        // when sending a POST request, we should let the backend know to return json data back.
        $response = $this->withHeaders([
            'Accept' => 'application/json'
        ])->post('/api/beacons', [
            'host_id' => '0',
            'title' => 'Smash brothers',
        ]);

        $response->assertStatus(201);
    }

    /**
     * Tests that validation checks FAIL on the POST request for beacons.
     * Should return a 422 status code for unprocessable entity.
     */
    public function test_validation_should_fail_on_post_request_returns_error_response(): void
    {
        // when sending a POST request, we should let the backend know to return json data back.
        $response = $this->withHeaders([
            'Accept' => 'application/json'
        ])->post('/api/beacons', ['host_id' => '', 'title' => '',]);

        $response->assertStatus(422);
    }
}
```

## HTTP status codes

Here's a list of relevant HTTP status codes that we might use:

**2xx Success**

- 200 OK: The request was successful.
- 201 Created: The request has been fulfilled, and a new resource has been created.
- 204 No Content: The request was successful, but there is no response body (often used for DELETE requests).


**3xx Redirection:**

- 301 Moved Permanently: The requested resource has been permanently moved to a different URL.
- 302 Found (or 307 Temporary Redirect): The requested resource is temporarily available at a different URL.
- 304 Not Modified: The client's cached copy is up-to-date, so there's no need to transfer a new one.

**4xx Client Errors:**

- 400 Bad Request: The server could not understand the request (often due to malformed syntax).
- 401 Unauthorized: Authentication is required and has failed or has not yet been provided.
- 403 Forbidden: The server understands the request but refuses to fulfill it.
- 404 Not Found: The requested resource could not be found on the server.
- 422 Unprocessable Entity: The request was well-formed but semantically incorrect (often used for validation errors).
- 429 Too Many Requests: The user has sent too many requests in a given amount of time.

**5xx Server Errors:**

- 500 Internal Server Error: A generic error message indicating that something went wrong on the server.
- 502 Bad Gateway: The server, while acting as a gateway or proxy, received an invalid response from the upstream server it accessed.
- 503 Service Unavailable: The server is currently unable to handle the request due to temporary overloading or maintenance.
- 504 Gateway Timeout: The server, while acting as a gateway or proxy, did not receive a timely response from the upstream server.