### Changelog
- PMMP 1.1dev (no API version) - Introduced
- NC 1.1.0dev (1.0.2dev, API 12.1) deprecated [[BanAPI::cmdWhitelist | BanAPI#deprecated-cmdwhitelistcmd]]  

API to ban, kick players, and check their statuses.

## Functions

### `isOp(username)`
* <b>Description:</b> Checks is player op or not
* <b>Return:</b> true if the player is op, false otherwise.
* <b>Arguments:</b>
  * **mixed** `username` - username to check. Must be a string.

### `isBanned(username)`
* <b>Description:</b> Checks is player banned or not
* <b>Return:</b> true if the player is banned, false otherwise.
* <b>Arguments:</b>
  * **mixed** `username` - username to check. Must be a string.

### `isIPBanned(ip)`
* <b>Description:</b> Checks is ip banned or not
* <b>Return:</b> true if ip is banned, false otherwise.
* <b>Arguments:</b>
  * **mixed** `ip` - ip to check. Must be a string.

### `inWhitelist(username)`
* <b>Description:</b> Checks is player whitelisted or not
* <b>Return:</b> true if the player is whitelisted, false otherwise.
* <b>Arguments:</b>
  * **mixed** `username` - username to check. Must be a string.


### `ban(username)`
* <b>Description:</b> Ban a player.
* <b>Return:</b> nothing
* <b>Arguments:</b>
  * **mixed** `username` - username to ban. Must be a string.

### `pardon(username)`
* <b>Description:</b> Unban a player.
* <b>Return:</b> nothing
* <b>Arguments:</b>
  * **mixed** `username` - username to unban. Must be a string.

### `kick(username, reason="No Reason")`
* <b>Description:</b> Kick a player.
* <b>Return:</b> nothing
* <b>Arguments:</b>
  * **mixed** `username` - username to kick. Must be a string.
  * **mixed** `reason` - kick reason. Must be a string.

### `banIP(ip)`
* <b>Description:</b> Ban ip address.
* <b>Return:</b> nothing
* <b>Arguments:</b>
  * **mixed** `ip` - ip to ban. Must be a string.

### `pardonIP(ip)`
* <b>Description:</b> Unban ip address.
* <b>Return:</b> nothing
* <b>Arguments:</b>
  * **mixed** `ip` - ip to ban. Must be a string.

### **Deprecated** `cmdWhitelist(cmd)`
* <b>Description:</b> Use [[ConsoleAPI::cmdWhitelist|ConsoleAPI#cmdWhitelistcmd]]. 
* <b>Return:</b> nothing
* <b>Arguments:</b>
  * **mixed** `cmd` - Name of the command. Must be a string.
