## Systems

Systems contain your game's logic, previously written in a MonoBehavior's `Start()` or `Update()` methods.

Systems MUST NOT store any data, i.e. no variables or constants. They can only have `Start()`, `Update()`, `FixedUpdate()`, Event Handler methods, and helper methods.

To create a System, create a new class deriving from `EgoSystem`:

```C#
// ExampleSystem.cs
using UnityEngine;

public class ExampleSystem : EgoSystem
{
    // ...
}
```

You specify the System's desired Components in `EgoSystem`'s Type Parameters:

```C#
// ExampleSystem.cs
using UnityEngine;

public class ExampleSystem : EgoSystem<Rigidbody, BoxCollider, Example>
{
    // ...	
}
```

Here, `ExampleSystem` can update GameObjects with `Rigidbody`, `BoxCollider` and `Example` Components attached. EgoCS Systems so far support up to 12 desired Components.

## Start()

Like with typical Unity3D Components, you can write initialization code in `Start()`:

```C#
// ExampleSystem.cs
using UnityEngine;

public class ExampleSystem : EgoSystem<Rigidbody, BoxCollider, Example>
{
    public override void Start()
    {	
        // ...
    }	
}
```

## Update() and FixedUpdate()

Again, like with typical Unity3D Components, you can write logic you want to run every frame in `Update()` and every Physics Engine tick in `FixedUpdate()`:

```C#
// ExampleSystem.cs
using UnityEngine;

public class ExampleSystem : EgoSystem<Rigidbody, BoxCollider, Example>
{
    public override void Update()
    {
        // ...
    }
	
    public override void FixedUpdate()
    {
        // ...
    }	
}
```

## ForEachGameObject()

`ForEachGameObject()` iterates over the System's GameObjects, and automatically grabs & separates the GameObject's attached `EgoComponent` and the System's desired Components.

`ForEachGameObject()` has one argument, a [lambda](https://msdn.microsoft.com/en-CA/library/bb397687.aspx) callback which is invoked for each GameObject:

```C#
// ExampleSystem.cs
using UnityEngine;

public class ExampleSystem : EgoSystem<Rigidbody, BoxCollider, Example>
{
    public override void Update()
    {
        ForEachGameObject( () =>
        {
            // ...
        } );
    }
}
```

The lambda's first argument must be an `EgoComponent`, and the following arguments must match the System's desired Component Types. The lambda must also return `void`:

```C#
// ExampleSystem.cs
using UnityEngine;

public class ExampleSystem : EgoSystem<Rigidbody, BoxCollider, Example>
{
    public override void Update()
    {
        ForEachGameObject( ( EgoComponent ego, Rigidbody rb, BoxCollider boxCollider, Example example ) =>
        {
            // ...
        } );
    }
}
```

You can safely call `ForEachGameObject()` anywhere in a System: `Start()`, `Update()`, `FixedUpdate()`, Event Handler methods, and Helper methods. You should NEVER nest `ForEachGameObject()`calls.