### `v-dem/queasy-db`

# QuEasy PHP Framework - Database - Package Reference

## Class `queasy\db\Db`

* Inherits: `PDO`

### Constants

* <sub>`int`</sub> **`RETURN_STATEMENT`**
* <sub>`int`</sub> **`RETURN_ONE`**
* <sub>`int`</sub> **`RETURN_ALL`**
* <sub>`int`</sub> **`RETURN_VALUE`**

### Methods

#### **`__construct`**

Arguments:

* <sub>`mixed`</sub> `$configOrDsn` = `_null_`
* <sub>`string`</sub> `$user` = `_null_`
* <sub>`string`</sub> `$password` = `_null_`
* <sub>`array`</sub> `$options` = `_null_`


* **`setLogger`** ( `LoggerInterface` $logger ) : `void`
* **`table`** ( `string` $name ) : `Table`
* **`run`** ( `string` $sql, `array` $params = _array()_, `array` $options = _array()_ ) : `PDOStatement`
* **`id`** ( `string` $sequence = _null_ ) : `string`
* **`trans`** ( `callable` $func ) : `void`

