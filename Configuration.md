Add the following platform to your Homebridge `config.json`, whereas the `<PATH_TO_YOUR_LOG_FILE>` means the path where homebridge stores its log.
This can either be set up by the script you're calling on boot or, by the call you issue to launch homebridge.
See [Usage](#usage) for further information.


```JSON
{
    "platform": "Server",
    "port": 8765,
    "name": "Homebridge Server",
    "log" : "<PATH_TO_YOUR_LOG_FILE>"
}
```

See [Usage](https://github.com/gismo141/homebridge-server/wiki/Usage) on how to use the Log-file.

# Disclaimer

If you want to start homebridge as a service, for example on every boot, see [Running Homebridge on Bootup](https://github.com/nfarina/homebridge/wiki/Running-HomeBridge-on-a-Raspberry-Pi#running-homebridge-on-bootup).