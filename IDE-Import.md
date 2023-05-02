This document gives instructions on how to configure a development environment for VerCors, using either Intellij IDEA or Visual Studio Code. Most VerCors developers use Intellij IDEA. Although VerCors supports Windows, MacOs and other unixen, most developers use a Linux distribution, so the development experience is tested more thoroughly on Linux.

# Shared setup
This section describes how to install the prerequisites in more detail. The instructions after the shared setup were however tested only under these conditions:
- A fresh installation of Ubuntu 22.04

## Ubuntu
Install required dependencies:

```bash
apt install curl git openjdk-17-jdk-headless
```

> Note that VerCors will also work with later jdks – it is not necessary to install an older one. `openjdk-17-jdk` includes `openjdk-17-jdk-headless`.

Clone the VerCors repository (~500MB):

```
git clone ssh://git@github.com/utwente-fmt/vercors.git
```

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

Move into the repository:

```bash
cd vercors
```

Compile VerCors:

```bash
./mill -j 0 vercors.compile
```

Run an example to verify your setup works:

```bash
./bin/vct examples/concepts/arrays/array.pvl
```

That's it! 🥳

## MacOs
Yet to be written...

## Windows
Yet to be written...

# IntelliJ IDEA
Install IntelliJ IDEA if you do not have it yet:

```bash
snap install --classic intellij-idea-community
```

> Note: intellij-idea-ultimate is free for educational use. See e.g. [here](https://education.github.com/pack). It includes features that are useful to us, such as a profiler.

