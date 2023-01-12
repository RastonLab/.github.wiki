# How to harden a Linode instance

It is impossible keep an instance 100% secure. However, preventative measures are still necessary to stay relatively safe.

[Hardening Access to Your Server | Linux Security Tutorial](https://youtu.be/eeaFoZlSq6I) and a Linode article called [Setting Up and Securing a Compute Instance](https://www.linode.com/docs/guides/set-up-and-secure/)

## Step 1 - Updating the system

One important step is to update the system with recent vulnerability patches:

```
sudo apt update
sudo apt dist-upgrade
```

After upgrading, a reboot may be necessary to install all updates:

```
sudo reboot
```

---

## Step 2 - Setting local timezone

Timezones by default are UTC. When checking logs, timestamps should reflect your timezone:

```
sudo dpkg-reconfigure tzdata
```

Select `US`, then `Eastern` from the menu that appears.

---

## Step 3 - Automatic updates

While manually updating Linux distributions only takes a few commands, it is not always practical to log in on a regular schedule to perform them. Install the unattended-upgrades package:

```
sudo apt install unattended-upgrades
```

```
sudo dpkg-reconfigure --priority=low unattended-upgrades
```

Select `<Yes>` when prompted

---

## Step 4 - Harden SSH Access

Passwords are easy to create and use, but creating secure passwords is difficult. Using SSH keys allows for secure logins without needed to remember a password (note: passwords are still needed for `sudo` commands)

This step is adapted from the JMU Computer Science Wiki for using SSH keys with VSCode and STU:

- https://wiki.cs.jmu.edu/student/stu/vscode

This step also adapts information from a Linode tutorial on SSH keys:

- https://www.linode.com/docs/guides/set-up-and-secure/#harden-ssh-access

The following are the commands I used:

> Note:
>
> `example_user` is a placeholder for your username on your Linode instance
>
> `instance_ip_address` is a placeholder for your Linode instance's public IP address

Verify that you can properly connect to the instance using your password:

```
ssh example_user@instance_ip_address
```

On your personal machine, generate an ssh key:

```
ssh-keygen -t ed25519
```

Prepare your instance by creating a `.ssh` directory and giving it proper user permissions. Make sure you are signed in as a limited user (non-root):

```
mkdir -p ~/.ssh && sudo chmod -R 700 ~/.ssh/
```

Run one of the following on your personal machine to transfer the public key to your instance:

- If your personal machine is Linux:

  ```
  ssh-copy-id example_user@192.0.2.1
  ```

- If your personal machine is macOS:

  ```
  scp ~/.ssh/id_ed25519.pub example_user@instance_ip_address:~/.ssh/authorized_keys
  ```

- If your personal machine is Windows (`MyUserName` is your Windows username):

  ```
  scp C:\Users\MyUserName\.ssh/id_ed25519.pub example_user@instance_ip_address:~/.ssh/authorized_keys
  ```

Run the following on your instance to prevent other users from accessing the public key directory:

```
sudo chmod -R 700 ~/.ssh && chmod 600 ~/.ssh/authorized_keys
```

### (Optional) Setup an SSH configuration file for easier SSH access

This allows VSCode to prompt you pre-configured SSH options. When using a terminal, a shortened name is used instead of a username and IP address. Traverse to the `.ssh` directory on your operating system (for Windows this is typically `C:\Users\MyUserName\.ssh`). You may need to enable hidden to find the `.ssh` directory.

The file needs to be named `config` with no file extension (this may require enabling file extensions):

```
Host linode
    Hostname instance_ip_address
    User example_user
```

Verify the following command allow you to access your host without entering a password:

```
ssh linode
```
