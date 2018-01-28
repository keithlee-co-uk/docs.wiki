Installations are based from a base install of the [netinst](https://www.debian.org/releases/stable/debian-installer/) of [Debian](https://www.debian.org/) 9 (Stretch) I'm using a [VirtualBox](https://www.virtualbox.org/) VM with the guest additions installed.  
For no specific reason I have given the VM 2GB memory, 2 processors and a 100GB hard drive with dynamically allocated storage.  
On network adapter1 I use NAT  
and adapter2 is connected to a VirtualBox Host-only network which I'll use with Docker later.  
I have a shared folder to my host machine.

----

* **[Index Page](Home)**

----

## Table of Contents

* [Install a Graphical Shell](#install-a-graphical-shell)
* [Browser and plugin](#chromium-browser-plugin)
* [IDE Install](#ide-install)
* [Python Environment](VENV)
* [CookieCutter](cookiecutter)




----

## Install a Graphical Shell

You may be very happy to work with a pure console environment, if so skip this part.  
In the future I may get around to developing a vim configuration and vim dotfile repository to install the various helper plugins for vim.  
For now I use the gnome desktop  

  `sudo apt-get install task-gnome-desktop`


----

## Chromium Browser plugin

I also installed the chromium browser here so that we can use a plugin for rendering the README files we will produce.

  `sudo apt-get install chromium`

### Installation

Open chromium, and Click the following

'Customize and Control Chromium' (3 dot top left of the interface) > Settings > Extensions > 'Markdown Preview Plus'

Install the plugin.

----

## IDE Install

[Wing IDE](http://www.wingware.com/) may be downloaded with the link.
You will need a paid for License key for the professional version, which I'll be using but the Personal and 101 versions are free License versions.

Download the install file and run from a terminal

for example

 `sudo dpkg -i Downloads/wingide6_6.0.4-1_amd64.deb`

----

## Python Environment Install
[Installing pyvenv](VENV)


----


* **[Index Page](Home)**
