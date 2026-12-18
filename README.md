
--==================================================
-- NIGHTFALL PANEL v1.1
-- Roblox Studio | Luau | LocalScript
--==================================================

local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")
local RunService = game:GetService("RunService")
local CollectionService = game:GetService("CollectionService")

local Player = Players.LocalPlayer
local PlayerGui = Player:WaitForChild("PlayerGui")

-- CONFIG
local Config = {
    Version = "1.1",
    DefaultSpeed = 16,
    MinSpeed = 8,
    MaxSpeed = 32,
    RefreshRate = 0.5,

    Tags = {
        Twisted = "NightfallTwisted",
        Item = "NightfallItem",
        Machine = "NightfallMachine"
    }
}

-- COLORS
local C = {
    Background = Color3.fromRGB(12, 14, 24),
    Panel = Color3.fromRGB(22, 25, 40),
    Secondary = Color3.fromRGB(34, 38, 58),
    Purple = Color3.fromRGB(145, 85, 255),
    Cyan = Color3.fromRGB(55, 220, 235),
    Blue = Color3.fromRGB(65, 130, 255),
    White = Color3.fromRGB(245, 245, 255),
    Gray = Color3.fromRGB(155, 160, 185),
    Green = Color3.fromRGB(65, 220, 140),
    Red = Color3.fromRGB(255, 75, 100)
}

-- CLEANUP
local previous = PlayerGui:FindFirstChild("NightfallPanel")
if previous then
    previous:Destroy()
end

-- HELPERS
local function create(class, properties, parent)
    local obj = Instance.new(class)

    for key, value in pairs(properties) do
        obj[key] = value
    end

    obj.Parent = parent
    return obj
end

local function round(obj, radius)
    create("UICorner", {
        CornerRadius = UDim.new(0, radius or 9)
    }, obj)
end

local function outline(obj, color)
    create("UIStroke", {
        Color = color or C.Purple,
        Transparency = 0.55,
        Thickness = 1
    }, obj)
end

local function animate(obj, properties)
    TweenService:Create(
        obj,
        TweenInfo.new(0.2, Enum.EasingStyle.Quart),
        properties
    ):Play()
end

-- GUI
local GUI = create("ScreenGui", {
    Name = "NightfallPanel",
    ResetOnSpawn = false,
    IgnoreGuiInset = true,
    ZIndexBehavior = Enum.ZIndexBehavior.Sibling
}, PlayerGui)

-- LOADING
local Loading = create("Frame", {
    Size = UDim2.fromScale(1, 1),
    BackgroundColor3 = C.Background,
    BorderSizePixel = 0
}, GUI)

local LoadingTitle = create("TextLabel", {
    AnchorPoint = Vector2.new(0.5, 0.5),
    Position = UDim2.fromScale(0.5, 0.42),
    Size = UDim2.fromOffset(400, 50),
    BackgroundTransparency = 1,
    Text = "NIGHTFALL PANEL",
    TextColor3 = C.White,
    Font = Enum.Font.GothamBlack,
    TextSize = 27
}, Loading)

local LoadingStatus = create("TextLabel", {
    AnchorPoint = Vector2.new(0.5, 0.5),
    Position = UDim2.fromScale(0.5, 0.52),
    Size = UDim2.fromOffset(350, 25),
    BackgroundTransparency = 1,
    Text = "Initializing Interface...",
    TextColor3 = C.Cyan,
    Font = Enum.Font.Gotham,
    TextSize = 13
}, Loading)

local BarBack = create("Frame", {
    AnchorPoint = Vector2.new(0.5, 0.5),
    Position = UDim2.fromScale(0.5, 0.59),
    Size = UDim2.fromOffset(300, 9),
    BackgroundColor3 = C.Secondary,
    BorderSizePixel = 0
}, Loading)
round(BarBack, 10)

local Bar = create("Frame", {
    Size = UDim2.fromScale(0, 1),
    BackgroundColor3 = C.Purple,
    BorderSizePixel = 0
}, BarBack)
round(Bar, 10)

