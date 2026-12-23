local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Workspace = game:GetService("Workspace")
local UserInputService = game:GetService("UserInputService")

local LocalPlayer = Players.LocalPlayer

if game.PlaceId ~= 4924922222 then
	return
end

local function safeLoad(url)
	local ok, res = pcall(function()
		return loadstring(game:HttpGet(url))()
	end)
	return ok and res or nil
end

local function getRE(name)
	local re = ReplicatedStorage:FindFirstChild("RE")
	return re and re:FindFirstChild(name)
end

local function setRPText(mode, text)
	local re = getRE("1RPNam1eTex1t")
	if re and text and text ~= "" then
		pcall(function()
			re:FireServer(mode, text)
		end)
	end
end

local function setRPColor(mode, color)
	local re = getRE("1RPNam1eColo1r")
	if re and color then
		pcall(function()
			re:FireServer(mode, color)
		end)
	end
end

-- RP inicial seguro
task.spawn(function()
	task.wait(2)
	setRPText("RolePlayName", "FOX OFICIAL")
	setRPColor("PickingRPNameColor", Color3.fromRGB(168, 85, 247))
	setRPText("RolePlayBio", "FOX OFICIAL")
	setRPColor("PickingRPBioColor", Color3.fromRGB(15, 15, 20))
end)

local sanderXYUI = safeLoad("https://raw.githubusercontent.com/kigredns/testUIDK/refs/heads/main/SanderXYUI.lua")
if not sanderXYUI then
	warn("Não foi possível carregar o SanderXYUI.lua")
	return
end

local window = sanderXYUI:MakeWindow({
	Name = "FOX OFICIAL",
	HidePremium = false,
	SaveConfig = true,
	IntroEnabled = false,
	ConfigFolder = "FoxOficialCfg",
})

-- Botão flutuante FOX Hub (fundo preto, SEM borda, FOX branco e Hub vermelho)
local FoxGui = Instance.new("ScreenGui")
FoxGui.Name = "FoxHubToggleGui"
FoxGui.ResetOnSpawn = false
FoxGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
FoxGui.DisplayOrder = 999999

local okCore = pcall(function()
	FoxGui.Parent = game:GetService("CoreGui")
end)
if not okCore then
	FoxGui.Parent = LocalPlayer:WaitForChild("PlayerGui")
end

local FoxButton = Instance.new("TextButton")
FoxButton.Name = "FoxHubButton"
FoxButton.Size = UDim2.new(0, 74, 0, 74)
FoxButton.Position = UDim2.new(0, 18, 0.5, -37)
FoxButton.BackgroundColor3 = Color3.fromRGB(0, 0, 0) -- fundo preto
FoxButton.BorderSizePixel = 0
FoxButton.RichText = true
FoxButton.Text = '<font color="#FFFFFF">FOX</font>\n<font color="#FF2A2A">Hub</font>'
FoxButton.Font = Enum.Font.GothamBlack
FoxButton.TextSize = 15
FoxButton.TextWrapped = true
FoxButton.AutoButtonColor = false
FoxButton.Active = true
FoxButton.Parent = FoxGui

Instance.new("UICorner", FoxButton).CornerRadius = UDim.new(1, 0)

local dragging = false
local moved = false
local dragInput = nil
local dragStart = Vector2.zero
local startPos = UDim2.zero

FoxButton.InputBegan:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.Touch or input.UserInputType == Enum.UserInputType.MouseButton1 then
		dragging = true
		moved = false
		dragStart = input.Position
		startPos = FoxButton.Position

		input.Changed:Connect(function()
			if input.UserInputState == Enum.UserInputState.End then
				dragging = false
			end
		end)
	end
end)

FoxButton.InputChanged:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.Touch or input.UserInputType == Enum.UserInputType.MouseMovement then
		dragInput = input
	end
end)

UserInputService.InputChanged:Connect(function(input)
	if dragging and input == dragInput then
		local delta = input.Position - dragStart
		if delta.Magnitude > 8 then
			moved = true
		end
		FoxButton.Position = UDim2.new(
			startPos.X.Scale,
			startPos.X.Offset + delta.X,
			startPos.Y.Scale,
			startPos.Y.Offset + delta.Y
		)
	end
end)

