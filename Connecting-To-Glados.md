# GLADOS Server

Rose-Hulman is currently running a Debian server named GLADOS to host the frontend webserver and backend for the system.

Normal users should not need this connection information, as the system's frontend should eliminate any need to connect to the GLADOS server directly.

If you'd like to self host the services GLADOS hosts instead of using them, check out the [User Setup Guide](./User-Guide).

## Connecting to GLADOS

In order to connect via ssh, you must be on the Rose VPN, have an active Rose domain account, and get yourself registered via active directory.

### Generate an SSH Key

You can learn how to generate an SSH key for your machine, and learn more about SSH keys, at [ssh.com](https://www.ssh.com/academy/ssh/keygen).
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

## Server Maintenance

This is done manually for the time being, to update the version running on the Glados server, ssh into the server and execute the following commands in the `usr/local/bin/github/Monorepo`. You'll need sudo access to run some of these commands.

Note that if you're setting up a deployed copy of the system for the first time, you'll need to set up a .env file.
The directions for that are in the [User Setup Guide](./User-Guide).

Upon connecting via ssh using the directions in the [Connect to the Server](#connect-to-the-server) section, you'll be in your own user directory.

Change directly to the folder the repository is in by making sure the cd command starts with a forward slash:

`cd /usr/local/bin/github/Monorepo`

### Option 1: Run the Restart Script

Run `sudo bash deployed-restart.sh`

### Option 2: Run the Commands Manually

Stop all running containers:

`docker ps -aq | xargs docker stop | xargs docker rm`

(learn how that command works [here](https://www.cloudbees.com/blog/docker-how-to-stop-and-remove-all-containers-at-once))

Pull the latest files from the git repo:

`git pull`

Build the containers again (with the files you git pulled earlier):

`sudo docker compose up --build -d`

Check if they're running successfully:

`docker ps -a`

You should see a status report confirming the three containers glados-frontend, glados-backend, and glados-mongodb are running. Connect to glados.csse.rose-hulman.edu on your machine connected to the Rose-Hulman network to ensure that the server is reachable.

### Viewing Logs

To view the logs of the containers, run `docker logs <container name>`.

You can use `docker ps -a` to see the names of the containers.

### Deploying a Previous Version

If something goes particularly wrong, you can deploy a previous version of the system by checking out a previous commit and following the deploy process again.

To do this, run `git log` to see the commit history, or use a tool like `gitk` to see the commit history graphically.

To checkout a previous commit, run `git checkout <commit hash>`.

Alternatively, if there is already a tag on that version you wish to switch to, checkout a previous tag, run `git checkout <tag name>`.
