# ConsoleAPI

## Classes
### ConsoleLoop

## Functions

### **register**
* Args: cmd<String>, help<String>, callback<Array>
* Return : None
* Registers a new command
```
$this->register("help", "[page|command name]", array($this, "defaultCommands"));
$this->register("status", "", array($this, "defaultCommands"));
```

### **alias**
* Args: alias<String>, cmd<String>
* Return: True
* Adds an alias for the command
```
$this->server->api->console->alias("lag", "ping");
$this->server->api->console->alias("suicide", "kill");
```