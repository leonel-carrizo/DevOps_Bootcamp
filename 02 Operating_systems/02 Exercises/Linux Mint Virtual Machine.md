# Exercises

# Linux Mint VM

Create a Linux Mint Virtual Machine on your computer. Check the distribution, 
which package manager it uses (yum, apt, apt-get). Which CLI editor is configured
(Nano, Vi, Vim). What software center/software manager it uses. Which shell is 
configured for your user. 

---

Linux Mint is not supported on ARM architectures at the momment of the installation,
so I have tried to installed on a Windows machine for the exercise porpuse.

- Download VirtualBox from the [Website](https://www.virtualbox.org/wiki/Downloads)
- Download Linux Mint ISO from [Linux Mint Website](https://linuxmint.com/download.php)
- Follow the [installation instruction](https://linuxmint-installation-guide.readthedocs.io/en/latest/)

Linux Mint is a Linux distribution based on Debian.

I check the version installed and follow and recommended system updates:

```bash
uname -a

sudo apt update
sudo apt upgrade -y

sudo reboot

```


It uses `apt` packege manager
that wrap `apt-get`. By default it cames with `Nano` editor.
It use `Bash` shell.
I Install de `Cinnamon Edition` which came with a IU app called Updates Manager.
You can create snapshots, update the whole system.
It cames with `Software Manager` known as `MinInstall`, and additionally you
use `Flathub` (flatpack) or snap.


Additionally I have installed Ubuntu following the steps on the demo video at
the beginning of this module.
