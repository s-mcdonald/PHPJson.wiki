This page is to describe the goal for the HYDRATION of JsonSerializable.

This project will most likely be achieved in 4 Milestones as set out below.

## Milestones

* M1 - Basic Object Hydration - Scala properties hydrated [M1](https://github.com/s-mcdonald/PHPJson/pull/2)

* M2 - Scala Constructor args Instantiated

* M3 - Object Denormalizers

* M4 - Hydrate Complex objects with the DeNormalizers

## Objectives:

* Hydrate Complex objects from json string
* Complex Objects MUST have JsonSerializable on the parent class.
* HYDRATE using JsonProperty attribute.
* optional: HYDRATE using json-config



** OPTIONAL** - HYDRATE with JSConfig

```json
{
  "map": {
    "theparent" : [
      "\\SomeNamespace\\ParentClass::class"
    ],
    "thechild" : [ 
      "\\SomeNamespace\\Another::class",
      "\\SomeNamespace\\ExtendsAnother::class"
    ]
  },
  "serializable": [
    {
      "name" : "theparent",
      "serialization": {
        "map": {
          "phpChildObjectProperty" : "jsonPropName"
        }
      }
    },
    {
      "name" : "thechild",
      "serialization": {
        "map": {
          "username" : "userName"
        }
      }
    }
  ],
  "deserializable": [
    {
      "name" : "theparent",
      "serialization": {
        "map": {
          "jsonPropName" : "phpChildObjectProperty"
        }
      }
    }
  ]
}
```