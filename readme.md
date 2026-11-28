# This Repositiory
This Repository documents the steps to connect the online functions of a Skoda, Seat/Cupra (or other supported brands) to openHAB. It adds to the repositiory [CarConnectiviry](https://github.com/tillsteinbach/CarConnectivity) all the [openHAB](https://www.openhab.org/) related steps and configuration examples.

# Preconditions
- MQTTBroker: You have a [MQTT Broker](https://mosquitto.org/), which is connected to [openHAB](https://www.openhab.org/). Prepare IP-address, user and password of this broker for later.
- openHAB: [MQTT Binding](https://www.openhab.org/addons/bindings/mqtt/) installed and connected to broker above.
- VIN of your car available
- API key or user and password available to access the could server of you vehicle brand, For skoda you find the needed API key in the mySkoda App in Profile->Smart Home:

![image](doc/mySkoda_app_web.png)

# Installation Steps:

The Installation steps are based on an [openHAB](https://www.openhab.org/) installation in linux like [openhabian](https://www.openhab.org/docs/installation/openhabian.html). But you can transfer them to any other openhab installtion it you identify the rignt file locations

## Step 1: CarConnectivity
[This project](https://github.com/olialb/CarConnectivityOpenhab) contains all the script and configuration files you need in the following steps. You can clone the project in a temporary directory or just download the zip file and unzip it in a temporary directory.

The directory structure of this github project is matching openhab configuration directory structure usually located at */etc/openhab*
Copy all the files from the following directories on the same directory loccation in openhab.

```bash

cp your_temp_directory/automation/jsr223/* /etc/openhab/automation/jsr223/.
cp your_temp_directory/items/* /etc/openhab/items/.
cp your_temp_directory/services/* /etc/openhab/services/.
```

## Step 2: Meshcore-MQTT

We need to install [meshcore-mqtt](https://github.com/ipnet-mesh/meshcore-mqtt) on a linux machine in your local network. This can be, for example, in your [openhabian](https://www.openhab.org/docs/installation/openhabian.html) debian system.

In this example we install the [meshcore-mqtt](https://github.com/ipnet-mesh/meshcore-mqtt) client in the openhabian user directory

```bash
cd /home/openhabian
```

The following commands are taken from [meshcore-mqtt](https://github.com/ipnet-mesh/meshcore-mqtt). Please double check there, if they are still valid when you do the installation:

```bash
git clone https://github.com/ipnet-mesh/meshcore-mqtt
cd meshcore-mqtt
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

We don't do further configuration for now. We can leave the virtual environment with:

```bash
deactivate
```

## Step 3: Configure Meshcore-MQTT
A prepared configuration file is located in this repository and if you followed step one you find it in the openhab services folder:

```bash
/etc/openhab/services/MeshCoreMqttConfig.yaml
```

You need to configure the following eintries in this file:

- replace *broker_ip_address* with the ip address of your MQTT broker
- replace *your_username* with the user of your MQTT broker
- replace *your_password* with the password of your MQTT broker
- replace *meshcore_device_ip_address* with the ip address of your loraWan meshcore device

If you like you can remove some of the events in case you don't need them in openHAB

Now you can try if meshcore-mqtt starts sucessfully with the following command:

```bash
/home/openhabian/meshcore-mqtt/venv/bin/python -m meshcore_mqtt.main --config-file /etc/openhab/services/MeshCoreMqttConfig.yaml
```

## Step 4: systemd service to start Meshcore-MQTT



## Step X: Meshcore MQTT Thing
Add the following MQTT thing to your openHAB MQTT thing configuration:
```java
    //Meshcore MQTT bridge
    Thing topic Meshcore "Meshcore" {
        Channels:
            //Define channels as basic string type with JSON content
            Type string : telemetry "Telemetry" [ stateTopic="meshcore/telemetry" ]
            Type string : channel_msg "Channel Message" [ stateTopic="meshcore/message/channel/+" ]
            Type string : direct_msg "Direct Message" [ stateTopic="meshcore/message/direct/+" ]
    }
```


# Step 3:
Configure the ini file for your personal needs:
```
nano nspanelMqttBridge.ini
```
Details of the configuration you can find in next section: [Configuration of ini file](iniFile)

# Step 4:
Configure the pages (cards) and screen saver card of your panel in yaml files. How to do this is documented in section [Card file configuration](YamlOverview). The example files in the *./config* folder should be enough to make some first tests.

# Step 5:
Test you configuration by starting the bridge from the command line. Go to the installation folder and enable the python environment with:
```bash
source venv/bin/activate
```
start the bridge:
```bash
python nspanel_mqtt_bridge.py
```
Check the logs carefully and fix all issues in your personal configuration before you go to step 6.

# Step 6:
Enable the systemd service which was prepared in the setup script:
```bash
sudo systemctl enable nsPanelMqttBridge
```
and start the service:
```bash
sudo systemctl start nsPanelMqttBridge
```
Now the service is running in th back ground and the logs are stored in the configured log file location in case you want to check them. From now on systemd should start the bridge automatically after each reboot.

# Step 7
If you want to control the panel brightness and switch between cards over openHAB you need to add an MQTT thing to your openHAB thing configuration. As an example configuration, matching to the *nspanel01* default config after setup, it looks like this:

```javascript
//nspanel display
Thing topic nspanel01 "nspanel01" @ "Flur" {
    Channels:
        //Standard channels
        Type dimmer  : brightness       "display brightness"     [stateTopic="nspanel-bridge/flur/brightness", commandTopic="nspanel-bridge/flur/brightness/set"]
        Type dimmer  : brightness_saver "Screensaver brightness" [stateTopic="nspanel-bridge/flur/brightness_saver", commandTopic="nspanel-bridge/flur/brightness_saver/set"]
        Type number  : timeout          "Screensaver timeout"    [stateTopic="nspanel-bridge/flur/timeout", commandTopic="nspanel-bridge/flur/timeout/set"]
        Type string  : current_card     "Currend card"           [stateTopic="nspanel-bridge/flur/card", commandTopic="nspanel-bridge/flur/card/set"]
        Type string  : status_card     "Status card"             [stateTopic="nspanel-bridge/flur/status_card", commandTopic="nspanel-bridge/flur/status_card/set"]
        Type switch  : status_left       "Status left"           [stateTopic="nspanel-bridge/flur/status_left", commandTopic="nspanel-bridge/flur/status_left/set"]
        Type switch  : status_right      "Satus right"           [stateTopic="nspanel-bridge/flur/status_right", commandTopic="nspanel-bridge/flur/status_right/set"]
        Type string  : notification     "Notification"           [stateTopic="nspanel-bridge/flur/notfication", commandTopic="nspanel-bridge/flur/notfication/set"]
        Type string  : version_hmi      "Version HMI"            [stateTopic="nspanel-bridge/flur/version_hmi", transformationPattern="JSONPATH:$.hmi"]
        Type string  : version_panel    "Version Panel"          [stateTopic="nspanel-bridge/flur/version_panel", transformationPattern="JSONPATH:$.panel"]
}
```
For more details about the topic structure and functionality behind see: [Exposed MQTT topics and usage](mqttTopics)



# Later updates
After you successfully installed the bridge and actived the systemd service, you can later update the bridge to the latest release by calling the update shell script:

```bash
bash ./update.sh
```

NOTE: Only your ini file content will be kept during the update. All other local changes, like in skin or language json files will be lost!! Please make a backup of these changes when you want to restore them after the update.

The script

 1. stops the systemd service
 2. moves the ini file content to a backup file
 3. get the latest files from the release branch
 4. move the ini file content back
 5. start the systemd service again

