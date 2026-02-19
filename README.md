-- ==================== 服务与基础变量 ====================
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local LocalPlayer = Players.LocalPlayer
local PlayerGui = LocalPlayer:WaitForChild("PlayerGui")

-- 全局功能开关
_G.AutoKarmaEnabled = false
_G.AutoHoopsEnabled = false

-- ==================== GUI界面创建 ====================
-- 主GUI容器
local MainGui = Instance.new("ScreenGui")
MainGui.Name = "NinjaLegendsCheat"
MainGui.Parent = PlayerGui

-- 主功能窗口
local MainFrame = Instance.new("Frame")
MainFrame.Name = "MainFrame"
MainFrame.Parent = MainGui
MainFrame.BackgroundColor3 = Color3.new(1, 1, 1)
MainFrame.BorderSizePixel = 4
MainFrame.Position = UDim2.new(0.19525066, 0, 0.497435898, 0)
MainFrame.Size = UDim2.new(0, 504, 0, 304)

-- 窗口标题
local TitleLabel = Instance.new("TextLabel")
TitleLabel.Name = "TitleLabel"
TitleLabel.Parent = MainFrame
TitleLabel.BackgroundTransparency = 1
TitleLabel.Position = UDim2.new(-0.242063493, 0, -0.016447369, 0)
TitleLabel.Size = UDim2.new(0, 753, 0, 50)
TitleLabel.Font = Enum.Font.GothamBold
TitleLabel.Text = "Unknown Ninja Legends"
TitleLabel.TextColor3 = Color3.new(0, 0, 0)
TitleLabel.TextSize = 35
TitleLabel.TextWrapped = true

-- ==================== 功能按钮创建（按原布局还原） ====================
-- 底部第一行
local ResetBtn = Instance.new("TextButton")
ResetBtn.Name = "ResetBtn"
ResetBtn.Parent = MainFrame
ResetBtn.BackgroundColor3 = Color3.new(0.501961, 0.501961, 0.0117647)
ResetBtn.BorderColor3 = Color3.new(0.0627451, 0.501961, 0.00392157)
ResetBtn.BorderSizePixel = 3
ResetBtn.Position = UDim2.new(0.0218253974, 0, 0.914473712, 0)
ResetBtn.Size = UDim2.new(0, 65, 0, 18)
ResetBtn.Font = Enum.Font.GothamBold
ResetBtn.Text = "RESET"
ResetBtn.TextColor3 = Color3.new(0, 0, 0)
ResetBtn.TextSize = 18

local AutoBadBtn = Instance.new("TextButton")
AutoBadBtn.Name = "AutoBadBtn"
AutoBadBtn.Parent = MainFrame
AutoBadBtn.BackgroundColor3 = Color3.new(0.501961, 0.501961, 0.0117647)
AutoBadBtn.BorderColor3 = Color3.new(0.0627451, 0.501961, 0.25098)
AutoBadBtn.BorderSizePixel = 3
AutoBadBtn.Position = UDim2.new(0.174603179, 0, 0.914473712, 0)
AutoBadBtn.Size = UDim2.new(0, 106, 0, 21)
AutoBadBtn.Font = Enum.Font.GothamBold
AutoBadBtn.Text = "AUTO BAD"
AutoBadBtn.TextColor3 = Color3.new(0, 0, 0)
AutoBadBtn.TextSize = 14

local AutoBadOffBtn = Instance.new("TextButton")
AutoBadOffBtn.Name = "AutoBadOffBtn"
AutoBadOffBtn.Parent = MainFrame
AutoBadOffBtn.BackgroundColor3 = Color3.new(0.501961, 0.501961, 0.0117647)
AutoBadOffBtn.BorderColor3 = Color3.new(0.0627451, 0.501961, 0.25098)
AutoBadOffBtn.BorderSizePixel = 3
AutoBadOffBtn.Position = UDim2.new(0.412698418, 0, 0.917763174, 0)
AutoBadOffBtn.Size = UDim2.new(0, 42, 0, 21)
AutoBadOffBtn.Font = Enum.Font.GothamBold
AutoBadOffBtn.Text = "OFF"
AutoBadOffBtn.TextColor3 = Color3.new(0, 0, 0)
AutoBadOffBtn.TextSize = 14

local AutoGoodBtn = Instance.new("TextButton")
AutoGoodBtn.Name = "AutoGoodBtn"
AutoGoodBtn.Parent = MainFrame
AutoGoodBtn.BackgroundColor3 = Color3.new(0.501961, 0.501961, 0.0117647)
AutoGoodBtn.BorderColor3 = Color3.new(0.0627451, 0.501961, 0.25098)
AutoGoodBtn.BorderSizePixel = 3
AutoGoodBtn.Position = UDim2.new(0.521825373, 0, 0.914473712, 0)
AutoGoodBtn.Size = UDim2.new(0, 106, 0, 21)
AutoGoodBtn.Font = Enum.Font.GothamBold
AutoGoodBtn.Text = "AUTO GOOD"
AutoGoodBtn.TextColor3 = Color3.new(0, 0, 0)
AutoGoodBtn.TextSize = 14

