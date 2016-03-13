`EgoInterface`'s have a custom Inspector that show the Systems registered with EgoCS (without the `System` suffix):

(IMAGE-HERE)

When a System is disabled, its `Update()`, `FixedUpdate()`, and Event Handler methods are safely skipped.

Simply toggle the check-box next to the System you want to enable or disable. This even works while running in the editor!

(IMAGE-HERE)

**NOTE:** All Systems are enabled in game builds and cannot be disabled at runtime.