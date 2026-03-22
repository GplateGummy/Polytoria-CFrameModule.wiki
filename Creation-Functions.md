[[Home]] | [[Constants and Properties]] | [[CFrame Math and Operators]] | **Creation Functions** | [[Conversion and Decomposition]] | [[Space Transformation]] | [[Object Handling]]

---

### `CFrame.New(...)` / `CFrame.new(...)`

Creates a new CFrame. Accepts several argument combinations:

| Arguments | Behaviour |
|---|---|
| *(none)* | Returns the identity CFrame at the origin. |
| `(Vector3)` | CFrame at that position with no rotation. |
| `(Vector3, Vector3)` | CFrame at the first position, looking toward the second. |
| `(x, y, z)` | CFrame at those coordinates with no rotation. |
| `(x, y, z, qx, qy, qz, qw)` | CFrame from a position and a quaternion. |
| `(x, y, z, r00..r22)` | CFrame from all 12 raw components (position + 3x3 matrix). |

```lua
local a = CFrame.New(0, 10, 0)
local b = CFrame.New(Vector3.New(0, 0, 0), Vector3.New(1, 0, 0))  -- look-at shorthand
local c = CFrame.New(1, 2, 3)
```

---

## `CFrame.lookAt(at, lookTarget, up)`

Creates a CFrame positioned at `at` with its **front face** pointing toward `lookTarget`.

| Parameter | Type | Description |
|---|---|---|
| `at` | `Vector3` | The position of the new CFrame. |
| `lookTarget` | `Vector3` | The point to look at. |
| `up` *(optional)* | `Vector3` | World up direction. Defaults to `Vector3.New(0, 1, 0)`. |

```lua
local cf = CFrame.lookAt(Vector3.New(0, 0, 0), Vector3.New(10, 0, 0))
-- At the origin, facing toward X+
```

---

## `CFrame.lookAlong(at, direction, up)`

Creates a CFrame positioned at `at`, pointing in a specific `direction` vector rather than at a target point. Useful when you have a direction rather than a destination.

| Parameter | Type | Description |
|---|---|---|
| `at` | `Vector3` | The position of the new CFrame. |
| `direction` | `Vector3` | The direction to face. Does not need to be normalised. |
| `up` *(optional)* | `Vector3` | World up direction. Defaults to `Vector3.New(0, 1, 0)`. |

```lua
local cf = CFrame.lookAlong(Vector3.New(0, 5, 0), Vector3.New(0, 1, 0))
-- At (0,5,0), facing straight up
```

---

## `CFrame.Angles(rx, ry, rz)`

Creates a rotation-only CFrame from Euler angles in **radians**, applied in Y -> X -> Z order. This is the shortest way to create a rotation for everyday use.

```lua
local rot = CFrame.Angles(math.rad(45), 0, 0)
-- 45-degree tilt around X
```

---

## `CFrame.fromEulerAnglesYXZ(rx, ry, rz)`

The same as `CFrame.Angles`. Creates a rotation CFrame from Euler angles in **radians** using Y -> X -> Z order, which matches how Polytoria and Roblox handle rotation internally.

```lua
local rot = CFrame.fromEulerAnglesYXZ(0, math.rad(90), 0)
-- 90-degree rotation around Y
```

---

## `CFrame.fromEulerAnglesXYZ(rx, ry, rz)`

Creates a rotation CFrame from Euler angles in **radians** applied in X -> Y -> Z order. Use this when you specifically need XYZ order.

```lua
local rot = CFrame.fromEulerAnglesXYZ(math.rad(30), math.rad(60), 0)
```

---

## `CFrame.fromOrientation(rx, ry, rz)`

Alias for `CFrame.fromEulerAnglesYXZ`. Included to match the Roblox API.

---

## `CFrame.fromAxisAngle(axis, angle)`

Creates a rotation CFrame by rotating `angle` radians around a given `axis` vector.

| Parameter | Type | Description |
|---|---|---|
| `axis` | `Vector3` | The axis to rotate around. Does not need to be normalised. |
| `angle` | `number` | Rotation in radians. |

```lua
local rot = CFrame.fromAxisAngle(Vector3.New(0, 1, 0), math.rad(45))
-- Same as a 45-degree Y rotation
```

---

## `CFrame.fromMatrix(pos, vX, vY, vZ)`

Creates a CFrame from a position and up to three basis vectors. If `vZ` is omitted it is computed automatically as the cross product of `vX` and `vY`. All vectors are orthonormalised before use.

| Parameter | Type | Description |
|---|---|---|
| `pos` | `Vector3` | The position. |
| `vX` | `Vector3` | The right-facing basis vector (X axis). |
| `vY` | `Vector3` | The upward basis vector (Y axis). |
| `vZ` *(optional)* | `Vector3` | The backward basis vector (Z axis). Computed if omitted. |

```lua
local cf = CFrame.fromMatrix(
    Vector3.New(0, 0, 0),
    Vector3.New(1, 0, 0),  -- right
    Vector3.New(0, 1, 0)   -- up
)
```

---

## `CFrame.fromPolyRotation(polyRotation)`

Converts a Polytoria rotation `Vector3` (in **degrees**) into a CFrame. This is the easiest way to go from a part's `.Rotation` property to something you can do math with.

```lua
local cf = CFrame.fromPolyRotation(myPart.Rotation)
```

---

## `CFrame.fromRotationBetweenVectors(from, to)`

Creates a rotation-only CFrame representing the shortest rotation needed to turn the `from` vector so it points in the same direction as `to`.

```lua
local rot = CFrame.fromRotationBetweenVectors(
    Vector3.New(1, 0, 0),  -- current direction
    Vector3.New(0, 1, 0)   -- target direction
)
```