# Killbrick-easy-code-
What this script does is when you touch a certain part you die


```lua

local kp = Instance.new("Part")
kp.PartName = "killpart"
kp.Size = Vector3.new(6, 1, 6)
kp.Position = Vector3.new(0, 5, 0)
kp.Color = Color3.FromRGB(255, 0, 0)
kp.Anchored = true
kp.Parent = workspace

  kp.Touched:Connect(function(hit)
     local humanoid = hit.Parent:FindFirstChild("Humanoid")
if humanoid then
humanoid.Health = 0
  end
end)
