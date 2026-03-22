<html><body>
<!--StartFragment--><html><head></head><body><h1>Constants and Properties</h1>
<p>[[Home]] | [[CFrame Math and Operators]] | [[Creation Functions]] | [[Conversion and Decomposition]] | [[Space Transformation]] | [[Object Handling]]</p>
<hr>
<h2>Module Constants</h2>
<p>These values are available directly on the <code>CFrame</code> table.</p>

Constant | Description
-- | --
CFrame.identity | A ready-made identity CFrame at the origin with no rotation.
CFrame.Identity | Alias for CFrame.identity.
CFrame.Version | The version string of the module.


<pre><code class="language-lua">local cf = CFrame.lookAt(Vector3.New(0, 0, 0), Vector3.New(10, 0, 0))

print(cf.LookVector)   -- ~Vector3(1, 0, 0)  — facing toward X+
print(cf.RightVector)  -- ~Vector3(0, 0, -1) — right side
print(cf.UpVector)     -- ~Vector3(0, 1, 0)  — up
</code></pre>
<p>A common use of <code>LookVector</code> is moving something forward:</p>
<pre><code class="language-lua">local cf = CFrame.GetCFrame(myPart)

-- Move 10 studs forward using LookVector
local newPos = cf.Position + cf.LookVector * 10
</code></pre></body></html><!--EndFragment-->
</body>
</html>