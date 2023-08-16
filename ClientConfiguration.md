# Client Configuration
This is a list of available client options, which can be configured in `<path to UberStrike>\UberStrike_Data\Paradise.Settings.Client.xml`.  
You should only ever need to edit this config file if you intend to play on any server other than the official Paradise server(s), or if you decide to disable Discord Rich Presence or automatic updates.

**Key**                   | **Type**  | **Default**                                  | **Description**
---                       | ---       | ---                                          | ---
EnableDiscordRichPresence | `bool`    | `true`                                       | Toggles [Discord Rich Presence](https://github.com/festivaldev/Paradise/wiki/ClientDiscordRPC) integration within UberStrike.
WebServiceBaseUrl         | `string`  | `https://paradise.festival.tf:5053/2.0/`     | The URL for the client to connect to the Web Services.<br>If connecting to a server other than `localhost`, you need to enter its IP or FQDN, followed by the port and the API Level.<br><ul><li>`1.0.1 → 4.3.8/4.3.9`</li><li>`1.0.2 → 4.3.10.1`</li><li>`2.0 → 4.7.1`</li></ul>
WebServicePrefix          | `string`  | `UberStrike.DataCenter.WebService.CWS.`      | The prefix used for web service names.
WebServiceSuffix          | `string`  | `Contract.svc`                               | The suffix used for web service names.
ImagePath                 | `string`  | `https://paradise.festival.tf:5054/images/`  | The URL for the client to download map thumbnails and server flags.<br>If connecting to a server other than `localhost`, you need to enter its IP or FQDN, followed by the port.
AutoUpdates               | `bool`    | `true`                                       | Used for enabling/disabling automatic updates. If `false`, a message will remind players that updates are currently disabled.
UpdateChannel             | `string`  | `Stable`<sup>1</sup>                         | The channel to check for updates. If an invalid channel is specified, `Stable` will be used instead.
UpdateUrl                 | `string`  | `https://paradise.festival.tf:5054/updates/` | The URL for the client to download updates from, usually the same host as `ImagePath` but with `/updates` appended.<br>If connecting to a server other than `localhost`, you need to enter its IP or FQDN, followed by the port and the path to be used for updates.

<details>
    <summary>
        <sup>[1]</sup>
        Allowed values for <code>UpdateChannel</code>
    </summary>
    <ul>
        <li><code>Stable</code></li>
        <li><code>Beta</code></li>
    </ul>
</details>
        