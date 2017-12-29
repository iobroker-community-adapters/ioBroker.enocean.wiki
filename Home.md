# ioBroker EnOcean
## These pages describe the current state of the EnOcean implementation for ioBroker.

### Prerequisites
The current implementation is based on the Node-Enocean implementation and needs therefore Nodejs version 8 or higher.

### User interface
The serial port and timeout is configured in the admin view using the following mask:
<img src="https://github.com/Jey-Cee/ioBroker.enocean/wiki/images/enocean_options.png" width="500">

The "Devices" tab contains an over about the devices and devices can be added and deleted.
<img src="https://github.com/Jey-Cee/ioBroker.enocean/wiki/images/enocean_devices.png" width="500">

The "Add Device Dialog" is used to add device manually. The entries for EEP and "Description" are shown [here](https://github.com/Jey-Cee/ioBroker.enocean/wiki/Device-Configuration---EEP-and-Description) and have to be added as they are shown in the table.

<img src="https://github.com/Jey-Cee/ioBroker.enocean/wiki/images/enocean_devices_add.png" width="300">

### Devices configuration 
The devices are configured automatically or manually. Unfortunately the automatic detection doesn't work as expected and is not recommanded.

[Click here for an overview](https://github.com/Jey-Cee/ioBroker.enocean/wiki/Device-Configuration---EEP-and-Description)

