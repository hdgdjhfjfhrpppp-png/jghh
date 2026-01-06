-- سكربت صمود مطور ضد الطرد والنت + إزالة التشويش - المطور: حسن 👑

local plr = game.Players.LocalPlayer
local vu = game:GetService("VirtualUser")
local RunService = game:GetService("RunService")
local TeleportService = game:GetService("TeleportService")
local GuiService = game:GetService("GuiService")
local CoreGui = game:GetService("CoreGui")
local Lighting = game:GetService("Lighting")

-- إزالة التشويش وتحسين الأداء
pcall(function()
    settings().Rendering.QualityLevel = Enum.QualityLevel.Level01
end)

Lighting.GlobalShadows = false
Lighting.FogEnd = 1000000
Lighting.Brightness = 0
Lighting.ClockTime = 14

for _, v in pairs(workspace:GetDescendants()) do
    if v:IsA("Part") or v:IsA("UnionOperation") or v:IsA("MeshPart") then
        v.Material = Enum.Material.SmoothPlastic
        v.Reflectance = 0
    end
end

-- منع AFK تلقائي (بدون حلقة داخل الحدث)
plr.Idled:Connect(function()
    vu:Button2Down(Vector2.new(0,0), workspace.CurrentCamera.CFrame)
    wait(1)
    vu:Button2Up(Vector2.new(0,0), workspace.CurrentCamera.CFrame)
end)

-- منع رسائل الطرد أو الخطأ
pcall(function()
    if CoreGui:FindFirstChild("RobloxPromptGui") then
        CoreGui.RobloxPromptGui:Destroy()
    end
end)

GuiService.ErrorMessageChanged:Connect(function()
    GuiService:ClearError()
end)

-- منع الطرد اليدوي (Kick)
local mt = getrawmetatable(game)
setreadonly(mt, false)
local old = mt.__namecall
mt.__namecall = newcclosure(function(self, ...)
    if getnamecallmethod() == "Kick" then
        return nil
    end
    return old(self, ...)
end)

-- إعادة الاتصال التلقائي عند فشل النقل
plr.OnTeleport:Connect(function(state)
    if state == Enum.TeleportState.Failed then
        wait(1)
        TeleportService:Teleport(game.PlaceId)
    end
end)

-- الحفاظ على الجلسة لو النت قطع مؤقتاً
RunService.Heartbeat:Connect(function()
    if not game:IsLoaded() then
        repeat wait(1) until game:IsLoaded()
    end
end)

print("✅ تم تفعيل باتش الصمود + إزالة التشويش من المطور حسن 👑")
