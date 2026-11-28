# This Repositiory
This Repository documents the steps to connect the online functions of a Skoda, Seat/Cupra (or other supported brands) to openHAB. It adds to the repositiory [CarConnectiviry](https://github.com/tillsteinbach/CarConnectivity) all the [openHAB](https://www.openhab.org/) related steps and configuration examples. The examples are based on the Skoda brand.

# Preconditions
- MQTTBroker: You have a [MQTT Broker](https://mosquitto.org/), which is connected to [openHAB](https://www.openhab.org/). Prepare IP-address, user and password of this broker for later.
- openHAB: [MQTT Binding](https://www.openhab.org/addons/bindings/mqtt/) installed and connected to broker above.
- VIN of your car available
- API key or user and password available to access the cloud service of you vehicle brand, For skoda you find the needed API key in the mySkoda App in Profile->Smart Home:

![image](doc/mySkoda_app_web.png)

# Installation Steps:

The Installation steps are based on an [openHAB](https://www.openhab.org/) installation in linux like [openhabian](https://www.openhab.org/docs/installation/openhabian.html). But you can transfer them to any other openhab installtion it you identify the rignt file locations

## Step 1: CarConnectivityOpenhab
[This project](https://github.com/olialb/CarConnectivityOpenhab) contains all the script and configuration files you need in the following steps. You can clone the project in a temporary directory or just download the zip file and unzip it in a temporary directory.

The directory structure of this github project is matching openhab configuration directory structure usually located at */etc/openhab*
Copy all the files from the following directories on the same directory loccation in openhab.

```bash

cp your_temp_directory/items/* /etc/openhab/items/.
cp your_temp_directory/services/* /etc/openhab/services/.
```

## Step 2: CarConnectivity

We need to install [CarConnectivity](https://github.com/tillsteinbach/CarConnectivity) on a linux machine in your local network. This can be, for example, in your [openhabian](https://www.openhab.org/docs/installation/openhabian.html) debian system.

In this example we install the [CarConnectivity](https://github.com/tillsteinbach/CarConnectivity) client in the openhabian user directory

```bash
cd /home/openhabian
```

The following commands are taken from [CarConnectivity](https://github.com/tillsteinbach/CarConnectivity). Please double check there, if they are still valid when you do the installation!. First we need to install the base repository and create a virtual environment for python:

```bash
git clone https://github.com/tillsteinbach/CarConnectivity
cd CarConnectivity
python -m venv venv
source venv/bin/activate
```

Now we need to install the needed brand connector and the MQTT plugin.

```bash
pip3 install carconnectivity-plugin-mqtt
pip3 install carconnectivity-connector-skoda
```

We can leave the virtual environment with:

```bash
deactivate
```

## Step 3: Configure CarConnectivity
A prepared configuration file for Skoda brand is located in this repository and if you followed step one you find it in the openhab services folder:

```bash
/etc/openhab/services/carconnectivity.json
```

You need to configure the following eintries in this file:

- replace *my_mqtt_broker* with the ip address of your MQTT broker
- replace *mqtt_user* with the user of your MQTT broker
- replace *mqtt_password* with the password of your MQTT broker
- replace *my_vin* with the VIN of your vehicle
- replace *my_api_key* with the API key from the mySkoda app

Now you can try carConnectivity starts sucessfully with the following command:

```bash
/home/openhabian/CarConnectivity/venv/bin/carconnectivity /etc/openhab/services/carconnectivity.json
```

## Step 4: CorConnectivity systemd service
That the CarConnectivity MQTT client is always running and starting up after reboot you need to create a systemd service. An example file for such a service configuration is found in:

```bash
/etc/openhab/services/connectivity.service
```

Install the servive by calling the following commands:

```bash
sudo cp /etc/openhab/services/carconnectivity.service /lib/systemd/system/carconnectivity.service
sudo chmod 644 /lib/systemd/system/carconnectivity.service
sudo systemctl daemon-reload
sudo systemctl enable CarConnectivity
sudo systemctl start CarConnectivity
```

After this you always check the status of the service with:

```bash
sudo systemctl status CarConnectivity
```

## Step 5: Vehicle Topic configuration in openHAB
This example is based on the MQTT topics for a Skoda Epiq!! The available topics can very on the vehicle type and you online contract. You need to adapt the [openHAB](https://www.openhab.org/) Thing and Item configuration accordingly by checking the MQTT topics with an [MQTT Explorer](https://mqtt-explorer.com/)

Add the MQTT thing for your vehicle to your openHAB MQTT thing configuration and replace *\$MY_VIN\$* with your real VIN:
```java
     //car connecttivity Skoda Epiq
    Thing topic Car01 "Car 01" @ "Garage" {
        Channels:
            // base topics
            Type string : state             "Status"            [ stateTopic="carconnectivity/0/garage/$MY_VIN$/state"]
            Type number : odo               "Kilometerstand"    [ stateTopic="carconnectivity/0/garage/$MY_VIN$/odometer"]
            Type string : vin               "VIN"               [ stateTopic="carconnectivity/0/garage/$MY_VIN$/vin"]
            Type string : manufacturer      "Hersteller"        [ stateTopic="carconnectivity/0/garage/$MY_VIN$/manufacturer"]
            Type string : name              "Name"              [ stateTopic="carconnectivity/0/garage/$MY_VIN$/name"]
            Type string : type              "Typ"               [ stateTopic="carconnectivity/0/garage/$MY_VIN$/type"]
            //drives topics
            Type number : total_range       "Reichweite"        [ stateTopic="carconnectivity/0/garage/$MY_VIN$/drives/total_range"]
            Type number : battery_level     "Batterie Level"    [ stateTopic="carconnectivity/0/garage/$MY_VIN$/drives/primary/level"]
            Type number : range_full        "Reichweite voll"   [ stateTopic="carconnectivity/0/garage/$MY_VIN$/drives/primary/range_estimated_full"]
            //doors topics
            Type contact : doors_state      "Türen"             [ stateTopic="carconnectivity/0/garage/$MY_VIN$/doors/open_state", on="open", off="closed"]
            Type contact : doors_lock       "Schlösser"         [ stateTopic="carconnectivity/0/garage/$MY_VIN$/doors/lock_state", on="unlocked", off="locked"]
            Type contact : trunk_state      "Kofferraum"        [ stateTopic="carconnectivity/0/garage/$MY_VIN$/doors/trunk/open_state", on="open", off="closed"]
            Type contact : bonnet_state     "Motorhaube"        [ stateTopic="carconnectivity/0/garage/$MY_VIN$/doors/bonnet/open_state", on="open", off="closed"]
            //Windows topics
            Type contact : windows_state    "Fenster"           [ stateTopic="carconnectivity/0/garage/$MY_VIN$/windows/open_state", on="open", off="closed"]
            //Lights topics
            Type switch : lights            "Licht"             [ stateTopic="carconnectivity/0/garage/$MY_VIN$/lights/light_state" ,on="on", off="off"]
            //position topics
            Type number : latitude          "Latitude"          [ stateTopic="carconnectivity/0/garage/$MY_VIN$/position/latitude"]
            Type number : longitude         "Longitude"         [ stateTopic="carconnectivity/0/garage/$MY_VIN$/position/longitude"]
            Type string : position_type     "Positionstyp"      [ stateTopic="carconnectivity/0/garage/$MY_VIN$/position/position_type"]
            //Address topics
            Type string : street            "Straße"            [ stateTopic="carconnectivity/0/garage/$MY_VIN$/position/position_location/road"]
            Type string : house_number      "Hausnummer"        [ stateTopic="carconnectivity/0/garage/$MY_VIN$/position/position_location/house_number"]
            Type string : city              "Stadt"             [ stateTopic="carconnectivity/0/garage/$MY_VIN$/position/position_location/city"]
            Type string : postal_code       "Postleitzahl"      [ stateTopic="carconnectivity/0/garage/$MY_VIN$/position/position_location/postcode"]
            Type string : country           "Land"              [ stateTopic="carconnectivity/0/garage/$MY_VIN$/position/position_location/country"]
            Type string : position          "Position"          [ stateTopic="carconnectivity/0/garage/$MY_VIN$/position/position_location/display_name"]
            //Charging topics
            Type string : charging_state    "Ladestatus"        [ stateTopic="carconnectivity/0/garage/$MY_VIN$/charging/state"]
            Type string : connector_state   "Anschlussstatus"   [ stateTopic="carconnectivity/0/garage/$MY_VIN$/charging/connector/connection_state"]
            Type string : connector_lock    "Anschlusslock"     [ stateTopic="carconnectivity/0/garage/$MY_VIN$/charging/connector/lock_state"]
            Type string : power             "External power"    [ stateTopic="carconnectivity/0/garage/$MY_VIN$/charging/power"]
            //climatization topics
            Type string : clima_state       "Klimatisierung"    [ stateTopic="carconnectivity/0/garage/$MY_VIN$/climatization/state"]
            Type number : clima_temp        "Klima Zieltemp."   [ stateTopic="carconnectivity/0/garage/$MY_VIN$/climatization/settings/target_temperature"]
            //window heating topics
            Type switch : window_heating    "Fensterheizung"    [ stateTopic="carconnectivity/0/garage/$MY_VIN$/window_heating/heating_state"]
            Type switch : window_heat_front "Fensterheizung vorne"  [ stateTopic="carconnectivity/0/garage/$MY_VIN$/window_heating/front/heating_state"]
            Type switch : window_heat_rear  "Fensterheizung hinten" [ stateTopic="carconnectivity/0/garage/$MY_VIN$/window_heating/rear/heating_state"]
    }

```
All the items for this MQTT channels you can find in the file

```bash
/etc/openhab/items/car.items
```

```java
// base topics
String Car01_State "State [%s]" { channel="mqtt:topic:mosquitto:Car01:state" }
Number Car01_OdoMeter "Odo [%.1f km]" {channel="mqtt:topic:mosquitto:Car01:odo"}
String Car01_Vin "VIN [%s]" {channel="mqtt:topic:mosquitto:Car01:vin"}
String Car01_Manufacturer "Hersteller [%s]" {channel="mqtt:topic:mosquitto:Car01:manufacturer"}
String Car01_Name "Name [%s]" {channel="mqtt:topic:mosquitto:Car01:name"}
String Car01_Type "Typ [%s]" {channel="mqtt:topic:mosquitto:Car01:type"}
// drives topics
Number Car01_Total_range "Reichweite [%.1f km]" {channel="mqtt:topic:mosquitto:Car01:total_range"}
Number Car01_battery_level "Batterie Level [%.0f %%]" {channel="mqtt:topic:mosquitto:Car01:battery_level"}
Number Car01_range_full "Reichweite voll [%.1f km]" {channel="mqtt:topic:mosquitto:Car01:range_full"}
// doors topics
Contact Car01_doors_state "Türen [%s]" {channel="mqtt:topic:mosquitto:Car01:doors_state"}
Contact Car01_doors_lock "Schlösser [%s]" {channel="mqtt:topic:mosquitto:Car01:doors_lock"}
Contact Car01_trunk_state "Kofferraum [%s]" {channel="mqtt:topic:mosquitto:Car01:trunk_state"}
Contact Car01_bonnet_state "Motorhaube [%s]" {channel="mqtt:topic:mosquitto:Car01:bonnet_state"}
// windows topics
Contact Car01_windows_state "Fenster [%s]" {channel="mqtt:topic:mosquitto:Car01:windows_state"}
//lights topics
Switch Car01_lights "Licht [%s]" {channel="mqtt:topic:mosquitto:Car01:lights"}
// position topics
Number Car01_Longitude  "Position Longitude [%f]" { channel="mqtt:topic:mosquitto:Car01:longitude" }
Number Car01_Latitude  "Position Latitude [%f]" { channel="mqtt:topic:mosquitto:Car01:latitude" }
Location Car01_Location "Car Location"
String Car01_Possition_type "Position type [%s]" {channel="mqtt:topic:mosquitto:Car01:position_type"}
String Car01_Position "Position [%s]" {channel="mqtt:topic:mosquitto:Car01:position"}
//Address topics
String Car01_Street "Straße [%s]" {channel="mqtt:topic:mosquitto:Car01:street"}
String Car01_House_number "Hausnummer [%s]" {channel="mqtt:topic:mosquitto:Car01:house_number"}
String Car01_City "Stadt [%s]" {channel="mqtt:topic:mosquitto:Car01:city"}
String Car01_Postal_code "Postleitzahl [%s]" {channel="mqtt:topic:mosquitto:Car01:postal_code"}
String Car01_Country "Land [%s]" {channel="mqtt:topic:mosquitto:Car01:country"}
// charging topics
String Car01_charging_state "Chargimg state [%s]" { channel="mqtt:topic:mosquitto:Car01:charging_state" }
String Car01_connector_state "Connector state [%s]" { channel="mqtt:topic:mosquitto:Car01:connector_state" }
String Car01_connector_lock "Connector locked [%s]" { channel="mqtt:topic:mosquitto:Car01:connector_lock" }
Number Car01_power "External power [%.1f W]" { channel="mqtt:topic:mosquitto:Car01:power" }
// climatization topics
String Car01_clima_state "Climatization state [%s]" { channel="mqtt:topic:mosquitto:Car01:clima_state" }
Number Car01_clima_temp "Climatization target temp. [%.1f °C]" { channel="mqtt:topic:mosquitto:Car01:clima_temp" }
// window heating topics
Switch Car01_window_heating "Window heating [%s]" { channel="mqtt:topic:mosquitto:Car01:window_heating" }
Switch Car01_window_heat_front "Window heating front [%s]" { channel="mqtt:topic:mosquitto:Car01:window_heat_front" }
Switch Car01_window_heat_rear "Window heating rear [%s]" { channel="mqtt:topic:mosquitto:Car01:window_heat_rear" }
```

You may notice that the item *Car01_Location* is not mapped to an MQTT channel. This is because the location data is shared in two separate channles for Latitude and longitude. You need to create a rule to build an openHAB *location* item out of it:

```java
rule "location change"
when
        Item Car01_Latitude received update or
        Item Car01_Longitude received update
then

    if( (Car01_Latitude.state != NULL) && (Car01_Longitude.state != NULL) ) {
        sendCommand(Car01_Location, new PointType(Car01_Latitude.state.toString() +","+ Car01_Longitude.state.toString()))
    }
end
```
