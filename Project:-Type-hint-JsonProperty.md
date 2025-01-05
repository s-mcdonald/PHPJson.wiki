# Type Hinting

In the JsonProperty, we can add a type hint parameter which is null by default (current behaviour)

If null, the serializer will attempt to find the correct property to hydrate or serialize.
With a specific type added, the serializer will know what type to convert from.