local AutoGoodOffBtn = Instance.new("TextButton")
AutoGoodOffBtn.Name = "AutoGoodOffBtn"
AutoGoodOffBtn.Parent = MainFrame
AutoGoodOffBtn.BackgroundColor3 = Color3.new(0.501961, 0.501961, 0.0117647)
AutoGoodOffBtn.BorderColor3 = Color3.new(0.0627451, 0.501961, 0.25098)
AutoGoodOffBtn.BorderSizePixel = 3
AutoGoodOffBtn.Position = UDim2.new(0.759920597, 0, 0.917763174, 0)
AutoGoodOffBtn.Size = UDim2.new(0, 42, 0, 21)
AutoGoodOffBtn.Font = Enum.Font.GothamBold
AutoGoodOffBtn.Text = "OFF"
AutoGoodOffBtn.TextColor3 = Color3.new(0, 0, 0)
AutoGoodOffBtn.TextSize = 14

-- 第二行
local MaxJumpBtn = Instance.new("TextButton")
MaxJumpBtn.Name = "MaxJumpBtn"
MaxJumpBtn.Parent = MainFrame
MaxJumpBtn.BackgroundColor3 = Color3.new(0.501961, 0.501961, 0.0117647)
MaxJumpBtn.BorderColor3 = Color3.new(0.0627451, 0.501961, 0.00392157)
MaxJumpBtn.BorderSizePixel = 3
MaxJumpBtn.Position = UDim2.new(0.0238095243, 0, 0.802631557, 0)
MaxJumpBtn.Size = UDim2.new(0, 65, 0, 18)
MaxJumpBtn.Font = Enum.Font.GothamBold
MaxJumpBtn.Text = "MAX JP"
MaxJumpBtn.TextColor3 = Color3.new(0, 0, 0)
MaxJumpBtn.TextSize = 18

local InfiniteInvisibleBtn = Instance.new("TextButton")
InfiniteInvisibleBtn.Name = "InfiniteInvisibleBtn"
InfiniteInvisibleBtn.Parent = MainFrame
InfiniteInvisibleBtn.BackgroundColor3 = Color3.new(0.501961, 0.501961, 0.0117647)
InfiniteInvisibleBtn.BorderColor3 = Color3.new(0.0627451, 0.501961, 0.25098)
InfiniteInvisibleBtn.BorderSizePixel = 3
InfiniteInvisibleBtn.Position = UDim2.new(0.174603179, 0, 0.799342096, 0)
InfiniteInvisibleBtn.Size = UDim2.new(0, 106, 0, 21)
InfiniteInvisibleBtn.Font = Enum.Font.GothamBold
InfiniteInvisibleBtn.Text = "Inf Invsible"
InfiniteInvisibleBtn.TextColor3 = Color3.new(0, 0, 0)
InfiniteInvisibleBtn.TextSize = 14

local UnlockAllIslandBtn = Instance.new("TextButton")
UnlockAllIslandBtn.Name = "UnlockAllIslandBtn"
UnlockAllIslandBtn.Parent = MainFrame
UnlockAllIslandBtn.BackgroundColor3 = Color3.new(0.501961, 0.501961, 0.0117647)
UnlockAllIslandBtn.BorderColor3 = Color3.new(0.0627451, 0.501961, 0.25098)
UnlockAllIslandBtn.BorderSizePixel = 3
UnlockAllIslandBtn.Position = UDim2.new(0.521825373, 0, 0.799342096, 0)
UnlockAllIslandBtn.Size = UDim2.new(0, 106, 0, 21)
UnlockAllIslandBtn.Font = Enum.Font.GothamBold
UnlockAllIslandBtn.Text = "Unlock All Island"
UnlockAllIslandBtn.TextColor3 = Color3.new(0, 0, 0)
UnlockAllIslandBtn.TextSize = 14

-- 第三行
local RemoveNotificationBtn = Instance.new("TextButton")
RemoveNotificationBtn.Name = "RemoveNotificationBtn"
RemoveNotificationBtn.Parent = MainFrame
RemoveNotificationBtn.BackgroundColor3 = Color3.new(0.501961, 0.501961, 0.0117647)
RemoveNotificationBtn.BorderColor3 = Color3.new(0.0627451, 0.501961, 0.25098)
RemoveNotificationBtn.BorderSizePixel = 3
RemoveNotificationBtn.Position = UDim2.new(0.176587299, 0, 0.684210539, 0)
RemoveNotificationBtn.Size = UDim2.new(0, 106, 0, 21)
RemoveNotificationBtn.Font = Enum.Font.GothamBold
RemoveNotificationBtn.Text = "Remove Nofication"
RemoveNotificationBtn.TextColor3 = Color3.new(0, 0, 0)
RemoveNotificationBtn.TextSize = 10

local BigHeadAllBtn = Instance.new("TextButton")
BigHeadAllBtn.Name = "BigHeadAllBtn"
BigHeadAllBtn.Parent = MainFrame
BigHeadAllBtn.BackgroundColor3 = Color3.new(0.501961, 0.501961, 0.0117647)
BigHeadAllBtn.BorderColor3 = Color3.new(0.0627451, 0.501961, 0.25098)
BigHeadAllBtn.BorderSizePixel = 3
BigHeadAllBtn.Position = UDim2.new(0.521825373, 0, 0.684210539, 0)
BigHeadAllBtn.Size = UDim2.new(0, 106, 0, 21)
BigHeadAllBtn.Font = Enum.Font.GothamBold
BigHeadAllBtn.Text = "Big Head All"
BigHeadAllBtn.TextColor3 = Color3.new(0, 0, 0)
BigHeadAllBtn.TextSize = 14

