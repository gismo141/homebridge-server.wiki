Add the following platform to your Homebridge `config.json`.

```JSON
{
    "platform": "Server",
    "port"    : 8765,
    "name"    : "Homebridge Server",
    "log"     : "<PATH_TO_YOUR_LOG_FILE>",
    "restart" : "<COMMAND_TO_EXECUTE>"
}
```

Depending on the way you're executing homebridge, you can adapt the configuration.

See [Usage](https://github.com/gismo141/homebridge-server/wiki/Usage) on how to use the Log-file.

# Disclaimer

If you want to start homebridge as a service, for example on every boot, see [Running Homebridge on Bootup](https://github.com/nfarina/homebridge/wiki/Running-HomeBridge-on-a-Raspberry-Pi#running-homebridge-on-bootup).
