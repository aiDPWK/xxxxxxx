-- SwitchHub - Auto Farm Raid + Auto Cards + Auto Modifiers
-- For your own game only

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")

local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

-- ====================== SETTINGS / REMOTES ======================
-- [ADAPT] Put your real remotes here
local Remotes = {
	StartRaid     = nil, -- ReplicatedStorage.Remotes.StartRaid
	Attack        = nil, -- ReplicatedStorage.Remotes.Attack
	SelectCard    = nil, -- ReplicatedStorage.Remotes.SelectCard
	SelectModifier= nil, -- ReplicatedStorage.Remotes.SelectModifier
}

-- Preferred cards & modifiers (change to the ones you want)
local PreferredCards = {
	"CardName1",
	"CardName2",
	"CardName3"
}

local PreferredModifiers = {
	"ModifierName1",
	"ModifierName2",
	"ModifierName3"
}

-- ====================== FARM MODULE ======================
local FarmModule = {
	IsFarming = false,
	AutoCards = false,
	AutoModifiers = false,
	Connection = nil
}

function FarmModule:StartFarm()
	if self.IsFarming then return end
	self.IsFarming = true

	self.Connection = RunService.Heartbeat:Connect(function()
		if not self.IsFarming then return end

		local character = player.Character
		if not character then return end

		local root = character:FindFirstChild("HumanoidRootPart")
		local humanoid = character:FindFirstChild("Humanoid")
		if not root or not humanoid or humanoid.Health <= 0 then return end

		-- Find nearest enemy
		local nearest = nil
		local closestDist = math.huge

		for _, obj in ipairs(workspace:GetChildren()) do
			if obj:IsA("Model") and obj ~= character then
				local enemyHumanoid = obj:FindFirstChild("Humanoid")
				local enemyRoot = obj:FindFirstChild("HumanoidRootPart")
				if enemyHumanoid and enemyRoot and enemyHumanoid.Health > 0 then
					local dist = (root.Position - enemyRoot.Position).Magnitude
					if dist < closestDist and dist < 80 then
						closestDist = dist
						nearest = obj
					end
				end
			end
		end

		if nearest then
			root.CFrame = nearest.HumanoidRootPart.CFrame * CFrame.new(0, 0, 4)
			if Remotes.Attack then
				pcall(function()
					Remotes.Attack:FireServer(nearest)
				end)
			end
		else
			if Remotes.StartRaid then
				pcall(function()
					Remotes.StartRaid:FireServer()
				end)
			end
		end
	end)
end

function FarmModule:StopFarm()
	self.IsFarming = false
	if self.Connection then
		self.Connection:Disconnect()
		self.Connection = nil
	end
end

function FarmModule:ToggleCards(state)
	self.AutoCards = state
	if state then
		task.spawn(function()
			while self.AutoCards do
				-- [ADAPT] Replace with your actual card selection logic
				if Remotes.SelectCard then
					for _, cardName in ipairs(PreferredCards) do
						pcall(function()
							Remotes.SelectCard:FireServer(cardName)
						end)
					end
				end
				task.wait(1.5)
			end
		end)
	end
end

function FarmModule:ToggleModifiers(state)
	self.AutoModifiers = state
	if state then
		task.spawn(function()
			while self.AutoModifiers do
				-- [ADAPT] Replace with your actual modifier selection logic
				if Remotes.SelectModifier then
					for _, modName in ipairs(PreferredModifiers) do
						pcall(function()
							Remotes.SelectModifier:FireServer(modName)
						end)
					end
				end
				task.wait(1.5)
			end
		end)
	end
end

-- ====================== UI ======================
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "SwitchHub"
screenGui.ResetOnSpawn = false
screenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
screenGui.Parent = playerGui

local main = Instance.new("Frame")
main.Name = "Main"
main.Size = UDim2.new(0, 460, 0, 320)
main.Position = UDim2.new(0.5, -230, 0.5, -160)
main.BackgroundColor3 = Color3.fromRGB(18, 12, 28)
main.BorderSizePixel = 0
main.Active = true
main.Draggable = true
main.Parent = screenGui

local corner = Instance.new("UICorner")
corner.CornerRadius = UDim.new(0, 10)
corner.Parent = main

local stroke = Instance.new("UIStroke")
stroke.Color = Color3.fromRGB(90, 40, 160)
stroke.Thickness = 1.5
stroke.Parent = main

-- Title
local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, 0, 0, 36)
title.BackgroundTransparency = 1
title.Text = "Switch Hub  [ Series X ]"
title.TextColor3 = Color3.fromRGB(200, 140, 255)
title.Font = Enum.Font.GothamBold
title.TextSize = 16
title.Parent = main

-- Left Section (Farming)
local leftSection = Instance.new("Frame")
leftSection.Size = UDim2.new(0.48, 0, 1, -50)
leftSection.Position = UDim2.new(0.02, 0, 0, 42)
leftSection.BackgroundColor3 = Color3.fromRGB(25, 16, 38)
leftSection.BorderSizePixel = 0
leftSection.Parent = main