-- 第四行
local AutoSwingBtn = Instance.new("TextButton")
AutoSwingBtn.Name = "AutoSwingBtn"
AutoSwingBtn.Parent = MainFrame
AutoSwingBtn.BackgroundColor3 = Color3.new(0.501961, 0.501961, 0.0117647)
AutoSwingBtn.BorderColor3 = Color3.new(0.0627451, 0.501961, 0.25098)
AutoSwingBtn.BorderSizePixel = 3
AutoSwingBtn.Position = UDim2.new(0.0297619049, 0, 0.575657904, 0)
AutoSwingBtn.Size = UDim2.new(0, 106, 0, 21)
AutoSwingBtn.Font = Enum.Font.GothamBold
AutoSwingBtn.Text = "Auto Swing"
AutoSwingBtn.TextColor3 = Color3.new(0, 0, 0)
AutoSwingBtn.TextSize = 15

local AutoSellBtn = Instance.new("TextButton")
AutoSellBtn.Name = "AutoSellBtn"
AutoSellBtn.Parent = MainFrame
AutoSellBtn.BackgroundColor3 = Color3.new(0.501961, 0.501961, 0.0117647)
AutoSellBtn.BorderColor3 = Color3.new(0.0627451, 0.501961, 0.25098)
AutoSellBtn.BorderSizePixel = 3
AutoSellBtn.Position = UDim2.new(0.267857134, 0, 0.575657904, 0)
AutoSellBtn.Size = UDim2.new(0, 106, 0, 21)
AutoSellBtn.Font = Enum.Font.GothamBold
AutoSellBtn.Text = "Auto Sell"
AutoSellBtn.TextColor3 = Color3.new(0, 0, 0)
AutoSellBtn.TextSize = 15

local AutoFullSellBtn = Instance.new("TextButton")
AutoFullSellBtn.Name = "AutoFullSellBtn"
AutoFullSellBtn.Parent = MainFrame
AutoFullSellBtn.BackgroundColor3 = Color3.new(0.501961, 0.501961, 0.0117647)
AutoFullSellBtn.BorderColor3 = Color3.new(0.0627451, 0.501961, 0.25098)
AutoFullSellBtn.BorderSizePixel = 3
AutoFullSellBtn.Position = UDim2.new(0.509920657, 0, 0.575657904, 0)
AutoFullSellBtn.Size = UDim2.new(0, 106, 0, 21)
AutoFullSellBtn.Font = Enum.Font.GothamBold
AutoFullSellBtn.Text = "Auto Full Sell"
AutoFullSellBtn.TextColor3 = Color3.new(0, 0, 0)
AutoFullSellBtn.TextSize = 15

local FastSwingBtn = Instance.new("TextButton")
FastSwingBtn.Name = "FastSwingBtn"
FastSwingBtn.Parent = MainFrame
FastSwingBtn.BackgroundColor3 = Color3.new(0.501961, 0.501961, 0.0117647)
FastSwingBtn.BorderColor3 = Color3.new(0.0627451, 0.501961, 0.25098)
FastSwingBtn.BorderSizePixel = 3
FastSwingBtn.Position = UDim2.new(0.75, 0, 0.575657904, 0)
FastSwingBtn.Size = UDim2.new(0, 106, 0, 21)
FastSwingBtn.Font = Enum.Font.GothamBold
FastSwingBtn.Text = "Fast Swing"
FastSwingBtn.TextColor3 = Color3.new(0, 0, 0)
FastSwingBtn.TextSize = 15

-- 第五行
local RobotBossAttackBtn = Instance.new("TextButton")
RobotBossAttackBtn.Name = "RobotBossAttackBtn"
RobotBossAttackBtn.Parent = MainFrame
RobotBossAttackBtn.BackgroundColor3 = Color3.new(0.501961, 0.501961, 0.0117647)
RobotBossAttackBtn.BorderColor3 = Color3.new(0.0627451, 0.501961, 0.25098)
RobotBossAttackBtn.BorderSizePixel = 3
RobotBossAttackBtn.Position = UDim2.new(0.0317460336, 0, 0.450657904, 0)
RobotBossAttackBtn.Size = UDim2.new(0, 106, 0, 21)
RobotBossAttackBtn.Font = Enum.Font.GothamBold
RobotBossAttackBtn.Text = "Robot Attack"
RobotBossAttackBtn.TextColor3 = Color3.new(0, 0, 0)
RobotBossAttackBtn.TextSize = 15

local EternalBossAttackBtn = Instance.new("TextButton")
EternalBossAttackBtn.Name = "EternalBossAttackBtn"
EternalBossAttackBtn.Parent = MainFrame
EternalBossAttackBtn.BackgroundColor3 = Color3.new(0.501961, 0.501961, 0.0117647)
EternalBossAttackBtn.BorderColor3 = Color3.new(0.0627451, 0.501961, 0.25098)
EternalBossAttackBtn.BorderSizePixel = 3
EternalBossAttackBtn.Position = UDim2.new(0.267857134, 0, 0.453947365, 0)
EternalBossAttackBtn.Size = UDim2.new(0, 106, 0, 21)
EternalBossAttackBtn.Font = Enum.Font.GothamBold
EternalBossAttackBtn.Text = "Eternal  Attack"
EternalBossAttackBtn.TextColor3 = Color3.new(0, 0, 0)
EternalBossAttackBtn.TextSize = 15

