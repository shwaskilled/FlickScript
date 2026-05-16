local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Lighting = game:GetService("Lighting")
local Workspace = game:GetService("Workspace")
local Camera = Workspace.CurrentCamera
local LocalPlayer = Players.LocalPlayer


local SilentAim = {
    Enabled = true,
    FOV = 150,
    TargetPart = "Head",
    ShowFOV = false,
}

local BulletSpeed = {
    Enabled = true,
    Speed = 5000,
}

local NoSpread = {
    Enabled = false,
}

local Spinbot = {
    Enabled = false,
    Speed = 10,
}

local FOVField = {
    Enabled = false,
    Value = 70,
}

local ESP = {
    Box = true,        
    HealthBar = true,  
    Name = true,
    Distance = true,
}

local espObjects = {}

local function isPlayerValid(player)
    if not player or player == LocalPlayer then return false end
    local char = player.Character
    if not char then return false end
    local humanoid = char:FindFirstChild("Humanoid")
    if not humanoid or humanoid.Health <= 0 then return false end
    return true
end

local function getClosestPlayer()
    local closestPlayer = nil
    local shortestDistance = SilentAim.FOV

    for _, player in pairs(Players:GetPlayers()) do
        if isPlayerValid(player) then
            local char = player.Character
            local targetPart = char:FindFirstChild(SilentAim.TargetPart) or char:FindFirstChild("HumanoidRootPart")

            if targetPart then
                local screenPos, onScreen = Camera:WorldToViewportPoint(targetPart.Position)
                if onScreen then
                    local mousePos = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y / 2)
                    local distance = (Vector2.new(screenPos.X, screenPos.Y) - mousePos).Magnitude

                    if distance < shortestDistance then
                        closestPlayer = player
                        shortestDistance = distance
                    end
                end
            end
        end
    end

    return closestPlayer
end

local function createESP(player)
    local obj = {}

    
    obj.Box = Drawing.new("Square")
    obj.Box.Thickness = 1
    obj.Box.Filled = false
    obj.Box.Color = Color3.fromRGB(255, 255, 255)
    obj.Box.Visible = false

    
    obj.HealthBarBG = Drawing.new("Square")
    obj.HealthBarBG.Thickness = 1
    obj.HealthBarBG.Filled = true
    obj.HealthBarBG.Color = Color3.fromRGB(0, 0, 0)
    obj.HealthBarBG.Transparency = 0.5
    obj.HealthBarBG.Visible = false

    
    obj.HealthBar = Drawing.new("Square")
    obj.HealthBar.Thickness = 1
    obj.HealthBar.Filled = true
    obj.HealthBar.Color = Color3.fromRGB(0, 255, 0)
    obj.HealthBar.Visible = false

    
    obj.Name = Drawing.new("Text")
    obj.Name.Size = 14
    obj.Name.Center = true
    obj.Name.Outline = true
    obj.Name.Font = Drawing.Fonts.Monospace
    obj.Name.Color = Color3.fromRGB(255, 255, 255)
    obj.Name.Visible = false

    
    obj.Distance = Drawing.new("Text")
    obj.Distance.Size = 13
    obj.Distance.Center = true
    obj.Distance.Outline = true
    obj.Distance.Font = Drawing.Fonts.Monospace
    obj.Distance.Color = Color3.fromRGB(220, 220, 220)
    obj.Distance.Visible = false

    espObjects[player] = obj
end

local function removeESP(player)
    local obj = espObjects[player]
    if not obj then return end
    
    obj.Box:Remove()
    obj.HealthBarBG:Remove()
    obj.HealthBar:Remove()
    obj.Name:Remove()
    obj.Distance:Remove()
    
    espObjects[player] = nil
end

