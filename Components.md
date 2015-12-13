Creating an EgoCS-compatible Component Type is even simpler than creating a regular Unity3D Component.

```C#
using UnityEngine;
using System.Collections;

public class ExampleComponent : MonoBehaviour
{
    public float num;
}
```

EgoCS Components are just [Plain Old CLR Objects](https://en.wikipedia.org/wiki/Plain_Old_CLR_Object): They only store public data.

**NEVER** add MonoBehavior Messages (`Start()`, `Update()`, etc.) to an EgoCS Component.