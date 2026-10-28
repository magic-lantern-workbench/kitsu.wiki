This page provides information on how to build and install Kitsu on an Ubuntu 24.04 64-bit LTS Linux platform.

Instructions for building and installing the Open Source may be found on the Kitsu [Open Source Setup](https://kitsu.cg-wire.com/installation/#open-source-setup) web site.

# Docker Instructions

## CGWire Docker Image

Instructions for using the CGWire Docker image can be found at [Kitsu Docker](https://dev.kitsu.cloud/start-here/docker.html).
This is the default Kitsu configuration.

# Stand-alone Installation

## Dependencies

Kitsu has the following dependencies
* Node.js (version 20.18 or higher)
* Zou (up and running on port 5000)
* Zou Events - optional (up and running on port 5001)

Instructions for building Kitsu may be found at [Development Environment](https://kitsu.cg-wire.com/installation/#development-environment).
Those instructions are for the default Kitsu configurations.

>[!Note]
> The rest of these instructions are for the Magic Lantern Workbench Kitsu configuration.

## Zou Installation

_Zou_, the Kitsu API and database, is required by the Kitsu application. Instructions for installing the _zou_ components may be found at Magic Lantern Workbench Zou [Linux Build Instructions](https://github.com/magic-lantern-workbench/zou/wiki/Linux-Build-Instructions)

These Linux Build Instructions discuss a way to build Zou using a Docker Compose file. You may prefer this method in case you want
a simple way to build and run all the components that have been customized for the Magic Lantern Workbench.

## Kitsu Installation

Once Zou is running, you can use the Magic Lantern Workbench Zou Docker image for Kitsu.

`````
$ git clone git@github.com:magic-lantern-workbench/kitsu.git
$ cd kitsu
$ npm install
$ KITSU_API_TARGET=http://localhost:5000 KITSU_EVENT_TARGET=http://localhost:5001 npm run dev
`````

This starts **Vite**. Your development server is now running successfully. You can access the project's user interface by opening http://127.0.0.1:8080/ in your web browser.

**Vite** is a modern, ultra-fast build tool used to develop and bundle web applications. It acts as the engine behind your project, serving your code to the browser during development and packaging it for deployment.

>[!Note]
> If port 8080 is in use, use a different port such as port 8190
>
> KITSU_API_TARGET=http://localhost:5010 KITSU_EVENT_TARGET=http://localhost:5001 npm run dev -- --port 8190 --strictPort

### Stopping Vite

Use the command 'q' to exit the Vite server.

### Credentials

The credentials for the Docker image are: admin@example.com / mysecretpassword.

But you may have set them to something else while bringing up the mlw-zou-docker configuration. If that is the case, then use that
user/password instead.

# Unit Tests

Use the following to run unit tests:

`````
KITSU_API_TARGET=http://localhost:5000 KITSU_EVENT_TARGET=http://localhost:5001 npm run test:unit
`````


