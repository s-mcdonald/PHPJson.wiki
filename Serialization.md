# Serialization


This library enables the Serializing of PHP Objects/Classes. It also contains utility features for working with JSON structures.

Attributes are the default mechanism to map `POPO` fields to and from JSON for Serialization as they allow for quick and robust implementation.

While attributes are the default way to map fields in `PHPJson`. This library allows for the use of a JSON configuration file to be passed to the serializer as an alternative method. 


## Using the Serializer

```php
echo Json::serialize($user);

// Or
$serializer = new JsonSerializer();
echo $serializer->serialize($user);
```



## Quick Example
```php
class User implements JsonSerializable
{
    #[JsonProperty]
    public string $name;

    #[JsonProperty]
    public array $phoneNumbers;    
    
    private int $creditCard;
}
```
```json
{
    "name": "Foo",
    "phoneNumbers": [
        "044455444",
        "244755465"
    ]
}
```

## Override property names
You can override the property or method names by supplying your own.
```php
class User implements JsonSerializable
{
    #[JsonProperty('userName')]
    public string $name;

    #[JsonProperty('numbers')]
    public array $phoneNumbers;    
    
    private int $creditCard;
}
```
```json
{
    "userName": "Foo",
    "numbers": [
        "044455444",
        "244755465"
    ]
}
```

## Example using methods
```php
class User implements JsonSerializable
{
    #[JsonProperty('creditCardNumber')]
    public function getCreditCard(): int
    {
        return $this->creditCard;
    }
}
```
```json
{
    "creditCardNumber": "55044455444677"
}
```

## Deserialize (Object Hydration)
This feature is currently in development gives the ability to deserialize back to an object.
As long as the class you want to instantiate implements JsonSerializable interface, and the JSON property is mapped to the PHP property, you can instantiate any class from any JSON.

By default Json will only serialize values, if you want to deserialize (HYDRATE) the Json back to an object you need to pass `deserialize: true` in the attribute.

```json
{
    "name": "foo",
    "phoneNumbers": [
      "123456"
    ]
}
```
```php
$originalClass = new OriginalClass();

$json = Json::serialize($origalClass);
$object = Json::deserialize($json, NewClassType::class);
```
The JsonProperty attribute has additional arguments to handle
deserialization targets.

```php
class NewClassType implements JsonSerializable
{
    // Only this property will be loaded from JSON.
    #[JsonProperty(deserialize: true)]
    public string $name;

    #[JsonProperty]
    public array $phoneNumbers;    
   
}
```
The `NewClassType` will instantiate the object without `$phoneNumbers` being set.


## Promoted Constructor property attributes
Json allows for attributes on the promoted properties.

```php
class MyClass implements JsonSerializable
{
    public function __construct(
        #[JsonProperty('child', deserialize: true)]
        private string $childProperty,
    ){
    }
}
```


## Object Nesting Serialization.

Given the below classes, Json will serialize them into a single Json object with class nesting as required.

Take the below code for example:

```php
$sut = new ParentClass();
$sut->name = 'fu';
$sut->someChild = new ChildClass("bar");
```

```php
class ParentClass implements JsonSerializable
{
    #[JsonProperty('userName')]
    public string $name;

    #[JsonProperty('child')]
    public ChildClass $someChild;
}

class ChildClass implements JsonSerializable
{
    public function __construct(
        #[JsonProperty('childProp')]
        private string $childProperty,
    ){
    }
}
```
```json
{
    "userName": "fu",
    "child": {
        "childProp": "bar"
    }
}
```