[[Home]] | [[Constants and Properties]] | [[CFrame Math and Operators]] | [[Creation Functions]] | [[Conversion and Decomposition]] | **Space Transformation** | [[Object Handling]]

---

These methods convert points and directions between **world space** and a CFrame's **local space**.

## World Space vs. Local Space

**World space** is the shared coordinate system of the game; it defines every object's absolute position and rotation.

**Local space** is relative to a specific CFrame. The origin of local space is the CFrame's own position, and the axes align with its rotation. A point at `(0, 0, -5)` in local space means "5 studs in front of this CFrame", regardless of which direction it is actually facing in the world.

---

## `CFrame:ToWorldSpace(relativeCFrame)`

Transforms `relativeCFrame` from this CFrame's local space into world space. Equivalent to `self * relativeCFrame`.

```lua
local worldCF = parentCF:ToWorldSpace(localChildCF)
```

---

## `CFrame:ToObjectSpace(targetCFrame)`

Finds where `targetCFrame` is relative to this CFrame. Equivalent to `self:Inverse() * targetCFrame`. Useful for finding the local offset between two objects.

```lua
local localCF = parentCF:ToObjectSpace(worldCF)
```

---

## `CFrame:PointToWorldSpace(point)`

Takes a `Vector3` in this CFrame's **local space** and returns its position in **world space**. The CFrame's position is included in the result. Equivalent to `self * point`.

```lua
-- Find the world position 5 studs in front of this CFrame
local worldPos = myCF:PointToWorldSpace(Vector3.New(0, 0, -5))
```

---

## `CFrame:PointToObjectSpace(point)`

Takes a `Vector3` in **world space** and returns the equivalent position in this CFrame's **local space**.

```lua
local localPos = myCF:PointToObjectSpace(someWorldPosition)
```

---

## `CFrame:VectorToWorldSpace(vector)`

Rotates a direction `vector` from this CFrame's local space into world space. Unlike `PointToWorldSpace`, this does **not** apply the CFrame's position; only rotation is applied. Use this for directions, normals, and velocities.

```lua
-- Get the actual world-space forward direction of this CFrame
local worldForward = myCF:VectorToWorldSpace(Vector3.New(0, 0, -1))
```

---

## `CFrame:VectorToObjectSpace(vector)`

Rotates a world-space direction `vector` into this CFrame's local space. Only rotation is applied, not translation.

```lua
local localDir = myCF:VectorToObjectSpace(worldDirection)
```

---

## Quick Reference

| Method | Includes translation | Direction |
|---|---|---|
| `PointToWorldSpace` | Yes | Local -> World |
| `PointToObjectSpace` | Yes | World -> Local |
| `VectorToWorldSpace` | No | Local -> World |
| `VectorToObjectSpace` | No | World -> Local |
| `ToWorldSpace` | Yes | Local CFrame -> World CFrame |
| `ToObjectSpace` | Yes | World CFrame -> Local CFrame |