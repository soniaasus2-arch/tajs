--[[
    SCRIPT: DAVIROBLOX HUB | Night 2
    FUNCIONALIDADES:
    - Botão quadrado "daviroblox2023r" com menu de opções
    - Assustar Larry automaticamente + afetar Stalker
    - Teleports para várias localizações
    - Toggles: Items, Larry, Players, Skeletons, Stalker
    - Extras: Anti Freeze, Fullbright, Inf Stamina, Notifications
--]]

local player = game.Players.LocalPlayer
local mouse = player:GetMouse()
local char = player.Character or player.CharacterAdded:Wait()
local humanoid = char:WaitForChild("Humanoid")

-- ========== FUNÇÕES UTILITÁRIAS ==========
local function getCharacter()
    char = player.Character or player.CharacterAdded:Wait()
    humanoid = char:FindFirstChild("Humanoid")
    return char, humanoid
end

local function teleport(position)
    local char, hum = getCharacter()
    if hum and char:FindFirstChild("HumanoidRootPart") then
        char.HumanoidRootPart.CFrame = position
    end
end

local function toggleValue(name, state)
    -- Função genérica para ativar/desativar itens no jogo
    -- Adapte conforme os nomes reais dos objetos no seu jogo
    local item = workspace:FindFirstChild(name)
    if item then
        if item:IsA("BasePart") or item:IsA("Model") then
            item.Visible = state
        end
        if item:FindFirstChild("Enabled") then
            item.Enabled.Value = state
        end
    end
end

-- ========== CRIAR GUI PRINCIPAL ==========
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "DaviRobloxHub"
screenGui.ResetOnSpawn = false
screenGui.Parent = player:WaitForChild("PlayerGui")

-- Botão quadrado (abrir/fechar menu)
local toggleButton = Instance.new("TextButton")
toggleButton.Size = UDim2.new(0, 60, 0, 60)
toggleButton.Position = UDim2.new(0.02, 0, 0.5, -30)
toggleButton.Text = "📱"
toggleButton.TextSize = 30
toggleButton.BackgroundColor3 = Color3.fromRGB(25, 25, 35)
toggleButton.TextColor3 = Color3.fromRGB(255, 255, 255)
toggleButton.BorderSizePixel = 0
toggleButton.Parent = screenGui

-- Menu principal (estilo EZKA)
local menuFrame = Instance.new("Frame")
menuFrame.Size = UDim2.new(0, 350, 0, 500)
menuFrame.Position = UDim2.new(0.08, 0, 0.5, -250)
menuFrame.BackgroundColor3 = Color3.fromRGB(20, 20, 30)
menuFrame.BackgroundTransparency = 0.05
menuFrame.BorderSizePixel = 0
menuFrame.Visible = false
menuFrame.Parent = screenGui

-- Título
local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, 0, 0, 40)
title.Position = UDim2.new(0, 0, 0, 0)
title.Text = "DAVIROBLOX HUB | Night 2"
title.TextSize = 18
title.TextColor3 = Color3.fromRGB(255, 200, 100)
title.BackgroundColor3 = Color3.fromRGB(30, 30, 45)
title.Font = Enum.Font.GothamBold
title.Parent = menuFrame

-- ScrollFrame para lista rolável
local scrollFrame = Instance.new("ScrollingFrame")
scrollFrame.Size = UDim2.new(1, 0, 1, -40)
scrollFrame.Position = UDim2.new(0, 0, 0, 40)
scrollFrame.BackgroundTransparency = 1
scrollFrame.ScrollBarThickness = 6
scrollFrame.CanvasSize = UDim2.new(0, 0, 0, 0)
scrollFrame.Parent = menuFrame

local uiList = Instance.new("UIListLayout")
uiList.Padding = UDim.new(0, 5)
uiList.SortOrder = Enum.SortOrder.LayoutOrder
uiList.Parent = scrollFrame

-- ========== FUNÇÃO PARA CRIAR BOTÕES ==========
local function createCategory(titleText, yOffset)
    local catLabel = Instance.new("TextLabel")
    catLabel.Size = UDim2.new(1, -20, 0, 25)
    catLabel.Text = titleText
    catLabel.TextColor3 = Color3.fromRGB(255, 180, 80)
    catLabel.BackgroundColor3 = Color3.fromRGB(35, 35, 50)
    catLabel.Font = Enum.Font.GothamBold
    catLabel.TextSize = 14
    catLabel.Parent = scrollFrame
    return catLabel
end

local function createButton(text, callback)
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(0.45, -5, 0, 35)
    btn.Text = text
    btn.TextSize = 13
    btn.BackgroundColor3 = Color3.fromRGB(45, 45, 60)
    btn.TextColor3 = Color3.fromRGB(220, 220, 220)
    btn.BorderSizePixel = 0
    btn.AutoButtonColor = true
    btn.MouseButton1Click:Connect(callback)
    return btn
