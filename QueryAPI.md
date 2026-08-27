
### Changelog
* NC 1.1.0 (1.0.2dev, API 12.1) - Introduced
* NC 1.1.0 (1.1.0 beta 4, API 12.1) - Removed `NFV`(Not Found Value) class. [[NOT_FOUND_VALUE|QueryAPI#static-not_found_value]] is now `null` instead of the instance of NFV.

API for adding data into query. **Note: You should not use it for passing large amount data between server and other applications due to query protocol not being designed to handle it.**

## Fields
### static `NOT_FOUND_VALUE`
* <b>Description:</b> Represents a null value. **Changing this field is not a valid use of this field and may result in undefined behavior.**

## Functions
### `getQueryData()`
* <b>Description:</b> Get query data array
* <b>Return:</b> Array with data from query

### `addToQuery(name)`
* <b>Description:</b> Add entry into query. The value is `QueryAPI::$NOT_FOUND_VALUE`
* <b>Return:</b> None
* <b>Arguments:</b>
  * **mixed** `name` - name of the entry. Must be a valid array key. **It is recommended to use string as a name for entry**
* <b>Examples:</b>
  ```
  $this->addToQuery("plugins");
  $this->addToQuery("map");
  $this->addToQuery("numplayers");
  ```
  *Source: `QueryAPI::__construct`, NostalgiaCore*


### `updateQueryData(name, value)`
* <b>Description:</b> Add new entry or modify exisiting entry 
* <b>Return:</b> None
* <b>Arguments:</b>
  * **mixed** `name` - name of the entry. Must be a valid array key. **It is recommended to use string as a name for entry**
  * **mixed** `value` - value. Must be a valid right-side value for PHP concatenation operator
* <b>Examples:</b>
  ```
  $this->updateQueryData("game_id", "MINECRAFTPE");
  ```
  *Source: `QueryAPI::__construct`, NostalgiaCore*
