--// SKYNET PvP Mobile v1.0 – tudo em UM arquivo, copie e cole no executor
--// compatível com KRNL, Synapse, Fluxus, Delta, Arceus X, etc.

-- CONFIGURAÇÕES (mude aqui se quiser)
local CFG = {
    ESP_COR_CABECA = Color3.fromRGB(255,0,0),   -- cor da cabeça no ESP
    COR_CEU        = Color3.fromRGB(120,120,120),-- cinza do céu
    DISTANCIA_MAX  = 250,                        -- raio de renderização (studs)
    LARGURA_CIRCLE = 3                           -- espessura do círculo na cabeça
}

-- SERVIÇOS
local Players   = game:GetService("Players")
local Run       = game:GetService("RunService")
local UIS       = game:GetService("UserInputService")
local Tween     = game:GetService("TweenService")

-- PLAYER
local player    = Players.LocalPlayer
local camera    = workspace.CurrentCamera

-- ARMAR O SHIFT-LOCK MOBILE
local function forceShiftLock()
    player.DevEnableMouseLock = true
    UIS.MouseBehavior = Enum.MouseBehavior.LockCenter
end
player.CharacterAdded:Connect(forceShiftLock)
forceShiftLock()

-- MUDAR CÉU
local function setCeuCinza()
    local sky = Instance.new("Sky")
    sky.SkyboxBk = "rbxassetid://9851144463"
    sky.SkyboxDn = "rbxassetid://9851144463"
    sky.SkyboxFt = "rbxassetid://9851144463"
    sky.SkyboxLf = "rbxassetid://9851144463"
    sky.SkyboxRt = "rbxassetid://9851144463"
    sky.SkyboxUp = "rbxassetid://9851144463"
    sky.StarCount = 0
    game.Lighting.TimeOfDay = "12:00:00"
    game.Lighting:ClearAllChildren()
    sky.Parent = game.Lighting
end
setCeuCinza()

-- ESP E "GRUDAR NA CABEÇA"
local espFolder = Instance.new("Folder", camera)
espFolder.Name = "SKYNET_ESP"

local function createEsp(alvo)
    local head = alvo:WaitForChild("Head",5)
    if not head then return end

    local circle = Drawing.new("Circle")
    circle.Visible = false
    circle.Color = CFG.ESP_COR_CABECA
    circle.Thickness = CFG.LARGURA_CIRCLE
    circle.NumSides = 20
    circle.Radius = 12

    local conn; conn = Run.RenderStepped:Connect(function()
        if not alvo.Parent or not head then
            circle:Remove(); conn:Disconnect(); return
        end
        local pos, vis = camera:WorldToViewportPoint(head.Position)
        if vis and (head.Position - camera.CFrame.Position).Magnitude <= CFG.DISTANCIA_MAX then
            circle.Position = Vector2.new(pos.X, pos.Y)
            circle.Visible = true
        else
            circle.Visible = false
        end
    end)
end

-- CRIAR ESP PARA JOGADORES JÁ EXISTENTES
for _,p in ipairs(Players:GetPlayers()) do
    if p ~= player and p.Character then
        createEsp(p.Character)
    end
end

-- CRIAR ESP PARA NOVOS JOGADORES
Players.PlayerAdded:Connect(function(p)
    p.CharacterAdded:Connect(function(char)
        createEsp(char)
    end)
end)

-- "GRUDAR NA CABEÇA" (sem aimbot, apenas ajusta yaw suave)
Run.RenderStepped:Connect(function()
    local char = player.Character
    if not char or not char:FindFirstChild("HumanoidRootPart") then return end
    local root = char.HumanoidRootPart

    local maisPerto,dist = nil,math.huge
    for _,p in ipairs(Players:GetPlayers()) do
        if p ~= player and p.Character and p.Character:FindFirstChild("Head") then
            local d = (p.Character.Head.Position - root.Position).Magnitude
            if d < dist and d <= CFG.DISTANCIA_MAX then
                dist = d
                maisPerto = p.Character.Head
            end
        end
    end

    if maisPerto then
        local look = CFrame.new(root.Position, Vector3.new(maisPerto.Position.X, root.Position.Y, maisPerto.Position.Z))
        root.CFrame = root.CFrame:Lerp(look, 0.25) -- suavidade
    end
end)

-- FIM – SKYNET PvP Mobile pronto.