local AutoHoopsBtn = Instance.new("TextButton")
AutoHoopsBtn.Name = "AutoHoopsBtn"
AutoHoopsBtn.Parent = MainFrame
AutoHoopsBtn.BackgroundColor3 = Color3.new(0.501961, 0.501961, 0.0117647)
AutoHoopsBtn.BorderColor3 = Color3.new(0.0627451, 0.501961, 0.25098)
AutoHoopsBtn.BorderSizePixel = 3
AutoHoopsBtn.Position = UDim2.new(0.511904776, 0, 0.450657904, 0)
AutoHoopsBtn.Size = UDim2.new(0, 106, 0, 21)
AutoHoopsBtn.Font = Enum.Font.GothamBold
AutoHoopsBtn.Text = "Auto Hoops"
AutoHoopsBtn.TextColor3 = Color3.new(0, 0, 0)
AutoHoopsBtn.TextSize = 15

local AutoLevelPetBtn = Instance.new("TextButton")
AutoLevelPetBtn.Name = "AutoLevelPetBtn"
AutoLevelPetBtn.Parent = MainFrame
AutoLevelPetBtn.BackgroundColor3 = Color3.new(0.501961, 0.501961, 0.0117647)
AutoLevelPetBtn.BorderColor3 = Color3.new(0.0627451, 0.501961, 0.25098)
AutoLevelPetBtn.BorderSizePixel = 3
AutoLevelPetBtn.Position = UDim2.new(0.75, 0, 0.447368413, 0)
AutoLevelPetBtn.Size = UDim2.new(0, 106, 0, 21)
AutoLevelPetBtn.Font = Enum.Font.GothamBold
AutoLevelPetBtn.Text = "Auto LVL pet"
AutoLevelPetBtn.TextColor3 = Color3.new(0, 0, 0)
AutoLevelPetBtn.TextSize = 15

-- 第六行
local InfinitePetSlotBtn = Instance.new("TextButton")
InfinitePetSlotBtn.Name = "InfinitePetSlotBtn"
InfinitePetSlotBtn.Parent = MainFrame
InfinitePetSlotBtn.BackgroundColor3 = Color3.new(0.501961, 0.501961, 0.0117647)
InfinitePetSlotBtn.BorderColor3 = Color3.new(0.0627451, 0.501961, 0.25098)
InfinitePetSlotBtn.BorderSizePixel = 3
InfinitePetSlotBtn.Position = UDim2.new(0.0317460336, 0, 0.338815778, 0)
InfinitePetSlotBtn.Size = UDim2.new(0, 106, 0, 21)
InfinitePetSlotBtn.Font = Enum.Font.GothamBold
InfinitePetSlotBtn.Text = "Inf Pet Slot"
InfinitePetSlotBtn.TextColor3 = Color3.new(0, 0, 0)
InfinitePetSlotBtn.TextSize = 15

local PetGlitchBtn = Instance.new("TextButton")
PetGlitchBtn.Name = "PetGlitchBtn"
PetGlitchBtn.Parent = MainFrame
PetGlitchBtn.BackgroundColor3 = Color3.new(0.501961, 0.501961, 0.0117647)
PetGlitchBtn.BorderColor3 = Color3.new(0.0627451, 0.501961, 0.25098)
PetGlitchBtn.BorderSizePixel = 3
PetGlitchBtn.Position = UDim2.new(0.271825403, 0, 0.342105269, 0)
PetGlitchBtn.Size = UDim2.new(0, 106, 0, 21)
PetGlitchBtn.Font = Enum.Font.GothamBold
PetGlitchBtn.Text = "Pet Glitch"
PetGlitchBtn.TextColor3 = Color3.new(0, 0, 0)
PetGlitchBtn.TextSize = 15

-- ==================== 核心功能逻辑 ====================
-- 启用窗口拖拽
local function EnableFrameDrag()
    local DragScript = Instance.new("LocalScript", MainGui)
    local Frame = DragScript.Parent.MainFrame
    Frame.Draggable = true
    Frame.Active = true
    Frame.Selectable = true
end
coroutine.wrap(EnableFrameDrag)()

-- 窗口背景彩虹渐变
local function StartBackgroundGradient()
    local GradientScript = Instance.new("LocalScript", MainFrame)
    local TargetFrame = GradientScript.Parent
    while true do
        TargetFrame.BackgroundColor3 = Color3.fromRGB(157, 255, 198)
        task.wait(0.1)
        TargetFrame.BackgroundColor3 = Color3.fromRGB(108, 255, 243)
        task.wait(0.1)
        TargetFrame.BackgroundColor3 = Color3.fromRGB(103, 169, 255)
        task.wait(0.1)
        TargetFrame.BackgroundColor3 = Color3.fromRGB(123, 97, 255)
        task.wait(0.1)
        TargetFrame.BackgroundColor3 = Color3.fromRGB(214, 90, 255)
        task.wait(0.1)
        TargetFrame.BackgroundColor3 = Color3.fromRGB(255, 87, 205)
        task.wait(0.1)
        TargetFrame.BackgroundColor3 = Color3.fromRGB(255, 80, 83)
        task.wait(0.1)
        TargetFrame.BackgroundColor3 = Color3.fromRGB(255, 138, 84)
        task.wait(0.1)
        TargetFrame.BackgroundColor3 = Color3.fromRGB(255, 235, 83)
        task.wait(0.1)
        TargetFrame.BackgroundColor3 = Color3.fromRGB(16, 128, 64)
        task.wait(0.1)
        TargetFrame.BackgroundColor3 = Color3.fromRGB(255, 235, 83)
    end
