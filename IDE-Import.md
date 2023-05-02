This document gives instructions on how to configure a development environment for VerCors, using either Intellij IDEA or Visual Studio Code. Most VerCors developers use Intellij IDEA. Although VerCors supports Windows, MacOs and other unixen, most developers use a Linux distribution, so the development experience is tested more thoroughly on Linux.

# Shared setup
This section describes how to install the prerequisites in more detail. The instructions after the shared setup were however tested only under these conditions:
- A fresh installation of Ubuntu 22.04

## Ubuntu
Install required dependencies:

```bash
apt install git
```

Clone the VerCors repository (~500MB):

```
git clone ssh://git@github.com/utwente-fmt/vercors.git
```

> **Warning**
> If you get an error about access rights, please ensure:
> * `~/.ssh/id_rsa.pub` or another public key exists. If not, run `ssh-keygen`;
> * The key in `~/.ssh/id_rsa.pub` is associated to your github account. If not, visit <https://github.com/settings/keys>;
> * You have push access to the VerCors repository. If not, contact a member of the team.
> 
> You can also simply clone VerCors as read-only:
> 
> ```
> git clone https://github.com/utwente-fmt/vercors.git
> ```

