## Gardener - Microcontroller Plant Care System
DevTeam Project

### Short description:
Basically this is a project that aims to make a livable environment for our plants using microcontrollers and sensors.
Additionally there will be an easily accessible user interface that displays information about each plant.

### The workflow:
1. Sensors detects changes
2. Microcontroller processing and send to server
3. Central server display it on web
#
1. User make interaction on GUI
2. Server recognise it and send to the specific microcontroller
3. Arduino make changes with actuators.

### Sensors: 
Collect information about the plants like temperature, brightness, humidity and soil moisture. Our microcontroller(s) detects them, send it to a central server via Wifi module.

[Sensors](https://github.com/DevTeamSCH/gardener/wiki/sensors)

### Central SBC:
Provide a graphical user interface for us. That contains basic commands like "Water it". If we click on the button it sends a signal to either of Arduinos. Also RPI display the actual information about plants and updates it every couple of minutes.

### Actuators: 
They do the work instead of us. When a microcontroller recieve a signal it powers water pump or switch on/off leds.

[Actuators](https://github.com/DevTeamSCH/gardener/wiki/actuators)