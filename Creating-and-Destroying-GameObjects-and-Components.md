EgoCS has functions for creating and destroying GameObjects and Components at runtime that replace the ones build into Unity3D. This ensures that EgoCS can properly manage all GameObjects and their Components in the scene.

## Creating GameObjects

You can create GameObjects at runtime as usual:

```C#
var go = new GameObject();
```

But, you will also need to add them to EgoCS:

```C#
var go = new GameObject();
Ego.AddGameObject( go );
```

You can also Instantiate GameObjects from a prefab reference, but you must still add them to EgoCS:

```C#
Ego.AddGameObject( Object.Instantiate<GameObject>( prefab ) );
```

Note that `Ego.AddGameObject()` does not return the new GameObject. Instead, it returns an `EgoComponent` that gets attached to the new GameObject automatically by EgoCS. `EgoComponents` are just `MonoBehaviours`, so you can get the new GameObject like so:

```C#
GameObject go = Ego.AddGameObject( new GameObject() ).gameObject;
```

More info here: [[EgoComponents and Component Queries]]

## Creating Components

`Ego.AddComponent<C>( gameObject.GetComponent<EgoComponent>())` replaces `gameObject.AddComponent<C>()`:

```C#
//var rigidbody = gameObject.AddComponent<Rigidbody>();
var rigidbody = Ego.AddComponent<Rigidbody>( gameObject.GetComponent<EgoComponent>() );
```

## Destroying GameObjects and Components

EgoCS provides easy replacements for Unity3D's `Destroy()`.

Destroying GameObjects is simple:

```C#
// Destroy a GameObject:
Ego.Destroy( gameObject );
```

To destroy a Component attached to GameObject, you pass in a GameObject reference and specify the Component's type:
```C#
// Try to Destroy the Rigidbody attached to the GameObject:
Ego.Destroy<Rigidbody>( gameObject )
```
