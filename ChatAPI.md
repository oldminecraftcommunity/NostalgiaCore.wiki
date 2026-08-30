### Changelog
- PMMP (No API version) - Introduced
- NC 1.0.0 (API 12) - [[ChatAPI::broadcast|ChatAPI#broadcastmessage]] will also send message through discord webhook

API for sending chat messages.

## Functions
### `broadcast(message)`
* <b>Description:</b> Sends message to all players and discord(if enabled)
* <b>Return:</b> nothing
* <b>Arguments:</b>
  * **mixed** `message` - message to send. Must be a string.

### `send(owner, text, whitelist=false, blacklist=false)`
* <b>Description:</b> Send message to others
* <b>Return:</b> nothing
* <b>Arguments:</b>
  * **mixed** `owner` - owner of the message. Must be string, instance of Player or `false`. Using `false` as value makes it send message without additional formatting.
  * **mixed** `text` - message to send.
  * **mixed** `whitelist` - must be `false` or string[]. Considers all players to be whitelisted if false.
  * **mixed** `blacklist` - must be `false` or string[]. Considers no players to be blacklisted if false.

### `sendTo(owner, text, player)`
* <b>Description:</b> Send message to someone
* <b>Return:</b> nothing
* <b>Arguments:</b>
  * **mixed** `owner` - owner of the message. Must be string, instance of Player or `false`. Using `false` as value makes it send message without additional formatting.
  * **mixed** `text` - message to send.
  * **mixed** `player` - player's username to send the message to. Must be a string.
