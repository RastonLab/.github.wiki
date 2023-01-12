# How to create a non-root user with sudo privileges

The superuser, or root user, can perform any command on the system. For security, we want to create another user that reduce a user's privileges.

The following is a tutorial from Linode on setting up a limited user account:

- https://www.linode.com/docs/guides/set-up-and-secure/#add-a-limited-user-account

The following is a tutorial from Digital Ocean on setting up a new user. Follow Steps two and three:

- https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-22-04#step-2-creating-a-new-user

The following are the commands I used:

> Note:
>
> `example_user` is a placeholder for the user you want to create

```
adduser example_user
```

```
usermod -aG sudo sammy
```
