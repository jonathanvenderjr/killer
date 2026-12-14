--!strict
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")

local LocalPlayer = Players.LocalPlayer

-- Load your LinoriaMobileUI library from GitHub
local Library = loadstring(game:HttpGet("https://raw.githubusercontent.com/jonathanvenderjr/killer/refs/heads/main/src.txt"))()

-- 1. Create window
local Window = Library:CreateWindow({
	Title = "Killer Hub",
	Subtitle = "Linoria Mobile UI",
	ToggleKeybind = Enum.KeyCode.RightShift,
	Theme = "Tokyo Night",
})

Library:SetWatermark("Killer Hub | Mobile & Desktop")
Library:Notify("Loaded", "src.txt UI initialized.", 3)

-- 2. Create tabs
local MainTab = Window:AddTab("Main")
local VisualsTab = Window:AddTab("Visuals")
local SettingsTab = Window:AddTab("Settings")

-- 3. Main tab groupboxes
local PlayerBox = MainTab:AddGroupbox("Player", "left")
local MiscBox = MainTab:AddGroupbox("Misc", "right")

local speedToggle = PlayerBox:AddToggle("SpeedEnabled", {
	Text = "Custom WalkSpeed",
	Default = false,
	Callback = function(state: boolean)
		local char = LocalPlayer.Character
		local hum = char and char:FindFirstChildOfClass("Humanoid")
		if hum and not state then
			hum.WalkSpeed = 16
		end
	end,
})

local speedSlider = PlayerBox:AddSlider("WalkSpeedValue", {
	Text = "WalkSpeed",
	Min = 16,
	Max = 100,
	Default = 24,
	Rounding = 0,
	Suffix = " spd",
	Callback = function(val: number)
		local char = LocalPlayer.Character
		local hum = char and char:FindFirstChildOfClass("Humanoid")
		if hum and speedToggle.Value then
			hum.WalkSpeed = val
		end
	end,
})

MiscBox:AddDropdown("ModeDropdown", {
	Text = "Mode",
	Values = { "Default", "Aggressive", "Safe" },
	Default = "Default",
	Callback = function(selected: string)
		print("Mode selected:", selected)
	end,
})

MiscBox:AddDropdown("ExtrasMulti", {
	Text = "Extras",
	Values = { "Auto Sprint", "No Fog", "Fast UI" },
	Default = { "Auto Sprint" },
	Multi = true,
	Callback = function(map: { [string]: boolean })
		for k, v in pairs(map) do
			if v then
				print("Enabled extra:", k)
			end
		end
	end,
})

MiscBox:AddInput("PrefixInput", {
	Text = "Chat Tag",
	Default = "[Zeta]",
	Placeholder = "Enter tag...",
	Callback = function(txt: string)
		print("Tag:", txt)
	end,
})

MiscBox:AddButton("Test Notify", function()
	Library:Notify("Button Pressed", "Callback executed cleanly.", 2.5)
end)

-- 4. Visuals tab
local VisBox = VisualsTab:AddGroupbox("Visuals", "left")

VisBox:AddToggle("ColorEnabled", {
	Text = "Enable Accent Preview",
	Default = true,
})

VisBox:AddColorPicker("PreviewColor", {
	Text = "Preview Color",
	Default = Color3.fromRGB(122, 162, 247),
	Callback = function(col: Color3)
		print("Color hex:", "#" .. col:ToHex())
	end,
})

VisBox:AddKeyPicker("QuickBind", {
	Text = "Toggle WalkSpeed",
	Default = Enum.KeyCode.F,
	Mode = "Toggle",
	Callback = function(active: boolean)
		speedToggle:SetValue(active)
		Library:Notify("Keybind", "Custom WalkSpeed: " .. (active and "ON" or "OFF"), 2)
	end,
})

-- 5. Built-in Theme & Config tabs
Library:BuildThemeTab(SettingsTab)
Library:BuildConfigTab(SettingsTab)

-- 6. Keep WalkSpeed synced while toggle is active
RunService.Heartbeat:Connect(function()
	if not speedToggle.Value then
		return
	end
	local char = LocalPlayer.Character
	local hum = char and char:FindFirstChildOfClass("Humanoid")
	if hum and hum.WalkSpeed ~= speedSlider.Value then
		hum.WalkSpeed = speedSlider.Value
	end
end)