local function findHubGui()
	for _, root in ipairs({game:GetService("CoreGui"), LocalPlayer:FindFirstChild("PlayerGui")}) do
		if root then
			for _, gui in ipairs(root:GetChildren()) do
				if gui ~= FoxGui and gui:IsA("ScreenGui") then
					local nameLower = string.lower(gui.Name)
					if nameLower:find("sander") or nameLower:find("orion") or nameLower:find("fox") or nameLower:find("brookhaven") or gui:FindFirstChild("Main") then
						return gui
					end
				end
			end
		end
	end
	return nil
end

-- Troca o ciano/fundo do SanderXYUI para preto e roxo
local function aplicarTemaRoxoPreto()
	local hubGui = findHubGui()
	if not hubGui then return end

	local function ehCianoOuAzulado(c)
		return c.B > 0.45 and c.G > 0.25 and c.R < 0.45
	end

	for _, obj in ipairs(hubGui:GetDescendants()) do
		if obj:IsA("Frame") or obj:IsA("ScrollingFrame") or obj:IsA("TextButton") then
			local bg = obj.BackgroundColor3
			if ehCianoOuAzulado(bg) then
				obj.BackgroundColor3 = Color3.fromRGB(130, 45, 220) -- roxo
			elseif obj.BackgroundTransparency < 0.9 and bg.R < 0.28 and bg.G < 0.28 and bg.B < 0.35 then
				obj.BackgroundColor3 = Color3.fromRGB(8, 8, 12) -- fundo preto
			end
		elseif obj:IsA("UIStroke") then
			obj.Color = Color3.fromRGB(168, 85, 247) -- bordas roxas
		elseif obj:IsA("ImageLabel") or obj:IsA("ImageButton") then
			if ehCianoOuAzulado(obj.ImageColor3) then
				obj.ImageColor3 = Color3.fromRGB(168, 85, 247)
			end
		end
	end
end

-- Pinta o título "Atualizações" pequeno em vermelho e "Novidades do Hub" médio
local function estilizarTextosInfo()
	local hubGui = findHubGui()
	if not hubGui then return end

	for _, lbl in ipairs(hubGui:GetDescendants()) do
		if lbl:IsA("TextLabel") then
			local txt = lbl.Text or ""
			if txt == "Atualizações" or txt:find("^Atualizações") then
				lbl.TextColor3 = Color3.fromRGB(255, 50, 50) -- vermelho
				lbl.TextSize = 12 -- pequeno
			elseif txt == "Novidades do Hub" or txt:find("Novidades do Hub") then
				lbl.TextColor3 = Color3.fromRGB(240, 235, 255)
				lbl.TextSize = 16 -- médio
			end
		end
	end
end

local menuVisivel = true

local function setHubVisible(state)
	menuVisivel = state
	local hubGui = findHubGui()
	if hubGui then
		hubGui.Enabled = state
		return
	end

	pcall(function()
		if typeof(window) == "table" and window.MainFrame then
			window.MainFrame.Visible = state
		elseif typeof(window) == "table" and window.Toggle then
			window:Toggle()
		elseif typeof(Library) == "table" and Library.ToggleUI then
			Library:ToggleUI()
		end
	end)
end

FoxButton.MouseButton1Click:Connect(function()
	if moved then return end
	setHubVisible(not menuVisivel)
end)

-- Aba Informações
local infoTab = window:MakeTab({
	Name = "ℹ️ Informações",
	Icon = "rbxassetid://7734021680",
	PremiumOnly = false,
})

infoTab:AddButton({
	Name = "Discord (Em desenvolvimento)",
	Callback = function()
		warn("Discord ainda está em desenvolvimento.")
	end,
})

infoTab:AddParagraph("Atualizações", "Novidades do Hub")

-- Aba Carnival (Balloon Aimbot)
local carnivalTab = window:MakeTab({
	Name = "Carnival",
	Icon = "rbxassetid://7734021680",
	PremiumOnly = false,
})

local aimbotEnabled = false
local aimbotSmooth = 0.7

local function getClosestBalloon()
	local folder = Workspace:FindFirstChild("SummerCarnival")
	folder = folder and folder:FindFirstChild("Map")
	folder = folder and folder:FindFirstChild("Attractions")
	folder = folder and folder:FindFirstChild("BalloonPop")
	folder = folder and folder:FindFirstChild("Balloons")
	if not folder then return nil end

	local camPos = Workspace.CurrentCamera.CFrame.Position
	local best, bestDist = nil, math.huge

	for _, item in ipairs(folder:GetChildren()) do
		local part = item:IsA("BasePart") and item
			or (item:IsA("Model") and (item.PrimaryPart or item:FindFirstChildWhichIsA("BasePart")))
		if part then
			local dist = (part.Position - camPos).Magnitude
			if dist < bestDist then
				bestDist = dist
				best = part
			end
		end
	end
	return best