local leftCorner = Instance.new("UICorner")
leftCorner.CornerRadius = UDim.new(0, 8)
leftCorner.Parent = leftSection

local leftTitle = Instance.new("TextLabel")
leftTitle.Size = UDim2.new(1, 0, 0, 28)
leftTitle.BackgroundTransparency = 1
leftTitle.Text = "Farming"
leftTitle.TextColor3 = Color3.fromRGB(180, 120, 255)
leftTitle.Font = Enum.Font.GothamBold
leftTitle.TextSize = 14
leftTitle.Parent = leftSection

-- Right Section (Cards & Modifiers)
local rightSection = Instance.new("Frame")
rightSection.Size = UDim2.new(0.48, 0, 1, -50)
rightSection.Position = UDim2.new(0.50, 0, 0, 42)
rightSection.BackgroundColor3 = Color3.fromRGB(25, 16, 38)
rightSection.BorderSizePixel = 0
rightSection.Parent = main

local rightCorner = Instance.new("UICorner")
rightCorner.CornerRadius = UDim.new(0, 8)
rightCorner.Parent = rightSection

local rightTitle = Instance.new("TextLabel")
rightTitle.Size = UDim2.new(1, 0, 0, 28)
rightTitle.BackgroundTransparency = 1
rightTitle.Text = "Cards & Modifiers"
rightTitle.TextColor3 = Color3.fromRGB(180, 120, 255)
rightTitle.Font = Enum.Font.GothamBold
rightTitle.TextSize = 14
rightTitle.Parent = rightSection

-- Helper to create toggles
local function CreateToggle(parent, text, positionY)
	local btn = Instance.new("TextButton")
	btn.Size = UDim2.new(0.9, 0, 0, 30)
	btn.Position = UDim2.new(0.05, 0, 0, positionY)
	btn.BackgroundColor3 = Color3.fromRGB(40, 25, 60)
	btn.Text = "☐  " .. text
	btn.TextColor3 = Color3.fromRGB(220, 220, 220)
	btn.Font = Enum.Font.Gotham
	btn.TextSize = 13
	btn.TextXAlignment = Enum.TextXAlignment.Left
	btn.Parent = parent

	local btnCorner = Instance.new("UICorner")
	btnCorner.CornerRadius = UDim.new(0, 6)
	btnCorner.Parent = btn

	return btn
end

-- Toggles
local farmToggle = CreateToggle(leftSection, "Auto Farm Raid", 40)
local cardsToggle = CreateToggle(rightSection, "Auto Select Cards", 40)
local modifiersToggle = CreateToggle(rightSection, "Auto Select Modifiers", 80)

-- Status Label
local statusLabel = Instance.new("TextLabel")
statusLabel.Size = UDim2.new(0.9, 0, 0, 24)
statusLabel.Position = UDim2.new(0.05, 0, 0, 90)
statusLabel.BackgroundTransparency = 1
statusLabel.Text = "Status: Idle"
statusLabel.TextColor3 = Color3.fromRGB(160, 160, 180)
statusLabel.Font = Enum.Font.Gotham
statusLabel.TextSize = 12
statusLabel.TextXAlignment = Enum.TextXAlignment.Left
statusLabel.Parent = leftSection

-- Toggle Logic
local function SetToggleState(btn, state, onText)
	if state then
		btn.Text = "☑  " .. onText
		btn.BackgroundColor3 = Color3.fromRGB(50, 120, 60)
	else
		btn.Text = "☐  " .. onText
		btn.BackgroundColor3 = Color3.fromRGB(40, 25, 60)
	end
end

farmToggle.MouseButton1Click:Connect(function()
	if FarmModule.IsFarming then
		FarmModule:StopFarm()
		SetToggleState(farmToggle, false, "Auto Farm Raid")
		statusLabel.Text = "Status: Idle"
		statusLabel.TextColor3 = Color3.fromRGB(160, 160, 180)
	else
		FarmModule:StartFarm()
		SetToggleState(farmToggle, true, "Auto Farm Raid")
		statusLabel.Text = "Status: Farming..."
		statusLabel.TextColor3 = Color3.fromRGB(100, 255, 130)
	end
end)

cardsToggle.MouseButton1Click:Connect(function()
	local newState = not FarmModule.AutoCards
	FarmModule:ToggleCards(newState)
	SetToggleState(cardsToggle, newState, "Auto Select Cards")
end)

modifiersToggle.MouseButton1Click:Connect(function()
	local newState = not FarmModule.AutoModifiers
	FarmModule:ToggleModifiers(newState)
	SetToggleState(modifiersToggle, newState, "Auto Select Modifiers")
end)

print("[SwitchHub] Loaded - Auto Farm + Cards + Modifiers")
