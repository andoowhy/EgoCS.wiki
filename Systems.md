## Systems

Systems contain your game's logic, previously written in a MonoBehavior's `Start()` or `Update()` methods.

Systems should store NO data, i.e. no variables or constants. They can only have a `Start()`, `Update()`, `FixedUpdate()`, Event Handler methods, and helper methods.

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

Here, `ExampleSystem` can update GameObjects with `Rigidbody`, `BoxCollider` and `Example` Components attached. For now, EgoCS Systems can only have 5 desired Components, but this limit will increase. Since every GameObject has a Transform Component, you do not need to specify `Transform` in `EgoSystem`.

## Start()

Like with typical Unity3D Components, you can write initialization code in `Start()`:

```C#
// ExampleSystem.cs
using UnityEngine;

public class ExampleSystem : EgoSystem<Rigidbody, BoxCollider, Example>
{
	public override void Start()
	{
		base.Start()
		
		// ...
	}	
}
```

Unlike typical MonoBehaviors, you must override `EgoSystem.Start()`. You must also immediately call `base.Start()` to ensure that the System is properly initialized and hooked up to EgoCS.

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

You don't need to call `base.Update()` or `base.FixedUpdate()`. They are just empty methods to ensure that every System has valid `Update()` and `FixedUpdate()` methods.

## Bundles

In a naive ECS implementation, on *every* frame, *every* System would check *every* GameObject if it has the System's desired Components. This would definitely incur a perfomance hit.

In EgoCS, each System only performs this massive query once at the start. When a System finds a GameObject with the desired Components attached, the Component references are stored in a Bundle, and that bundle is pushed into the System's Bundle List.

This makes iterating over relevant GameObjects easy:

```C#
// ExampleSystem.cs
using UnityEngine;

public class ExampleSystem : EgoSystem< ... >
{
	public override void Update()
	{
		for(var bundle in bundles)
		{
			// ...
		}
	}
}
```

You can iterate over the Bundles List in `Start()`, `Update()`, `FixedUpdate()` or in Event Handlers. However, you should still only modify Rigidbody and other physics Components in `FixedUpdate()`.

Systems should not store any state, but the EgoCS-managed Bundles List is the only exception for the sake of performance.

Like with updating GameObjects, there is no guaranteed order for Bundles in a System's Bundles List. You should not try to change the order, nor should your game logic depend on it.

Bundles store their Component references in `component1, component2`, etc, in the order defined by `EgoSystem`'s Type Parameters. They also include the GameObject's attached `Transform` and `EgoComponent`.

```C#
// ExampleSystem.cs
using UnityEngine;

public class ExampleSystem : EgoSystem<Rigidbody, BoxCollider, Example>
{
	public override void Update()
	{
		for(var bundle in bundles)
		{
			Rigidbody rigidbody = bundle.component1;
			BoxCollider boxCollider = bundle.component2;
			Example example = bundle.component3;
			
			Tranform Tranform = bundle.transform;
			EgoComponent egoComponent = bundle.egoComponent;
			
			// ...
		}
	}
}
```

Event Handlers will be covered on the Events page.