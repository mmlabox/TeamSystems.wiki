Using Timeflux as a framework to streamline sending time series-data from a Pi or any other computer to an influxDB (which you can read more about [here](https://doc.timeflux.io/en/stable/extending/plugins.html#)) you’ll need a plug-in to handle the actual writing to a database, in this case we are using an InfluxDB, as mentioned. This documentation will briefly explain how the process of developing a plug-in for Timeflux is done and also give an example of a very crude version of an DB-plug-in.

# 1. How to make your own plugin
Timeflux documentation covers this quite well and can be found [here](https://doc.timeflux.io/en/stable/extending/plugins.html#). Basically you’ll need to either clone and make a new repo for your plug-in (recommended way of doing this) or you can make a local plug-in by downloading the .zip and install i accordingly to the instructions, NOTE (if you do it locally, you’ll need to configure *setup.cfg* additionally) but you should probably use an repository for this.

Don't forget to add you dependencies which you need for your new plug-in, when development is done you should be able to install it using pip: `pip install <plug-in_name>`. Note that you can use the flag `-e` if you wish to make an editable install, this means that you can edit your work and not have to re-install the plug-in, very useful for dev. purposes. 

# 2. Example plugin
We have developed a basic Timeflux plugin for integrating with an InfluxDB database. The repository is located at https://github.com/JeaSoup/timeflux_influx. There are three main parts of this repository:
- A *Timeflux node* (database plugin) that can be used in a Timeflux app
- A couple of *example Timeflux apps* using the node, one utilizing [timeflux_bitalino](https://github.com/timeflux/timeflux_bitalino) and one without dependencies or required hardware
- A *Dockerfile*


## 2.1 Example node
The plugin provides a node that accepts an address and a port, from which a connection to a running instance of an InfluxDB database is established. A Timeflux node is in essence nothing more than a constructor with user-definable parameters and an update loop that accepts data from Timeflux.

In figure 2.1 you can see the basic node and its capabilities.

`timeflux_influx/nodes/influx_writer.py`
![The code for influx_writer.py script](https://github.com/mmlabox/TeamSystems/blob/main/images/timeflux1.png)



## 2.2 Example Timeflux app
There is also a slightly more advanced example in `exampes/test_influx_bitalino.yaml` in which another plugin (timeflux_bitalino) is used in conjunction to read data from a Bitalino device and then pass it on to an InfluxDB instance.

`examples/basic.yaml`
![A basic Timeflux app](https://github.com/mmlabox/TeamSystems/blob/main/images/timeflux2.png)

## 2.3 Docker
In order to run the plugin in the repository, a Dockerfile is provided for easy installation and running. Simply follow these steps to be up and running. Note: a Docker daemon must be running on your machine in order to use Docker. On macOS and Windows, the simplest way is to download Docker Desktop and run it.

1. `git clone https://github.com/JeaSoup/timeflux_influx`
2. `cd timeflux_influx`
3. Edit the “params” part in the yaml file to your liking. Make sure the “host”- and “port”-parameters point to the machine running the InfluxDB instance. **Note**: `localhost/127.0.0.1` will not work since Docker assumes you mean the container itself. If InfluxDB is running on your machine, simply input your local IP-address.
4. `docker build -t mmbox/timeflux_influx .`
5. `docker run mmbox/timeflux_influx:latest`

If an error occurred, it probably means that the Timeflux app was unable to locate the InfluxDB instance. Possible solutions is to make sure that a database with the name “test” exists on the instance. Change “test” to whatever you changed the “database” parameter to in step 3. To create a database in InfluxDB, open an InfluxDB-shell and execute `CREATE DATABASE test;`.

`Dockerfile`

![An example Dockerfile](https://github.com/mmlabox/TeamSystems/blob/main/images/timeflux3.png)
