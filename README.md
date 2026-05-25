---------------------------------------------------
-- SAXZHUB / DMVSS | FINAL DEFINITIVE EDITION
---------------------------------------------------

local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local CoreGui = game:GetService("CoreGui")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Workspace = game:GetService("Workspace")

local LocalPlayer = Players.LocalPlayer
local Mouse = LocalPlayer:GetMouse()
local Cam = Workspace.CurrentCamera

-- Estado del Script
local S = {
    saEn = false, saFOV = 150, saPart = "Head", saDist = 500, saPrediction = 100,
    autoShoot = false, autoKill = false, instaKill = false,
    hbEn = false, hbSize = 10,
    espLines = false, espBoxes = false, espChams = false, espColor = Color3.fromRGB(255, 0, 0),
    speedEn = false, speedVal = 200, noclipEn = false,
    autoFarmHats = false, hatESP = false, shootDist = 300, fireDelay = 0.01
}

local GlobalGameInfo = { AlivePlayersFolder = nil, MyTeam = nil, EnemyTeam = nil, LastCheck = 0 }

---------------------------------------------------
-- LÓGICA DE EQUIPOS Y ROLES
---------------------------------------------------
local function SanitizeName(str) return tostring(str):gsub('%s+', '') end

local function UpdateGlobalGameInfo()
    local runningGames = workspace:FindFirstChild("RunningGames")
    if not runningGames then return end
    for _, gameFolder in ipairs(runningGames:GetChildren()) do
        local alive = gameFolder:FindFirstChild("AlivePlayers")
        if alive then
            if alive:FindFirstChild("TeamBlue") and alive.TeamBlue:FindFirstChild(SanitizeName(LocalPlayer.Name)) then
                GlobalGameInfo.MyTeam, GlobalGameInfo.EnemyTeam, GlobalGameInfo.AlivePlayersFolder = "TeamBlue", "TeamRed", alive
                return
            elseif alive:FindFirstChild("TeamRed") and alive.TeamRed:FindFirstChild(SanitizeName(LocalPlayer.Name)) then
                GlobalGameInfo.MyTeam, GlobalGameInfo.EnemyTeam, GlobalGameInfo.AlivePlayersFolder = "TeamRed", "TeamBlue", alive
                return
            end
        end
    end
end

local function isEnemy(p)
    if p == LocalPlayer then return false end
    UpdateGlobalGameInfo()
    if GlobalGameInfo.AlivePlayersFolder then
        local myTeam = GlobalGameInfo.AlivePlayersFolder:FindFirstChild(GlobalGameInfo.MyTeam)
        if myTeam and myTeam:FindFirstChild(SanitizeName(p.Name)) then return false end
        local enemyTeam = GlobalGameInfo.AlivePlayersFolder:FindFirstChild(GlobalGameInfo.EnemyTeam)
        if enemyTeam and enemyTeam:FindFirstChild(SanitizeName(p.Name)) then return true end
    end
    -- Fallback por atributo de equipo
    local myTeamAttr = LocalPlayer:GetAttribute("Team")
    local pTeamAttr = p:GetAttribute("Team")
    if myTeamAttr and pTeamAttr and myTeamAttr ~= pTeamAttr then return true end
    return true
end

---------------------------------------------------
-- LÓGICA DE INSTAKILL (MacHUB)
---------------------------------------------------
local function getKnifeRemote()
    local pkg = ReplicatedStorage:FindFirstChild("Packages", true)
    if not pkg then return nil end
    local net = pkg:FindFirstChild("Networking")
    return net and net:FindFirstChild("RE/Combat/KnifeKill")
end

local function doInstaKill()
    if not S.instaKill then return end
    local knife = getKnifeRemote()
    if not knife then return end
    
    for _, player in ipairs(Players:GetPlayers()) do
        if isEnemy(player) and player.Character then
            local humanoid = player.Character:FindFirstChildOfClass("Humanoid")
            if humanoid and humanoid.Health > 0 then
                for i = 1, 10 do -- Spam de 10 disparos para asegurar el kill
                    pcall(function() knife:FireServer(player, player) end)
                end
            end
        end
    end
end

---------------------------------------------------
-- LÓGICA DE AUTOSHOOT (LEEHUB)
---------------------------------------------------
local function getClosestEnemy()
    local target, closest = nil, math.huge
    for _, p in pairs(Players:GetPlayers()) do
        if p ~= LocalPlayer and p.Character and isEnemy(p) then
            local head = p.Character:FindFirstChild("Head")
            local hum = p.Character:FindFirstChildOfClass("Humanoid")
            if head and hum and hum.Health > 0 then
                local dist = (Cam.CFrame.Position - head.Position).Magnitude
                if dist < S.shootDist and dist < closest then
                    closest, target = dist, head
                end
            end
        end
    end
    return target
