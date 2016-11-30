The Node-Server responds to GET and POST requests via URL-scheme. Therefore it is very easy to build your own app and communicate with the server.

At the moment, only very easy manipulations are accessible via the API.

## Save Main Bridge Settings

```Bash
POST /saveBridgeSettingsbridgeName=%s&bridgeUserName=%s&bridgePin=%s
```

This instructs the server to save the given strings in the JSON-config. No validation is made in this stage. The server instructs the user to restart its Homebridge-service.

During the start-process the Homebridge-service verifies the `config.json` and quits with a message if an error occured.

## Get the Adding a Platform Page

```Bash
GET /addPlatform
```

This asks for the mask to add a platform and the server responds with a webpage, containing a textfield to enter the JSON-string and two buttons (`Add` and `Cancel`).

## Get the Adding an Accessory Page

```Bash
GET /addAccessory
```

This asks for the mask to add an accessory and the server responds with a webpage, containing a textfield to enter the JSON-string and two buttons (`Add` and `Cancel`).

## Directly add a Platform

```Bash
POST /savePlatformSettingsPlatformToAdd=%s
```

This adds the given JSON-string in the platform-part of the config. The server validates the String if it is valid JSON. If not it responds with a banner and the given JSON indicating that the process was not succcessful:

```HTML
<div class='alert alert-danger alert-dismissible fade in out'><a href='/addAccessory' class='close' data-dismiss='alert'>&times;</a><strong>Error!</strong> Invalid JSON-entry detected. Please verify your input!</div>
```

## Directly add an Accessory

```Bash
POST /saveAccessorySettingsAccessoryToAdd=%s
```

This adds the given JSON-string in the accessory-part of the config. The server validates the String if it is valid JSON. If not it responds with a banner and the given JSON indicating that the process was not succcessful:

```HTML
<div class='alert alert-danger alert-dismissible fade in out'><a href='/addAccessory' class='close' data-dismiss='alert'>&times;</a><strong>Error!</strong> Invalid JSON-entry detected. Please verify your input!</div>
```

## Remove a given Platform

```Bash
GET /removePlatform%i
```

This removes the platform given by the ID. The ID is, at the moment, only the number of platforms in the order of the JSON-file and starts with 0. 

## Remove a given Accessory

```Bash
GET /removeAccessory%i
```

This removes the accessory given by the ID. The ID is, at the moment, only the number of accessories in the order of the JSON-file and starts with 0. 
## Create a Backup of your Configuration

```Bash
GET /createBackup
```

This saves a copy of the `config.json` in the same folder just by adding an extension so the backup file is called `config.json.bak`.

## Show the Log of Homebridge

```Bash
GET /showLog
```

This reads the log-file (setup in the `config.json`) and shows it in a `<code>...</code>`-block on the webpage.

## Reboot your System to make changes active

```Bash
GET /reboot
```

This reboots the system that runs the homebridge-instance. At the moment it calls:

```Bash
sudo reboot
```