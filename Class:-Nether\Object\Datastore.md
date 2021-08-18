This class is a wrapper for arrays to allow datasets to be treated as both arrays and objects with chainable helper methods.

```php
$Dataset = [
	'Captain'         => 'Benjamin Sisko',
	'Chief Engineer'  => 'Miles O\'Brien',
	'Science Officer' => 'Jadzia Dax'
];

$Data = new Nether\Object\Datastore($Dataset);

print_r($Data);
```

```
Nether\Object\Datastore Object
(
    [Captain] => Benjamin Sisko
    [Chief Engineer] => Miles O'Brien
    [Science Officer] => Jadzia Dax
)
```