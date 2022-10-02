# Client Configuration
This is a list of available client options, which can be configured in `<path to UberStrike>\UberStrike_Data\Paradise.Settings.Client.xml`.  
You should only ever need to edit this config file if you intend to play on any server other than the official Paradise server(s).

| Key | Type | Default | Description |
|---|---|---|---|
| WebServiceBaseUrl | String | `https://localhost:8080/2.0/` | The URL for the client to connect to the Web Services. If connecting to a server other than `localhost`, you need to enter its IP or FQDN, followed by the port and the API Version (`2.0` for UberStrike 4.7.1, `1.0.1` for [[legacy versions|Legacy-Support]]) |
| WebServicePrefix | String | `UberStrike.DataCenter.WebService.CWS.` | The prefix used for web service names. |
| WebServiceSuffix | String | `Contract.svc` | The suffix used for web service names. |
| ImagePath | String | `https://localhost:8081/images` | The URL for the client to download map thumbnails and server flags. If connecting to a server other than `localhost`, you need to enter its IP or FQDN, followed by the port. |
| AutoUpdates | Boolean | `true` | Can be used for disabling automatic updates. If updates are disabled, a message will remind players that updates are currently disabled. |
| UpdateChannel | String | `Stable` | The channel to check for updates. `Stable` is the current public release, while `Beta` is used for bleeding edge development builds. If an invalid channel is specified, a fallback channel will be used (usually the same as `Stable`). |
| UpdateUrl | String | `https://localhost:8081/updates` | The URL for the client to download updates from, usually the same address as the File Server but with `/updates` appended. If connecting to a server other than `localhost`, you need to enter its IP or FQDN, followed by the port and the path to be used for updates. |