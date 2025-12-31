local Players = game:GetService("Players")
local Workspace = game:GetService("Workspace")
local Lighting = game:GetService("Lighting")
local RunService = game:GetService("RunService")
local player = Players.LocalPlayer

local xrayActive = false
local noSunActive = false
local autoExitBrainrot = false
local savedPosition = nil
local uiVisible = true

-- --- INTERFACE ---
local sg = Instance.new("ScreenGui", player.PlayerGui)
sg.Name = "HZ_HUB_V40_RESTORED"
sg.ResetOnSpawn = false

local frame = Instance.new("Frame", sg)
frame.Size = UDim2.new(0, 180, 0, 390) 
frame.Position = UDim2.new(0.02, 0, 0.35, 0)
frame.BackgroundColor3 = Color3.fromRGB(15, 15, 15)
frame.Active = true
frame.Draggable = true
Instance.new("UICorner", frame)

local title = Instance.new("TextLabel", frame)
title.Size = UDim2.new(1, 0, 0, 35)
title.Text = "HZ HUB V40"
title.BackgroundTransparency = 1
title.Font = Enum.Font.GothamBold
title.TextSize = 20
title.TextColor3 = Color3.new(1, 1, 1)

-- Título RGB
task.spawn(function()
    while true do
        for i = 0, 1, 0.01 do
            title.TextColor3 = Color3.fromHSV(i, 1, 1)
            task.wait(0.05)
        end
    end
end)

-- --- FUNÇÃO BOTÕES ---
local function createBtn(pos, text, color)
    local btn = Instance.new("TextButton", frame)
    btn.Size = UDim2.new(0, 160, 0, 35)
    btn.Position = pos
    btn.Text = text
    btn.BackgroundColor3 = color
    btn.TextColor3 = Color3.new(1, 1, 1)
    btn.Font = Enum.Font.SourceSansBold
    btn.TextSize = 11
    Instance.new("UICorner", btn)
    return btn
end

local btnXray = createBtn(UDim2.new(0, 10, 0, 45), "X-RAY [OFF]", Color3.fromRGB(40, 40, 40))
local btnSun = createBtn(UDim2.new(0, 10, 0, 85), "SEM SOL [OFF]", Color3.fromRGB(40, 40, 40))
local btnBrainrot = createBtn(UDim2.new(0, 10, 0, 125), "SAIR AO ENTREGAR [OFF]", Color3.fromRGB(40, 40, 40))
local btnSavePos = createBtn(UDim2.new(0, 10, 0, 165), "SALVAR POSIÇÃO", Color3.fromRGB(0, 80, 150))
local btnInstantTP = createBtn(UDim2.new(0, 10, 0, 205), "INSTANT TP (SAFE)", Color3.fromRGB(150, 0, 150))
local btnHide = createBtn(UDim2.new(0, 10, 0, 270), "OCULTAR PAINEL", Color3.fromRGB(60, 60, 60))
local btnExit = createBtn(UDim2.new(0, 10, 0, 310), "SAIR DO SERVIDOR", Color3.fromRGB(150, 0, 0))

-- --- LÓGICA V40 (ANTI-PULLBACK POR ANCORAGEM) ---
btnSavePos.MouseButton1Click:Connect(function()
    if player.Character and player.Character:FindFirstChild("HumanoidRootPart") then
        savedPosition = player.Character.HumanoidRootPart.CFrame
        btnSavePos.Text = "POSIÇÃO SALVA!"
        task.wait(1)
        btnSavePos.Text = "SALVAR POSIÇÃO"
    end
end)

btnInstantTP.MouseButton1Click:Connect(function()
    local char = player.Character
    local hrp = char and char:FindFirstChild("HumanoidRootPart")
    
    if hrp and savedPosition then
        -- Reset de velocidade física
        hrp.AssemblyLinearVelocity = Vector3.new(0,0,0)
        
        -- Teleporte Direto
        hrp.CFrame = savedPosition
        
        -- SISTEMA V40: Ancora o personagem por 0.5s para forçar o servidor a aceitar
        hrp.Anchored = true
        task.wait(0.5)
        hrp.Anchored = false
    else
        btnInstantTP.Text = "SEM POSIÇÃO!"
        task.wait(1)
        btnInstantTP.Text = "INSTANT TP (SAFE)"
    end
end)

-- --- CONEXÕES ---
btnXray.MouseButton1Click:Connect(function()
    xrayActive = not xrayActive
    btnXray.Text = xrayActive and "X-RAY [ON]" or "X-RAY [OFF]"
    btnXray.BackgroundColor3 = xrayActive and Color3.fromRGB(0, 120, 0) or Color3.fromRGB(40, 40, 40)
    if not xrayActive then
        for _, obj in pairs(Workspace:GetDescendants()) do
            if obj:IsA("BasePart") then obj.LocalTransparencyModifier = 0 end
        end
    end
end)

btnSun.MouseButton1Click:Connect(function()
    noSunActive = not noSunActive
    btnSun.Text = noSunActive and "SEM SOL [ON]" or "SEM SOL [OFF]"
    btnSun.BackgroundColor3 = noSunActive and Color3.fromRGB(0, 120, 0) or Color3.fromRGB(40, 40, 40)
end)

btnBrainrot.MouseButton1Click:Connect(function()
    autoExitBrainrot = not autoExitBrainrot
    btnBrainrot.Text = autoExitBrainrot and "SAIR AO ENTREGAR [ON]" or "SAIR AO ENTREGAR [OFF]"
    btnBrainrot.BackgroundColor3 = autoExitBrainrot and Color3.fromRGB(0, 120, 0) or Color3.fromRGB(40, 40, 40)
end)

-- Auto-Sair (V40 Style)
player.CharacterAdded:Connect(function(char)
    char.ChildRemoved:Connect(function(child)
        if autoExitBrainrot and string.find(string.lower(child.Name), "brainrot") then
            task.wait(0.1)
            player:Kick("HZ HUB: Entrega detectada!")
        end
    end)
end)

-- X-Ray Loop
task.spawn(function()
    while true do
        if xrayActive then
            for _, obj in pairs(Workspace:GetDescendants()) do
                if obj:IsA("BasePart") and not obj:IsDescendantOf(player.Character) and obj.Name ~= "Baseplate" then
                    if obj.LocalTransparencyModifier ~= 0.7 then obj.LocalTransparencyModifier = 0.7 end
                end
            end
        end
        task.wait(1.5)
    end
end)

-- Ocultar / Mostrar
local openIcon = Instance.new("ImageButton", sg)
openIcon.Size = UDim2.new(0, 50, 0, 50)
openIcon.Position = UDim2.new(0.02, 0, 0.4, 0)
openIcon.Image = "https://media.discordapp.net/attachments/1450305850936660109/1455947706982731797/0dbb69f430822a2cdf4cc730d6560529.webp"
openIcon.Visible = false
Instance.new("UICorner", openIcon)

btnHide.MouseButton1Click:Connect(function()
    frame.Visible = false
    openIcon.Visible = true
end)
openIcon.MouseButton1Click:Connect(function()
    frame.Visible = true
    openIcon.Visible = false
end)

btnExit.MouseButton1Click:Connect(function() player:Kick("Saída Manual.") end)

-- Sem Sol Loop
RunService.Heartbeat:Connect(function()
    if noSunActive then Lighting.ClockTime = 0 Lighting.GlobalShadows = false end
end)
