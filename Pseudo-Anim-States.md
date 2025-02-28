# <img align="right" width=128, height=128 src="https://github.com/Vaei/TurnInPlace/blob/main/Resources/Icon128.png">

> [!IMPORTANT]
> Pseudo anim states are implemented specifically for Dedicated Servers to not require evaluation of the animation graph

_Available from version 1.3.0 onwards_

Pseudo anim state will run the same logic that the Animation Graph uses to produce the same result, but in code. It then queries the same animation asset for it's curve at the time, without actually playing the animation.

The primary use-case for this is setting your mesh's `VisibilityBasedAnimTickOption` to `EVisibilityBasedAnimTickOption::AlwaysTickPose` instead of `EVisibilityBasedAnimTickOption::AlwaysTickPoseAndRefreshBones` for performance purposes. Refreshing bones is expensive and dedicated servers don't tend to have the most performant hardware, and are evaluating every single character.

To enable this system, simply set `UTurnInPlace::DedicatedServerAnimUpdateMode` to `ETurnAnimUpdateMode::Pseudo` instead of `ETurnAnimUpdateMode::Animation`