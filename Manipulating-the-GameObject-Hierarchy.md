Normally in Unity, you can set parent of a GameObject at runtime like so:

```C#
transform.parent = newParentGameObject.transform;

//or:

transform.SetParent( newParentGameObject.transform );

//or:

bool worldPositionStays = false;
transform.SetParent( newParentGameObject.transform, worldPositionStays );
```

When using EgoCS, you must instead use `Ego.SetParent()`, where the parameters are the desired parent's and child's `EgoComponent`:

```C#
Ego.SetParent( newParentEgoComponent, childEgoComponent );
```

To completely unparent the child, pass in `null` as the parent `EgoComponent`:

```C#
Ego.SetParent( null, childEgoComponent );
```
