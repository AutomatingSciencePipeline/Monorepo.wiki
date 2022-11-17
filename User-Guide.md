# User Guide

## Dependency Installation

There are very few dependencies to install since Docker will take care of most of them for you.

### Git

Git is code version management tool.

If you don't already have it installed, you can download it on the [git website](https://git-scm.com/downloads).

### Docker

Docker is a utility that manages small virtual machine "containers."

To install it, follow the instructions on [Docker's documentation](https://docs.docker.com/get-docker/).

You might encounter a permissions error on Windows
mentioning not being part of the docker-users group.
Directions to fix that can be found [here](https://icij.gitbook.io/datashare/faq-errors/you-are-not-allowed-to-use-docker-you-must-be-in-the-docker-users-group-.-what-should-i-do).

### Retrieve the Code

In a location of your choice in a drive with at least TODO GB of free space,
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

### Get the .env files

- TODO section about getting the .env files from us.
- Frontend folder has firebase public keys
- Backend has the firebase admin sdk key for the python code to work with, we can't distribute this publicly

## Run the System Locally
# Running Without Docker Contatiners
1. open a terminal in Monorepo root 
1. run `docker-compose up --build`
1. open a second terminal in `Monorepo/apps/frontend`
1. run `npm install`
1. once the packages are finished installing run `npm run dev`
1. go to http://localhost:3000 and log in

Now you are ready to run an experiment.

- TODO
- Probably `docker compose up` but might need to do different stuff for devcontainer stuff?
- To start the backend: in the repo root, run `docker-compose up -d`
- To start the frontend: in the `/apps/frontend` folder, run `npm run dev`. May need to `npm install` first because container not up yet

## Shut Down your Local Copy

- TODO
- User interface or `docker-compose down` from repo root to shutdown the containers

### Correctly Close Docker

Docker is very convenient for modular systems and development,
but unfortunately, it can be quite a memory hog.
In Windows task manager, it will show up as `Vmmem`,
since it's using the WSL2 backend.

Once you're done using it, make sure to 'Quit Docker Desktop' when you're done
to get your memory back.

![QuitDocker](https://i.imgur.com/ko3vFY2.png)

# Running an Experiment
### Currently the system only accepts single file python projects that have a single return value

Before running submitting an experiment to the system modify your code so that it accepts the location of a .ini config file to get access to experiment parameters, also have your file print out the return value to the command line.

A guide for using .ini config files can be found here: https://docs.google.com/document/d/1kTmFn61QkkfWvBuImnBgnrRV0LtZva7u6gRnt_BK9zY/edit

Set up your code such that it will accept a .ini config file in the form of
```
[DEFAULT]
g = 5
p = 50
gl = 1
mr = 0.2
s = 1
```
When First logged in this should be what you see.
![landing page](https://user-images.githubusercontent.com/23245825/201237091-42cd26fa-8649-4ecb-9386-bbabc3a85a01.PNG)

To start an experiment click the blue new 
experiment on the top left corner on the page.
This should bring up the parameter editing page

![parampage](https://user-images.githubusercontent.com/23245825/201238003-45dbc04f-2daf-4f20-8534-c6bbab01cbc4.PNG)
### The system currently supports 4 types of parameters, Integers, Floats, Booleans, and String
#### String values are treated as constants and are not iterated on
To add a parameter to the experiment click on the box that contains the type of parameter, this will add a form item that you can enter more information into like so.

![EmptyParams](https://user-images.githubusercontent.com/23245825/201237724-faf26335-dfb2-43c8-aab9-1b3d894be9bc.PNG)
You can then enter in the required information.
Once you have your desired parameters, click the next button to pull up the confirmation page. Clicking next again will bring up a page that contains a dropzone, when you are ready to run your experiment drag your experiment file into the dropzone and click dispatch.

Afterwards a new item will appear on the home page. once the experiment is concluded a button to download the results of the experiment will appear along with the amount of successes and failures

# Known bugs
* for integers and floats if there is not a value for step the experiment runner will enter into an infinite loop
* the home page can occasionally be finnicky with updating when new experiments are ran, a refresh of the page should fix that.