end

local function canSee(part)
    local ray = RaycastParams.new()
    ray.FilterDescendantsInstances = {LocalPlayer.Character, Cam}
    ray.FilterType = Enum.RaycastFilterType.Blacklist
    local result = workspace:Raycast(Cam.CFrame.Position, (part.Position - Cam.CFrame.Position).Unit * 500, ray)
    return result == nil or result.Instance:IsDescendantOf(part.Parent)
end

local lastFire = 0
local function fire()
    if not S.autoShoot or tick() - lastFire < S.fireDelay then return end
    local target = getClosestEnemy()
    if not target or not canSee(target) then return end
    local char = LocalPlayer.Character
    local weapon = char and char:FindFirstChildOfClass("Tool")
    if not weapon then return end
    local root = char:FindFirstChild("HumanoidRootPart")
    if not root then return end

    lastFire = tick()
    pcall(function()
        for _, s in ipairs(weapon:GetDescendants()) do
            if s:IsA("Script") or s:IsA("LocalScript") then s.Disabled = true end
        end
        if weapon:FindFirstChild("fire") then weapon.fire:FireServer() end
        local beam = ReplicatedStorage:FindFirstChild("LocalBeam")
        if beam then beam:Fire(weapon, target.Position) end
        if weapon:FindFirstChild("kill") then
            local dir = (target.Position - root.Position).Unit
            weapon.kill:FireServer(Players:GetPlayerFromCharacter(target.Parent), dir, root.Position)
        end
        task.wait(0.1)
        for _, s in ipairs(weapon:GetDescendants()) do
            if s:IsA("Script") or s:IsA("LocalScript") then s.Disabled = false end
        end
    end)
end

---------------------------------------------------
-- GUI SETUP
---------------------------------------------------
pcall(function() CoreGui:FindFirstChild("SAXZHUB_ULTRA"):Destroy() end)
local GUI = Instance.new("ScreenGui", CoreGui); GUI.Name = "SAXZHUB_ULTRA"; GUI.ResetOnSpawn = false

-- Intro Music
local Sound = Instance.new("Sound", GUI); Sound.SoundId = "rbxassetid://116142624842872"; Sound.Volume = 1; Sound:Play()

-- Intro Screen (TRANSPARENT)
local Loading = Instance.new("Frame", GUI); Loading.Size, Loading.BackgroundTransparency, Loading.ZIndex = UDim2.new(1,0,1,0), 1, 999
local LoadTitle = Instance.new("TextLabel", Loading); LoadTitle.Size, LoadTitle.Position = UDim2.new(1,0,0.2,0), UDim2.new(0,0,0.35,0)
LoadTitle.BackgroundTransparency, LoadTitle.Font, LoadTitle.Text = 1, Enum.Font.GothamBlack, "SAXZHUB / DMVSS"
LoadTitle.TextColor3, LoadTitle.TextSize = Color3.fromRGB(255,0,0), 45
local BarBG = Instance.new("Frame", Loading); BarBG.Size, BarBG.Position = UDim2.new(0,300,0,10), UDim2.new(0.5,-150,0.6,0); BarBG.BackgroundColor3 = Color3.fromRGB(30,30,30)
Instance.new("UICorner", BarBG).CornerRadius = UDim.new(1,0)
local Bar = Instance.new("Frame", BarBG); Bar.Size, Bar.BackgroundColor3 = UDim2.new(0,0,1,0), Color3.fromRGB(255,0,0); Instance.new("UICorner", Bar).CornerRadius = UDim.new(1,0)

task.spawn(function()
    TweenService:Create(Bar, TweenInfo.new(4, Enum.EasingStyle.Linear), {Size = UDim2.new(1,0,1,0)}):Play()
    task.wait(4)
    TweenService:Create(LoadTitle, TweenInfo.new(0.8), {TextTransparency = 1}):Play()
    TweenService:Create(BarBG, TweenInfo.new(0.8), {BackgroundTransparency = 1}):Play()
    TweenService:Create(Bar, TweenInfo.new(0.8), {BackgroundTransparency = 1}):Play()
    TweenService:Create(Sound, TweenInfo.new(1), {Volume = 0}):Play()
    task.wait(1); Loading:Destroy(); Sound:Stop()
end)

