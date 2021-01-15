Grafana

Guide

This is a short guide on how to setup and use grafana for viewing data from an influxDB. Grafana provides good instructions on how to install the software [here](https://grafana.com/docs/grafana/latest/installation/). Just follow the instructions depending on what OS you are running.


# 1. Setting up a data source
Once you follow the instructions on installing and starting your Grafana service you should be able to access grafana at your **localhost:3000**. Login in default user and password, which should be admin - admin.

Once logged in you will need to add a datasource to work with. Hit the cogwheel to your left in the menu and click on **Data Sources**: 

![Data Sources](https://github.com/mmlabox/TeamSystems/blob/main/images/grafana1.png) 

Once here we’ll **Add data source**, select **influx DB** from the list of time series databases. Name the source whatever you feel like but important fields that we need to fill in correct are:

* **Url**: This should be the current Ip-address of your VM on GCP, don't forget to add the port as well, which is 8086 (default for influxdb), example of format to fill in: **http://<ip>:<port>**
* **Database**: Use current database for the project
* **User**: Use current admin user for the influxDB
* **Password**: Use current password for the influxDB
* **HTTP Method**: GET

Now save and test the connection, if everything was filled in properly we should now have a connection to the database.



# 2. Setting up a Dashboard

Once we have data source we can create a dashboard to view our data:

![Dashboard](https://github.com/mmlabox/TeamSystems/blob/main/images/grafana2.png) 

Once created, add a panel and name it whatever you want (you can create multiple panels in one dashboard to view different kinds of data, for example different measurements in our database). 

When adding a new panel there’s a lot of options to get overwhelmed with, but focus on these settings to display your data for now, although feel free to play around with different options:

* Select a our earlier added source here:

![Add source](https://github.com/mmlabox/TeamSystems/blob/main/images/grafana3.png)
 
* Now edit the GUI for the query to be used on the data source:
 ![Edit the GUI](https://github.com/mmlabox/TeamSystems/blob/main/images/grafana4.png)
1. Enter a measurement that you wish to use
2. Enter what value to select
3. Remove mean() and add first()

That should give you something to start with! If no data is visible it is probably because of the time interval used. Just save the panel and go back to your dashboard and we can change the time interval and refresh time for the panel from there.

# 3. Filtering time intervals and refreshing panels

In the dashboard view you can access these settings to change what interval of time to view and how often to update our panels:

![Interval dashboard](https://github.com/mmlabox/TeamSystems/blob/main/images/grafana5.png)

Play around with some settings and broaden the time interval if no data is available. The default min update rate is set to 5s, you can override this and use 1s or whatever value you want. But you need to edit the config files for grafana.