end
coroutine.wrap(StartBackgroundGradient)()

-- RESET：自杀重置角色
local function InitResetBtn()
    local function OnClick()
        LocalPlayer.Character.Humanoid.Health = 0
    end
    ResetBtn.MouseButton1Click:Connect(OnClick)
end
coroutine.wrap(InitResetBtn)()

-- AUTO BAD：自动收集恶业灵魂+玩家操控
local function InitAutoBadBtn()
    local function OnClick()
        local AllPlayers = Players:GetPlayers()
        local KarmaType = "Bad"
        local LastLeftPlayer, LastJoinedPlayer = "", ""
        _G.AutoKarmaEnabled = true

        -- 自动装备武士刀
        local function EquipKatana()
            for _, Tool in pairs(LocalPlayer.Backpack:GetChildren()) do
                if Tool.ClassName == "Tool" and Tool:FindFirstChild("attackKatanaScript") then
                    LocalPlayer.Character.Humanoid:EquipTool(Tool)
                end
            end
        end

        -- 主循环
        while _G.AutoKarmaEnabled and task.wait(2) do
            -- 清除自身头顶名字
            local MyHead = workspace[LocalPlayer.Name]:FindFirstChild("Head")
            if MyHead and MyHead:FindFirstChild("nameGui") then
                MyHead.nameGui:Destroy()
            end

            -- 持续隐身
            LocalPlayer.ninjaEvent:FireServer("goInvisible")

            -- 强制离开安全区
            if LocalPlayer.Character:FindFirstChild("inSafezone") then
                LocalPlayer.Character.HumanoidRootPart.CFrame += Vector3.new(0, 200, 0)
            end

            -- 等待角色加载完成
            local RootPart = LocalPlayer.Character:WaitForChild("HumanoidRootPart")
            if RootPart then
                -- 监听玩家进出
                Players.PlayerRemoving:Connect(function(Player)
                    LastLeftPlayer = Player.Name
                    AllPlayers = Players:GetPlayers()
                end)
                Players.PlayerAdded:Connect(function(Player)
                    LastJoinedPlayer = Player.Name
                    AllPlayers = Players:GetPlayers()
                end)
                AllPlayers = Players:GetPlayers()

                -- 强制保持跳跃防止卡顿
                RunService.Stepped:Connect(function()
                    local Humanoid = LocalPlayer.Character:FindFirstChildOfClass("Humanoid")
                    if Humanoid then Humanoid:ChangeState(11) end
                end)

                -- 操控其他玩家头部
                for _, TargetPlayer in pairs(AllPlayers) do
                    if TargetPlayer.Name == LocalPlayer.Name then continue end
                    if TargetPlayer.Name == LastLeftPlayer or TargetPlayer.Name == LastJoinedPlayer then continue end
                    
                    local TargetCharacter = workspace:FindFirstChild(TargetPlayer.Name)
                    local TargetHead = TargetCharacter and TargetCharacter:FindFirstChild("Head")
                    if not TargetHead then continue end

                    -- 非安全区玩家：头部固定到自身身边
                    if not TargetPlayer.Character:FindFirstChild("inSafezone") then
                        TargetHead.CanCollide = false
                        TargetHead.Anchored = true
                        TargetHead.Position = RootPart.Position + Vector3.new(4.5, 0, 0)
                    -- 安全区玩家：头部拉到高空
                    else
                        TargetHead.CFrame = RootPart.CFrame + Vector3.new(0, 20, 0)
                    end
                end

                -- 自动激活武器
                local CurrentTool = LocalPlayer.Character:FindFirstChildOfClass("Tool")
                if CurrentTool then CurrentTool:Activate() end

                -- 自动收集对应业力的灵魂
                for _, SoulPart in pairs(workspace.soulPartsFolder:GetChildren()) do
                    if SoulPart.Name ~= "soulPart" then continue end
                    if not SoulPart.collectPlayers:FindFirstChild(LocalPlayer.Name) then continue end

                    local IsGoodSoul = SoulPart:FindFirstChild("isGoodKarma")
                    -- 恶业只收集非善业灵魂
                    if not IsGoodSoul and KarmaType == "Bad" then
                        RootPart.CFrame = SoulPart.CFrame + Vector3.new(0, 5, 0)
                        LocalPlayer.ninjaEvent:FireServer("collectSoul", SoulPart)
                    -- 善业只收集善业灵魂
                    elseif IsGoodSoul and KarmaType == "Good" then
                        RootPart.CFrame = SoulPart.CFrame + Vector3.new(0, 5, 0)
                        LocalPlayer.ninjaEvent:FireServer("collectSoul", SoulPart)
                    end
                end

                EquipKatana()
            end
        end
    end
    AutoBadBtn.MouseButton1Click:Connect(OnClick)
end
coroutine.wrap(InitAutoBadBtn)()

-- AUTO BAD OFF：关闭自动恶业
local function InitAutoBadOffBtn()
    local function OnClick()
        _G.AutoKarmaEnabled = false
    end
    AutoBadOffBtn.MouseButton1Click:Connect(OnClick)
