# Commands

The following is a list of commands you can execute in the Web Services console, the ingame lobby chat, or (if enabled) the Discord channel linked for chat integration.

> :information_source: The minimum required rank of each command is only used if the command is executed from outside the Web Services console.

Some commands take a username as a parameter. Usernames are case-insensitive and can be just a part of a player's name (like `exam` for `ExamplePlayer`). Be sure to run critical commands with usernames as precisely as possible. You may not want to ban an innocent player by accident.

- [`ban`](#ban)
- [`database`](#database)
- [`deop`](#deop)
- [`inventory`](#inventory)
- [`op`](#op)
- [`players`](#players)
- [`rooms`](#rooms)
- [`server`](#server)
- [`service`](#service)
- [`unban`](#unban)
- [`wallet`](#wallet)
- [`xp`](#xp)

## `ban`
Bans a player for a specified duration.

<table>
    <tr>
        <td>Aliases</td>
        <td>-</td>
    </tr>
    <tr>
        <td>Minimum Rank</td>
        <td><code>Moderator</code></td>
    </tr>
</table>

### Usage
```
ban <name> <duration> <reason>
```

The player with the username `name` will be banned for `duration` minutes. If `duration` is 0, the player will be permanently banned. If `reason` is specified, it will be shown on the player's screen, alongside when the ban will expire. The player will also be disconnected from any Realtime server immediately.

## `database`
Controls the LiteDB database instance.

<table>
    <tr>
        <td>Aliases</td>
        <td><code>db</code></td>
    </tr>
    <tr>
        <td>Minimum Rank</td>
        <td><code>Admin</code></td>
    </tr>
</table>

### Usage

```
database close
```

Saves the database and closes the instance. The database can only be closed if it's already open. If you need to access the database using LiteDB Studio, you need to close the database first. Otherwise you will get an error that the database is currently in use. 

---

```
database open
```

Opens a new database instance. The database can only be opened if it's not currently opened. If you connected to the database using LiteDB Studio, you need to disconnect from it first. Otherwise you will get an error that the database is currently in use.

---

```
database reload
```

Reloads the current database instance.

## `deop`
Resets a user's permission level.

<table>
    <tr>
        <td>Aliases</td>
        <td>-</td>
    </tr>
    <tr>
        <td>Minimum Rank</td>
        <td><code>Admin</code></td>
    </tr>
</table>

### Usage

```
deop <name>
```

If a player's current permission level is any other than `Default`, it will be reset to `Default` again. While the player might still see ingame functionality that came with the previous permission level, these features will no longer work for the player. The next time this player launches the game, all visual hints of this extended functionality will be gone.

## `inventory`
Adds or removes items from a player's inventory.

<table>
    <tr>
        <td>Aliases</td>
        <td><code>inv</code></td>
    </tr>
    <tr>
        <td>Minimum Rank</td>
        <td><code>SeniorModerator</code></td>
    </tr>
</table>

### Usage

```
inventory give <name> <item>
```

An item with the ID `item` will be added to the inventory of player `name`. Players currently ingame will need to click "Refresh" in the shop or relaunch their game to see the changes.

---

```
inventory give <name> <item>
```

An item with the ID `item` will be added to the inventory of player `name` if it's not in their inventory already.  
Players currently ingame will need to click "Refresh" in the shop or relaunch their game to see the changes.

---

```
inventory take <name> <item>
```

An item with the ID `item` will be removed from the inventory of player `name` if it's currently in their inventory. If they have it in the current loadout, the item will be removed from there too.  
Players currently ingame will need to click "Refresh" in the shop or relaunch their game to see the changes.

---

```
inventory set <name> <slot> <item>
```

Sets a specific slot `slot` to an item with the ID `item` in the inventory of player `name`. The item to be set must be in the inventory of player `name`.
Players currently ingame will need to click "Refresh" in the shop or relaunch their game to see the changes.

<details>
    <summary>Inventory Slots</summary>
    <table>
        <tr>
            <td>Boots</td>
        </tr>
        <tr>
            <td>Face</td>
        </tr>
        <tr>
            <td>FunctionalItem1</td>
        </tr>
        <tr>
            <td>FunctionalItem2</td>
        </tr>
        <tr>
            <td>FunctionalItem3</td>
        </tr>
        <tr>
            <td>Gloves</td>
        </tr>
        <tr>
            <td>Head</td>
        </tr>
        <tr>
            <td>LowerBody</td>
        </tr>
        <tr>
            <td>MeleeWeapon</td>
        </tr>
        <tr>
            <td>QuickItem1</td>
        </tr>
        <tr>
            <td>QuickItem2</td>
        </tr>
        <tr>
            <td>QuickItem3</td>
        </tr>
        <tr>
            <td>UpperBody</td>
        </tr>
        <tr>
            <td>Weapon1</td>
        </tr>
        <tr>
            <td>Weapon2</td>
        </tr>
        <tr>
            <td>Weapon3</td>
        </tr>
        <tr>
            <td>Webbing</td>
        </tr>
    </table>
</details>

## `op`
Sets a user's permission level.

<table>
    <tr>
        <td>Aliases</td>
        <td>-</td>
    </tr>
    <tr>
        <td>Minimum Rank</td>
        <td><code>Admin</code></td>
    </tr>
</table>

<details>
    <summary>Valid permission levels</summary>
    <table>
        <tr>
            <td>Default</td>
            <td><code>0</code></td>
        </tr>
        <tr>
            <td>QA</td>
            <td><code>3</code></td>
        </tr>
        <tr>
            <td>Moderator</td>
            <td><code>4</code></td>
        </tr>
        <tr>
            <td>SeniorQA</td>
            <td><code>6</code></td>
        </tr>
        <tr>
            <td>SeniorModerator</td>
            <td><code>7</code></td>
        </tr>
        <tr>
            <td>Admin</td>
            <td><code>10</code></td>
        </tr>
    </table>
</details>

### Usage

```
op <name> <level>
```

Sets a player's current permission level to a higher or lower level. To reset their permissions to default, use the `deop` command instead. Players will need to relaunch their game to get access to extended ingame functionality (such as the "Moderate" menu).

## `players`
Lists players.

<table>
    <tr>
        <td>Aliases</td>
        <td>-</td>
    </tr>
    <tr>
        <td>Minimum Rank</td>
        <td><code>Moderator</code></td>
    </tr>
</table>

### Usage

```
players list
```

Lists players that are currently online.

---

```
players list-all
```

Lists all known players.

---

```
players search <pattern>
```

Searches a player by name, Cmid or Steam ID. Partial matches are supported. Search patterns must contain at least 3 characters.

## `rooms`
List and manage game rooms.

<table>
    <tr>
        <td>Aliases</td>
        <td>-</td>
    </tr>
    <tr>
        <td>Minimum Rank</td>
        <td><code>Moderator</code></td>
    </tr>
</table>

### Usage

```
rooms list
```

List all rooms that are currently open.

---

```
rooms close <roomId>
```

Closes an open room `roomId` if it exists.

## `server`
Manage server credentials.

<table>
    <tr>
        <td>Aliases</td>
        <td>-</td>
    </tr>
    <tr>
        <td>Minimum Rank</td>
        <td><code>Admin</code></td>
    </tr>
</table>

### Usage

```
server generate
```

Generates credentials for a new server. Required if you want to have a multi-server setup. See [[Setting up Multi-Server|ServerMultiServerSetup]] for more information.

## `service`
Allows starting and stopping of services.

<table>
    <tr>
        <td>Aliases</td>
        <td><code>svc</code></td>
    </tr>
    <tr>
        <td>Minimum Rank</td>
        <td><code>Admin</code></td>
    </tr>
</table>

### Usage

```
service status
```

Display the current status of all known services.

---

```
service start <name>
```

Attempts to start a service named `name`.

---

```
service stop <name>
```

Stops a service named `name`.

---

```
service restart <name>
```

Restarts a service named `name`.

---

```
service start-all
```

Attempts to start all known services.

---

```
service stop-all
```

Stops all known services.

---

```
service restart-all
```

Restarts all known services.

## `unban`
Unbans a player.

<table>
    <tr>
        <td>Aliases</td>
        <td>-</td>
    </tr>
    <tr>
        <td>Minimum Rank</td>
        <td><code>Moderator</code></td>
    </tr>
</table>

### Usage

```
unban <name>
```

If a player with the username `name` is currently banned (that is, the ban expiry time is still in the future), the ban will be removed from the database and the player can connect to the server again.

## `wallet`
Manages credits and points in a player's wallet.

<table>
    <tr>
        <td>Aliases</td>
        <td>-</td>
    </tr>
    <tr>
        <td>Minimum Rank</td>
        <td><code>Moderator</code></td>
    </tr>
</table>

### Usage
#### Wallet Info

```
wallet info <name>
```

Shows the current status of a player's wallet.

#### Credits

> :information_source: Credits are the ex-premium currency that players could only earn by spending real money (or, in earlier versions of UberStrike, watching ads)

```
wallet credits add <name> <amount>
```

`amount` credits will be added to the wallet of the player with the username `name`.

---

```
wallet credits remove <name> <amount>
```

`amount` credits will be removed from the wallet of the player with the username `name`.

#### Points

> :information_source: Points are the common ingame currency players can receive by playing.

```
wallet points add <name> <amount>
```

`amount` points will be added to the wallet of the player with the username `name`.

---

```
wallet points remove <name> <amount>
```

`amount` points will be removed from the wallet of the player with the username `name`.

## `xp`
Increases or decreases a player's level.

<table>
    <tr>
        <td>Aliases</td>
        <td>-</td>
    </tr>
    <tr>
        <td>Minimum Rank</td>
        <td><code>Moderator</code></td>
    </tr>
</table>

### Usage

```
xp give <name> <amount>
```

Adds the specified amount of experience to increase a player's level.  
Players currently ingame will need to finish a game round or relaunch their game to see the changes.

---

```
xp take <name> <amount>
```

Removes the specified amount of experience to decrease a player's level.  
Players currently ingame will need to finish a game round or relaunch their game to see the changes.