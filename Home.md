### `v-dem/queasy-db`

# QuEasy Database Package Reference

## queasy\db\Db

* Inherits: PDO

### Constants

* **RETURN_STATEMENT**
* **RETURN_ONE**
* **RETURN_ALL**
* **RETURN_VALUE**

### Methods

* **__construct** ( `$configOrDsn` = _null_, `$user` = _null_, `$password` = _null_, _array_ `$options` = _null )_
* **setLogger** ( _LoggerInterface_ `$logger` )
* **table** ( `$name` )
* **run** ( `$sql`, _array_ `$params` = _array()_, _array_ `$options` = _array()_ )
* **id** ( `$sequence` = _null_ )
* **trans** ( `$func` )