local Percentage = create("TextLabel", {
    AnchorPoint = Vector2.new(0.5, 0.5),
    Position = UDim2.fromScale(0.5, 0.65),
    Size = UDim2.fromOffset(100, 25),
    BackgroundTransparency = 1,
    Text = "0%",
    TextColor3 = C.White,
    Font = Enum.Font.GothamBold,
    TextSize = 13
}, Loading)

-- MAIN PANEL
local Main = create("Frame", {
    AnchorPoint = Vector2.new(0.5, 0.5),
    Position = UDim2.fromScale(0.5, 0.5),
    Size = UDim2.fromOffset(650, 430),
    BackgroundColor3 = C.Background,
    BorderSizePixel = 0,
    Visible = false
}, GUI)

round(Main, 15)
outline(Main)

local Header = create("Frame", {
    Size = UDim2.new(1, 0, 0, 55),
    BackgroundColor3 = C.Panel,
    BorderSizePixel = 0
}, Main)
round(Header, 15)

create("TextLabel", {
    Position = UDim2.fromOffset(17, 0),
    Size = UDim2.new(1, -120, 1, 0),
    BackgroundTransparency = 1,
    Text = "NIGHTFALL PANEL",
    TextColor3 = C.White,
    Font = Enum.Font.GothamBlack,
    TextSize = 17,
    TextXAlignment = Enum.TextXAlignment.Left
}, Header)

local Minimize = create("TextButton", {
    Position = UDim2.new(1, -83, 0, 12),
    Size = UDim2.fromOffset(30, 30),
    BackgroundColor3 = C.Secondary,
    Text = "—",
    TextColor3 = C.White,
    Font = Enum.Font.GothamBold,
    TextSize = 18
}, Header)
round(Minimize, 8)

local Close = create("TextButton", {
    Position = UDim2.new(1, -43, 0, 12),
    Size = UDim2.fromOffset(30, 30),
    BackgroundColor3 = Color3.fromRGB(100, 35, 55),
    Text = "X",
    TextColor3 = C.White,
    Font = Enum.Font.GothamBold,
    TextSize = 14
}, Header)
round(Close, 8)

local Reopen = create("TextButton", {
    Position = UDim2.new(0, 15, 0.5, -22),
    Size = UDim2.fromOffset(145, 44),
    BackgroundColor3 = C.Purple,
    Text = "OPEN NIGHTFALL",
    TextColor3 = C.White,
    Font = Enum.Font.GothamBold,
    TextSize = 11,
    Visible = false
}, GUI)
round(Reopen, 10)

local function hidePanel()
    Main.Visible = false
    Reopen.Visible = true
end

local function showPanel()
    Main.Visible = true
    Reopen.Visible = false
end

Minimize.MouseButton1Click:Connect(hidePanel)
Close.MouseButton1Click:Connect(hidePanel)
Reopen.MouseButton1Click:Connect(showPanel)

-- DRAG
do
    local dragging = false
    local dragStart
    local startPosition

    Header.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1
        or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true
            dragStart = input.Position
            startPosition = Main.Position
        end
    end)

    UIS.InputChanged:Connect(function(input)
        if dragging and (
            input.UserInputType == Enum.UserInputType.MouseMovement
            or input.UserInputType == Enum.UserInputType.Touch
        ) then
            local delta = input.Position - dragStart

            Main.Position = UDim2.new(
                startPosition.X.Scale,
                startPosition.X.Offset + delta.X,
                startPosition.Y.Scale,
                startPosition.Y.Offset + delta.Y
            )
        end
    end)

    UIS.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1
        or input.UserInputType == Enum.UserInputType.Touch then
            dragging = false
        end
    end)
end

-- NAVIGATION
local Navigation = create("Frame", {
    Position = UDim2.fromOffset(12, 68),
    Size = UDim2.fromOffset(135, 348),
    BackgroundColor3 = C.Panel,
    BorderSizePixel = 0
}, Main)
round(Navigation, 10)

