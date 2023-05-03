# GLADOS Server

Rose-Hulman is currently running a Debian server named GLADOS to host the frontend webserver and backend for the system.

Typical users should not need this connection information
as the system's frontend eliminates their need to connect to the GLADOS server through a means other than a web browser.

If you'd like to self host the services GLADOS hosts instead of using them, check out the [User Setup Guide](./User-Guide).

## Connecting to GLADOS

In order to connect via ssh,
you must be on the Rose VPN (or Rose network),
have an active Rose domain account,
and get yourself registered via active directory.

### Generate an SSH Key

You can learn how to generate an SSH key for your machine, and learn more about SSH keys,
at [ssh.com](https://www.ssh.com/academy/ssh/keygen).
Both `ed25519` and `rsa` will work for the purposes of connecting.

### Contact Darryl

Once you have generated your SSH key, email it to `mouck at rose-hulman.edu` requesting access.

Darryl will add your key to Active Directory once he confirms that you're supposed to have access.

### Connect to the Server

In a terminal prompt:

```bash
ssh yourrhitnameanddigits@glados.csse.rose-hulman.edu
```

You will be prompted for your RHIT account password; enter it to continue.
If asked to save the host's fingerprint, you can respond with yes to not get the message again, or no if you so choose.

## Server Maintenance and Deployment

The server does not automatically update itself when new commits are pushed to the repository.
To update the version running on the Glados server,
you'll have to ssh into the server and execute some commands,
some of which require sudo access.

Note that if you're setting up a deployed copy of the system for the first time, you'll need to set up a .env file.
The directions for that are in the [User Setup Guide](./User-Guide).

Upon connecting via ssh using the directions in the [Connect to the Server](#connect-to-the-server) section,
you'll be in your own user directory.

Change directly to the folder the repository is in by making sure the cd command starts with a forward slash:

```bash
cd /usr/local/bin/github/Monorepo
```

### Update the .env File

If the fields in the `.env` file have been updated since the last time you deployed,
you will need to update the `.env` file on the server manually, since it is intentionally not tracked by git,
and will not be updated when you pull the latest files from the repository.

You can update the file by using a terminal text editor like nano or vim
and copying the contents of the `.env` file on your machine into the `.env` file on the server.

### Option 1: Run the Restart Script

This script will handle the update process for you.

```bash
sudo bash deployed-restart.sh
```

You should see a status report confirming the three containers glados-frontend, glados-backend, and glados-mongodb are running.
Connect to <http://glados.csse.rose-hulman.edu> on your machine (connected to the Rose-Hulman network) to ensure that the frontend server is reachable.

You should check the logs of each container via `docker logs <container name>` to see if they report any errors after restarting.

### Option 2: Run the Commands Manually

Alternatively, you can use the commands below.

Stop all running containers:

```bash
docker ps -aq | xargs docker stop | xargs docker rm
```

(learn how that command works [here](https://www.cloudbees.com/blog/docker-how-to-stop-and-remove-all-containers-at-once))

Pull the latest files from the git repo:

```bash
git pull
```

Build the containers again (with the files you git pulled earlier):

```bash
sudo docker compose up --build -d
```

Check if they're running successfully:

```bash
docker ps -a
```

You should see a status report confirming the three containers glados-frontend, glados-backend, and glados-mongodb are running.
Connect to <http://glados.csse.rose-hulman.edu> on your machine (connected to the Rose-Hulman network) to ensure that the frontend server is reachable.

## Viewing Logs

### Container Logs

To view the logs of the containers, such as what has been printed to system out and system error,
run `docker logs <container name>`.

You can use `docker ps -a` to see the names of the containers.

### Backend Log Files

The backend produces log text log files in the directory specified in the `gladosLogging.py` file.
Note that these log files exist within the container,
so the `docker-compose.yml` volume mounts the log directory to the host so log files can be viewed over ssh.
The server is configured to rotate these logs to prevent them from growing too large.
The rotation settings can be found in that same source file.

### Deploying a Previous Version

If something goes particularly wrong,
you can deploy a previous version of the system
by checking out a previous commit and following the deploy process again.

To do this, run `git log` to see the commit history,
or use a tool like `gitk` to see the commit history graphically.

To checkout a previous commit, run `git checkout <commit hash>`.

Alternatively, if there is already a tag on that version you wish to switch to,
checkout a previous tag, run `git checkout <tag name>`.
