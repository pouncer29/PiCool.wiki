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
In this folder one might notice the `50-landscape-sysinfo` file. This points to the `landscape-info` executeable. Which for me is located in `/usr/bin/landscape-sysinfo` and happens to just be a python script. And it has a [manpage](http://manpages.ubuntu.com/manpages/cosmic/man1/landscape-sysinfo.1.html). This means all I need to do to read the temperature is

**TLDR**
`landscape-sysinfo --sysinfo-plugins=Temperature`
which outputs the string:
`  Temperature: 58.9 C`. which can be parsed to grab the temperature.

### Controlling the Fan
I was actually super ticked that RPi.GPIO wasn't going to work. I thought we were done. Then I found [this](https://dev.to/tardisgallifrey/raspberry-pi-gpio-4-ways-45do) gem. So how it is done in python is pretty much the exact same way Dave's example works out. Turns out you can control GPIO on raspi by writing to a series of files in `/sys/class/gpio/`. Here are the basics summed up from Dave's blog.
1. write the pin# you want to setup gpio on to `/sys/class/gpio/export`
  - eg `echo "4" >> /sys/class/gpio/export`
  - This will setup a new folder for you to write to called `gpio<n>` where n is the number you input
2. Write whether or not it is going to be input or output ("in"/"out") to `/sys/class/gpio/gpio<n>/direction`
  - eg `echo "out" >> /sys/class/gpio/gpio4/direction`
3. Write "0" or "1" to `/sys/class/gpio/gpio<n>/value` to activate/deactivate the pin.
  - eg `echo "1" >> /sys/class/gpio/gpio4/value`

**TLDR**
Follow the Python example [here](https://dev.to/tardisgallifrey/raspberry-pi-gpio-4-ways-45do)