-- Main Frame
local Main = Instance.new("Frame", GUI); Main.Size, Main.Position = UDim2.new(0,520,0,310), UDim2.new(0.5,-260,0.5,-155)
Main.BackgroundColor3, Main.BorderSizePixel, Main.Visible = Color3.fromRGB(8,8,8), 0, false
Main.Active, Main.Draggable = true, true; Instance.new("UICorner",Main).CornerRadius = UDim.new(0,18)
local Glow = Instance.new("UIStroke", Main); Glow.Color, Glow.Thickness = Color3.fromRGB(255,0,0), 2
task.delay(4.5, function() Main.Visible = true end)

-- Topbar
local Top = Instance.new("Frame", Main); Top.Size, Top.BackgroundColor3 = UDim2.new(1,0,0,45), Color3.fromRGB(10,10,10); Instance.new("UICorner",Top).CornerRadius = UDim.new(0,18)
local Logo = Instance.new("TextLabel", Top); Logo.Position, Logo.Size, Logo.BackgroundTransparency = UDim2.new(0,18,0,0), UDim2.new(0,350,1,0), 1
Logo.Font, Logo.Text, Logo.TextColor3, Logo.TextSize = Enum.Font.GothamBlack, "SAXZHUB / DMVSS", Color3.fromRGB(255,0,0), 18
Logo.TextXAlignment = Enum.TextXAlignment.Left

-- Bubble & Minimize
local Bubble = Instance.new("ImageButton", GUI); Bubble.Size, Bubble.Position, Bubble.Visible = UDim2.new(0,60,0,60), UDim2.new(0.05,0,0.5,0), false
Bubble.BackgroundColor3, Bubble.Image = Color3.fromRGB(10,10,10), "rbxassetid://132700201524874"
Bubble.Active, Bubble.Draggable = true, true; Instance.new("UICorner", Bubble).CornerRadius = UDim.new(1,0)
local BubbleStroke = Instance.new("UIStroke", Bubble); BubbleStroke.Color, BubbleStroke.Thickness = Color3.fromRGB(255,0,0), 2
local MinimizeBtn = Instance.new("TextButton", Main); MinimizeBtn.Size, MinimizeBtn.Position = UDim2.new(0,30,0,30), UDim2.new(1,-40,0,8)
MinimizeBtn.BackgroundColor3, MinimizeBtn.Text, MinimizeBtn.TextColor3 = Color3.fromRGB(25,25,25), "-", Color3.new(1,1,1); MinimizeBtn.Font, MinimizeBtn.TextSize = Enum.Font.GothamBlack, 20; Instance.new("UICorner", MinimizeBtn).CornerRadius = UDim.new(1,0)

MinimizeBtn.MouseButton1Click:Connect(function() Main.Visible = false; Bubble.Visible = true end)
Bubble.MouseButton1Click:Connect(function() Main.Visible = true; Bubble.Visible = false end)

-- UI Structure
local Sidebar = Instance.new("Frame", Main); Sidebar.Size, Sidebar.Position = UDim2.new(0,125,1,-75), UDim2.new(0,15,0,52); Sidebar.BackgroundColor3 = Color3.fromRGB(10,10,10); Instance.new("UICorner",Sidebar).CornerRadius = UDim.new(0,18)
local TabScroll = Instance.new("ScrollingFrame", Sidebar); TabScroll.Size, TabScroll.Position, TabScroll.BackgroundTransparency = UDim2.new(1,0,1,-10), UDim2.new(0,0,0,5), 1; TabScroll.ScrollBarThickness = 0; Instance.new("UIListLayout", TabScroll).Padding = UDim.new(0,5)
local Content = Instance.new("Frame", Main); Content.Size, Content.Position, Content.BackgroundTransparency = UDim2.new(1,-165,1,-80), UDim2.new(0,150,0,52), 1

local Pages = {}
local function CreatePage(Name)
    local Page = Instance.new("ScrollingFrame", Content); Page.Size, Page.BackgroundTransparency, Page.Visible = UDim2.new(1,0,1,0), 1, false; Page.ScrollBarThickness, Page.AutomaticCanvasSize = 0, Enum.AutomaticSize.Y; Instance.new("UIListLayout", Page).Padding = UDim.new(0,10)
    Pages[Name] = Page; return Page
end

local function CreateTab(Name)
    local Tab = Instance.new("TextButton", TabScroll); Tab.Size, Tab.BackgroundColor3 = UDim2.new(1,0,0,35), Color3.fromRGB(15,15,15); Tab.Text, Tab.Font, Tab.TextColor3, Tab.TextSize = Name, Enum.Font.GothamBold, Color3.new(1,1,1), 13; Instance.new("UICorner", Tab).CornerRadius = UDim.new(0,8)
    Tab.MouseButton1Click:Connect(function() for _, p in pairs(Pages) do p.Visible = false end Pages[Name].Visible = true end)
