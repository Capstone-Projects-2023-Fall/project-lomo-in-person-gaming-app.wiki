Checkout the guides on how to get started for frontend and backend on the right side.

Please refer to the class diagrams and the database diagrams for a high-level direction on how each of the files interact with each other on the frontend, backend, and database. Note: the diagrams are subject to change, and the changes would realistically be decided by the people working on those areas.

For frontend development, checkout the **Getting started with frontend** guide.
- Uses ReactJS
- TailwindCSS for styling
- Laravel Echo library for WebSocket connection
- ______ library for HTTP API calls
- Google Maps API to generate the map

For backend development, checkout the **Getting started with backend** guide.
- Uses Laravel for API's
- Uses MongoDB for database
- Laravel Echo library for WebSocket
- Laravel Sanctum for authentication and middleware
- Uses docker containers to run Laravel and MongoDB database

For Docker commands and Laravel commands, check out the **Docker Laravel Commands** guide.

For MongoDB data type conversion to PHP, check out the **MongoDB database** guide.

## Setup local machine

For frontend development, **make sure you're in the `frontend/` folder**.

For backend development, **make sure you're in the `backend/` folder**.

For documentation, **make sure you're in the `documentation/` folder**.

1. **Install required programs** 
   1. Docker Desktop 4+
   2. npm 8+
   3. git 2+
   4. yarn 1.22+
   5. (For Windows machines only) Linux subsystem such as WSL
2. **Git clone this repo**
3. **Setup frontend**
   1. Go to the frontend folder: `cd frontend`
   2. Install node dependencies: `npm install`
4. **Setup backend**
   1. Go to the backend folder: `cd backend`
   2. Install backend dependencies
      1. Start the Docker Desktop application (Docker Desktop must be running the background to run any docker commands)
      2. Install composer dependencies (composer is a package manager for php)
          ```bash
         # multiline
          docker run --rm \
            -u "$(id -u):$(id -g)" \
            -v "$(pwd):/var/www/html" \
            -w /var/www/html \
            laravelsail/php82-composer:latest \
            composer install --ignore-platform-reqs
         
         # single line for powershell (may/may not work on windows)
          docker run --rm -u "$(id -u):$(id -g)" -v "$(pwd):/var/www/html" -w /var/www/html laravelsail/php82-composer:latest composer install --ignore-platform-reqs
          ```
      3. (Optional) Setup an alias for the `sail` command
          ```bash
          # you can either run this command from the laravel documentation website
          alias sail='[ -f sail ] && sh sail || sh vendor/bin/sail'

          # or you can add this to your ~/.bashrc or ~/.zshrc config files
          alias sail='vendor/bin/sail'

          # or don't setup an alias and use this:
          vendor/bin/sail 

          # or don't use sail at all and use the docker commands
          # <container-name> should be backend-laravel.test-1
          docker exec -it <container-name> <command>
          docker exec -it <container-name> php artisan

          # or don't use sail or the docker commands and instead use the docker container's command line instead
          docker exec -it sh # first run this to get inside the docker container's command line
          php artisan <command> # then run commands as if you it's your local machine
          ```
5. Setup documentation
   1. Go to `documentation` folder
   2. Install node dependencies: `yarn install`

## Run app
   3. Start the backend server
      1. Open the Docker Desktop application (Docker Desktop must be running the background to run any docker commands)
      2. Start the docker container
          ```bash
          cd backend
          
          # you can use sail
          sail up -d

          # or use docker commands
          docker compose up -d

          # -d means to start the container in detached mode so that it's running in the background and doesn't show real time logs in your terminal
          ```
   4. Start frontend server
      ```bash
      cd frontend
      npm start
      ```
   5. Go to http://localhost:3000 to see the frontend server
   6. Go to http://localhost/ to see the UI for the backend server (a default Laravel welcome screen)
      - Note: all API's calls will use the backend server's URL

### Stop running the app
1. Stop docker
    ```bash
    sail down # using sail
    docker compose down # or using docker
    ```
2. Stop the react server: enter `Ctrl+C` into the terminal running the react server.

## Run docusaurus on local machine
The official way to run docusaurus is to go into the `documentation/` folder and run `set PROJECT_NAME=lomo && yarn start`. But for some reason, `PROJECT_NAME` is not being set correctly, so it just remains empty and `yarn start` will throw an error.

So here's a hacky way to view docusaurus on your machine without waiting for it to merge into the main branch:

**NOTE: BE CAREFUL. DO. NOT. 'GIT COMMIT' OR 'GIT ADD' ANY CHANGES TO THE `docusaurus.config.js` FILE!**

1. `cd documentation`
2. Open `docusaurus.config.js`
3. Comment out `const title = ''+process.env.PROJECT_NAME.replaceAll('-',' ').split(' ').map((word) => { return word[0].toUpperCase() + word.substring(1); }).join(' ');`
1. Underneath it, add `const title='lomo'`
2. Save the file
3. Run `yarn start`
4. Go to http://localhost:3000 to view the docusarus website
5. Run `git checkout -- docusaurus.config.js` to discard the changes.