local Content = create("Frame", {
    Position = UDim2.fromOffset(158, 68),
    Size = UDim2.new(1, -170, 1, -80),
    BackgroundColor3 = C.Panel,
    BorderSizePixel = 0,
    ClipsDescendants = true
}, Main)
round(Content, 10)

local Pages = {}

local function createPage(name)
    local page = create("ScrollingFrame", {
        Name = name,
        Size = UDim2.fromScale(1, 1),
        BackgroundTransparency = 1,
        BorderSizePixel = 0,
        ScrollBarThickness = 3,
        ScrollBarImageColor3 = C.Purple,
        CanvasSize = UDim2.new(0, 0, 0, 0),
        Visible = false
    }, Content)

    local layout = create("UIListLayout", {
        Padding = UDim.new(0, 9),
        SortOrder = Enum.SortOrder.LayoutOrder
    }, page)

    create("UIPadding", {
        PaddingTop = UDim.new(0, 12),
        PaddingLeft = UDim.new(0, 12),
        PaddingRight = UDim.new(0, 12),
        PaddingBottom = UDim.new(0, 12)
    }, page)

    layout:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
        page.CanvasSize = UDim2.new(
            0, 0, 0,
            layout.AbsoluteContentSize.Y + 25
        )
    end)

    Pages[name] = page
    return page
end

local function showPage(name)
    for pageName, page in pairs(Pages) do
        page.Visible = pageName == name
    end
end

local function makeLabel(parent, text, height)
    return create("TextLabel", {
        Size = UDim2.new(1, 0, 0, height or 30),
        BackgroundTransparency = 1,
        Text = text,
        TextColor3 = C.White,
        Font = Enum.Font.GothamBold,
        TextSize = 14,
        TextXAlignment = Enum.TextXAlignment.Left,
        TextWrapped = true
    }, parent)
end

-- BUTTON
local function makeButton(parent, text, callback)
    local button = create("TextButton", {
        Size = UDim2.new(1, 0, 0, 40),
        BackgroundColor3 = C.Secondary,
        BorderSizePixel = 0,
        Text = text,
        TextColor3 = C.White,
        Font = Enum.Font.GothamBold,
        TextSize = 12,
        AutoButtonColor = false
    }, parent)

    round(button, 9)
    outline(button)

    button.MouseButton1Click:Connect(callback)

    return button
end

-- CORRECTED TOGGLE SYSTEM
local ToggleButtons = {}
local ToggleStates = {}

local function makeToggle(parent, name, callback, initialState)
    local active = initialState == true

    local button

    button = create("TextButton", {
        Size = UDim2.new(1, 0, 0, 43),
        BackgroundColor3 = active and C.Purple or C.Red,
        BorderSizePixel = 0,
        Text = name .. (active and " : ON" or " : OFF"),
        TextColor3 = C.White,
        Font = Enum.Font.GothamBold,
        TextSize = 12,
        AutoButtonColor = false
    }, parent)

    round(button, 9)
    outline(button)

    local function update(value, fireCallback)
        active = value == true

        button.Text = name .. (active and " : ON" or " : OFF")

        animate(button, {
            BackgroundColor3 = active and C.Purple or C.Red
        })

        ToggleStates[name] = active

        if fireCallback and callback then
            callback(active)
        end
    end

    button.MouseButton1Click:Connect(function()
        update(not active, true)
    end)

    ToggleButtons[name] = {
        Set = update,
        Button = button
    }

    ToggleStates[name] = active

    return button, update
end

-- HOME
local Home = createPage("HOME")

makeLabel(Home, "WELCOME TO NIGHTFALL", 35)
makeLabel(Home, "Version " .. Config.Version, 25)

local HomeESP = makeLabel(Home, "ESP STATUS: OFF", 25)
local HomeFarm = makeLabel(Home, "AUTO FARM: OFF", 25)
local HomeMove = makeLabel(Home, "MOVEMENT: READY", 25)

makeLabel(Home, "NIGHTFALL SYSTEMS ONLINE", 35)

-- ESP
local ESPPage = createPage("ESP")

makeLabel(ESPPage, "ESP MODULES", 32)

