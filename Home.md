Hi, Team!

**For frontend development, checkout the Getting started with React guide.**
- Uses ReactJS
- TailwindCSS for styling
- Uses a http-request library to make HTTP API calls
  - needs to pick one
- Google Maps API to generate the map

**For backend development, checkout the Getting started with Laravel guide.**
- Uses Laravel for API backend
- Uses MongoDB for database
- Uses docker containers to run Laravel and MongoDB database
- Uses Middleware to create private API routes
  - needs to choose between Laravel Sanctum (basic authetication for SPA's) or Laravel Passport (uses OAuth2, industry grade authentication, built to have the API be used by the public)
- uses WebSockets to push real-time changes
  - needs to pick WebSocket library that can be supported by Laravel and React. checkout the [Laravel WebSocket doc](https://laravel.com/docs/10.x/broadcasting) for options

**For Docker commands and Laravel commands, check out the Docker Laravel Commands guide.**

**For MongoDB data type conversion to PHP, check out the MongoDB database guide.**

## Setup local machine

For frontend development, **make sure you're in the `frontend/` folder**.

For backend development, **make sure you're in the `backend/` folder**.

For documentation, **make sure you're in the `documentation/` folder**.

### 1. Install required programs
1. Docker Desktop 4+
2. npm 8+
3. git 2+
4. yarn 1.22+
5. (Required for Windows machines only) WSL 2
   1. [Install WSL 2](https://www.youtube.com/watch?v=28Ei63qtquQ)
   2. [Setup Docker Desktop with WSL 2](https://docs.docker.com/desktop/wsl/)
   3. If using Visual Studio Code, [setup WSL 2 with vscode](https://code.visualstudio.com/docs/remote/wsl) and install the WSL extension into the remote WSL's version of vscode.
### 2. Git clone the repo
### 3. Setup frontend
1. Go to the frontend folder: `cd frontend`
2. Install node dependencies: `npm install`
### 4. Setup backend
1. Go to the backend folder: `cd backend`
2. Start the Docker Desktop application (Docker Desktop must be running the background to run any 
3. Start up the terminal you want to work with, either in vscode or the terminal app.
   1. (For Windows only) Run `wsl` to start WSL in the terminal you want to work with
4. [Install composer dependencies]() (composer is a package manager for php)
   ```bash
   docker run --rm -u "$(id -u):$(id -g)" -v "$(pwd):/var/www/html" -w /var/www/html laravelsail/php82-composer:latest composer install --ignore-platform-reqs
   ```
5. Run `./vendor/bin/sail up -d` to build the image and start the container
   1. `-d` = run in detached mode so that it frees up your terminal for continual use
6. Enter the container's terminal either through your terminal or through the Docker Desktop
   1. **Through your terminal:** run `docker exec -it backend-laravel.test-1 bash`
      1. `-it` = interactive
      2. `backend-laravel.test-1` = the container name, you can find the container name using `docker ps -a`
   2. **Through Docker Desktop:** Open Docker Desktop Dashboard > click Containers tab on the left > click on the down arrow next to 'backend' > Click the 'laravel.test' container > Click 'exec' tab > Run `bash`
7. While in the container's terminal, make sure that your `pwd` is `/var/www/html`. This is laravel's working directory.
8. While in the container's terminal, run `npm install` to install node dependencies.
9. Go to localhost in your browser, and make sure you see the laravel welcome screen.
   1.  For Windows: http://localhost:80
   2.  For Mac: http://localhost
10. Done!
    1.  To return to your terminal and exit the container's terminal: run `exit`
    2.  To stop the container: from your terminal, run `./vendor/bin/sail down`

#### Troubleshooting for Windows
If you run `npm install` and get an error about """can't write to `/var/www/html` because of permissions""", then
   1. While in the container's terminal, run `chmod -R 775 storage/` to recursively change storage folder's permissions to allow read, write, and execute for your local environment.
   2. While in the container's terminal, run `chown -R root:root storage/` to recursively change the storage folder's ownership to `root` for your local environment.
   3. While in the container's terminal, run `php artisan storage:link`. Make sure you get the message `The [public/storage] link has been connected to [storage/app/public].`
   4. Try to run `npm install` again.

#### (Optional) Setup sail alias
In order to use the `sail` command, it has to be completely typed out: `./vendor/bin/sail <command>`

**If you want to use the docker commands, don't setup the alias.** Refer to the **Docker Laravel Commands** guide for executing laravel commands in docker.

If you want to use the sail command, then you can use `./vendor/bin/sail` or setup an alias to shortend it to `sail`.
- To setup the alias run:
   ```bash
   alias sail='[ -f sail ] && sh sail || sh vendor/bin/sail'
   ```

### 5. Setup docusaurus
1. Go to `documentation` folder
2. Install node dependencies: run `yarn install`

## Run app
1. Start the backend server
   1. Go to the `backend/` folder: `cd backend`
   2. Open the Docker Desktop application (Docker Desktop must be running the background to run any docker commands)
   3. Start the docker container:
      1. Using sail, run `./vendor/bin/sail up -d`
      2. Using docker commands, run `docker compose up -d`
2. Start frontend server
   1. Go to the `frontend/` folder: `cd frontend`
   2. Run `npm start` to start the development server
3. Go to http://localhost:3000 to see the frontend server
4. To see the backend UI:
   1.  For Windows: http://localhost:80
   2.  For Mac: http://localhost

## Stop running the app
1. Stop docker
   1. Using sail, run `./vendor/bin/sail down`
   2. Using docker, run `docker compose down`
2. Stop the react server: enter `Ctrl+C` into the terminal running the react server.

## Run docusaurus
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