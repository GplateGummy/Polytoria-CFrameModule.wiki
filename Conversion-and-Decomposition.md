[[Home]] | [[Constants and Properties]] | [[CFrame Math and Operators]] | **Conversion and Decomposition** | [[Creation Functions]] | [[Space Transformation]] | [[Object Handling]]

---

These methods break a CFrame back down into angles, components, or other representations.

## `CFrame:GetComponents()`

Returns all 12 raw numbers that make up the CFrame: position (`x, y, z`) followed by the 9 values of the rotation matrix (`r00` through `r22`).

```lua
local x, y, z, r00, r01, r02, r10, r11, r12, r20, r21, r22 = myCFrame:GetComponents()
```

---

## `CFrame:ToEulerAnglesYXZ()`

Decomposes the rotation into Euler angles in **radians** using Y -> X -> Z order. Returns `rx, ry, rz`. This matches the order used by Polytoria and Roblox.

```lua
local rx, ry, rz = myCFrame:ToEulerAnglesYXZ()
print(math.deg(ry))  -- Y rotation in degrees
```

---

## `CFrame:ToEulerAnglesXYZ()`

Decomposes the rotation into Euler angles in **radians** using X -> Y -> Z order. Returns `rx, ry, rz`.

```lua
local rx, ry, rz = myCFrame:ToEulerAnglesXYZ()
```

---

## `CFrame:ToOrientation()`

Alias for `CFrame:ToEulerAnglesYXZ()`. Included to match the Roblox API.

---

## `CFrame:ToPolyRotation()`

Converts the CFrame's rotation into a Polytoria-compatible rotation `Vector3` in **degrees**, using YXZ order. This is the inverse of `CFrame.fromPolyRotation` and is used whenever you need to write a rotation back to a part.

```lua
local rot = myCFrame:ToPolyRotation()
myPart.Rotation = rot
```

---

## `CFrame:ToAxisAngle()`

Decomposes the rotation into an axis-angle representation. Returns a `Vector3` axis and a `number` angle in **radians**.

```lua
local axis, angle = myCFrame:ToAxisAngle()
print("Rotating", math.deg(angle), "degrees around", axis)
```

---

## `CFrame:ToRotationVector()`

Returns the rotation encoded as a single **rotation vector**. The vector's direction is the rotation axis and its magnitude is the angle in **radians**. This is a compact single-value representation of rotation.

```lua
local rv = myCFrame:ToRotationVector()
```

---

## `CFrame:Inverse()`

Returns a new CFrame that is the mathematical inverse of this one. If a CFrame moves you 5 studs right, its inverse moves you 5 studs left.

```lua
local inv = myCFrame:Inverse()
local backToOrigin = myCFrame * inv  -- approximately identity
```

---

## `CFrame:Lerp(goal, alpha)`

Smoothly interpolates between this CFrame and `goal`. Uses SLERP for the rotation component so the angular path is always the shortest arc. `alpha` ranges from `0` (this CFrame) to `1` (the goal).

| Parameter | Type | Description |
|---|---|---|
| `goal` | `CFrame` | The target CFrame to interpolate toward. |
| `alpha` | `number` | Blend factor between `0` and `1`. |

```lua
-- Halfway between two CFrames
local mid = startCF:Lerp(endCF, 0.5)

-- Animate over time inside a loop
local alpha = 0
while alpha < 1 do
    alpha = alpha + 0.01
    CFrame.SetCFrame(myPart, startCF:Lerp(endCF, alpha))
    wait()
end
```

---

## `CFrame:Orthonormalize()`

Returns a corrected version of this CFrame where the rotation matrix has been re-orthonormalized. Useful if floating-point drift has accumulated over many successive multiplications.

```lua
-- After hundreds of multiplications, correct any drift
accumulatedCFrame = accumulatedCFrame:Orthonormalize()
```