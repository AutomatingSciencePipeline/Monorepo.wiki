# GLADOS Server

Rose-Hulman is currently running a Debian server named GLADOS to host the frontend webserver and backend for the system.

Normal users should not need this connection information, as the system's frontend should eliminate any need to connect to the GLADOS server directly.

If you'd like to self host the services GLADOS hosts instead of using them, check out the [User Setup Guide](./User-Guide).

In order to connect via ssh, you must be on the Rose VPN, have an active Rose domain account, and get yourself registered via active directory.

## Generate an SSH Key

You can learn how to generate an SSH key for your machine, and learn more about SSH keys, at [ssh.com](https://www.ssh.com/academy/ssh/keygen).
Both `ed25519` and `rsa` will work for the purposes of connecting.

## Contact Darryl

Once you have generated your SSH key, email it to `mouck at rose-hulman.edu` requesting access.

## Connect to the Server

In a terminal prompt:

```bash
ssh yourrhitnameanddigits@glados.csse.rose-hulman.edu
```

You will be prompted for your RHIT account password; enter it to continue.
If asked to save the host's fingerprint, you can respond with yes to not get the message again, or no if you so choose.

## Server Maintenance

This is done manually for the time being, to update the version running on the Glados server, ssh into the server and execute the following commands in the `usr/local/bin/github/Monorepo`. You'll need sudo access to run some of these commands.

Note that if you're setting it up for the first time, you'll need to set up a .env file.

Upon connecting, You'll be in your own user directory, so `cd ../..` to the top level directory.

Change to the folder the repository is in:

`cd usr/local/bin/github/Monorepo`

### Option 1: Run the Restart Script

Run `bash deployed-restart.sh`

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
