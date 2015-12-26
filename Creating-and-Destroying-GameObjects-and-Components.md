EgoCS has functions for creating and destroying GameObjects and Components at runtime that replace the ones build into Unity3D. This ensures that EgoCS can properly manage all GameObjects and their Components in the scene.

## Creating GameObjects

You can create or instantiate GameObjects in code as usual:

```C#
var go = new GameObject();
```

But, you will also need to add them to EgoCS:

```C#
var go = new GameObject();
Ego.AddGameObject( go );

// Or

var go = Ego.AddGameObject( new GameObject() );

```

## Creating Components

`Ego.AddComponent<C>( gameObject )` replaces `gameObject.AddComponent<C>()`:

```C#
//var rigidbody = gameObject.AddComponent<Rigidbody>();
var rigidbody = Ego.AddComponent<Rigidbody>( gameObject );
```

## Destroying GameObjects and Components

EgoCS provides easy and type-safe replacements for Unity3D's `Destroy()`:

```C#
// Destroy a GameObject:
Ego.Destroy( gameObject );

// Try to destroy a Component of a given on a GameObject:
Ego.Destroy<Rigidbody>( gameObject )
```
