Clone this repository (to `<PLUGIN_DOWNLOAD_FOLDER>` e.g.: `~/Developer/homebridge-server`)

```Bash
git clone https://github.com/gismo141/homebridge-server ~/Developer/homebridge-server
cd ~/Developer/homebridge-server
npm install
```

Adapt your configuration as shown in [Configuration](https://github.com/gismo141/homebridge-server/wiki/Configuration).
Adapt the call below and launch Homebridge:

```Bash
homebridge -D -U <HOMEBRIDGE_CONFIG_FOLDER> -P <PLUGIN_DOWNLOAD_FOLDER>
```

If you want to use the Log-preview, adapt the call accordingly:

```Bash
homebridge -D -U <HOMEBRIDGE_CONFIG_FOLDER> -P <PLUGIN_DOWNLOAD_FOLDER> > <HOMEBRIDGE_LOG_FILE> 2>&1 &
```

For the given example, the call could look like:

```Bash
homebridge -D -U ~/.homebridge -P ~/Developer/homebridge-server > ~/.homebridge/output.log 2>&1 &
```

After this command, you should be able to access the server on your local machine under `http://localhost:8765`.