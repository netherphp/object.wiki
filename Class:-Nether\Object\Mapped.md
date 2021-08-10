> NOTE: THIS CLASS IS DEPRECATED.
> It is preferred that Nether\Object\Prototype is used instead.

This is the old Mapped object that uses a static PropertyMap to define the schema translation aspect.

```php
$RowFromDB = [
	'user_id'=> '1',
	'user_name'=> 'bob',
	'user_email'=> 'bmajdak-at-php-dot-net',
	'user_title'=> 'Chief Iconoclast'
];

class User
extends Nether\Object\Mapped {

	static protected
	$PropertyMap = [
		'user_id'    => 'ID:int',
		'user_name'  => 'Name',
		'user_email' => 'Email',
		'user_title' => 'Title'
	];

}

var_dump(new User($RowFromDB));
```

```
object(User)#3 (4) {
	["ID"]=> int(1)
	["Name"]=> string(3) "bob"
	["Email"]=> string(22) "bmajdak-at-php-dot-net"
	["Title"]=> string(16) "Chief Iconoclast"
}
```