end
coroutine.wrap(InitAutoBadOffBtn)()

-- AUTO GOOD：自动收集善业灵魂（逻辑同恶业，仅业力类型不同）
local function InitAutoGoodBtn()
    local function OnClick()
        local AllPlayers = Players:GetPlayers()
        local KarmaType = "Good"
        local LastLeftPlayer, LastJoinedPlayer = "", ""
        _G.AutoKarmaEnabled = true

        local function EquipKatana()
            for _, Tool in pairs(LocalPlayer.Backpack:GetChildren()) do
                if Tool.ClassName == "Tool" and Tool:FindFirstChild("attackKatanaScript") then
                    LocalPlayer.Character.Humanoid:EquipTool(Tool)
                end
            end
        end

        while _G.AutoKarmaEnabled and task.wait(2) do
            local MyHead = workspace[LocalPlayer.Name]:FindFirstChild("Head")
            if MyHead and MyHead:FindFirstChild("nameGui") then
                MyHead.nameGui:Destroy()
            end

            LocalPlayer.ninjaEvent:FireServer("goInvisible")

            if LocalPlayer.Character:FindFirstChild("inSafezone") then
                LocalPlayer.Character.HumanoidRootPart.CFrame += Vector3.new(0, 200, 0)
            end

            local RootPart = LocalPlayer.Character:WaitForChild("HumanoidRootPart")
            if RootPart then
                Players.PlayerRemoving:Connect(function(Player)
                    LastLeftPlayer = Player.Name
                    AllPlayers = Players:GetPlayers()
                end)
                Players.PlayerAdded:Connect(function(Player)
                    LastJoinedPlayer = Player.Name
                    AllPlayers = Players:GetPlayers()
                end)
                AllPlayers = Players:GetPlayers()

                RunService.Stepped:Connect(function()
                    local Humanoid = LocalPlayer.Character:FindFirstChildOfClass("Humanoid")
                    if Humanoid then Humanoid:ChangeState(11) end
                end)

                for _, TargetPlayer in pairs(AllPlayers) do
                    if TargetPlayer.Name == LocalPlayer.Name then continue end
                    if TargetPlayer.Name == LastLeftPlayer or TargetPlayer.Name == LastJoinedPlayer then continue end
                    
                    local TargetCharacter = workspace:FindFirstChild(TargetPlayer.Name)
                    local TargetHead = TargetCharacter and TargetCharacter:FindFirstChild("Head")
                    if not TargetHead then continue end

                    if not TargetPlayer.Character:FindFirstChild("inSafezone") then
                        TargetHead.CanCollide = false
                        TargetHead.Anchored = true
                        TargetHead.Position = RootPart.Position + Vector3.new(4.5, 0, 0)
                    else
                        TargetHead.CFrame = RootPart.CFrame + Vector3.new(0, 20, 0)
                    end
                end

                local CurrentTool = LocalPlayer.Character:FindFirstChildOfClass("Tool")
                if CurrentTool then CurrentTool:Activate() end

                for _, SoulPart in pairs(workspace.soulPartsFolder:GetChildren()) do
                    if SoulPart.Name ~= "soulPart" then continue end
                    if not SoulPart.collectPlayers:FindFirstChild(LocalPlayer.Name) then continue end

                    local IsGoodSoul = SoulPart:FindFirstChild("isGoodKarma")
                    if not IsGoodSoul and KarmaType == "Bad" then
                        RootPart.CFrame = SoulPart.CFrame + Vector3.new(0, 5, 0)
                        LocalPlayer.ninjaEvent:FireServer("collectSoul", SoulPart)
                    elseif IsGoodSoul and KarmaType == "Good" then
                        RootPart.CFrame = SoulPart.CFrame + Vector3.new(0, 5, 0)
                        LocalPlayer.ninjaEvent:FireServer("collectSoul", SoulPart)
                    end
                end

                EquipKatana()
            end
        end
    end
    AutoGoodBtn.MouseButton1Click:Connect(OnClick)
end
coroutine.wrap(InitAutoGoodBtn)()

-- AUTO GOOD OFF：关闭自动善业
local function InitAutoGoodOffBtn()
    local function OnClick()
        _G.AutoKarmaEnabled = false
    end
    AutoGoodOffBtn.MouseButton1Click:Connect(OnClick)
end
coroutine.wrap(InitAutoGoodOffBtn)()

-- MAX JP：最大跳跃次数
local function InitMaxJumpBtn()
    local function OnClick()
        while true do
            task.wait(.001)
            LocalPlayer.multiJumpCount.Value = 50
        end
    end
    MaxJumpBtn.MouseButton1Click:Connect(OnClick)
end
coroutine.wrap(InitMaxJumpBtn)()

-- Inf Invsible：无限隐身
local function InitInfiniteInvisibleBtn()
    local function OnClick()
        while true do
            task.wait(.0001)
            LocalPlayer.ninjaEvent:FireServer("goInvisible")
        end
    end
    InfiniteInvisibleBtn.MouseButton1Click:Connect(OnClick)
end
coroutine.wrap(InitInfiniteInvisibleBtn)()

