[[Home]] | [[Constants and Properties]] | **CFrame Math and Operators** | [[Creation Functions]] | [[Conversion and Decomposition]] | [[Space Transformation]] | [[Object Handling]]

---

You can use standard math symbols to combine or move CFrames.

## Addition and Subtraction (`+` and `-`)

Using `+` or `-` only affects the **position**. The rotation is unchanged, and the offset is applied in **world space**, not local space.

```lua
local start = CFrame.New(0, 5, 0)
local offset = Vector3.New(10, 0, 0)

local moved = start + offset  -- Position is now (10, 5, 0)
local back  = start - offset  -- Position is now (-10, 5, 0)
```

---

## Multiplication (`*`)

Multiplication is the most powerful operator. It handles two cases depending on what the right-hand side is.

### CFrame * CFrame

Combines two CFrames. The right-hand CFrame is applied relative to the left-hand one; its position and rotation are interpreted in the left CFrame's local space. This is the standard way to compose transforms.

```lua
local pos = CFrame.New(5, 0, 5)
local rot = CFrame.Angles(0, math.rad(90), 0)

local combined = pos * rot
-- Positioned at (5, 0, 5), rotated 90 degrees around Y
```

### CFrame * Vector3

Transforms a point from the CFrame's **local space** into **world space**. The position of the CFrame is included in the result.

Multiplying by `Vector3.New(0, 0, -5)` gives you the spot 5 studs **in front** of wherever the CFrame is facing.

```lua
local facing = CFrame.lookAt(Vector3.New(0, 5, 0), Vector3.New(10, 5, 0))
local inFront = facing * Vector3.New(0, 0, -10)
-- World position 10 studs in front of 'facing'
```

---

## Operator Summary

| Expression | Result type | What it does |
|---|---|---|
| `CFrame + Vector3` | `CFrame` | Shifts position by the Vector3 in world space. |
| `CFrame - Vector3` | `CFrame` | Shifts position backward in world space. |
| `CFrame * CFrame` | `CFrame` | Combines transforms (right is relative to left). |
| `CFrame * Vector3` | `Vector3` | Transforms a local point into world space. |