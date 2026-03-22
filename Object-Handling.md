[[Home]] | [[Constants and Properties]] | [[CFrame Math and Operators]] | [[Creation Functions]] | [[Conversion and Decomposition]] | [[Space Transformation]] | **Object Handling**

---

Since Polytoria stores position and rotation as separate properties, the module provides helper functions to read and write CFrame data on parts and players.

## `CFrame.GetCFrame(instance)`

Reads an instance's `.Position` and `.Rotation` and combines them into a single CFrame you can do math with.

```lua
local cf = CFrame.GetCFrame(game["Environment"]["Brick"])

-- Get the world position 5 studs in front of the part
local aheadPos = cf * Vector3.New(0, 0, -5)
```

---

## `CFrame.SetCFrame(instance, newCFrame)`

Teleports an instance to the exact position and rotation of `newCFrame` by directly setting `.Position` and `.Rotation`.

```lua
local goal = CFrame.New(0, 10, 0)
CFrame.SetCFrame(game["Environment"]["Brick"], goal)
```

---

## `CFrame.SetLocalCFrame(instance, newCFrame)`

The same as `SetCFrame`, but sets `.LocalPosition` and `.LocalRotation` instead. Use this for parts inside a model when you want to position them relative to their parent rather than the world.

```lua
CFrame.SetLocalCFrame(myPart, CFrame.New(0, 2, 0))
```

---

## `CFrame.MoveCFrame(instance, newCFrame)`

Similar to `SetCFrame`, but moves the instance using Polytoria's `MovePosition` and `MoveRotation` functions rather than directly assigning properties.

```lua
CFrame.MoveCFrame(game["Environment"]["Brick"], CFrame.New(5, 0, 0))
```

---

## `CFrame.TweenCFrame(instance, newCFrame, duration, tweenType, callback)`

Smoothly tweens an instance to a target CFrame over `duration` seconds. Calls `Tween:TweenPosition` and `Tween:TweenRotation` internally. Returns both tween IDs so you can cancel them if needed.

| Parameter | Type | Description |
|---|---|---|
| `instance` | `Instance` | The object to tween. |
| `newCFrame` | `CFrame` | The target position and rotation. |
| `duration` | `number` | Duration of the tween in seconds. |
| `tweenType` | `TweenType` | The easing style to use. |
| `callback` *(optional)* | `function` | Called when the position tween finishes. |

```lua
local posId, rotId = CFrame.TweenCFrame(
    game["Environment"]["Brick"],
    goalCF,
    1.5,
    Enum.EasingStyle.Quad
)
```

---

## Choosing the Right Function

| Situation | Function to use |
|---|---|
| Read a part's current transform | `GetCFrame` |
| Instantly move a part | `SetCFrame` |
| Move a part inside a model (local space) | `SetLocalCFrame` |
| Move with Polytoria Move functions | `MoveCFrame` |
| Animate a part to a new position | `TweenCFrame` |