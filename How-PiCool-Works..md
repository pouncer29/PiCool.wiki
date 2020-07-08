# How Things Work

For those of you who are interested. This is how Pi Cool works.

The First Pi Cool was created for Raspian OS. Because Raspian is a 32bit Operating system I quickly got sick of having to settle for the lack of software. However I did create a functioning cooling script for them. Once I switched to Ubuntu server, I thought "Oh wow! I'm so glad I wrote an installer so that I can just configure and away I Go!" However this was not the case. Python's RPi.GPIO library does not work for ubuntu server... That was issue number one. I was also unable to _read_ the temperature from the pi using the `vcgencmd measure_temp` process. Things were looking pretty bleak _but_ notice when you log into ubuntu server you get a nice big message as such.
```
System information as of Tue Jul  7 21:50:09 CST 2020

  System load:  0.07               Temperature:           56.5 C
  Usage of /:   20.7% of 28.95GB   Processes:             138
  Memory usage: 7%                 Users logged in:       1
  Swap usage:   0%                 IPv4 address for eth0: 123.45.6.7
```
Seeing that temperature gave me hope. So Here it is.


## How It works: Ubuntu Server
### The Temperature Reading
1. motd
   As was preluded to, to read the temperature I took a look into how to adjust the login message and found [this](https://linuxconfig.org/disable-dynamic-motd-and-news-on-ubuntu-20-04-focal-fossa-linux) article. I then took a look into `motd`. This exists in the `/etc/update-motd.d` folder
2. landscape
In this folder one might notice the `50-landscape-sysinfo` file. This points to the `landscape-info` executeable. Which for me is located in `/usr/bin/landscape-sysinfo` and happens to just be a python script. And it has a [manpage](http://manpages.ubuntu.com/manpages/cosmic/man1/landscape-sysinfo.1.html). 
