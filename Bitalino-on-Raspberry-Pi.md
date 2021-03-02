Bitalino on Raspberry Pi
Guide


# 1. How to setup and connect properly to Bitalino on a Raspberry Pi

You’ll need to have a Raspberry with bluetooth support and follow these instructions, we’ll be using the **blueman** pack since the built in bluetooth software (at least for me) did not connect properly to the bitalino. It did manage to pair but not connect:

* `sudo apt-get install blueman`

Once installed navigate to **Menu > Preferences > Bluetooth Manager**, search for the device and pair, connect and you should see a message saying that the device has connected successfully and can be accessed through **/dev/rfcomm0** (could be a different rfcomm, if you have something else used for **rfcomm0**).

# 2. Using the bitalino with influxDB plugin and docker 
https://github.com/JeaSoup/timeflux_influx 

Prerequisites:

* You’ll need [Docker](https://azatb.com/2020/10/25/how-to-install-docker-on-raspberry-pi-4-linux-hint/) installed on your Raspberry (also good [instructions](https://phoenixnap.com/kb/docker-on-raspberry-pi) for install and removal)

Clone the repo linked above and build the docker image. Example of doing this: **docker build -t mmbox/timeflux-bitalino .** note the dot “.” at the end of the command. You need to be in the directory of the actual Dockerfile to use the command. Once the image is done you can run it with the following command:

* `docker run -it --device=/dev/rfcomm0 mmbox/timeflux-bitalino`

This command will make `/dev/rfcomm0` accessible in the docker container and hopefully the script should work. Notice that the docker file uses a command when finished building:

* `CMD ['timeflux', '-d', 'examples/test_influx_bitalino.yaml']`

The repository provides two example .yaml (applications to run) files, if you want to try the whole thing out without bitalino please use the `examples/basic.yaml`. Just change the command above to use the basic.yaml file and rebuild the image (`docker build -t mmbox/timeflux .`), notice we left out bitalino in the naming of the image, so we can easily run what the two different configurations as we please. Now we do not need to connect to the bluetooth device (Bitalino) and can use the command below:

`docker run mmbox/timeflux`

# 3. Potential issues with connecting the Bitalino

If you follow the instructions above you should hopefully have connected successfully. But make sure that rfcomm0 has been created on your Raspberry by using this command:

`ls /dev/rfcomm0`

If so, profit!

Make sure to use the `--device=/dev/rfcomm0` in you run-command for docker. This will make the device accessible in the docker container. But if it still does not work, run the command to enter the container shell:

`docker run -it --device=/dev/rfcomm0 mmbox/timeflux-bitalino bin/bash`

We did add bin/bash to the earlier used command and should give us access to the shell. Once inside, use:

`ls /dev/rfcomm0`

To make sure the container has access to `rfcomm0`. If it’s not there, then try to repeat the above process of pairing the Bitalino and connecting once again, making sure the device is reachable through `/dev/rfcomm0`