local function updateESP()
    for _, player in pairs(Players:GetPlayers()) do
        if player == LocalPlayer then continue end
        if not espObjects[player] then createESP(player) end

        local obj = espObjects[player]
        local char = player.Character
        local humanoid = char and char:FindFirstChild("Humanoid")
        local hrp = char and char:FindFirstChild("HumanoidRootPart")
        local head = char and char:FindFirstChild("Head")

        if not hrp or not head or not humanoid or humanoid.Health <= 0 then
            obj.Box.Visible = false
            obj.HealthBarBG.Visible = false
            obj.HealthBar.Visible = false
            obj.Name.Visible = false
            obj.Distance.Visible = false
            continue
        end

        local hrpScreen, hrpOnScreen = Camera:WorldToViewportPoint(hrp.Position)

        if not hrpOnScreen then
            obj.Box.Visible = false
            obj.HealthBarBG.Visible = false
            obj.HealthBar.Visible = false
            obj.Name.Visible = false
            obj.Distance.Visible = false
            continue
        end

        
        local headScreen = Camera:WorldToViewportPoint(head.Position + Vector3.new(0, head.Size.Y / 2, 0))
        local footScreen = Camera:WorldToViewportPoint(hrp.Position - Vector3.new(0, 3.5, 0))
        
        local height = math.abs(headScreen.Y - footScreen.Y)
        local width = height * 0.55
        local x = hrpScreen.X - width / 2
        local y = headScreen.Y

        
        if ESP.Box then
            obj.Box.Position = Vector2.new(x, y)
            obj.Box.Size = Vector2.new(width, height)
            obj.Box.Visible = true
        else
            obj.Box.Visible = false
        end

        
        if ESP.HealthBar then
            local healthPct = math.clamp(humanoid.Health / humanoid.MaxHealth, 0, 1)
            local barWidth = 3
            local barPadding = 5
            local barX = x - barWidth - barPadding

            
            obj.HealthBarBG.Position = Vector2.new(barX, y)
            obj.HealthBarBG.Size = Vector2.new(barWidth, height)
            obj.HealthBarBG.Visible = true

            
            local healthHeight = height * healthPct
            obj.HealthBar.Position = Vector2.new(barX, y + (height - healthHeight))
            obj.HealthBar.Size = Vector2.new(barWidth, healthHeight)
            obj.HealthBar.Color = Color3.fromHSV(healthPct * 0.35, 1, 1) -- Transiciona de Verde para Vermelho
            obj.HealthBar.Visible = true
        else
            obj.HealthBarBG.Visible = false
            obj.HealthBar.Visible = false
        end

        
        if ESP.Name then
            obj.Name.Text = player.Name
            obj.Name.Position = Vector2.new(hrpScreen.X, y - 16)
            obj.Name.Visible = true
        else
            obj.Name.Visible = false
        end

        
        if ESP.Distance then
            local localChar = LocalPlayer.Character
            local localHRP = localChar and localChar:FindFirstChild("HumanoidRootPart")
            local dist = localHRP and math.floor((hrp.Position - localHRP.Position).Magnitude) or 0
            
            obj.Distance.Text = dist .. "m"
            obj.Distance.Position = Vector2.new(hrpScreen.X, y + height + 2)
            obj.Distance.Visible = true
        else
            obj.Distance.Visible = false
        end
    end
end

Players.PlayerRemoving:Connect(removeESP)


local Projectile = require(ReplicatedStorage.ModuleScripts.GunModules.Projectile)
local oldCast = Projectile.Cast

Projectile.Cast = function(self, bulletId, origin, endpoint, force)
    if NoSpread.Enabled then
        endpoint = origin + Camera.CFrame.LookVector * 800
    end
    if SilentAim.Enabled then
        local target = getClosestPlayer()
        if target then
            local char = target.Character
            local targetPart = char:FindFirstChild(SilentAim.TargetPart) or char:FindFirstChild("HumanoidRootPart")
            if targetPart then
                endpoint = targetPart.Position
            end
        end
    end
    if BulletSpeed.Enabled then
        force = BulletSpeed.Speed
    end
    return oldCast(self, bulletId, origin, endpoint, force)
end

-- Loop de renderização ativo via RenderStepped
RunService.RenderStepped:Connect(function(dt)
    if FOVField.Enabled then
        Camera.FieldOfView = FOVField.Value
    end

    updateESP()
end)
