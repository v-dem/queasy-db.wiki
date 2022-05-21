### `v-dem/queasy-db`

# QuEasy PHP Framework - Database - Package Reference

## Class `queasy\db\Db`

* Inherits: `PDO`

### Constants

* <sub>`int`</sub> **`RETURN_STATEMENT`**
* `int` **RETURN_ONE**
* `int` **RETURN_ALL**
* `int` **RETURN_VALUE**

### Methods

* **__construct** ( `mixed` $configOrDsn = _null_, `string` $user = _null_, `string` $password = _null_, `array` $options = _null_ )
* **setLogger** ( `LoggerInterface` $logger ) : `void`
* **table** ( `string` $name ) : `Table`
* **run** ( `string` $sql, `array` $params = _array()_, `array` $options = _array()_ ) : `PDOStatement`
* **id** ( `string` $sequence = _null_ ) : `string`
* **trans** ( `callable` $func ) : `void`

