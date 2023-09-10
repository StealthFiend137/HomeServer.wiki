## Prerequisites
- You can log in using a username and password initially.
- The following scripts are all powershell
- Run following from the windows user's folder

# Windows environment set up.
**This section only needs to be done once per windows user.  To setup a second and subsequent Pi's skip down to [Configure the remote Pi](#configure-the-remote-pi).**

## Enable the SSH Agent Windows service
**Skip this step when following this guide and update this page if this is or isn't actually required.**
```powershell
set-service ssh-agent -StartupType Automatic
start-service ssh-agent
```

## Generate a public and privare pair of SSH keys on
```powershell
ssh-keygen
```
accept the defaults and you'll have two new files:
`.ssh/id_rsa`
`.ssh/id_rsa.pub`

# Configure the remote Pi
**Do this for each Pi you want to connect to**

## Install the new public certificate on the target Pi.
Microsoft's implementation of SSH doesn't currently include the `ssh-copy-id` command, but we can work around this using the following command instead:
```powershell
type id_rsa.pub | ssh [username]@[ipaddress] "mkdir .ssh; cat >> .ssh/authorized_keys"
```

## Breaking that command down.
- `type id_rsa.pub |` Reads the content of the `id_rsa.pub` file and pipes it to the following command.
- `ssh [username]@[ipaddress]` Connects to the machine you want to install the key into, using your username and password.
- `mkdir .ssh` Ensures the .ssh folder exists.  (the .ssh folder in your home directly isn't created by default apparently.  This command will error if the folder does exist, but the rest of this command will still excute fine).
- `;` Is the command deliminter, indicates that that there is another command that should execute separately from the previous one.
- `cat >> .ssh/authorized_keys` Takes the output that was piped in from the first command and appends (or creates) it to the .ssh/authorised_keys file.
