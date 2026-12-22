local Lighting = game:GetService("Lighting")

for _,v in pairs(workspace:GetDescendants()) do
    if v:IsA("ParticleEmitter") or v:IsA("Trail") or v:IsA("Beam") then
        v.Enabled = false
    elseif v:IsA("BasePart") then
        v.Material = Enum.Material.SmoothPlastic
        v.Reflectance = 0
    end
end

for _,v in pairs(Lighting:GetDescendants()) do
    if v:IsA("PostEffect") then
        v.Enabled = false
    end
end

Lighting.GlobalShadows = false
settings().Rendering.QualityLevel = Enum.QualityLevel.Level01

print("Anti-Lag Enabled!")
