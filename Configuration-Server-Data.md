# Server Configuration: Web Service Data

This is an overview of available Web Service data configuration options. The Web Service data controls which maps are available to play, which items are available in the shop, or which servers a client can connect to.  
These files are simple JSON files, located in `<path to Paradise.WebServices>\Data` (or `<path to Paradise.WebServices>\Data\Legacy` when using Paradise for legacy game versions).

If you change any of these files, the `ApplicationWebService` needs to be restarted and any clients must reconnect.

## ApplicationConfiguration.json

This file controls the rewards at the end of each round, as well as available levels. UberStrike used to have a cap at level 80, however for the sake of science we increased that to 100.  
The required XP to reach a new level is also based on numbers from GTA Online, again for the sake of science.

If you are playing on official Paradise server(s), levels are just cosmetic, as items in the shop are not bound to a minimum level.

| Key | Type | Default | Description |
|---|---|---|---|
| MaxLevel | Number | `100` | Defines the maximum level a player can reach. Vanilla UberStrike is capped at level 80. |
| XpRequiredPerLevel | Dictionary&lt;string, Number&gt; | [GTA Online values](https://gta.fandom.com/wiki/Rank#Ranks_1-120)<br>(you may need to click "Expand") | A dictionary of levels and the respective amount of XP to reach it. |
| PointsBaseLoser | Number | `16` | Amount of received points when **loosing** a round. |
| PointsPerMinuteLoser | Number | `32` | Amount of received points for every minute played when **loosing** a round. |
| PointsBaseWinner | Number | `50` | Amount of received points when **winning** a round. |
| PointsPerMinuteWinner | Number | `100` | Amount of received points for every minute played when **winning** a round. |
| PointsHeadshot | Number | `15` | Points for every headshot. |
| PointsNutshot | Number | `25` | Points for every nutshot. |
| PointsSmackdown | Number | `20` | Points for every smackdown (melee kill). |
| PointsKill | Number | `50` | Points for every regular kill. |
| XpBaseLoser | Number | `16` | Amount of received XP when **loosing** a round. |
| XpPerMinuteLoser | Number | `32` | Amount of received XP for every minute played when **loosing** a round. |
| XpBaseWinner | Number | `50` | Amount of received XP when **winning** a round. |
| XpPerMinuteWinner | Number | `100` | Amount of received XP for every minute played when **winning** a round. |
| XpHeadshot | Number | `15` | XP for every headshot. |
| XpNutshot | Number | `25` | XP for every nutshot. |
| XpSmackdown | Number | `20` | XP for every smackdown (melee kill). |
| XpKill | Number | `50` | XP for every regular kill. |

## ApplicationData.json

With this file, you can control which servers a client can connect to.

| Key | Type | Default | Description |
|---|---|---|---|
| CommServer | Dictionary | See [CommServer](#commserver) | Defines the server for realtime communication (chat and notifications about new mails). |
| GameServer | Array&lt;Dictionary&gt; | See [GameServer](#gameserver) | Defines a list of game servers players can create matches on. |
| IsEnabled | Bool | `true` | Used for checking a client's version, but currently unused in Paradise. |
| WarnPlayer | Bool | `false` | Dito. |
| EncryptionInitVector | String | `aaaabbbbccccdddd` | Init vector used for encrypting client-server messages using Rijndael. Unused in Paradise without legacy support. |
| EncryptionPassPhrase | String | `voJRIh4LEA/lnk19/HucN9qywkxsYNHHE5H410vTRrw=` | Passprahse used for Rijndael encryption. |

*Note: The encryption strings above are not actually used in official Paradise Server(s).*

### CommServer
| Key | Type | Default | Description |
|---|---|---|---|
| IP | String | `localhost` | The IP of a Paradise CommServer used for realtime chat. FQDNs and IP addresses are supported. |
| Port | Number | `5055` | The port to connect to. |
| UsageType | Number | `6` | A server's usage type. Always `6` for CommServers.<br>`None = 0, All = 1, Mobile = 2, CommServer = 6` |


### GameServer
| Key | Type | Default | Description |
|---|---|---|---|
| IP | String | `localhost` | The IP of a Paradise Game Server used playing actual games. FQDNs and IP addresses are supported. |
| Port | Number | `5056` | The port to connect to. |
| Name | String | `Test` | The GameServer's name. Prepending a [ISO-3166-1 alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) two-letter country code in brackets (like `[US]` or `[DE]`) allows you to set a server's country flag.<br>Supported flags can be found in `<path to Paradise.WebServices>\www\flags`. |
| PhotonId | Number | `5982379` | A unique identifier used to differentiate multiple Photon servers. If you serve multiple game servers, every server **must** have a unique PhotonId! |
| MinLatency | Number | `100` | The minimum latency a server has, used for sorting in the server browser. |
| Region | Number | `1` | The region of a Paradise Game Server. Probably unused by the game.<br>`UsEast = 0, EuWest = 1, AsiaPacific = 2, UsWest = 3, SouthKorea = 4, Japan = 5` |
| UsageType | Number | `6` | A server's usage type. Always `1` for GameServers.<br>`None = 0, All = 1, Mobile = 2, CommServer = 6` |

### Example

```json
{
	"CommServer": {
		"IP": "localhost",
		"Port": 5055,
		"Region": 1,
		"UsageType": 6
	},
	"GameServers": [
		{
            "IP": "localhost",
            "Port": 5056,
            "Name": "Test",
			"PhotonId": 5982379,
            "MinLatency": 100,
			"Region": 1,
			"UsageType": 1
		}
	]
}
```

## Bundles.json

This file let's you specify bundles containing credits, points or even items. Since every item is free on official Paradise server(s), there is no use for this file other than for demo purposes.  
Keep in mind that when you set a price for a bundle, there will be no actual purchase made. The client however thinks that the purchase has been completed, and thus adds the bundle's contents to your account.

| Key | Type | Description |
|---|---|---|
| Id | Number | A bundle's unique identifier. |
| Name | String | A bundle's display name that is shown in the shop. |
| Description | String | The bundle's description text. |
| ImageUrl | String | A URL pointing to an image used for "lottery popups" (probably nonexistent in 4.7.1).<br>Recommended image size is 282x317. |
| IconUrl | String | A URL pointing to an image that is shown in the list of available bundles.<br>Recommended image size is 75x75. |
| USDPrice | Number | A decimal number representing the bundle's price. This is just visual and no actual money will be transferred to anyone<br>For bundles to appear in the list of available bundles, you **must** set a price (even if it's just 0.00) |
| Credits | Number | The amount of credits added to a player's wallet upon purchasing this bundle. |
| Points | Number | The amount of points added to a player's wallet upon purchasing this bundle. |
| BundleItemViews | Array | _No documentation available, please check back later._ |
| Availability | Array&lt;Number&gt; | A list of channels where this bundle will be available. As UberStrike 4.7.1 can only be played via Steam, the list must include `12` for the bundle to be visible.<br>`WebPortal = 0, WebFacebook = 1, WindowsStandalone = 4, MacAppStore = 5, OSXStandalone = 7, IPhone = 8, IPad = 9, Android = 10, Steam = 12` |

### Example

```json
[
	{
		"Id": 1,
		"Name": "Example Bundle",
        "Description": "This is an example bundle",
		"ImageUrl": "https://via.placeholder.com/150",
		"IconUrl": "https://via.placeholder.com/32",
		"USDPrice": 0.00,
		"Credits": 1,
		"Points": 1,
		"Availability": [ 12 ]
	}
]
```

## Maps.json

This file holds the definition for every map in the game, and the available options for each gamemode.

Also, huge thanks to [@jonaszadach](https://github.com/jonaszadach) for completing the missing map descriptions!

| Key | Type | Description |
|---|---|---|
| DisplayName | String | The map's display name, shown in "Explore Maps" or when selecting a map for a new match. |
| Description | String | The map's description, shown when selecting a map for a new match. You can put some map lore in here or just describe the map layout in general, it's up to you. |
| SceneName | String | The name of the scene to load when selecting this map. The scene name is the file name - not the name of a scene's root node - of a scene created using Unity. |
| MapId | Number | A unique internal identifier used by UberStrike to link maps to their respective definition. |
| Settings | Dictionary | A dictionary containing the gamemode-specific settings for a map, per gamemode (see [#gamemode-settings}) |

### Gamemode Settings

Each gamemode has it's own settings for each map. If a map doesn't include settings for a specific gamemode, the game creation screen will not allow you to start a game with this gamemode.  
Gamemode can either be `1` (Deathmatch), `2` (Team Deathmatch) or `3` (Team Elimination, currently unavailable).

| Key | Type | Default | Description |
|---|---|---|---|
| KillsMin | Number | `1` | The **minimum** number of kills for a player or team to win a round. |
| KillsMax | Number | `200` | The **maximum** number of kills for a player or team to win a round. |
| KillsCurrent | Number | `100` | The default amount of required kills to win a round. |
| PlayersMin | Number | `2` | The **minimum** number of players allowed to join a game. |
| PlayersMax | Number | `32` | The **maximum** number of player allowed to join a game. This value should not exceed the number of spawn points placed on a map. |
| PlayersCurrent | Number | `32` | The default number of players allowed to join a game. |
| TimeMin | Number | `60` (1 minute) | The **minimum** time (in seconds) a single round can last. |
| TimeMax | Number | `600` (10 minutes) | The **maximum** time (in seconds) a single round can last. |
| TimeCurrent | Number | `300` (5 minutes) | The default time (in seconds) a single round can last. |

### Example

```json
[
	{
		"DisplayName": "Example Map",
		"Description": "This is an example map. It has a floor, 4 walls and no ceiling so you can see the sky.",
		"SceneName": "ParadiseExampleMap",
		"MapId": 128,
		"Settings": {
			"1": {
				"KillsMin": 1,
				"KillsMax": 200,
				"KillsCurrent": 100,
				"PlayersMin": 2,
				"PlayersMax": 16,
				"PlayersCurrent": 16,
				"TimeMin": 60,
				"TimeMax": 600,
				"TimeCurrent": 300
			},
			"2": {
				"KillsMin": 1,
				"KillsMax": 200,
				"KillsCurrent": 100,
				"PlayersMin": 2,
				"PlayersMax": 16,
				"PlayersCurrent": 16,
				"TimeMin": 60,
				"TimeMax": 600,
				"TimeCurrent": 300
			},
			"3": {
				"KillsMin": 1,
				"KillsMax": 200,
				"KillsCurrent": 100,
				"PlayersMin": 2,
				"PlayersMax": 16,
				"PlayersCurrent": 16,
				"TimeMin": 60,
				"TimeMax": 600,
				"TimeCurrent": 300
			}
		}
	}
]
```