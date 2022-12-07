# GLADOS Server

Rose-Hulman is currently running a debian server named GLADOS to host the frontend webserver and backend for the system.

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