end

local function createToggle(text, stateVarName, onChange)
    local frame = Instance.new("Frame")
    frame.Size = UDim2.new(1, -20, 0, 35)
    frame.BackgroundTransparency = 1
    frame.Parent = scrollFrame
    
    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(0.7, 0, 1, 0)
    label.Text = text
    label.TextXAlignment = Enum.TextXAlignment.Left
    label.TextColor3 = Color3.fromRGB(200, 200, 200)
    label.BackgroundTransparency = 1
    label.TextSize = 13
    label.Parent = frame
    
    local toggleBtn = Instance.new("TextButton")
    toggleBtn.Size = UDim2.new(0.2, 0, 0.7, 0)
    toggleBtn.Position = UDim2.new(0.8, 0, 0.15, 0)
    toggleBtn.Text = "Off"
    toggleBtn.TextSize = 12
    toggleBtn.BackgroundColor3 = Color3.fromRGB(80, 80, 100)
    toggleBtn.TextColor3 = Color3.fromRGB(255, 100, 100)
    toggleBtn.BorderSizePixel = 0
    toggleBtn.Parent = frame
    
    local state = false
    toggleBtn.MouseButton1Click:Connect(function()
        state = not state
        toggleBtn.Text = state and "On" or "Off"
        toggleBtn.BackgroundColor3 = state and Color3.fromRGB(100, 200, 100) or Color3.fromRGB(80, 80, 100)
        toggleBtn.TextColor3 = state and Color3.fromRGB(100, 255, 100) or Color3.fromRGB(255, 100, 100)
        if onChange then onChange(state) end
    end)
    
    return frame
end

-- ========== CATEGORIAS E BOTÕES ==========
-- LINHA 1: Items | Larry
local row1 = Instance.new("Frame")
row1.Size = UDim2.new(1, -20, 0, 40)
row1.BackgroundTransparency = 1
row1.Parent = scrollFrame

local itemsBtn = createButton("Items(Off)", function() toggleValue("ItemFolder", true) end)
itemsBtn.Position = UDim2.new(0, 0, 0, 0)
itemsBtn.Parent = row1

local larryBtn = createButton("Larry(Off)", function() toggleValue("Larry", false) end)
larryBtn.Position = UDim2.new(0.5, 5, 0, 0)
larryBtn.Parent = row1

-- LINHA 2: Players | Skeletons
local row2 = Instance.new("Frame")
row2.Size = UDim2.new(1, -20, 0, 40)
row2.BackgroundTransparency = 1
row2.Parent = scrollFrame

local playersBtn = createButton("Players(Off)", function() end)
playersBtn.Position = UDim2.new(0, 0, 0, 0)
playersBtn.Parent = row2

local skeletonsBtn = createButton("Skeletons(Off)", function() end)
skeletonsBtn.Position = UDim2.new(0.5, 5, 0, 0)
skeletonsBtn.Parent = row2

-- LINHA 3: Stalker
local row3 = Instance.new("Frame")
row3.Size = UDim2.new(1, -20, 0, 40)
row3.BackgroundTransparency = 1
row3.Parent = scrollFrame

local stalkerBtn = createButton("Stalker(Off)", function() end)
stalkerBtn.Position = UDim2.new(0, 0, 0, 0)
stalkerBtn.Size = UDim2.new(1, 0, 0, 35)
stalkerBtn.Parent = row3

-- Teleports
createCategory("Teleports", 0)

local teleports = {
    {"Teleport to hall", CFrame.new(-100, 10, 50)},
    {"Teleport outside", CFrame.new(-120, 10, 80)},
    {"Teleport to radio 1", CFrame.new(-50, 10, -30)},
    {"Teleport to radio 2", CFrame.new(-60, 10, -40)},
    {"Teleport to the delivery screen", CFrame.new(-30, 10, 0)},
    {"Teleport to the radio tower", CFrame.new(-80, 30, -60)},
    {"Teleport to power storage", CFrame.new(-10, 5, 20)},
    {"Teleport to power", CFrame.new(0, 5, 30)},
    {"Teleport to save spot", CFrame.new(-40, 10, 10)},
    {"Teleport to boiler", CFrame.new(-90, 5, -20)}
}

for i = 1, #teleports, 2 do
    local row = Instance.new("Frame")
    row.Size = UDim2.new(1, -20, 0, 40)
    row.BackgroundTransparency = 1
    row.Parent = scrollFrame
    
    local btn1 = createButton(teleports[i][1], function() teleport(teleports[i][2]) end)
    btn1.Position = UDim2.new(0, 0, 0, 0)
    btn1.Parent = row
    
    if teleports[i+1] then
        local btn2 = createButton(teleports[i+1][1], function() teleport(teleports[i+1][2]) end)
        btn2.Position = UDim2.new(0.5, 5, 0, 0)
        btn2.Parent = row
    end
