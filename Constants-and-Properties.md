[[Home]] | **Constants and Properties** | [[CFrame Math and Operators]] | [[Creation Functions]] | [[Conversion and Decomposition]] | [[Space Transformation]] | [[Object Handling]]

---

## Module Constants

These values are available directly on the `CFrame` table.

| Constant | Description |
|---|---|
| `CFrame.identity` | A ready-made identity CFrame at the origin with no rotation. |
| `CFrame.Identity` | Alias for `CFrame.identity`. |
| `CFrame.Version` | The version string of the module, e.g. `"V1.22"`. |

```lua
local cf = CFrame.identity
print(cf.Position)  -- Vector3(0, 0, 0)
```

---

## Instance Properties

These properties can be read on any CFrame value returned by the module.

### Position

| Property | Type | Description |
|---|---|---|
| `.x` / `.X` | `number` | The X coordinate of the position. |
| `.y` / `.Y` | `number` | The Y coordinate of the position. |
| `.z` / `.Z` | `number` | The Z coordinate of the position. |
| `.Position` | `Vector3` | The full position as a Vector3. |
| `.Pos` | `Vector3` | Alias for `.Position`. |
| `.P` | `Vector3` | Alias for `.Position`. |

```lua
local cf = CFrame.New(4, 8, 15)

print(cf.x)         -- 4
print(cf.y)         -- 8
print(cf.z)         -- 15
print(cf.Position)  -- Vector3(4, 8, 15)
```

---

### Direction Vectors

These are unit vectors derived from the CFrame's rotation matrix. They describe which way the CFrame is oriented in world space.

| Property | Type | Description |
|---|---|---|
| `.LookVector` | `Vector3` | Points in the **forward** direction the CFrame is facing. |
| `.RightVector` | `Vector3` | Points to the **right** of the CFrame. |
| `.UpVector` | `Vector3` | Points **upward** from the CFrame. |
| `.XVector` | `Vector3` | Alias for `.RightVector` (the X axis column). |
| `.YVector` | `Vector3` | Alias for `.UpVector` (the Y axis column). |
| `.ZVector` | `Vector3` | The raw Z-axis column of the rotation matrix. This points **backward**, opposite to `LookVector`. |

```lua
local cf = CFrame.lookAt(Vector3.New(0, 0, 0), Vector3.New(10, 0, 0))

print(cf.LookVector)   -- ~Vector3(1, 0, 0)  — facing toward X+
print(cf.RightVector)  -- ~Vector3(0, 0, -1) — right side
print(cf.UpVector)     -- ~Vector3(0, 1, 0)  — up
```

A common use of `LookVector` is moving something forward:

```lua
local cf = CFrame.GetCFrame(myPart)

-- Move 10 studs forward using LookVector
local newPos = cf.Position + cf.LookVector * 10
```