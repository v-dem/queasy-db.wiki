### `v-dem/queasy-db`

# QuEasy PHP Framework - Database - Package Reference

## `queasy\db\Db`

* Inherits: `PDO`

### Constants

* `int` **RETURN_STATEMENT**
* `int` **RETURN_ONE**
* `int` **RETURN_ALL**
* `int` **RETURN_VALUE**

### Methods

* **__construct** ( `mixed` $configOrDsn = _null_, `string` $user = _null_, `string` $password = _null_, `array` $options = _null_ )
* `void` **setLogger** ( `LoggerInterface` $logger )
* `Table` **table** ( `string` $name )
* `PDOStatement` **run** ( `string` $sql, `array` $params = _array()_, `array` $options = _array()_ )
* `string` **id** ( `string` $sequence = _null_ )
* `void` **trans** ( `callable` $func )