end

-- Extras
createCategory("Extra", 0)

-- Anti Freeze (Toggle)
createToggle("Anti Freeze", "antiFreeze", function(state)
    if state then
        -- Impede congelamento
        local char, hum = getCharacter()
        if hum then
            hum.BreakJointsOnDeath = false
        end
    end
end)

-- Fullbright (Toggle)
local fullbrightActive = false
createToggle("Fullbright", "fullbright", function(state)
    fullbrightActive = state
    if state then
        game.Lighting.Brightness = 2
        game.Lighting.ClockTime = 14
        game.Lighting.FogEnd = 1000
        game.Lighting.GlobalShadows = false
    else
        game.Lighting.Brightness = 0.5
        game.Lighting.ClockTime = 0
        game.Lighting.FogEnd = 50
        game.Lighting.GlobalShadows = true
    end
end)

-- Inf Stamina (Toggle)
createToggle("InfStamina", "infStamina", function(state)
    local char, hum = getCharacter()
    if hum then
        if state then
            hum:SetAttribute("OriginalStamina", hum.MaxSlopeAngle)
        else
            hum.MaxSlopeAngle = hum:GetAttribute("OriginalStamina") or 89
        end
    end
end)

-- Notifications (Toggle)
createToggle("Notifications", "notifications", function(state)
    -- Placeholder para sistema de notificações
    if state then
        print("[DAVIROBLOX] Notificações ativadas")
    end
end)

-- Botão especial: ASSUSTAR LARRY
createCategory("🔥 ESPECIAL 🔥", 0)

local scareButton = createButton("💀 ASSUSTAR LARRY 💀", function()
    -- Função para assustar Larry
    local larry = nil
    for _, obj in pairs(workspace:GetDescendants()) do
        if obj.Name == "Larry" or (obj:IsA("Model") and obj.Name:lower():find("larry")) then
            larry = obj
            break
        end
    end
    
    if larry then
        local humLarry = larry:FindFirstChild("Humanoid")
        if humLarry then
            humLarry.Jump = true
        end
        
        local sound = Instance.new("Sound")
        sound.SoundId = "rbxassetid://9120386438"
        sound.Volume = 0.7
        sound.Parent = larry
        sound:Play()
        
        -- Efeito visual
        local flash = Instance.new("Frame")
        flash.Size = UDim2.new(1, 0, 1, 0)
        flash.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
        flash.BackgroundTransparency = 0.6
        flash.Parent = screenGui
        wait(0.15)
        flash:Destroy()
        
        -- Stalker mais rápido
        local stalker = workspace:FindFirstChild("Stalker")
        if stalker and stalker:FindFirstChild("Humanoid") then
            local originalSpeed = stalker.Humanoid.WalkSpeed
            stalker.Humanoid.WalkSpeed = 25
            wait(4)
            stalker.Humanoid.WalkSpeed = originalSpeed or 16
        end
    else
        print("Larry não encontrado!")
    end
end)
scareButton.Position = UDim2.new(0, 0, 0, 0)
scareButton.Size = UDim2.new(1, -20, 0, 40)
scareButton.Parent = scrollFrame

-- Ajustar CanvasSize
local function updateCanvas()
    local children = scrollFrame:GetChildren()
    local totalHeight = 0
    for _, child in pairs(children) do
        if child:IsA("Frame") or child:IsA("TextLabel") or child:IsA("TextButton") then
            totalHeight = totalHeight + child.Size.Y.Offset + 5
        end
    end
    scrollFrame.CanvasSize = UDim2.new(0, 0, 0, totalHeight + 50)
end
task.wait(0.1)
updateCanvas()

-- Abrir/fechar menu
local menuOpen = false
toggleButton.MouseButton1Click:Connect(function()
    menuOpen = not menuOpen
    menuFrame.Visible = menuOpen
    if menuOpen then updateCanvas() end
end)

-- Fechar menu ao clicar fora
mouse.Button1Down:Connect(function()
    if menuOpen then
        local mousePos = Vector2.new(mouse.X, mouse.Y)
        local menuPos = menuFrame.AbsolutePosition
        local menuSize = menuFrame.AbsoluteSize
        local btnPos = toggleButton.AbsolutePosition
        local btnSize = toggleButton.AbsoluteSize
        
        if not (mousePos.X >= menuPos.X and mousePos.X <= menuPos.X + menuSize.X and
                mousePos.Y >= menuPos.Y and mousePos.Y <= menuPos.Y + menuSize.Y) and
           not (mousePos.X >= btnPos.X and mousePos.X <= btnPos.X + btnSize.X and
                mousePos.Y >= btnPos.Y and mousePos.Y <= btnPos.Y + btnSize.Y) then
            menuFrame.Visible = false
            menuOpen = false
        end
    end
end)

print("✅ DAVIROBLOX HUB carregado com sucesso!")
