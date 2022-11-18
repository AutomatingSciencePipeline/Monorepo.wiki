# Developer Guide

This guide contains a short tutorial on getting a local development environment up and running.

## Dependency Installation

### Follow the User Guide

Follow the steps in the [User Guide](https://github.com/AutomatingSciencePipeline/Monorepo/wiki/User-Guide)
to install Git, Docker, and obtain a local copy of the codebase if you don't already have one.

### Visual Studio Code

We strongly suggest using Visual Studio Code (VS Code) as your IDE.
Numerous configuration files and utilities, such as development containers,
are already included with the repo and make setup very simple.

It can be downloaded [here](https://code.visualstudio.com/download).

### Remote Development Extensions

The Remote Development extension pack for VS Code allows you to connect your IDE to connect to remote servers, or containers, and develop from them as if they were your local computer.

It can be installed with [this quick install link](vscode:extension/ms-vscode-remote.vscode-remote-extensionpack) or downloaded via its [marketplace page](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.vscode-remote-extensionpack).

## Development Containers

> Note - as of Fall 2022, this system is not fully working yet. Until then, use the directions in the 'Running without Devcontainers' section.

Each service in the project has its own [development container](https://code.visualstudio.com/docs/remote/containers),
a Docker container that describes all dependencies and startup scripts needed to run the service. They also come pre-loaded with a bunch of relevant Visual Studio Code extensions for that service.

The system has numerous benefits:

- No need to worry about what's already installed on a developer machine (ex. Node.js or Python installed version conflicts)
- Expedited, and largely automated, dev environment setup
- System will be on the exact same OS in production as on any developer machine

In order to open a service as a container, simply open the folder of the service, and the Remote Contaiers extension should prompt you to re-open it in a container instead.

![Open In a Container Instead Prompt](https://i.imgur.com/I8lToyR.png)

This container should be treated as relatively disposable.
You should keep any information you want to persist inside the container tracked via Git.

Although you can install your own extensions, they will have to be re-installed when the container is rebuilt, unless you add them to the devcontainer definition.

## Running without Devcontainers

If you want to run without devcontainers, you will have to manually install some of the dependencies.

- Specific Node.js version v14.15.1
  - Other versions will lead to vague errors when trying to run the frontend!
  - Download from the [Node.js old releases page](https://nodejs.org/download/release/v14.15.1/)
  - Make sure you uninstall any other versions you have already installed before trying to install this version

### Container and Host Dependency Incompatibilities

Because the dev containers are simulated systems of their own, when package managers (ex. npm, pip) install packages, they will install the package versions appropriate for those platforms (ex. Windows versus Unix).
This means that trying to use the files from a functioning devcontainer may not work on the host machine.
As an example, in the frontend, if you were to run `npm install` from the Windows host machine, it would install the Windows implementations of those packages and produce plentiful vague error messages when trying to use them from the container.
On the flip side, if you were to run `npm install` from inside the container (indended), then trying to run the node project on the Windows host machine would similarly result in error messages.
If you want to stop using the container for some reason, you should delete all dependency folders and have the package managers reinstall them.

### Troubleshooting Container Opening

- VSCode says: "Docker returned an error. Make sure the Docker daemon is running and select an option how to proceed."
  - You probably have Docker off. Re-open Docker Desktop so it starts its background process again, then press Retry on the VSCode popup
- Further troubleshooting
  - <https://docs.docker.com/desktop/troubleshoot/overview/>

### Rebuilding Containers

The first time you open a development container,
it will take quite a while to open, as it's downloading various files to use to simulate the machine image it's running.
In the future, it will open much faster, since it doesn't have to do this.

If you make modifications to the development container setup (usually just the `.devcontainer` file), VS Code will ask you to rebuild the container to update it to account for these changes. Updating the source code of the service alone does not require the container to be rebuilt.

This might delete some files if you aren't careful, so make a copy or commit/stash them first. Since the git repository is a level above each service's container, you can rebuild one container without affecting others, or deleting source file changes in another service's container.

## Repository Guide

In order to keep the entire codebase in sync as it is developed,
we have opted to organize every service into a singular monorepo.

The top level repository folder does not contain any projects on its own
outside of various configuration files, convenience scripts, and GitHub actions.

As described in the [Development Containers section](#development-containers),
you can edit a service via its development container,
which will automatically take care of any required dependencies for you.

Next, we'll break down the role of each portion of the system,
what technologies it uses, and why it exists.

> As of Fall 2022, this section is currently in the [Project Plan document](https://docs.google.com/document/d/1EcsoAmEUo8DS7LGOQmBP4Fj7Hs4RnHHUcwrb0x5Ec6g/edit#heading=h.7ni5k7zcz0fu), and will be expanded upon here later when the details are finalized.

TODO embed image of system diagram

### Frontend

TODO

### Backend

TODO

### Python Runner

TODO

### Java Runner

TODO

## Updating NPM Dependencies

TODO migrate to wiki page <https://docs.google.com/document/d/1dTPyqyJV0d6_K5R-NeKyX4dnM5PHDZGoYHW1yeD1CLU/edit>
