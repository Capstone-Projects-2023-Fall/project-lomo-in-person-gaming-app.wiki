- [Getting started with frontend](#getting-started-with-frontend)
- [Getting started with backend](#getting-started-with-backend)
  - [Hello world example](#hello-world-example)

## Getting started with frontend

WIP

## Getting started with backend

IGNORE most of the folders in the `backend/`. They're for laravel's frontend website (http://localhost/). Unless you want to build out a user interface for the backend too. Laravel was designed to be either a standalone backend or a full stack web app.

Most of the backend work will be in the `backend/route` and `backend/database` (maybe) folders.

**Files we'll be using in the `backend/route` folder:**

In a nutshell, 
- Routes are like website links. 
- Any `.php` files created under this folder, will create a new subpage link similar to `example.com/subpage`. E.g: `github.com/profile` or `google.com/images`. 
- Any html protocols created in those files will build on the file's route. 

`api.php` - used to create API routes. Routes created under this file will be called with an api route `/api/{our_awesome_api_function}` like this `http://example.com/api/get_user`.

Custom `.php` files - most likely not going to happen, unless we need to create objects for our database resources like user, beacon, comment.

**Files we'll be using in the `backend/database` folder:**

WIP

Most likely using. Unclear.

### Creating API's 