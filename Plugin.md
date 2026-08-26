# _interface_ Plugin

## Methods
### **__construct**
* Args: (ServerAPI $api, $server = false)
> server - 
### **init**
* Args: None
### **__destruct**
* Args: None


## Examples:
```
class DummyPlugin implements Plugin{
	public function __construct(ServerAPI $api, $server = false){	
	}
	
	public function init(){
	}
	
	public function __destruct(){
	}
}
```