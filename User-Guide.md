# User Guide

This section covers how to, as a user of the Automating Science Project system, run a simulation of the system on your local machine.

## Dependency Installation

There are relatively few dependencies to install since Docker will take care of most of them for you.

### Git

Git is code version management tool.

If you don't already have it installed, you can download it on the [git website](https://git-scm.com/downloads).

### Docker

Docker is a utility that manages small virtual machine "containers."

To install it, follow the instructions on [Docker's documentation](https://docs.docker.com/get-docker/).

You might encounter a permissions error on Windows
mentioning not being part of the docker-users group.
Directions to fix that can be found [here](https://icij.gitbook.io/datashare/faq-errors/you-are-not-allowed-to-use-docker-you-must-be-in-the-docker-users-group-.-what-should-i-do).

### Fall 2022 Special Notes

Because the frontend is not yet in its own container, you will also have to install a specific version of Node.js. This will not be required in the final form of the system.

Directions for doing so can be found on the [Dev Guide](Dev-Guide#running-without-devcontainers).

### Retrieve the Code

In a location of your choice in a drive with at least 1 GB of free space,
use Git to clone the repo.

Your command will probably look like this:

```bash
git clone https://github.com/AutomatingSciencePipeline/Monorepo.git
```

Or this if you have [ssh keys](https://docs.github.com/en/authentication/connecting-to-github-with-ssh) set up:

```bash
git clone git@github.com:AutomatingSciencePipeline/Monorepo.git
```

If that isn't working for some reason,
you can download a zip from [here](https://github.com/AutomatingSciencePipeline/Monorepo/archive/refs/heads/main.zip) instead.
Note that, if you download a zip, Windows or antivirus programs may block you from running the code,
in which case you will have to navigate various security dialogs to unblock it.

### Get the .env files

The system keeps track of private keys (strings that act as passwords to various services) in a `.env` file.
For security reasons, these cannot be publicly distributed with the rest of the code.

You can get a copy of our `.env` file from our private Discord in the [#env-files channel](https://discord.com/channels/1017208818989539368/1042935101601873970). Note that you must already be a member of the Discord to open this link; contact us if you need access.

The file should be named exactly `.env` (no file name, file extension of `env`) and placed in the root folder of the repository.

#### Alternative: Set up your own .env file

TODO This section will provide an overview of the steps needed to set up a totally separate version of the project that does not need our `.env` file, in case the user doesn't want to be linked to our own hosted resources.

Notes about what services will need to be set up:

- Firebase
  - Frontend code has the Firebase public key in it (which does not need to be securely stored)
  - Admin SDK key for the python backend code (secure)

## Run the System Locally

1. Open a terminal in Monorepo root folder (`Monorepo/`)
1. Run `docker-compose up --build`
   - This will start up the Docker Compose for the project, which will turn on the backend.
   - Optionally use the flag `-d` to detach it from the terminal window, which means Docker will keep running even when the terminal is closed.
   - If you see an error message like `open //./pipe/docker_engine: The system cannot find the file specified` you probably don't have Docker started.
   - The `--build` flag indicates it should build the container from scratch. You can exclude this flag from future runs, but you should build again after pulling new code from the repo.
   - If this succeeds, the last message in the console should be similar to: `glados-backend  | Press CTRL+C to quit`
1. Open a second terminal in `Monorepo/apps/frontend/`
1. Run `npm install`
1. Once the packages are finished installing, run `npm run dev`
   - This will run the frontend web server.
   - If this succeeds, the last message in the console should be similar to: `ready - started server on 0.0.0.0:3000, url: http://localhost:3000`
1. Go to <http://localhost:3000> (or another address, if the command output reports a different url) in your browser
   - Pages will be compiled as you visit them, so load times can be a bit long.
1. Sign up for an account, or log in.

> Fall 2022 Special Note: In the final version of the system, the Node frontend install and startup will also be handled by Docker.

> Fall 2022 Special Note: The 'Sign up with Google/Twitter/Github' buttons are not yet implemented.

Now you are ready to run an experiment.

See the [Running an Experiment guide](./Running-An-Experiment).

## Shut Down your Local Copy

To stop the frontend, you can use `Ctrl+C` in console to kill the Node server.

To stop the backend, you must shut down the docker container. There are a few ways to do this:

- In the repo root, run the command `docker-compose down`
- If you did not use the `-d` flag when starting the docker compose, using `Ctrl+C` will shut down the compose and containers.
- Use Docker's user interface 'Stop' button

### Correctly Close Docker

Docker is very convenient for modular systems and development,
but unfortunately, it can be quite a memory hog.
In Windows task manager, it will show up as `Vmmem`,
since it's using the WSL2 backend.

Once you're done using it, make sure to 'Quit Docker Desktop' from the tray icon (Windows) when you're done
to get your memory back.

![QuitDocker](https://i.imgur.com/ko3vFY2.png)
