### Changelog (pre-NC changes are not listed here)
* PMMP (pre-plugin) - introduced
* NC 1.1.0 (1.0.2dev, API 12.1) - added `cmdWhitelist` into ConsoleAPI
* NC 1.1.0 (1.0.2dev, API 12.1) - added `debug`/`info`/`notice`/`warn`/`error` static functions

This API is used to manage commands.

## Functions
### `register(cmd, help, callback)`
* <b>Description:</b> Register a command
* <b>Return:</b> nothing
* <b>Arguments:</b>
  * **mixed** `cmd` - Name of the command. Must be a string.
  * **mixed** `help` - Command description that is displayed in `/help` menu. Must be a string.
  * **mixed** `callback` - callback to a function that handles a command ([[Command Handler Functions]]).
* <b>Examples:</b>
  ```
  $this->register("help", "[page|command name]", array($this, "defaultCommands"));
  $this->register("status", "", array($this, "defaultCommands"));
  ```
  *Source: `ConsoleAPI::init`, NostalgiaCore*

### `alias(alias, cmd)`
* <b>Description:</b> Creates a command alias
* <b>Return:</b> true
* <b>Arguments:</b>
  * **mixed** `alias` - Name of the alias. Must be a string.
  * **mixed** `cmd` - Command alias. Must be a string.
* <b>Examples:</b>
  #### Create a new alias for a command
  ```
  $this->server->api->console->alias("tps", "status");
  ```
  *Source: `ConsoleAPI::init`, NostalgiaCore*
  #### Create a new alias for a command with predefined argument
  ```
  $this->server->api->console->alias("ban-ip", "banip add");
  ```
  *Source: `BanAPI::init`, NostalgiaCore*

### `cmdWhitelist(cmd)`
* <b>Description:</b> Makes it possible to use command without op
* <b>Return:</b> nothing
* <b>Arguments:</b>
  * **mixed** `cmd` - Name of the command. Must be a string.