local ESPEnabled = {
    Player = false,
    Twisted = false,
    Item = false,
    Machine = false
}

local ESPColors = {
    Player = C.Blue,
    Twisted = C.Red,
    Item = C.Green,
    Machine = C.Purple
}

local Highlights = {}

local function getRoot(object)
    if object:IsA("Player") then
        local character = object.Character
        return character and character:FindFirstChild("HumanoidRootPart")
    elseif object:IsA("Model") then
        return object.PrimaryPart
            or object:FindFirstChildWhichIsA("BasePart", true)
    elseif object:IsA("BasePart") then
        return object
    end
end

local function clearHighlight(object)
    local data = Highlights[object]

    if data then
        data.Highlight:Destroy()
        data.Billboard:Destroy()
        Highlights[object] = nil
    end
end

local function addESP(object, kind)
    if Highlights[object] or object == Player then
        return
    end

    local root = getRoot(object)
    if not root then return end

    local target = object:IsA("Player") and object.Character or object
    if not target then return end

    local highlight = create("Highlight", {
        Adornee = target,
        FillColor = ESPColors[kind],
        OutlineColor = ESPColors[kind],
        FillTransparency = 0.8,
        DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
    }, target)

    local billboard = create("BillboardGui", {
        Adornee = root,
        Size = UDim2.fromOffset(180, 35),
        StudsOffset = Vector3.new(0, 3, 0),
        AlwaysOnTop = true
    }, GUI)

    local text = create("TextLabel", {
        Size = UDim2.fromScale(1, 1),
        BackgroundTransparency = 1,
        TextColor3 = ESPColors[kind],
        TextStrokeTransparency = 0.3,
        Font = Enum.Font.GothamBold,
        TextSize = 12,
        Text = object.Name
    }, billboard)

    Highlights[object] = {
        Highlight = highlight,
        Billboard = billboard,
        Text = text,
        Kind = kind
    }
end

local function refreshESP(kind)
    if not ESPEnabled[kind] then
        for object, data in pairs(Highlights) do
            if data.Kind == kind then
                clearHighlight(object)
            end
        end
        return
    end

    if kind == "Player" then
        for _, target in ipairs(Players:GetPlayers()) do
            if target ~= Player then
                addESP(target, kind)
            end
        end
    else
        for _, object in ipairs(
            CollectionService:GetTagged(Config.Tags[kind])
        ) do
            addESP(object, kind)
        end
    end
end

local function updateESPStatus()
    local total = 0

    for _, value in pairs(ESPEnabled) do
        if value then
            total += 1
        end
    end

    HomeESP.Text = "ESP STATUS: " ..
        (total > 0 and total .. "/4 ACTIVE" or "OFF")
end

for _, kind in ipairs({
    "Player",
    "Twisted",
    "Item",
    "Machine"
}) do

    makeToggle(ESPPage, kind .. " ESP", function(enabled)
        ESPEnabled[kind] = enabled
        refreshESP(kind)
        updateESPStatus()
    end)
end

-- ESP UPDATE
task.spawn(function()
    while GUI.Parent do
        local playerRoot = getRoot(Player)

        for object, data in pairs(Highlights) do
            local root = getRoot(object)

            if root and playerRoot then
                local distance = math.floor(
                    (root.Position - playerRoot.Position).Magnitude
                )

                local displayName =
                    object:GetAttribute("DisplayName") or object.Name

                data.Text.Text = displayName .. " | " .. distance .. "m"
            else
                clearHighlight(object)
            end
        end

        task.wait(Config.RefreshRate)
    end
end)

-- NEW OBJECTS
for _, kind in ipairs({"Twisted", "Item", "Machine"}) do
    CollectionService:GetInstanceAddedSignal(
        Config.Tags[kind]
    ):Connect(function(object)
        if ESPEnabled[kind] then
            addESP(object, kind)
        end
    end)
end

Players.PlayerAdded:Connect(function(target)
    target.CharacterAdded:Connect(function()
        task.wait(1)

        if ESPEnabled.Player then
            addESP(target, "Player")
        end
    end)
end)