end

RunService.RenderStepped:Connect(function()
	if not aimbotEnabled then return end
	local char = LocalPlayer.Character
	local hum = char and char:FindFirstChildOfClass("Humanoid")
	if not hum or hum.Health <= 0 then return end

	local targetPart = getClosestBalloon()
	if targetPart then
		local cam = Workspace.CurrentCamera
		cam.CFrame = cam.CFrame:Lerp(CFrame.new(cam.CFrame.Position, targetPart.Position), aimbotSmooth)
	end
end)

carnivalTab:AddToggle({
	Name = "Balloon Aimbot",
	Default = false,
	Callback = function(v)
		aimbotEnabled = v
	end,
})

-- Aba You
local youTab = window:MakeTab({
	Name = "You",
	Icon = "rbxassetid://7734021680",
	PremiumOnly = false,
})

youTab:AddTextbox({
	Name = "RolePlay Name",
	Default = "",
	TextDisappear = true,
	Callback = function(v)
		setRPText("RolePlayName", v)
	end,
})

youTab:AddTextbox({
	Name = "RolePlay Bio",
	Default = "",
	TextDisappear = true,
	Callback = function(v)
		setRPText("RolePlayBio", v)
	end,
})

local rgbNameConn, rgbBioConn
local hueName, hueBio = 0, 0

youTab:AddToggle({
	Name = "RGB Name",
	Default = false,
	Callback = function(v)
		if rgbNameConn then rgbNameConn:Disconnect(); rgbNameConn = nil end
		if v then
			rgbNameConn = RunService.Heartbeat:Connect(function(dt)
				hueName = (hueName + dt * 0.15) % 1
				setRPColor("PickingRPNameColor", Color3.fromHSV(hueName, 1, 1))
			end)
		end
	end,
})

youTab:AddToggle({
	Name = "RGB Bio",
	Default = false,
	Callback = function(v)
		if rgbBioConn then rgbBioConn:Disconnect(); rgbBioConn = nil end
		if v then
			rgbBioConn = RunService.Heartbeat:Connect(function(dt)
				hueBio = (hueBio + dt * 0.15) % 1
				setRPColor("PickingRPBioColor", Color3.fromHSV(hueBio, 1, 1))
			end)
		end
	end,
})

local rainbowEnabled = false
local rainbowColors = {
	"Bright red", "Bright orange", "Bright yellow",
	"Bright green", "Bright blue", "Bright violet",
}

task.spawn(function()
	while true do
		if rainbowEnabled then
			for _, c in ipairs(rainbowColors) do
				if not rainbowEnabled then break end
				local remotes = ReplicatedStorage:FindFirstChild("Remotes")
				local ev = remotes and remotes:FindFirstChild("ChangeBodyColor")
				if ev then pcall(function() ev:FireServer(c) end) end
				task.wait(0.3)
			end
		end
		task.wait(0.3)
	end
end)

youTab:AddToggle({
	Name = "Loop Rainbow Skin",
	Default = false,
	Callback = function(v)
		rainbowEnabled = v
	end,
})

-- Anti Sit
local antiSitEnabled = false
local seatConn

local function bindAntiSit(char)
	if seatConn then seatConn:Disconnect(); seatConn = nil end
	local hum = char and char:FindFirstChildOfClass("Humanoid")
	if not hum then return end

	hum:SetStateEnabled(Enum.HumanoidStateType.Seated, not antiSitEnabled)
	if antiSitEnabled and hum.Sit then
		hum.Sit = false
	end

	seatConn = hum.Seated:Connect(function(active)
		if antiSitEnabled and active then
			hum.Sit = false
			task.defer(function()
				hum:ChangeState(Enum.HumanoidStateType.GettingUp)
			end)
		end
	end)
end

youTab:AddToggle({
	Name = "Anti Sit",
	Default = false,
	Callback = function(v)
		antiSitEnabled = v
		if LocalPlayer.Character then
			bindAntiSit(LocalPlayer.Character)
		end
	end,
})

LocalPlayer.CharacterAdded:Connect(function(char)
	task.wait(0.5)
	bindAntiSit(char)
end)

-- Aplica o tema preto/roxo e o estilo da aba Informações depois que a UI terminar de montar
task.delay(0.5, function()
	aplicarTemaRoxoPreto()
	estilizarTextosInfo()
end)
