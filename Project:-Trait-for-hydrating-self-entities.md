A Trait to be added so that the developer can use a trait within their class to hydrate the entity from json without a serializer.

Example

```php
class User {

   use JsonSerializable;
}
```

The the developer can use the new functions from their entity.

```php

$user = User::createFromJson('...');
$user = User::createFromArray('...');
$json = User::serialize(['prop1', 'prop2']);
```

Completed at [M1](https://github.com/s-mcdonald/PHPJson/pull/15)