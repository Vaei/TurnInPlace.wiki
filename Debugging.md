# <img align="right" width=128, height=128 src="https://github.com/Vaei/TurnInPlace/blob/main/Resources/Icon128.png">

# Preview

This is what you see with the debugging all enabled

![debugging_example](https://github.com/Vaei/repo_files/blob/main/TurnInPlace/debugging_example.png)

# Server Physics Bodies

This is extremely useful, it visualizes the physics bodies on the server, so you can actively observe the server's animations.

For this you must add my `SimpleAnimation` plugin to your project: https://github.com/Vaei/SimpleAnimation

Then you can enable `bDrawServerPhysicsBodies` on your `UTurnInPlace` component.

> [!TIP]
> You do not need to modify this plugin at all. It is added as an optional plugin and will detect it being added.
> <br>Enable the SimpleAnimation plugin in your .uproject then recompile your code so that the `WITH_SIMPLE_ANIMATION` pre-processor compiles the functionality

# Logging

To get a lot of information about the state of the TurnInPlace you can use `Log LogTurnInPlace Verbose` from the console. This will log the `CurveValue`, `LastCurveValue`, and `TurnOffset` along with the local role each frame.

# Turn Offset

Use `p.Turn.Debug.TurnOffset` to get a read-out for `TurnOffset` drawn to your screen

# Directional Arrows

Use the following CVars to draw directional arrows:

* `p.Turn.Debug.TurnOffset.Arrow` (Green)
* `p.Turn.Debug.ActorDirection.Arrow` (Pink)
* `p.Turn.Debug.ControlDirection.Arrow` (Black)

# Function

Alternatively, use the blueprint function `Debug Turn In Place` to activate or deactivate all CVars. The demo character does this with a flip flop for convenience.
