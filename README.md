local Players = game:GetService("Players")
local player = Players.LocalPlayer

-- COORDENADAS
local BANK   = Vector3.new(-284.94, 5.48, 511.31)
local STORE  = Vector3.new(-41.76, 3.50, 254.39)
local ESCAPE = Vector3.new(1368.90, 33.23, -641.10)

-- TP DIRETO (NÃO SOBE / NÃO AFUNDA)
local function tpDirect(pos)
	local char = player.Character or player.CharacterAdded:Wait()
	local hrp = char:WaitForChild("HumanoidRootPart")

	local startPos = pos - Vector3.new(0, 15, 0)

	local params = RaycastParams.new()
	params.FilterDescendantsInstances = {char}
	params.FilterType = Enum.RaycastFilterType.Blacklist
	params.IgnoreWater = true

	local ray = workspace:Raycast(startPos, Vector3.new(0, -25, 0), params)

	local finalPos
	if ray then
		finalPos = ray.Position + Vector3.new(0, 3, 0)
	else
		finalPos = startPos
	end

	hrp.CFrame = CFrame.new(finalPos)
end

-- GUI
local gui = Instance.new("ScreenGui")
gui.Name = "menu fram broh by cezar"
gui.Parent = player.PlayerGui

local frame = Instance.new("Frame", gui)
frame.Size = UDim2.new(0, 240, 0, 190)
frame.Position = UDim2.new(0.03, 0, 0.35, 0)
frame.BackgroundColor3 = Color3.fromRGB(20,20,20)
frame.BorderSizePixel = 0
frame.Active = true
frame.Draggable = true
Instance.new("UICorner", frame).CornerRadius = UDim.new(0, 14)

local title = Instance.new("TextLabel", frame)
title.Size = UDim2.new(1,0,0,35)
title.BackgroundTransparency = 1
title.Text = "menu fram broh by cezar"
title.Font = Enum.Font.GothamBold
title.TextSize = 15
title.TextColor3 = Color3.new(1,1,1)

local function makeButton(text, y, callback)
	local b = Instance.new("TextButton", frame)
	b.Size = UDim2.new(0.9,0,0,40)
	b.Position = UDim2.new(0.05,0,y,0)
	b.Text = text
	b.Font = Enum.Font.GothamBold
	b.TextSize = 14
	b.TextColor3 = Color3.new(1,1,1)
	b.BackgroundColor3 = Color3.fromRGB(45,45,45)
	b.BorderSizePixel = 0
	Instance.new("UICorner", b).CornerRadius = UDim.new(0, 10)
	b.MouseButton1Click:Connect(callback)
end

-- BOTÕES
makeButton("🏦 Banco", 0.25, function()
	tpDirect(BANK)
end)

makeButton("🏪 Loja", 0.5, function()
	tpDirect(STORE)
end)

makeButton("🚀 Fuga", 0.75, function()
	tpDirect(ESCAPE)
end)
