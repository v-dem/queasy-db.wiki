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

##### Arguments

* <sub>`mixed`</sub> `$configOrDsn` = `_null_`
* <sub>`string`</sub> `$user` = `_null_`
* <sub>`string`</sub> `$password` = `_null_`
* <sub>`array`</sub> `$options` = `_null_`

##### Throws

* `DbException`
* `InvalidArgumentException`

#### **`setLogger`**

##### Arguments

* <sub>`LoggerInterface`</sub> `$logger`

#### **`table`**

##### Arguments

* <sub>`string`</sub> `$name`

##### Returns <sub>`Table`</sub>

#### **`run`**

##### Arguments

* <sub>`string`</sub> `$sql`
* <sub>`array`</sub> `$params` = `_array()_`
* <sub>`array`</sub> `$options` = `_array()_`

##### Returns <sub>`PDOStatement`</sub>

#### **`id`**

##### Arguments

* <sub>`string`</sub> `$sequence` = `_null_`

##### Returns <sub>`string`</sub>

#### **`trans`**

##### Arguments

* <sub>`callable`</sub> `$func`

