# 1. InfluxDB on Google Cloud Platform

At the moment of writing this guide the Mmbox project has an influxDB running on a VM on GCP (Google Cloud Platform). This database can be accessed from anywhere, provided that you as a user present the correct credentials (username and password) when trying to write/read from the database. The idea is for each team (systems, audio and video) to implement functionality for their sensors scripts to write to this database.

# 2. How to write to an InfluxDB from your Python script

We will need to use a python module for influxDB found here to be able to write to our newly configured database. We will be using: from influxdb import DataFrameClient since we’ll be writing DataFrames. Have a look at the documentation above on how to do this. Example:

```python
DataFrameClient(host=self._host, port=self._port, database= self._database, username=self._username, password=self._password)
```

This is what you will need to provide when establishing a client:

- host (this is the external ip to our VM on GCP)
- port
- database
- username
- password

To get access to the credentials, please contact a project supervisor.

This is an example of actually writing data. Notice that you need to provide a measurement as the second parameter, recommended example naming of measurement for each team (sensor) is:
- Audio: **mmbox_audio**
- Video: **mmbox_video_<pose/face/mobile>**
- Bitalino: **mmbox_bitalino**

```python
.write_points(self.i.data, self._measurement, batch_size=1000)
```

The first parameter is the actual data, the DataFrame, that you will send.

## 2.1 Example of how the DataFrame should look like
Here follows an example on how the DataFrame should be constructed. **NOTE** Make sure you provide a timestamp and seen below named ***time***:

![DataFrame structure](https://github.com/mmlabox/TeamSystems/blob/main/images/influx1.png)

# 3. Setting up your time file for config data
As mentioned before we do have some “sensitive” data that we do not wish to have accessible in our gitHub-repos when we implement the functionality to write to our database. So we need to use an .env file to store our configs locally and not push this to our repos. We will be using **python-dotenv** which you can find and read more about here.

**NOTE!** please add `.env`-file to `.gitignore` to make sure the information is not pushed to your repo

An image of what the `.env` file should look like exists, but is not uploaded here because of privacy reasons. Please contact a project supervisor if you need it.

Access the .env data by using:
```python
from dotenv import load_dotenv
import os
load_dotenv()
```

Example of accessing username:
```python
self._username = os.getenv("DB_USER")
```

# 4. Final words
With the above information you should hopefully be able to implement functionality to write to our influxDB in your Python script. Make sure to put the logic of actually writing to the database in each iteration of new data you acquire from your sensor.