Players.PlayerRemoving:Connect(clearHighlight)

-- AUTO FARM ASSISTANT
local FarmPage = createPage("AUTO FARM")

makeLabel(FarmPage, "AUTO FARM ASSISTANT", 32)

local farmActive = false
local FarmStatus = makeLabel(FarmPage, "STATUS: OFF", 30)
local FarmTarget = makeLabel(FarmPage, "TARGET: NONE", 30)

local function findNearest(tag)
    local playerRoot = getRoot(Player)
    if not playerRoot then return nil end

    local nearest
    local shortest = math.huge

    for _, object in ipairs(CollectionService:GetTagged(tag)) do
        local root = getRoot(object)

        if root and object:IsDescendantOf(workspace) then
            local distance = (
                playerRoot.Position - root.Position
            ).Magnitude

            if distance < shortest then
                shortest = distance
                nearest = object
            end
        end
    end

    return nearest
end

local FarmButton

FarmButton = makeButton(FarmPage, "ENABLE AUTO FARM", function()
    farmActive = not farmActive

    FarmButton.Text = farmActive
        and "DISABLE AUTO FARM"
        or "ENABLE AUTO FARM"

    FarmButton.BackgroundColor3 = farmActive and C.Purple or C.Red

    FarmStatus.Text = "STATUS: " ..
        (farmActive and "ON" or "OFF")

    FarmStatus.TextColor3 = farmActive and C.Green or C.Red

    HomeFarm.Text = "AUTO FARM: " ..
        (farmActive and "ON" or "OFF")
end)

task.spawn(function()
    while GUI.Parent do
        if farmActive then
            local item = findNearest(Config.Tags.Item)
            local machine = findNearest(Config.Tags.Machine)

            local target = item or machine

            FarmTarget.Text = "TARGET: " ..
                (target and target.Name or "NONE")
        end

        task.wait(0.5)
    end
end)

makeLabel(FarmPage,
    "This version identifies objectives. Collection and machine progress require server integration.",
    65
)

-- MOVEMENT
local MovementPage = createPage("MOVEMENT")

makeLabel(MovementPage, "MOVEMENT CONTROLS", 32)

local currentSpeed = Config.DefaultSpeed

local SpeedDisplay = makeLabel(
    MovementPage,
    "WALKSPEED: " .. currentSpeed,
    30
)

local SpeedInput = create("TextBox", {
    Size = UDim2.new(1, 0, 0, 38),
    BackgroundColor3 = C.Secondary,
    TextColor3 = C.White,
    PlaceholderText = "Enter speed",
    Text = tostring(currentSpeed),
    Font = Enum.Font.Gotham,
    TextSize = 14,
    ClearTextOnFocus = false
}, MovementPage)
round(SpeedInput, 8)

local function applySpeed(value)
    value = tonumber(value)
    if not value then return end

    currentSpeed = math.clamp(
        math.floor(value),
        Config.MinSpeed,
        Config.MaxSpeed
    )

    local character = Player.Character
    local humanoid = character and character:FindFirstChildOfClass("Humanoid")

    if humanoid then
        humanoid.WalkSpeed = currentSpeed
    end

    SpeedInput.Text = tostring(currentSpeed)
    SpeedDisplay.Text = "WALKSPEED: " .. currentSpeed
    HomeMove.Text = "MOVEMENT: " .. currentSpeed
end

makeButton(MovementPage, "APPLY SPEED", function()
    applySpeed(SpeedInput.Text)
end)

makeButton(MovementPage, "+ 2 SPEED", function()
    applySpeed(currentSpeed + 2)
end)

makeButton(MovementPage, "- 2 SPEED", function()
    applySpeed(currentSpeed - 2)
end)

makeButton(MovementPage, "RESET SPEED", function()
    applySpeed(Config.DefaultSpeed)
end)

-- NOCLIP
local noclipEnabled = false
local noclipConnection
local originalCollision = {}

