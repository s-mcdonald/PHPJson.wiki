
## Deserialize (Object Hydration)
For simple Hydration, you do not need to implement any attributes or have a mapping for properties, as long as the Class you use has the same properties within your json, PHPJson will hydrate your class or entity.

### PHP
```php
class MyUser 
{
    public string $name;
    public int $age;
    public bool $isActive;
}
```

### JSON
```json
{
  "name": "Freddy",
  "age": 35,
  "isActive": true
}
```
### JSON
```php
$myUser = Json::deserialize($json, MyUser::class);
```
```
YourNamespace\MyUser Object (
    'name' => 'Freddy'
    'age' => 35
    'isActive' => true
)
```

The JsonProperty attribute has additional arguments to handle
deserialization targets. This will allow you to map to a field with a different property name.

```php
class MyUser 
{
    #[JsonProperty('name')]
    public string $userName;

    public int $age;
    public bool $isActive;
}
```