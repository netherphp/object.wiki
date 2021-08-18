This class is a wrapper for arrays to allow datasets to be treated as both
arrays and objects with chainable helper methods.

# Array Access / Iterator

On the surface Datastore objects can be treated like normal arrays. To start
with you give it an array of data you want to work with or nothing to start
with an empty dataset.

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



```php
var_dump($Data['Captain']);

foreach($Data as $Key => $Val)
printf('%s: %s%s', $Key, $Val, PHP_EOL);
```

```
string(14) "Benjamin Sisko"

Captain: Benjamin Sisko
Chief Engineer: Miles O'Brien
Science Officer: Jadzia Dax
```



# General Methods

## `Count(): int`

Return how many items are in this dataset.


## `Each(callable $Func, ?array $Argv)`

* `$Func(mixed $Value, mixed $Key, Datastore $self, ...): void`

Run this function once for every item in this dataset. If additional arguments
are supplied they will be added. Best for just looping over the dataset when
not needing to alter it.


## `Get(int|string $Key): mixed`

Get whatever is stored under this key.


## `GetRef(int|string $Key): mixed`

Same as `Get` but returns a reference of the value.


## `HasKey(int|string $Key): bool`

Returns if the key specified for exists in the dataset.


## `HasValue(mixed $Val, bool $Strict=FALSE): bool`

Returns if the value specified is found in the dataset.


## `Values(): array`

Returns a new array with fresh indexing via array_values().


