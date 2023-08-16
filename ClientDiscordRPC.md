# Discord Rich Presence
Paradise includes Discord Rich Presence integration for UberStrike. Rich Presence shows your current ingame activity in your Discord profile.  
Discord Rich Presence is fully optional and is only enabled if each of the following requirements are met:
* Discord is currently running
* `Paradise.Client.DiscordRPC.exe` is located in `<path to UberStrike>\UberStrike_Data\Plugins`
* `EnableDiscordRichPresence` is set to `true` in `Paradise.Settings.Client.xml`

## Possible Activities
Location                             | Displayed Text/Example                            | Shows Time Elapsed | Shows Time Remaining
---                                  | ---                                               | ---                | ---
Loading Screen<br>(Before Main Menu) | `Playing UberStrike`                              | No                 | No
Main Menu                            | `Main Menu`<br>`Home Screen`                      | No                 | No
Server Browser                       | `Main Menu`<br>`Browsing Servers`                 | No                 | No
Player Statistics                    | `Main Menu`<br>`Looking at Statistics`            | No                 | No
Shop                                 | `Main Menu`<br>`Buying Gear`                      | No                 | No
Inbox                                | `Main Menu`<br>`Reading Inbox Messages`           | No                 | No
Clan                                 | `Main Menu`<br>`Messaging Clan Members`           | No                 | No
Explore Maps                         | `Main Menu`<br>`Exploring Maps`                   | No                 | No
Lobby Chat                           | `Main Menu`<br>`Chatting with Players`            | No                 | No
Training                             | `Training`<br>`Gideon's Tower`<br>`00:34 elapsed` | Yes                | No

While playing a match, there are different activities depending on the current match state:

Game State                | Displayed Text/Example                                                                    | Shows Time Elapsed | Shows Time Remaining
---                       | ---                                                                                       | ---                | ---
Pregame Loadout           | `Deathmatch - The Warehouse`<br>`Selecting loadout`                                       | No                 | No
Waiting for Players       | `Team Elimination - Apex Twin`<br>`Waiting for players`                                   | No                 | No
Match Countdown           | `Team Deathmatch - Spaceport Alpha`<br>`Waiting for round to start`                       | No                 | No
Match Running<sup>1</sup> | `Deathmatch - Temple of the Raven`<br>`Playing - 8 kill(s) remaining`<br>`7:23 remaining` | No                 | Yes
Match Ended               | `Team Elimination - Aqualab Research Hub`<br>`Round ended`                                | No                 | No
Round Statistics          | `Team Deathmatch - SuperPRISM Reactor`<br>`Viewing round statistics`                      | No                 | No

<sup>[1]</sup> A button to join the game is displayed below the current activity.