local function setNoclip(enabled)
    noclipEnabled = enabled

    if noclipConnection then
        noclipConnection:Disconnect()
        noclipConnection = nil
    end

    if enabled then
        noclipConnection = RunService.Stepped:Connect(function()
            local character = Player.Character
            if not character then return end

            for _, part in ipairs(character:GetDescendants()) do
                if part:IsA("BasePart") then
                    if originalCollision[part] == nil then
                        originalCollision[part] = part.CanCollide
                    end

                    part.CanCollide = false
                end
            end
        end)
    else
        for part, original in pairs(originalCollision) do
            if part and part.Parent then
                part.CanCollide = original
            end
        end

        table.clear(originalCollision)
    end

    HomeMove.Text = enabled
        and "MOVEMENT: NOCLIP ON"
        or "MOVEMENT: READY"
end

makeToggle(MovementPage, "NOCLIP", setNoclip)

-- SETTINGS
local SettingsPage = createPage("SETTINGS")

makeLabel(SettingsPage, "PANEL SETTINGS", 32)

makeButton(SettingsPage, "RESET ALL ESP", function()
    for kind in pairs(ESPEnabled) do
        ESPEnabled[kind] = false

        if ToggleButtons[kind .. " ESP"] then
            ToggleButtons[kind .. " ESP"].Set(false, false)
        end
    end

    for object in pairs(Highlights) do
        clearHighlight(object)
    end

    updateESPStatus()
end)

makeButton(SettingsPage, "STOP AUTO FARM", function()
    farmActive = false

    FarmButton.Text = "ENABLE AUTO FARM"
    FarmButton.BackgroundColor3 = C.Red

    FarmStatus.Text = "STATUS: OFF"
    FarmStatus.TextColor3 = C.Red
    HomeFarm.Text = "AUTO FARM: OFF"
end)

makeButton(SettingsPage, "RESTORE MOVEMENT", function()
    setNoclip(false)
    applySpeed(Config.DefaultSpeed)

    if ToggleButtons["NOCLIP"] then
        ToggleButtons["NOCLIP"].Set(false, false)
    end
end)

makeLabel(SettingsPage, "NIGHTFALL PANEL v" .. Config.Version, 30)

-- NAVIGATION BUTTONS
local tabs = {
    "HOME",
    "ESP",
    "AUTO FARM",
    "MOVEMENT",
    "SETTINGS"
}

for index, name in ipairs(tabs) do
    local tab = create("TextButton", {
        Position = UDim2.fromOffset(8, 10 + (index - 1) * 48),
        Size = UDim2.new(1, -16, 0, 39),
        BackgroundColor3 = index == 1 and C.Purple or C.Secondary,
        Text = name,
        TextColor3 = C.White,
        Font = Enum.Font.GothamBold,
        TextSize = 10,
        BorderSizePixel = 0
    }, Navigation)

    round(tab, 8)

    tab.MouseButton1Click:Connect(function()
        showPage(name)

        for _, other in ipairs(Navigation:GetChildren()) do
            if other:IsA("TextButton") then
                other.BackgroundColor3 =
                    other.Text == name and C.Purple or C.Secondary
            end
        end
    end)
end

showPage("HOME")

-- RESPAWN
Player.CharacterAdded:Connect(function()
    table.clear(originalCollision)

    task.wait(1)

    if noclipEnabled then
        setNoclip(true)
    end

    applySpeed(currentSpeed)

    for _, target in ipairs(Players:GetPlayers()) do
        if target ~= Player and ESPEnabled.Player then
            addESP(target, "Player")
        end
    end
end)

-- LOADING
local stages = {
    "Initializing Interface...",
    "Loading ESP Modules...",
    "Loading Farming System...",
    "Initializing Movement...",
    "Loading Complete!"
}

for index, text in ipairs(stages) do
    LoadingStatus.Text = text

    local progress = index / #stages

    animate(Bar, {
        Size = UDim2.fromScale(progress, 1)
    })

    Percentage.Text = math.floor(progress * 100) .. "%"

    task.wait(0.4)
end

task.wait(0.3)

Loading:Destroy()
Main.Visible = true

print("[NIGHTFALL] PANEL v1.1 INITIALIZED")
