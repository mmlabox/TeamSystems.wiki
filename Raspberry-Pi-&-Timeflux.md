# 1. Setting up the Pi
This is written for using the Model 4 B of the Pi, all the accessories and equipment needed for actually running the Pi can be found here. One thing to note from previous Model 3 is that you do need a micro-HDMI for the display for Model 4.

First step, use any flash-tool available to flash an SD-card with the Raspberry Pi OS. Raspberry has their own tool-kit for this, called Raspberry Pi Imager and can be found here. I did end up having an issue using this software to flash the Raspberry Pi OS (recommended)-version onto my own card and did use BalenEtcher instead, if you choose this method you need to download the image for the OS here.

Once the card is flashed follow the instructions on how to plug-in your Pi, these can be found here. If you stick to the guide you should be all set to boot up your Pi.

If you however want to access your Pi using SSH and VNC see next section “1.1 SSH & VNC”.

## 1.1 SSH & VNC
There are many guides out there on how to do this and it’s fairly simple. Feel free to google around or try these steps below:

If you have access to a monitor, watch this video.

If you do not, follow these steps:

1. If it is the first time booting up your Pi using you’ll need to create a file called SSH in the root of your SD-card, this will enable SSH. Power up and connect your Pi to your network using ethernet.
2. Access your router and check the list for connected devices and find your Pi and the IP address for it.
    - Alternatively, open command-line and type ifconfig and hit enter, if you used ethernet ip will be listed under eth0, if you used wifi it’s listed under wlan0
3. From your host computer of choice use `ssh pi@<ip-adress-here>` from the terminal. This should prompt you with username and password, by default the name is pi and password is raspberry.
4. Once inside the shell use sudo raspi-config then navigate to Interfacing `Options > VNC` and enable it.
5. Download your VNC software of choice or use this. Simply use the IP address you acquired and whatever username and password you have for your Pi and now you should be able to access the Pi desktop following the instructions from chosen VNC software.

Note - it could be a good idea to set a static IP for your Pi if you want to access it more than once using this method.

# 2. Installning Timeflux
If you want to install Timeflux on your Pi simply follow the instructions here. Everything should be good to go, except using Conda on your Pi, as of writing it is not supported for Python 3.7 and Pi which is required for Timeflux to run. So just skip installing conda and run the pip-installations and it should work.

However if you want to use a virtual environment check this out.

## 2.1 Timeflux & Docker
If you want to use docker on the Pi there’s as said before many guides out there, so feel free to google or use these steps: 

```
curl -sSl https://get.docker.com | sh
sudo usermod -aG docker pi
docker run hello-world
```

If steps 3 succeeded docker is now installed and you should be good to go, have a look at the docker documentation, because it can be quite a lot to take in at first.

Now if you want to run timeflux using docker there’s a docker image that should have everything to run installed - https://hub.docker.com/r/jeasoup/rpi-timeflux  

If you want to try this out run 

`docker run jeasoup/rpi-timeflux`

this should pull the image and run a container. At the moment it is configured to stay alive till you stop the container, for dev/testing purposes. To get into the container shell, run 

`docker exec -it <container id> bash`. 

Once in the shell you can use 

`timeflux -d test.yaml` 

and it should run the test script.