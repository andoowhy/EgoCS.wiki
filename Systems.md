## Systems

Systems contain your game's logic, previously written in a MonoBehavior's `Start()` or `Update()` methods.

Systems MUST NOT store any data, i.e. no variables or constants. They can only have `Start()`, `Start( C component, ... )`, `Update()`, `Update( C component, ... )`, `FixedUpdate()`,  `FixedUpdate( C component, ... )`, Event Handler methods, and helper methods.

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

Like with typical Unity3D Components, you can write initialization code in `Start()`. If you override `Start()`, don't forget to call `base.Start()` as well:

```C#
// ExampleSystem.cs
using UnityEngine;

public class ExampleSystem : EgoSystem<Rigidbody, BoxCollider, Example>
{
    public override void Start()
    {
        base.Start();		
        // ...
    }	
}
```

You can also override `Start( EgoComponent egoComponent, C Component, ... )`, which will automatically be called for each GameObject the System is updating. It passes in each GameObject's attached EgoComponent, every attached Component desired by the System. The Component arguments' count, order and Type in `Start( EgoComponent egoComponent, C Component, ... )` must match the System's:

```C#
// ExampleSystem.cs
using UnityEngine;

public class ExampleSystem : EgoSystem<Rigidbody, BoxCollider, Example>
{
    public override void Start( EgoComponent ego, Rigidbody rigidbody, BoxCollider boxCollider, Example example)
    {		
        // ...
    }	
}
```
## Update() and FixedUpdate()

Again, like with typical Unity3D Components, you can write logic you want to run every frame in `Update()` and every Physics Engine tick in `FixedUpdate()`. If you override `Update()` or `FixedUpdate()`, don't forget to call `base.Update()` and `base.FixedUpdate()` as well:

```C#
// ExampleSystem.cs
using UnityEngine;

public class ExampleSystem : EgoSystem<Rigidbody, BoxCollider, Example>
{
    public override void Update()
    {
        base.Update();
        // ...
    }
	
    public override void FixedUpdate()
    {
        base.FixedUpdate();
        // ...
    }	
}
```

Like with `Start( EgoComponent egoComponent, C Component, ... )`, you can override `Update( EgoComponent egoComponent, C Component, ... )` and `FixedUpdate( EgoComponent egoComponent, C Component, ... )`.

They also pass in each GameObject's attached EgoComponent, every attached Component desired by the System. Again, the Component arguments' count, order and Type in `Update( EgoComponent egoComponent, C Component, ... )` and `FixedUpdate( EgoComponent egoComponent, C Component, ... )` must match the System's:

```C#
// ExampleSystem.cs
using UnityEngine;

public class ExampleSystem : EgoSystem<Rigidbody, BoxCollider, Example>
{
    public override void Update( EgoComponent ego, Rigidbody rigidbody, BoxCollider boxCollider, Example example)
    {		
        // ...
    }

    public override void FixedUpdate( EgoComponent ego, Rigidbody rigidbody, BoxCollider boxCollider, Example example)
    {		
        // ...
    }	
}
```