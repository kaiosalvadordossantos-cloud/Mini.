-- ===============================
-- LocalScript (StarterPlayerScripts)
-- ===============================
-- Painel Administrativo com abas (Armas/Carros) e whitelist

local ADMIN_USERIDS = {
    [7255074977] = true, -- Seu UserId!
}

local armas = {"Parafal", "uzi", "ia2", "g2", "ar15"}
local carros = {
    "F1 Ferrari",
    "f1 Mercedes",
    "Ferrari Purosangue",
    "cybertruck",
    "Lamborghini Urus",
    "Dodge Charger"
}

local player = game.Players.LocalPlayer
if not ADMIN_USERIDS[player.UserId] then
    return -- Só admins veem o painel
end

local function criarBotao(nome, parent, onClick, y)
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(1, 0, 0, 30)
    btn.Position = UDim2.new(0, 0, 0, y)
    btn.Text = nome
    btn.Parent = parent
    btn.BackgroundColor3 = Color3.fromRGB(45, 45, 45)
    btn.TextColor3 = Color3.fromRGB(255, 255, 255)
    btn.Font = Enum.Font.SourceSans
    btn.TextSize = 20
    btn.MouseButton1Click:Connect(function()
        onClick(nome)
    end)
    return btn
end

-- UI
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "AdminPanel"
screenGui.Parent = player:WaitForChild("PlayerGui")

local painel = Instance.new("Frame", screenGui)
painel.Size = UDim2.new(0, 320, 0, 420)
painel.Position = UDim2.new(0, 30, 0.5, -210)
painel.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
painel.BorderSizePixel = 0

local titulo = Instance.new("TextLabel", painel)
titulo.Size = UDim2.new(1, 0, 0, 40)
titulo.Text = "Painel Admin"
titulo.BackgroundTransparency = 1
titulo.TextColor3 = Color3.fromRGB(255, 255, 127)
titulo.Font = Enum.Font.SourceSansBold
titulo.TextSize = 24

-- Abas
local abaFrame = Instance.new("Frame", painel)
abaFrame.Position = UDim2.new(0, 0, 0, 40)
abaFrame.Size = UDim2.new(1, 0, 0, 40)
abaFrame.BackgroundTransparency = 1

local abaArmas = Instance.new("TextButton", abaFrame)
abaArmas.Size = UDim2.new(0.5, 0, 1, 0)
abaArmas.Position = UDim2.new(0, 0, 0, 0)
abaArmas.Text = "Armas"
abaArmas.BackgroundColor3 = Color3.fromRGB(45, 45, 45)
abaArmas.TextColor3 = Color3.fromRGB(255, 255, 255)
abaArmas.Font = Enum.Font.SourceSansBold
abaArmas.TextSize = 20

local abaCarros = Instance.new("TextButton", abaFrame)
abaCarros.Size = UDim2.new(0.5, 0, 1, 0)
abaCarros.Position = UDim2.new(0.5, 0, 0, 0)
abaCarros.Text = "Carros"
abaCarros.BackgroundColor3 = Color3.fromRGB(45, 45, 45)
abaCarros.TextColor3 = Color3.fromRGB(255, 255, 255)
abaCarros.Font = Enum.Font.SourceSansBold
abaCarros.TextSize = 20

-- Containers para botões de armas e carros
local armasContainer = Instance.new("Frame", painel)
armasContainer.Position = UDim2.new(0, 10, 0, 90)
armasContainer.Size = UDim2.new(1, -20, 1, -120)
armasContainer.BackgroundTransparency = 1

local carrosContainer = Instance.new("Frame", painel)
carrosContainer.Position = UDim2.new(0, 10, 0, 90)
carrosContainer.Size = UDim2.new(1, -20, 1, -120)
carrosContainer.BackgroundTransparency = 1

-- Preenche abas
for i, arma in ipairs(armas) do
    criarBotao(arma, armasContainer, function(nome)
        game.ReplicatedStorage.SpawnArma:FireServer(nome)
    end, (i - 1) * 35)
end

for i, carro in ipairs(carros) do
    criarBotao(carro, carrosContainer, function(nome)
        game.ReplicatedStorage.SpawnCarro:FireServer(nome)
    end, (i - 1) * 35)
end

-- Troca de abas
local function mostrarAba(nomeAba)
    armasContainer.Visible = nomeAba == "Armas"
    carrosContainer.Visible = nomeAba == "Carros"
    abaArmas.BackgroundColor3 = nomeAba == "Armas" and Color3.fromRGB(78, 78, 78) or Color3.fromRGB(45, 45, 45)
    abaCarros.BackgroundColor3 = nomeAba == "Carros" and Color3.fromRGB(78, 78, 78) or Color3.fromRGB(45, 45, 45)
end

abaArmas.MouseButton1Click:Connect(function() mostrarAba("Armas") end)
abaCarros.MouseButton1Click:Connect(function() mostrarAba("Carros") end)

-- Inicialmente mostra a aba de Armas
mostrarAba("Armas")

-- Botão para fechar
local fecharBtn = Instance.new("TextButton", painel)
fecharBtn.Size = UDim2.new(0, 60, 0, 30)
fecharBtn.Position = UDim2.new(1, -70, 0, 10)
fecharBtn.Text = "Fechar"
fecharBtn.BackgroundColor3 = Color3.fromRGB(120, 30, 30)
fecharBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
fecharBtn.MouseButton1Click:Connect(function()
    screenGui:Destroy()
end)

-- ===============================
-- Script do Servidor (ServerScriptService)
-- ===============================
-- ATENÇÃO: Coloque ESTA PARTE em ServerScriptService

--[[

local ADMIN_USERIDS = {
    [7255074977] = true,
}

local ReplicatedStorage = game:GetService("ReplicatedStorage")
local SpawnArma = ReplicatedStorage:WaitForChild("SpawnArma")
local SpawnCarro = ReplicatedStorage:WaitForChild("SpawnCarro")

SpawnArma.OnServerEvent:Connect(function(player, armaName)
    if not ADMIN_USERIDS[player.UserId] then
        player:Kick("Sem permissão administrativa.")
        return
    end
    local arma = ReplicatedStorage:FindFirstChild(armaName)
    if arma then
        arma:Clone().Parent = player.Backpack
    end
end)

SpawnCarro.OnServerEvent:Connect(function(player, carroName)
    if not ADMIN_USERIDS[player.UserId] then
        player:Kick("Sem permissão administrativa.")
        return
    end
    local carro = ReplicatedStorage:FindFirstChild(carroName)
    if carro and player.Character
