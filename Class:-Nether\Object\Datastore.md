This class is a wrapper for arrays to allow datasets to be treated as both arrays and objects with chainable helper methods.

```php
$Dataset = [
	'One'   => 'The Number 1',
	'Two'   => 'The Number 2',
	'Three' => 'The Number 3'
];

$Data = new Nether\Object\Datastore($Dataset);

var_dump($Data);
```

```
object(Nether\Object\Datastore)#3 (3) {
  ["One"]=>
  string(12) "The Number 1"
  ["Two"]=>
  string(12) "The Number 2"
  ["Three"]=>
  string(12) "The Number 3"
}
```