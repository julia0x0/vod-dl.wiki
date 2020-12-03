# Welcome to the vod-dl wiki!

The program vod-dl is, at its core, a wrapper for the amazing twitch-dl package that is available with pip or on github. This adds functionality to it. 
There is an installer.sh file that you can use to install this program to a linux machine. Unfortunately I do not currently have the expertise to code an installer for windows. For windows, you can probably just run it using cmd prompt.

However, for linux users, there are some extra steps that you need to take before you can run vod-dl from anywhere on the command line. You need to add ~/.usr/bin, where vod-dl is installed, to your PATH. The way you can do this is by editing a file that runs at the startup of your computer, like .bashrc, and add this:
```PATH=$PATH:~/.usr/bin```
Also, you must install python3 and pip3 prior to installing or running vod-dl.

In order to install installer.sh you might need authenticate it with your sudo password a couple of times, since it installs twitch-dl with pip3.
