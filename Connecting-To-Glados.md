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

This is done manually for the time being, to update the version running on the Glados server, ssh into the server and execute the following commands in the home/chanb/GitHub/Monorepo (need sudo access):


`docker container stop glados-frontend glados-backend`

`git pull`

`sudo docker compose up --build -d`

`docker ps`


You should see a status report confirming the two containers glados-frontend and glados-backend are running. Connect to glados.csse.rose-hulman.edu on your machine connected to the Rose-Hulman network to ensure that the server is reachable.


