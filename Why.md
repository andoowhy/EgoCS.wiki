# Why?

In my last year of college, for one of my final group projects, my team ran head-first into the limitations of Unity3D's GameObject / Component Relationship.

We were working on a competitive local-multiplayer king-of-the-kill brawler, inspired heavily by Super Smash Bros. and Castle Crashers. Players could move their characters around the map, attack each other, and dash into each other, briefly stunning their enemies.

We split these mechanics up into reasonable components: 

- Movement Component
- Attack Component
- Dash Component

Everything was great... until we wanted to combine mechanics. We wanted to make a super-attack: when players input the correct combo, they would attack *and* dash into their enemy, dealing more damage & sending them flying backwards.

But, where asked ourselved where this logic should go? In the Attack Component? In the Dash Component? In a completely separate Component? We didn't have the answer at the time, and what we ended up writing felt like a dirty hack. I knew there had to be better way.

# On The Way To An ECS

In some spare time, after I had graduated, I puttered around with our code and the "cleanest" solution I came up with (before I learned about ECS) was to move *all* of the logic out the Movement, Attack and Dask Components into a new Player Component:

    // PlayerComponent.cs
	[RequireComponent(typeof(MovementComponent)]
    [RequireComponent(typeof(AttackComponent)]
    [RequireComponent(typeof(DashComponent)]
    public class PlayerComponent : MonoBehaviour
	{
		MovementComponent movement;
		AttackComponent attack;
		DashComponent dash;
		
		void Start()
		{
				movement = GetComponent<MovementComponent>();
				attack = GetComponent<AttackComponent>();
				dash = GetComponent<DashComponent>();
		}
		
		void Update()
		{
			UpdateMovement();
			UpdateAttack();
			UpdateDash();
			UpdateSuperAttack();
		}
		
		void UpdateMovement()
		{
			...	
		}
		
		void UpdateAttack()
		{
			...	
		}
		
		void UpdateDash()
		{
			...	
		}
		
		void UpdateSuperAttack()
		{
			// Uses movement, attack & dash with no problem!
			...	
		}
	}

This put all of the player logic in *one, centralized* place while still keeping the Components (and therefore their data) separate! However, RequireComponent() creates highly-coupled, inflexible code.

If we translate this rigid, highly-coupled PlayerComponent into EgoCS, we actually split the logic into multiple systems *and* use multiple Components at the same time:

    // MovementSystem.cs
	public class MovementSystem : EgoSystem<MovementComponent>
    {
		public override void Update()
		{
			...	
		}
	}
	
	// AttackSystem.cs
	public class AttackSystem : EgoSystem<AttackComponent>
    {
		public override void Update()
		{
			...	
		}
	}
	
	// DashSystem.cs
	public class DashSystem : EgoSystem<DashComponent>
    {
		public override void Update()
		{
			...	
		}
	}
	
	// SuperAttackSystem.cs
	public class SuperAttackSystem : EgoSystem<MovementComponent, AttackComponent, DashComponent>
    {
		public override void Update()
		{
			...	
		}
	}
	
# In Conclusion
	
Unity3D's GameObject / Component Relationship is at its best when all Component are completely separate and independant from one another. But, this is clearly a pipedream, as anyone programming with Unity3d has written GetComponent() and even RequireComponent() more times than they can remember.