-- Unlock All Island：解锁所有岛屿
local function InitUnlockAllIslandBtn()
    local function OnClick()
        local IslandParts = workspace.islandUnlockParts
        -- 依次传送到所有岛屿解锁点
        LocalPlayer.Character.HumanoidRootPart.CFrame = IslandParts["Enchanted Island"].CFrame
        task.wait(.7)
        LocalPlayer.Character.HumanoidRootPart.CFrame = IslandParts["Astral Island"].CFrame
        task.wait(.7)
        LocalPlayer.Character.HumanoidRootPart.CFrame = IslandParts["Mystical Island"].CFrame
        task.wait(.7)
        LocalPlayer.Character.HumanoidRootPart.CFrame = IslandParts["Space Island"].CFrame
        task.wait(.7)
        LocalPlayer.Character.HumanoidRootPart.CFrame = IslandParts["Tundra Island"].CFrame
        task.wait(.7)
        LocalPlayer.Character.HumanoidRootPart.CFrame = IslandParts["Eternal Island"].CFrame
        task.wait(.7)
        LocalPlayer.Character.HumanoidRootPart.CFrame = IslandParts["Sandstorm Island"].CFrame
        task.wait(.7)
        LocalPlayer.Character.HumanoidRootPart.CFrame = IslandParts["Thunderstorm Island"].CFrame
    end
    UnlockAllIslandBtn.MouseButton1Click:Connect(OnClick)
end
coroutine.wrap(InitUnlockAllIslandBtn)()

-- Remove Nofication：关闭通知GUI
local function InitRemoveNotificationBtn()
    local function OnClick()
        local PlayerGui = LocalPlayer.PlayerGui
        PlayerGui.statEffectsGui.Enabled = not PlayerGui.statEffectsGui.Enabled
        PlayerGui.hoopGui.Enabled = not PlayerGui.hoopGui.Enabled
    end
    RemoveNotificationBtn.MouseButton1Click:Connect(OnClick)
end
coroutine.wrap(InitRemoveNotificationBtn)()

-- Big Head All：所有玩家大头
local function InitBigHeadAllBtn()
    local function OnClick()
        while task.wait(1) do
            for _, TargetPlayer in pairs(Players:GetPlayers()) do
                if TargetPlayer.Name == LocalPlayer.Name then continue end
                local TargetHead = TargetPlayer.Character.Head
                TargetHead.CanCollide = false
                TargetHead.Size = Vector3.new(5, 5, 5)
                TargetHead.Transparency = 0
            end
        end
    end
    BigHeadAllBtn.MouseButton1Click:Connect(OnClick)
end
coroutine.wrap(InitBigHeadAllBtn)()

-- Auto Swing：自动挥刀
local function InitAutoSwingBtn()
    local function OnClick()
        while task.wait(.0001) do
            -- 手持武器直接挥刀
            local CurrentTool = LocalPlayer.Character:FindFirstChildOfClass("Tool")
            if CurrentTool then
                LocalPlayer.ninjaEvent:FireServer("swingKatana")
            else
                -- 无武器自动装备背包里的武器
                for _, Tool in pairs(LocalPlayer.Backpack:GetChildren()) do
                    if Tool.ClassName == "Tool" and Tool:FindFirstChild("attackShurikenScript") then
                        LocalPlayer.Character.Humanoid:EquipTool(Tool)
                        task.wait(.0001)
                        if Tool:FindFirstChild("attackKatanaScript") then
                            LocalPlayer.Character.Humanoid:EquipTool(Tool)
                        end
                    end
                end
            end
        end
    end
    AutoSwingBtn.MouseButton1Click:Connect(OnClick)
end
coroutine.wrap(InitAutoSwingBtn)()

-- Auto Sell：自动出售
local function InitAutoSellBtn()
    local function OnClick()
        while task.wait(0.01) do
            local SellCircle = workspace.sellAreaCircles.sellAreaCircle.circleInner
            local RootPart = LocalPlayer.Character:WaitForChild("HumanoidRootPart")
            -- 把出售区拉到自己身边触发出售
            SellCircle.CFrame = RootPart.CFrame
            task.wait(.05)
            -- 还原出售区位置
            SellCircle.CFrame = workspace.Part.CFrame
        end
    end
    AutoSellBtn.MouseButton1Click:Connect(OnClick)
end
coroutine.wrap(InitAutoSellBtn)()

-- Auto Full Sell：忍术满了自动出售
local function InitAutoFullSellBtn()
    local function OnClick()
        while task.wait(.001) do
            -- 检测到满忍术菜单显示时触发出售
            if LocalPlayer.PlayerGui.gameGui.maxNinjitsuMenu.Visible then
                local SellCircle = workspace.sellAreaCircles.sellAreaCircle.circleInner
                local RootPart = LocalPlayer.Character:WaitForChild("HumanoidRootPart")
                SellCircle.CFrame = RootPart.CFrame
                task.wait(.05)
                SellCircle.CFrame = workspace.Part.CFrame
            end
        end
    end
    AutoFullSellBtn.MouseButton1Click:Connect(OnClick)
end
coroutine.wrap(InitAutoFullSellBtn)()

-- Fast Swing：快速挥刀（清除攻击冷却）
local function InitFastSwingBtn()
    local function OnClick()
        for _, Tool in pairs(LocalPlayer.Backpack:GetChildren()) do
            if Tool:FindFirstChild("attackTime") then
                Tool.attackTime.Value = 0
            end
        end
    end
    FastSwingBtn.MouseButton1Click:Connect(OnClick)
