Depending on your configuration you need to adapt the call!
The basic structure is:

```Bash
homebridge -D -U <HOMEBRIDGE_CONFIG_FOLDER>
```

so using the above example:

```Bash
homebridge -D -U ~/.homebridge
```

After this command, you should be able to access the server on your local machine under `http://localhost:8765`.

# Log-File

To enable the plugin to show you the log, you have to put this file-path into your config, whereas `<HOMEBRIDGE_LOG_FILE>` should match in the `config.json` and in the call.
Launch Homebridge via:

```Bash
homebridge -D -U <HOMEBRIDGE_CONFIG_FOLDER> > <HOMEBRIDGE_LOG_FILE> 2>&1 &
```

If you want to use e.g. `/home/pi/.homebridge/output.log` as `<HOMEBRIDGE_LOG_FILE>` the config will be:

```JSON
{
    "platform": "Server",
    "port": 8765,
    "name": "Homebridge Server",
    "log" : "/home/pi/.homebridge/output.log"
}
```

and the call will be:

```Bash
homebridge -D -U /home/pi/.homebridge > /home/pi/.homebridge/output.log 2>&1 &
```

By issueing the above command, the output of Homebridge will be written to the file `/home/pi/.homebridge/output.log` and you should be able to view it in your browser by clicking on the Log-Button on the webpage.