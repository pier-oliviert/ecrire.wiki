This tutorial uses ArchLinux x64 on DigitalOcean. While the  VPS provider but make sure you have root access to your instance as you need to have root privilege to install Ecrire.

This tutorial assume that you know how to connect to ssh and gain access to the root user of your server.

## Upgrade the system, install basic packages

Now, before installing packages, you'll want to make sure your system is updated. There's been a modification of ArchLinux's internal system needs [3 steps instead of 1](https://www.archlinux.org/news/binaries-move-to-usrbin-requiring-update-intervention/).

```
# pacman -Syu --ignore filesystem,bash
# pacman -S bash
# pacman -Su
```

If everything has gone smoothly, you should have an updated system ready to host your blog! Next step is to install stuff you will need to host your blog.

```
# pacman -S git ruby postgresql
```

## Create a user

In this scenario, you are going to create a user named `ecrire` belonging to the group *http*.

```
# useradd -m -G http ecrire
```