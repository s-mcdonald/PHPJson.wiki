### Why
Removing `JsonSerializable` as a dependence for a class to be serialized means there is less effort for a developer to implement this package.
Second, it means we can be more flexible when allowing objects to be serialized.

### How
We should be able to just accept an `object` type for replacing type hinting.
Also keeping JsonEnum for now to differentiate for the Normalizer.

### Milestones
1. Replace JsonSerializable with `object`
