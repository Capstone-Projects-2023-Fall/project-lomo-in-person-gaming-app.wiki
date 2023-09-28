Welcome to the project-lomo-in-person-gaming-app wiki!

**This is both a cheatsheet and a knowledge speedrun** on the absolute bare minimum things that you need to know to get started.

**Bolded means required know at "hello world" level.**

Unbolded means you can get away with knowing _very_ little to none and be completely fine. It just helps with wrapping the mind around the technology or to understand it a little bit more.

## Docker

Need to understand these:
  - what a docker container is
  - **what the sail command is**
    - remapping of docker commands to make it easier and faster to run docker commands in laravel
  - how docker-compose works
    - the equivalent of a makefile in C
    - you can use `docker run` to start a container with literally *multiple* lines of options OR put all of those options in a docker-compose.yml file and run `docker compose up` instead

Need to know how to do these:
  - **start/stop a docker container**
    - `-d` option means in detached mode so you can keep using your terminal
    - command line:
      - `sail up`, `sail down`
      - `docker compuse up`, `docker compose down`
    - from docker desktop under the "containers" tab
  - use the laravel related command line tools with sail


## React / getting started with frontend

Need to understand these:
- what react is
- when to create components and when NOT to create components

Need to know how to do these:
- **create a component**
- **import a component**
- unit testing in React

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
- how HTML protocols work

Need to know how to do these:
- **send/get data to/from the frontend**
- **send/get data to/from the database**
- unit testing in laravel?????????