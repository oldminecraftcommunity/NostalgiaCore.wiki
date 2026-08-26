# Phar Plugins

## Structure

### Directory
```
plugin.phar
|__ plugin.cfg
|__ src
   |__ com
      |__ example
         |__ plugin
             |__MainClass.php
             |__ClassLoader.php
```
### plugin.cfg
```
name=ExamplePlugin
description=An Example Plugin!
version=1.0
author=Wiki
mainFile=com/example/plugin/MainClass.php
classLoader=com/example/plugin/ClassLoader.php
api=12.1
```
### ClassLoader.php
```php
<?php
namespace com\example\plugin;

use IClassLoader;

class ClassLoader implements IClassLoader{
	public function loadAll($dir){
		//Load all classes EXCEPT ClassLoader and MainClass here
		//$dir is path/to/nostalgiacore/plugins/plugin.phar
	}
}
```

## Packing the plugin to phar

* If you are using some online tool(https://phar-converter.github.io/ like this), the plugin must be zipped, where plugin.cfg and src/ dir must be in the root of zip.
* If you are using eclipse, you need to enable gz compression when exporting to phar.

## Launching plugin without packing it to .phar
* https://github.com/ArkQuark/NostalgIaPlugins/blob/main/DevToolsG.php you can use this plugin.