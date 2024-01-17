# Developer Guide

This guide contains a short tutorial on getting a local development environment up and running.

## Dependency Installation

### Follow the User Guide

Follow the steps in the [User Guide](https://github.com/AutomatingSciencePipeline/Monorepo/wiki/User-Guide)
to install Git, Docker, and obtain a local copy of the codebase if you don't already have one.

You can stop once you get to the "Run the System Locally" heading
since that tells you how to run the Production copy,
but you want to run a development copy instead.

### Visual Studio Code

We strongly suggest using Visual Studio Code (VSCode) as your IDE.
Numerous configuration files and utilities, such as suggested extensions,
are already included with the repo.

It can be downloaded [here](https://code.visualstudio.com/download).

### Remote Development Extensions

The Remote Development extension pack for VS Code allows you to connect your IDE to connect to remote servers, or containers,
and develop from them as if they were your local computer.

It can be installed with [this quick install link](vscode:extension/ms-vscode-remote.vscode-remote-extensionpack)
or downloaded via its [marketplace page](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.vscode-remote-extensionpack).

## Info on Development Containers

> Note - as of Spring Quarter 2022, the devcontainers system is not fully working yet, so go with the Without Devcontainers approach.

<details>
<summary>Info on Devcontainers vs Without</summary>

Each service in the project has its own [development container](https://code.visualstudio.com/docs/remote/containers),
a Docker container that describes all dependencies and startup scripts needed to run the service.
They also come pre-loaded with a bunch of relevant Visual Studio Code extensions for that service.

The system has numerous benefits:

- No need to worry about what's already installed on a developer machine (ex. Node.js or Python installed version conflicts)
- Expedited, and largely automated, dev environment setup
- System will be on the exact same OS in production as on any developer machine

And a few downsides:

- Overhead of running a docker container for each service
- One VSCode window must be opened per service, because each one lacks the installed dependencies of the other services
- More cumbersome to attach debuggers to
- The project files are no longer directly on your local machine

Depending on your choice, follow the directions in one of the below sections:

- [Running without Devcontainers](#running-with-devcontainers)
- [Running with Devcontainers](#running-with-devcontainers)

</details>

## Running without Devcontainers

If you want to run without devcontainers,
you will have to install the dependencies on your local machine.
The `dev-install.sh` bash script in the repo root will help with this,
and will also attempt to update python and node packages for you.

1. Have git bash installed
2. Open a new bash window in the root of the repo. You may have to do this multiple times, so consider copying the folder path to your clipboard, or using some other approach of your choice to make it easy to get back to this folder.
3. Run `bash dev-install.sh` and follow any GUIs or prompts that it makes in the setup process.
    - This could involve **re-opening the shell (to refresh env vars) and running the script again,**
      uninstalling programs you already have installed, or restarting your computer.
    - If you run into permission issues when installing pyenv, run `powershell Set-ExecutionPolicy -ExecutionPolicy RemoteSigned`
4. Open up Docker Desktop, then click the gear icon in the top right to access the settings.
   - Ensure "Use the WSL 2 based engine" option is checked.
   - If it isn't, check it, then follow [these directions](https://www.digitalcitizen.life/how-add-or-remove-unwanted-windows-features-programs-or-apps/) to navigate enable the "Windows Subsystem for Linux" Windows Feature if it is not already enabled. Restart your computer, then open Docker Desktop again and follow any prompts it gives you to finish WSL setup.
5. Open VSCode and open the repo root folder as a workspace folder
6. Accept the extension suggestions that the workspace is offering
   - If VSCode does not prompt you to install any extensions,
     you can go to the Extensions VSCode tab,
     click the filter button, then select the "Recommended" option
     (or you can search `@recommended` in the search).
     You should now see a "Workspace Reccommendations" section
     and a "Other Reccommendations" section.
     Install everything in the "Workspace Reccommendations" section,
     you can ignore the "Other" section.

     ![Workspace Recommended](https://i.imgur.com/V9MqNSe.png)
7. Decline opening the workspace in a container (since you have chosen the directions path to not use them)

   ![Don't Open in Container](https://i.imgur.com/6MooVaJ.png)
8. Configure the python interpreter via Ctrl+Shift+P `Python: Select Interpreter` and pick `Use Python from 'python.defaultInterpreterPath' setting`
   - Remember, you must have ran the dev-install script (which creates the venv this points to) for this Python install to exist
   - If this doesn't show up, you don't have the Pylint extension installed. Go back to step 5 and make sure you have the other extensions installed.
9. Make sure the frontend linter is working
   - If the linter isn't working, your editor will not report the errors that the CI will be complain about later down the line.
   - In order to test this, we'll introduce a syntax error and make sure that it reports it as a problem. You can undo this change after you're done.
   - Open `/apps/frontend/pages/_app.tsx`
   - Add the line `var unused = 'hi';` as shown in the screenshot below and confirm that the same 3 errors are reported when you hover over the symbol `unused`.

     ![Intentional Error](https://i.imgur.com/6at100I.png)
   - If you don't see all 3 errors, make sure you have all of the reccommended extensions installed like described in a past step, make sure that you have ran the dev install script, and check the vscode "Output" window (near the terminal) and select "ESLint" from the dropdown and look for errors.

### Build and Run the Services

Once you have selected one of the below methods for launching the services, follow the [Running an Experiment](./Running-An-Experiment) guide to start interacting with the system.

#### With Docker

You can quickly build and launch all service containers via VSCode Tasks.

Ctrl+Shift+P -> `Tasks: Run Task` -> `DEVELOPMENT Docker Compose Up (Attached)`

If you don't want to use VSCode tasks to start the commands, look at the `.vscode/tasks.json` file to see what commands are run behind the scenes.

This supports enable hot reloading for the backend and frontend.
Once the docker containers are built (this will take a while for the first run) you should start seeing log messages from the containers.

The Docker Desktop application will tell you what port the frontend is accessible from, but it should match the port specified in your env file.

![Docker Desktop screenshot](https://i.imgur.com/W8zJPks.png)

Click on the link shown in the screenshot and it should open a page to the frontend in your browser.
Once you try to connet, the frontend will start to build for hot reloading.

The frontend's hot reloading is really slow at first but gets better after its first builds are done. It will take **multiple seconds, possibly in excess of 30**, to turn on for the first time.
While it is building, your browser will be sitting on a blank page still trying to connect. This is normal.

After it finishes loading, you should be taken to the homepage.

#### Manually

Alternatively, instead of using Docker to host each service, you could also run them on your local machine with the directions below.

> Warning: There might be some dependencies of experiments or the system that don't work on windows. We usually run it in (linux) containers so do this at your own risk of time loss and troubleshooting nightmares.

##### Launch the Backend portion

###### Run Backend via VSCode Run and Debug

1. Open VSCode
2. Open the repo root folder as a workspace folder
3. Open the 'Run and Debug' pane and launch the 'Debug Backend' task

###### Run Backend via Command Line

1. Open a bash terminal to the `/apps/backend` directory
2. Activate the python virtual environment created by the setup script.
   - In bash: `source ./.venv/scripts/activate`
3. Execute the CMD line of `backend.Dockerfile` (but not the text CMD itself)
   - There may be one for production and one for development; pick between them depending on what you're doing
   - You'll need a copy of the env file located in the backend folder. This should have already been set up for you by the dev install script. You can run the install script again to replace the copy in the backend folder with your copy in the repo root.
   - You may need to manually fill in arguments ex. `$BACKEND_PORT` with their values from the env file

##### Launch the Frontend portion

###### Run Frontend via VSCode Run and Debug

1. Open VSCode
2. Open the repo root folder as a workspace folder
3. Open the 'Run and Debug' pane and launch the 'Debug Frontend' task

###### Run Frontend via Command Line

1. Open a terminal to the `/apps/frontend` directory
2. Run `npm run dev` for the development server.
   - The production server is complicated; it takes place in multiples stages in `frontend.Dockerfile`

## Running with Devcontainers

> Note - as of Winter Quarter 2022, the devcontainers system is not fully working yet, so go with the Without Devcontainers approach.

<details>
<summary>Info on Devcontainers</summary>

In order to open a service's dev container, simply open the folder of the service, and the Remote Contaiers extension should prompt you to re-open it in a container instead.

![Open In a Container Instead Prompt](https://i.imgur.com/I8lToyR.png)

This container should be treated as relatively disposable.
You should keep any information you want to persist inside the container tracked via Git.

Opening the container should also launch a development container version of all project services.

Although you can install your own extensions, they will have to be re-installed when the container is rebuilt, unless you add them to the devcontainer definition.

### Container and Host Dependency Incompatibilities

> TD;DR: If you switch between host and devcontainers, you must wipe your node and python modules.

Because the dev containers are simulated systems of their own, when package managers (ex. npm, pip) install packages, they will install the package versions appropriate for those platforms (ex. Windows versus Unix).
This means that trying to use the files from a functioning devcontainer may not work on the host machine.
As an example, in the frontend, if you were to run `npm install` from the Windows host machine, it would install the Windows implementations of those packages and produce plentiful vague error messages when trying to use them from the container.
On the flip side, if you were to run `npm install` from inside the container (indended), then trying to run the node project on the Windows host machine would similarly result in error messages.
If you want to stop using the container for some reason, you should delete all dependency folders and have the package managers reinstall them.

### Troubleshooting Container Opening

- VSCode says: "Docker returned an error. Make sure the Docker daemon is running and select an option how to proceed."
  - You probably have Docker off. Re-open Docker Desktop so it starts its background process again, then press Retry on the VSCode popup
- `Error response from daemon: driver failed programming external connectivity on endpoint glados-mongodb (af0293d74d69643342266883ec30ba50e10df928e3a7d94c3283cbaad888eff9): Bind for 0.0.0.0:27017 failed: port is already allocated`
  - You probably have another MongoDB instance running on your machine, and it could also be configured to auto-start. Kill it and try again.
- Further troubleshooting
  - <https://docs.docker.com/desktop/troubleshoot/overview/>

### Rebuilding Containers

The first time you open a development container,
it will take quite a while to open, as it's downloading various files to use to simulate the machine image it's running.
In the future, it will open much faster, since it doesn't have to do this.

If you make modifications to the development container setup (usually just the `.devcontainer` file), VS Code will ask you to rebuild the container to update it to account for these changes. Updating the source code of the service alone does not require the container to be rebuilt.

This might delete some files if you aren't careful, so make a copy or commit/stash them first. Since the git repository is a level above each service's container, you can rebuild one container without affecting others, or deleting source file changes in another service's container.

</details>

## Troubleshooting
While starting up the containers, you might run into this type of error : 
`docker: Error response from daemon: Ports are not available: exposing port TCP 0.0.053 -> 0.0.0.0 listen tcp 0.0.0.53: bind: address already in use.`

If so, try `netstat -ano | find "3000"` to find PIDs that is using port 3000.

If you find the PID, execute `taskkill /F /PID 2844` (Change 2844 to your pid from the previous result)

And then try starting the containers again.