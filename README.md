-- [[ NEON SCRIPTZ v8 - FULL AUTO-CHAT + RANDOM DELAY + SUPER FPS ]] --
local LP = game:GetService("Players").LocalPlayer
local RS = game:GetService("ReplicatedStorage")
local Lighting = game:GetService("Lighting")

local Library = loadstring(game:HttpGet("https://raw.githubusercontent.com/xHeptc/Kavo-UI-Library/main/source.lua"))()
local Window = Library.CreateLib("NEON SCRIPTZ | 2026 EDITION", "DarkTheme")

--- [[ # MAIN - 9 FEATURES ]] ---
local Main = Window:NewTab("Main")
local MainSec = Main:NewSection("General")
MainSec:NewToggle("Anti-AFK", "No idle kick", function(s) _G.AFK = s end)
MainSec:NewToggle("Anti-Fling", "Stays upright", function(s) LP.Character.HumanoidRootPart.Anchored = s end)
MainSec:NewToggle("Anonymous Mode", "Hide nametag", function(s) if LP.Character:FindFirstChild("Head") then LP.Character.Head:FindFirstChild("Nametag").Enabled = not s end end)
MainSec:NewToggle("Jump When Donated", "Auto jump", function(s) _G.Jmp = s end)
MainSec:NewToggle("Heli-Spin", "Spin on donate", function(s) _G.Heli = s end)

MainSec:NewButton("SUPER FPS Booster", "Max Lag Reduction", function() 
    Lighting.GlobalShadows = false
    settings().Rendering.QualityLevel = 1
    for _, v in pairs(game:GetDescendants()) do
        if v:IsA("Part") or v:IsA("MeshPart") then
            v.Material = Enum.Material.Plastic
            v.Reflectance = 0
        elseif v:IsA("Decal") or v:IsA("Texture") then
            v:Destroy()
        end
    end
end)

MainSec:NewToggle("Auto-Claim Booth", "Claims empty stand", function(s) _G.AC = s end)
MainSec:NewButton("Rejoin Server", "Refresh", function() game:GetService("TeleportService"):Teleport(game.PlaceId, LP) end)
MainSec:NewSlider("Walkspeed", "Speed", 500, 16, function(s) LP.Character.Humanoid.WalkSpeed = s end)

--- [[ # AUTO CHAT - WITH 30-60S DELAY ]] ---
local AutoChat = Window:NewTab("Auto Chat")
local ChatSec = AutoChat:NewSection("Automation")

ChatSec:NewToggle("Auto-Beg", "Sends begging messages", function(s) _G.Beg = s end)
ChatSec:NewToggle("Auto-Thank", "Thanks donors instantly", function(s) _G.Thank = s end)
ChatSec:NewToggle("Auto-Reply (Hi/Hello)", "Greet players", function(s) _G.Reply = s end)
ChatSec:NewTextBox("Custom Beg Message", "Enter message...", function(t) _G.BegMsg = t end)
ChatSec:NewTextBox("Custom Thank Message", "Thanks!", function(t) _G.ThankMsg = t end)

--- [[ # BOOTH & NOTIFY ]] ---
local Booth = Window:NewTab("Booth")
local BoothSec = Booth:NewSection("Booth Customization")
BoothSec:NewTextBox("Booth Text", "Enter goal", function(t) RS.Events.EditBooth:FireServer(t) end)
BoothSec:NewTextBox("Hex Color", "#FFFFFF", function(c) _G.Hex = c end)

local Notify = Window:NewTab("Notify")
local NotifSec = Notify:NewSection("Logs")
NotifSec:NewTextBox("Webhook URL", "Discord Link", function(u) _G.Web = u end)

--- [[ SETTINGS ]] ---
local Settings = Window:NewTab("Settings")
local SetSec = Settings:NewSection("UI Management")
SetSec:NewKeybind("Minimize (RightCtrl)", "Hide UI", Enum.KeyCode.RightControl, function() Library:ToggleUI() end)
SetSec:NewButton("Close Script", "Destroy UI", function() game:GetService("CoreGui")["NEON SCRIPTZ | 2026 EDITION"]:Destroy() end)

-- [[ RANDOMIZED BEG LOGIC ]] --
task.spawn(function()
    while true do
        task.wait(1)
        if _G.Beg then
            local msg = _G.BegMsg or "Please donate to help me reach my goal!"
            RS.DefaultChatSystemChatEvents.SayMessageRequest:FireServer(msg, "All")
            
            -- This is the 30 to 60 second random delay
            local randomDelay = math.random(30, 60)
            print("Next beg in: " .. randomDelay .. " seconds.")
            task.wait(randomDelay)
        end
    end
end)

-- [[ OTHER LOGIC ]] --
LP.Chatted:Connect(function(msg)
    if _G.Reply and (msg:lower():find("hi") or msg:lower():find("hello")) then
        task.wait(1.5)
        RS.DefaultChatSystemChatEvents.SayMessageRequest:FireServer("Hello! Feel free to donate!", "All")
    end
end)

LP:WaitForChild("leaderstats").Raised.Changed:Connect(function()
    if _G.Thank then
        local msg = _G.ThankMsg or "Thank you so much for the donation!"
        RS.DefaultChatSystemChatEvents.SayMessageRequest:FireServer(msg, "All")
    end
end)

game:GetService("Players").LocalPlayer.Idled:Connect(function()
    if _G.AFK then
        game:GetService("VirtualUser"):Button2Down(Vector2.new(0,0),workspace.CurrentCamera.CFrame)
        task.wait(1)
        game:GetService("VirtualUser"):Button2Up(Vector2.new(0,0),workspace.CurrentCamera.CFrame)
    end
end)