end
coroutine.wrap(InitFastSwingBtn)()

-- Robot Attack：自动攻击机器人BOSS
local function InitRobotBossAttackBtn()
    local function OnClick()
        while task.wait(.001) do
            -- 等待BOSS加载
            local RobotBoss = workspace.bossFolder:WaitForChild("RobotBoss")
            local BossRoot = RobotBoss:WaitForChild("HumanoidRootPart")
            if not BossRoot then continue end

            -- 传送到BOSS身边
            LocalPlayer.Character.HumanoidRootPart.CFrame = BossRoot.CFrame
            
            -- 自动攻击
            local CurrentTool = LocalPlayer.Character:FindFirstChildOfClass("Tool")
            if CurrentTool then
                CurrentTool:Activate()
            else
                -- 自动装备武器并设置冷却
                for _, Tool in pairs(LocalPlayer.Backpack:GetChildren()) do
                    if Tool.ClassName == "Tool" and Tool:FindFirstChild("attackKatanaScript") then
                        Tool.attackTime.Value = 0.2
                        LocalPlayer.Character.Humanoid:EquipTool(Tool)
                        -- 远程攻击自动装备手里剑
                        if attackfar then
                            for _, Shuriken in pairs(LocalPlayer.Backpack:GetChildren()) do
                                if Shuriken.ClassName == "Tool" and Shuriken:FindFirstChild("attackShurikenScript") then
                                    LocalPlayer.Character.Humanoid:EquipTool(Shuriken)
                                end
                            end
                        end
                    end
                end
            end
        end
    end
    RobotBossAttackBtn.MouseButton1Click:Connect(OnClick)
end
coroutine.wrap(InitRobotBossAttackBtn)()

-- Eternal Attack：自动攻击永恒BOSS
local function InitEternalBossAttackBtn()
    local function OnClick()
        while task.wait(.001) do
            local EternalBoss = workspace.bossFolder:WaitForChild("EternalBoss")
            local BossRoot = EternalBoss:WaitForChild("HumanoidRootPart")
            if not BossRoot then continue end

            LocalPlayer.Character.HumanoidRootPart.CFrame = BossRoot.CFrame
            
            local CurrentTool = LocalPlayer.Character:FindFirstChildOfClass("Tool")
            if CurrentTool then
                CurrentTool:Activate()
            else
                for _, Tool in pairs(LocalPlayer.Backpack:GetChildren()) do
                    if Tool.ClassName == "Tool" and Tool:FindFirstChild("attackKatanaScript") then
                        Tool.attackTime.Value = 0.2
                        LocalPlayer.Character.Humanoid:EquipTool(Tool)
                        if attackfar then
                            for _, Shuriken in pairs(LocalPlayer.Backpack:GetChildren()) do
                                if Shuriken.ClassName == "Tool" and Shuriken:FindFirstChild("attackShurikenScript") then
                                    LocalPlayer.Character.Humanoid:EquipTool(Shuriken)
                                end
                            end
                        end
                    end
                end
            end
        end
    end
    EternalBossAttackBtn.MouseButton1Click:Connect(OnClick)
end
coroutine.wrap(InitEternalBossAttackBtn)()

-- Auto Hoops：自动完成Hoops任务
local function InitAutoHoopsBtn()
    local function OnClick()
        _G.AutoHoopsEnabled = true
        while _G.AutoHoopsEnabled do
            local AllHoops = workspace.Hoops:GetChildren()
            for i = 1, #AllHoops do
                if not _G.AutoHoopsEnabled then break end
                for j = 1, 10 do
                    AllHoops[i].touchPart.CFrame = LocalPlayer.Character.HumanoidRootPart.CFrame
                    task.wait()
                end
                task.wait()
            end
        end
    end
    AutoHoopsBtn.MouseButton1Click:Connect(OnClick)
end
coroutine.wrap(InitAutoHoopsBtn)()

-- Auto LVL pet：自动升级宠物
local function InitAutoLevelPetBtn()
    local function OnClick()
        while task.wait(.0001) do
            -- 把所有Hoop触发点拉到自己身边刷经验
            for _, Descendant in pairs(workspace.Hoops:GetDescendants()) do
                if Descendant:IsA("TouchTransmitter") then
                    Descendant.Parent.CFrame = LocalPlayer.Character.HumanoidRootPart.CFrame
                end
            end
        end
    end
    AutoLevelPetBtn.MouseButton1Click:Connect(OnClick)
end
coroutine.wrap(InitAutoLevelPetBtn)()

-- Inf Pet Slot：无限宠物栏位
local function InitInfinitePetSlotBtn()
    local function OnClick()
        LocalPlayer.maxPetCapacity.Value = 9999
    end
    InfinitePetSlotBtn.MouseButton1Click:Connect(OnClick)
end
coroutine.wrap(InitInfinitePetSlotBtn)()

-- Pet Glitch：宠物属性拉满
local function InitPetGlitchBtn()
    local function OnClick()
        local AllPetDescendants = LocalPlayer.petsFolder:GetDescendants()
        for _, Descendant in pairs(AllPetDescendants) do
            if Descendant.ClassName == "NumberValue" then
                Descendant.Value = 999999
            end
        end
    end
    PetGlitchBtn.MouseButton1Click:Connect(OnClick)
end
coroutine.wrap(InitPetGlitchBtn)()