end

local function CreateSection(Parent, Title)
    local Sec = Instance.new("Frame", Parent); Sec.Size, Sec.BackgroundColor3 = UDim2.new(1,0,0,30), Color3.fromRGB(15,15,15); Sec.AutomaticSize = Enum.AutomaticSize.Y; Instance.new("UICorner", Sec).CornerRadius = UDim.new(0,8)
    local Ttl = Instance.new("TextLabel", Sec); Ttl.Size, Ttl.Position, Ttl.BackgroundTransparency = UDim2.new(1,-10,0,25), UDim2.new(0,10,0,0), 1; Ttl.Text, Ttl.Font, Ttl.TextColor3, Ttl.TextSize = Title, Enum.Font.GothamBold, Color3.fromRGB(255,0,0), 14; Ttl.TextXAlignment = Enum.TextXAlignment.Left
    local Container = Instance.new("Frame", Sec); Container.Position, Container.Size, Container.BackgroundTransparency = UDim2.new(0,5,0,30), UDim2.new(1,-10,0,0), 1; Container.AutomaticSize = Enum.AutomaticSize.Y; Instance.new("UIListLayout", Container).Padding = UDim.new(0,5)
    return Container
end

local function CreateToggle(Parent, Name, Callback)
    local Btn = Instance.new("TextButton", Parent); Btn.Size, Btn.BackgroundColor3 = UDim2.new(1,0,0,30), Color3.fromRGB(25,25,25); Btn.Text, Btn.Font, Btn.TextColor3, Btn.TextSize = "  "..Name, Enum.Font.GothamBold, Color3.new(1,1,1), 13; Btn.TextXAlignment = Enum.TextXAlignment.Left; Instance.new("UICorner", Btn).CornerRadius = UDim.new(0,6)
    local Status = Instance.new("Frame", Btn); Status.AnchorPoint, Status.Position, Status.Size = Vector2.new(1,0.5), UDim2.new(1,-10,0.5,0), UDim2.new(0,40,0,18)
    local active = false; Status.BackgroundColor3 = Color3.fromRGB(200,0,0); Instance.new("UICorner", Status).CornerRadius = UDim.new(0,4)
    Btn.MouseButton1Click:Connect(function() active = not active Status.BackgroundColor3 = active and Color3.fromRGB(0,200,0) or Color3.fromRGB(200,0,0) Callback(active) end)
end

-- Pages
local pgCombat = CreatePage("Combat"); CreateTab("Combat")
local pgVisual = CreatePage("Visuals"); CreateTab("Visuals")
local pgDuels = CreatePage("Duels"); CreateTab("Duels")

-- Combat Page
local secC = CreateSection(pgCombat, "Combat Features")
CreateToggle(secC, "Auto Shoot (LeeHub)", function(v) S.autoShoot = v end)
CreateToggle(secC, "InstaKill (MacHUB)", function(v) S.instaKill = v end)
CreateToggle(secC, "Silent Aim", function(v) S.saEn = v end)

-- Visuals Page
local secV = CreateSection(pgVisual, "Visuals")
CreateToggle(secV, "Highlight Enemies", function(v) S.espChams = v end)

-- Duels Page
local secD = CreateSection(pgDuels, "Duels Special")
CreateToggle(secD, "Auto Farm Hats", function(v) S.autoFarmHats = v end)

-- Main Loop
RunService.Heartbeat:Connect(function()
    fire()
    if S.instaKill then doInstaKill() end
    
    if S.autoFarmHats then
        for _, obj in ipairs(Workspace:GetDescendants()) do
            if (obj.Name:lower():find("hat") or obj.Name:lower():find("sombrero")) and obj:IsA("BasePart") then
                LocalPlayer.Character.HumanoidRootPart.CFrame = obj.CFrame
                task.wait(0.1)
            end
        end
    end
    
    for _, p in ipairs(Players:GetPlayers()) do
        if p ~= LocalPlayer and p.Character and isEnemy(p) then
            local hl = p.Character:FindFirstChild("Force_HL")
            if S.espChams then
                if not hl then hl = Instance.new("Highlight", p.Character) hl.Name = "Force_HL" end
                hl.FillColor = S.espColor
            elseif hl then hl:Destroy() end
        end
    end
end)

Pages["Combat"].Visible = true
print("SAXZHUB / DMVSS LOADED")
