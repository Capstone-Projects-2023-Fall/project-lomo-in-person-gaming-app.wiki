**For frontend development, checkout the Getting started with React guide.**
- Uses ReactJS
- TailwindCSS for styling
- Uses a http-request library to make HTTP API calls
  - needs to pick one
- Google Maps API to generate the map

**For backend development, checkout the Getting started with Laravel guide.**
- Uses Laravel for API backend
- Uses MongoDB for database
- Uses Laravel Sanctum as the middleware to authenticate API routes
- uses WebSockets to push real-time changes
  - needs to pick WebSocket library that can be supported by Laravel and React. checkout the [Laravel WebSocket doc](https://laravel.com/docs/10.x/broadcasting) for options

**For executing commands in the Docker container, check out the Execute commands in container guide.**

**For MongoDB data type conversion to PHP, check out the MongoDB datatype conversions guide.**

## Setup local machine

For frontend development, **make sure you're in the `frontend/` folder**.

For backend development, **make sure you're in the `backend/` folder**.

For documentation, **make sure you're in the `documentation/` folder**.

### System requirments
Any of these operating systems should work for development:
- Windows 10 and above
- Ubuntu 22.04.3 LTS (Jammy Jellyfish) and above
- MacOS 10.15.7 Catalina and above

### 1. Install required programs
1. Docker Desktop 4+
2. node 18.18+ and npm 8+
3. git 2+
4. yarn 1.22+
5. (Required for Windows machines only) WSL2 + Ubuntu 22.04.3 LTS
   1. [Install WSL2 with Ubuntu 22.04.2 LTS](https://www.youtube.com/watch?v=28Ei63qtquQ)
   2. [Setup Docker Desktop with WSL2](https://docs.docker.com/desktop/wsl/)
   3. If using Visual Studio Code, [setup WSL2 with vscode](https://code.visualstudio.com/docs/remote/wsl) and install the "WSL extension" into the WSL's version of vscode.
### 2. Git clone the repo

### 3. Setup frontend
1. Go to the frontend folder: `cd frontend`
2. Install node dependencies: `npm install`

### 4. Setup backend
1. Go to the backend folder: `cd backend`
2. Start the Docker Desktop application (Docker Desktop must be running the background to run any 
3. Start up the terminal you want to work with, either in vscode or the terminal app.
   1. (For Windows only) Run `wsl` to start WSL in the terminal you want to work with
4. Install composer dependencies (composer is a package manager for php)
   ```bash
   docker run --rm -u "$(id -u):$(id -g)" -v "$(pwd):/var/www/html" -w /var/www/html laravelsail/php82-composer:latest composer install --ignore-platform-reqs
   ```
5. Copy the `.env.example` file and name it `.env` **!important**
6. Run `./vendor/bin/sail up -d` to build the image and start the container
   1. `-d` = run in detached mode so that it frees up your terminal for continual use
7. Go to http://localhost in your browser to view the backend UI
8. Done!
    1.  To stop the container: from your terminal, run `./vendor/bin/sail down`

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
1. **Start the backend server**
   1. Go to the `backend/` folder: `cd backend`
   2. Open the Docker Desktop application (Docker Desktop must be running the background to run any docker commands)
   3. Start the docker container:
      1. Using sail, run `./vendor/bin/sail up -d`
      2. Using docker commands, run `docker compose up -d`
2. **Start frontend server**
   1. Go to the `frontend/` folder: `cd frontend`
   2. Run `npm start` to start the development server
3. Go to https://localhost:3000 to see the frontend server
4. To see the backend UI, go to https://localhost

## Stop running the app
1. Stop docker
   1. Using sail, run `./vendor/bin/sail down`
   2. Using docker, run `docker compose down`
2. Stop the react server: enter `Ctrl+C` into the terminal running the react server.

## Run docusaurus
Go into the `documentation/` folder and run:
```bash
export PROJECT_NAME=project-lomo-in-person-gaming-app && yarn start
```

## Troubleshooting for Windows
If you **CANNOT RUN THE DOCKER COMMAND TO INSTALL COMPOSER DEPENDENCIES**, you must git clone the project in the WSL's VM and use the files and folders instead of crossing over to the Windows files and folders. Unfortunately, this is the only solution right now unless someone figures out another one.

If you get a **PERMISSIONS type error for `/var/www/html/storage`**, you need to change the permissions and owner of the `storage/` folder. In the container's terminal (Docker Desktop Dashboard > "Containers" tab > laravel.test > "exec" tab), run these commands in order:

```bash
# enter the bash command line
bash

# recursively change permissions on storage to allow read,write,execute for owner and group
chmod -R 775 storage/

# recursively change owner and group to root
chown -R root:root storage/

# setup the storage link between storage/ and public/storage folders
php artisan storage:link

# clear the cache and config
php artisan cache:clear
php artisan config:clear
```