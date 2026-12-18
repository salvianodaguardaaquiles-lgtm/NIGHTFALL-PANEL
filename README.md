--[[
    NIGHTFALL PANEL v1.0.0
    Executor: Delta (Android/iOS)
    Jogo: Dandy's World (sua cópia)
    Tudo em um único script. Cola no Delta e executa.
--]]

-- ========== BOOT GUARD ==========
if not game:IsLoaded() then game.Loaded:Wait() end
task.wait(0.5)

local Players            = game:GetService("Players")
local RunService         = game:GetService("RunService")
local TweenService       = game:GetService("TweenService")
local UserInputService   = game:GetService("UserInputService")
local Workspace          = game:GetService("Workspace")

local LocalPlayer = Players.LocalPlayer
local PlayerGui   = LocalPlayer:WaitForChild("PlayerGui")

-- ========== GUI PARENT SEGURO (Delta mobile) ==========
local function getSafeParent()
    local ok, res = pcall(function() return gethui() end)
    if ok and res then return res end
    local ok2, res2 = pcall(function() return game:GetService("CoreGui") end)
    if ok2 and res2 then return res2 end
    return PlayerGui
end
local GUI_PARENT = getSafeParent()

-- ========== TEMA ==========
local THEME = {
    bg        = Color3.fromRGB(12, 10, 22),
    panel     = Color3.fromRGB(20, 16, 36),
    panel2    = Color3.fromRGB(28, 22, 48),
    purple    = Color3.fromRGB(140, 80, 255),
    blue      = Color3.fromRGB(40, 140, 255),
    cyan      = Color3.fromRGB(0, 210, 230),
    text      = Color3.fromRGB(230, 225, 255),
    textDim   = Color3.fromRGB(140, 130, 180),
    green     = Color3.fromRGB(0, 255, 120),
    yellow    = Color3.fromRGB(255, 220, 0),
    red       = Color3.fromRGB(255, 80, 80),
}
local VERSION = "1.0.0"

-- ========== UTIL ==========
local function new(class, props, parent)
    local inst = Instance.new(class)
    for k, v in pairs(props or {}) do inst[k] = v end
    if parent then inst.Parent = parent end
    return inst
end

local function corner(inst, radius)
    new("UICorner", {CornerRadius = UDim.new(0, radius or 8)}, inst)
end

local function stroke(inst, color, thickness)
    new("UIStroke", {
        Color = color or THEME.purple,
        Thickness = thickness or 1,
        Transparency = 0.4,
    }, inst)
end

local function getHRP()
    local char = LocalPlayer.Character
    return char and char:FindFirstChild("HumanoidRootPart")
end

local function getHumanoid()
    local char = LocalPlayer.Character
    return char and char:FindFirstChildOfClass("Humanoid")
end

-- ========== ESTADO GLOBAL ==========
local State = {
    esp = {Player = false, Twisted = false, Item = false, Machine = false},
    farm = false,
    noclip = false,
    speed = 16,
}

-- ========== TELA DE CARREGAMENTO ==========
local function buildLoadingScreen()
    local gui = new("ScreenGui", {
        Name = "NightfallLoading",
        IgnoreGuiInset = true,
        ResetOnSpawn = false,
        ZIndexBehavior = Enum.ZIndexBehavior.Sibling,
    }, GUI_PARENT)

    local bg = new("Frame", {
        Size = UDim2.new(1, 0, 1, 0),
        BackgroundColor3 = THEME.bg,
        BorderSizePixel = 0,
    }, gui)

    local logo = new("TextLabel", {
        Size = UDim2.new(0, 400, 0, 60),
        Position = UDim2.new(0.5, -200, 0.35, 0),
        BackgroundTransparency = 1,
        Text = "NIGHTFALL PANEL",
        TextColor3 = THEME.purple,
        TextSize = 36,
        Font = Enum.Font.GothamBold,
        TextTransparency = 1,
    }, bg)

    local barBg = new("Frame", {
        Size = UDim2.new(0, 360, 0, 6),
        Position = UDim2.new(0.5, -180, 0.55, 0),
        BackgroundColor3 = Color3.fromRGB(30, 25, 50),
        BorderSizePixel = 0,
    }, bg)
    corner(barBg, 999)

    local barFill = new("Frame", {
        Size = UDim2.new(0, 0, 1, 0),
        BackgroundColor3 = THEME.cyan,
        BorderSizePixel = 0,
    }, barBg)
    corner(barFill, 999)

    local pct = new("TextLabel", {
        Size = UDim2.new(0, 100, 0, 24),
        Position = UDim2.new(0.5, -50, 0.62, 0),
        BackgroundTransparency = 1,
        Text = "0%",
        TextColor3 = THEME.textDim,
        TextSize = 16,
        Font = Enum.Font.Gotham,
    }, bg)

    local status = new("TextLabel", {
        Size = UDim2.new(0, 400, 0, 24),
        Position = UDim2.new(0.5, -200, 0.68, 0),
        BackgroundTransparency = 1,
        Text = "Initializing Interface...",
        TextColor3 = THEME.textDim,
        TextSize = 14,
        Font = Enum.Font.Gotham,
    }, bg)

    TweenService:Create(logo, TweenInfo.new(0.8, Enum.EasingStyle.Quad), {TextTransparency = 0}):Play()

    local stages = {
        {pct = 15,  text = "Initializing Interface...",  delay = 0.30},
        {pct = 35,  text = "Loading ESP Modules...",     delay = 0.35},
        {pct = 60,  text = "Loading Farming System...",  delay = 0.35},
        {pct = 80,  text = "Initializing Movement...",   delay = 0.30},
        {pct = 100, text = "Loading Complete!",          delay = 0.45},
    }
    for _, s in ipairs(stages) do
        status.Text = s.text
        TweenService:Create(barFill, TweenInfo.new(s.delay, Enum.EasingStyle.Quad),
            {Size = UDim2.new(s.pct / 100, 0, 1, 0)}):Play()
        pct.Text = s.pct .. "%"
        task.wait(s.delay)
    end

    local fade = TweenService:Create(bg, TweenInfo.new(0.6), {BackgroundTransparency = 1})
    fade:Play()
    for _, d in ipairs(bg:GetDescendants()) do
        if d:IsA("TextLabel") then
            TweenService:Create(d, TweenInfo.new(0.6), {TextTransparency = 1}):Play()
        elseif d:IsA("Frame") then
            TweenService:Create(d, TweenInfo.new(0.6), {BackgroundTransparency = 1}):Play()
        end
    end
    fade.Completed:Wait()
    gui:Destroy()
end

-- ========== ESP MODULE (inline) ==========
local ESP = {}
ESP.active = {}
ESP.colors = {
    Player  = THEME.cyan,
    Twisted = THEME.purple,
    Item    = THEME.yellow,
    Machine = THEME.green,
}

function ESP.create(obj, base, kind)
    if ESP.active[obj] then return end
    local color = ESP.colors[kind]

    local hl = new("Highlight", {
        FillColor = color,
        OutlineColor = color,
        FillTransparency = 0.6,
        OutlineTransparency = 0.1,
        DepthMode = Enum.HighlightDepthMode.AlwaysOnTop,
    }, obj)

    local bb = new("BillboardGui", {
        Size = UDim2.new(0, 130, 0, 28),
        StudsOffset = Vector3.new(0, 3, 0),
        AlwaysOnTop = true,
    }, base)

    local lbl = new("TextLabel", {
        Size = UDim2.new(1, 0, 1, 0),
        BackgroundTransparency = 1,
        TextColor3 = color,
        TextScaled = true,
        Font = Enum.Font.GothamBold,
        TextStrokeTransparency = 0.3,
        Text = obj.Name,
    }, bb)

    ESP.active[obj] = {hl = hl, bb = bb, lbl = lbl, base = base, kind = kind}
end

function ESP.remove(obj)
    local d = ESP.active[obj]
    if not d then return end
    if d.hl then d.hl:Destroy() end
    if d.bb then d.bb:Destroy() end
    ESP.active[obj] = nil
end

function ESP.clearKind(kind)
    for obj, d in pairs(ESP.active) do
        if d.kind == kind then ESP.remove(obj) end
    end
end

function ESP.update()
    local hrp = getHRP()
    if not hrp then return end
    for obj, d in pairs(ESP.active) do
        if not obj or not obj.Parent or not d.base or not d.base.Parent then
            ESP.remove(obj)
        else
            local dist = (hrp.Position - d.base.Position).Magnitude
            d.lbl.Text = obj.Name .. " | " .. math.floor(dist) .. "m"
        end
    end
end

-- Filtros
local TWISTED_NAMES = {
    ["Twisted Dandy"] = true, ["Twisted Sprout"] = true,
    ["Twisted Goob"] = true, ["Twisted Yatta"] = true,
    ["Twisted Pebble"] = true, ["Twisted Shelly"] = true,
    ["Twisted Vee"] = true, ["Twisted Astro"] = true,
}
local ITEM_NAMES = {
    ["Research Capsule"] = true, ["Tape"] = true,
    ["Medkit"] = true, ["Card"] = true,
}

local function isOtherPlayer(obj)
    if not obj:IsA("Model") then return false end
    local p = Players:GetPlayerFromCharacter(obj)
    return p ~= nil and p ~= LocalPlayer
end
local function isTwisted(obj)
    if not obj:IsA("Model") then return false end
    for n in pairs(TWISTED_NAMES) do
        if obj.Name:find(n, 1, true) then return true end
    end
    return obj.Name:lower():find("twisted") ~= nil
end
local function isItem(obj)
    if not (obj:IsA("Model") or obj:IsA("BasePart")) then return false end
    for n in pairs(ITEM_NAMES) do
        if obj.Name:find(n, 1, true) then return true end
    end
    return obj:FindFirstChildOfClass("ProximityPrompt") ~= nil
end
local function isMachine(obj)
    if not obj:IsA("Model") then return false end
    if obj.Name:lower():find("machine") then return true end
    local p = obj:FindFirstChildOfClass("ProximityPrompt")
    return p ~= nil and not isItem(obj)
end

local function scanFor(kind, filter)
    for _, obj in ipairs(Workspace:GetDescendants()) do
        if ESP.active[obj] then continue end
        if not filter(obj) then continue end
        local base
        if obj:IsA("Model") then
            base = obj.PrimaryPart or obj:FindFirstChildWhichIsA("BasePart")
        elseif obj:IsA("BasePart") then
            base = obj
        end
        if base then ESP.create(obj, base, kind) end
    end
end

-- ========== FARM MODULE (inline) ==========
local Farm = {running = false, done = {}, thread = nil}

local function findNearestPrompt(filterFn)
    local hrp = getHRP()
    if not hrp then return nil, math.huge end
    local best, bestDist = nil, math.huge
    for _, obj in ipairs(Workspace:GetDescendants()) do
        if not obj:IsA("ProximityPrompt") then continue end
        if not obj.Enabled then continue end
        if Farm.done[obj] then continue end
        if filterFn and not filterFn(obj) then continue end
        local part = obj.Parent
        if part and part:IsA("BasePart") then
            local dist = (hrp.Position - part.Position).Magnitude
            if dist < bestDist then best, bestDist = obj, dist end
        end
    end
    return best, bestDist
end

local function machineFilter(prompt)
    local p = prompt.Parent
    return p and p.Name:lower():find("machine")
end
local function itemFilter(prompt)
    local p = prompt.Parent
    return p and not p.Name:lower():find("machine")
end

function Farm.start()
    if Farm.running then return end
    Farm.running = true
    Farm.thread = task.spawn(function()
        while Farm.running do
            local hrp = getHRP()
            if not hrp then task.wait(0.5); continue end

            local prompt, dist = findNearestPrompt(machineFilter)
            if not prompt then prompt, dist = findNearestPrompt(itemFilter) end

            if prompt and dist < 500 then
                local origHold = prompt.HoldDuration
                prompt.HoldDuration = 0
                pcall(function()
                    prompt:InputHoldBegin()
                    task.wait(0.1)
                    prompt:InputHoldEnd()
                end)
                prompt.HoldDuration = origHold
                Farm.done[prompt] = true
                task.wait(0.3)
            else
                task.wait(0.5)
            end
        end
    end)
end

function Farm.stop()
    Farm.running = false
    if Farm.thread then task.cancel(Farm.thread); Farm.thread = nil end
end

-- ========== MOVEMENT (inline, com loops de reaplicação) ==========
local Movement = {
    noclipConn = nil,
    speedConn = nil,
    targetSpeed = 16,
}

function Movement.setNoclip(enabled)
    State.noclip = enabled
    if Movement.noclipConn then
        Movement.noclipConn:Disconnect()
        Movement.noclipConn = nil
    end
    if not enabled then
        local char = LocalPlayer.Character
        if char then
            for _, p in ipairs(char:GetDescendants()) do
                if p:IsA("BasePart") then p.CanCollide = true end
            end
        end
        return
    end
    Movement.noclipConn = RunService.Stepped:Connect(function()
        local char = LocalPlayer.Character
        if char then
            for _, p in ipairs(char:GetDescendants()) do
                if p:IsA("BasePart") then p.CanCollide = false end
            end
        end
    end)
end

function Movement.setSpeed(speed)
    State.speed = speed
    Movement.targetSpeed = speed
    if Movement.speedConn then Movement.speedConn:Disconnect() end
    Movement.speedConn = RunService.Heartbeat:Connect(function()
        local hum = getHumanoid()
        if hum then hum.WalkSpeed = Movement.targetSpeed end
    end)
    local hum = getHumanoid()
    if hum then hum.WalkSpeed = speed end
end

LocalPlayer.CharacterAdded:Connect(function(char)
    char:WaitForChild("Humanoid")
    task.wait(0.1)
    if State.noclip then Movement.setNoclip(true) end
    Movement.setSpeed(Movement.targetSpeed)
end)

-- ========== PAINEL PRINCIPAL ==========
local function buildPanel()
    local gui = new("ScreenGui", {
        Name = "NightfallPanel",
        IgnoreGuiInset = true,
        ResetOnSpawn = false,
        ZIndexBehavior = Enum.ZIndexBehavior.Sibling,
    }, GUI_PARENT)

    -- Botão flutuante para reabrir
    local reopen = new("TextButton", {
        Size = UDim2.new(0, 50, 0, 50),
        Position = UDim2.new(0, 20, 0.5, -25),
        BackgroundColor3 = THEME.panel,
        Text = "N",
        TextColor3 = THEME.purple,
        TextSize = 24,
        Font = Enum.Font.GothamBold,
        Visible = false,
        ZIndex = 50,
    }, gui)
    corner(reopen, 999)
    stroke(reopen, THEME.purple, 2)

    local main = new("Frame", {
        Size = UDim2.new(0, 520, 0, 420),
        Position = UDim2.new(0.5, -260, 0.5, -210),
        BackgroundColor3 = THEME.panel,
        BorderSizePixel = 0,
        ZIndex = 10,
    }, gui)
    corner(main, 12)
    stroke(main, THEME.purple, 1.5)

    -- Barra superior
    local top = new("Frame", {
        Size = UDim2.new(1, 0, 0, 40),
        BackgroundColor3 = THEME.panel2,
        BorderSizePixel = 0,
        ZIndex = 11,
    }, main)
    corner(top, 12)

    new("TextLabel", {
        Size = UDim2.new(0, 200, 1, 0),
        Position = UDim2.new(0, 16, 0, 0),
        BackgroundTransparency = 1,
        Text = "NIGHTFALL PANEL",
        TextColor3 = THEME.purple,
        TextSize = 16,
        Font = Enum.Font.GothamBold,
        TextXAlignment = Enum.TextXAlignment.Left,
        ZIndex = 12,
    }, top)

    local minBtn = new("TextButton", {
        Size = UDim2.new(0, 28, 0, 28),
        Position = UDim2.new(1, -68, 0, 6),
        BackgroundColor3 = THEME.panel,
        Text = "—",
        TextColor3 = THEME.text,
        TextSize = 16,
        Font = Enum.Font.GothamBold,
        ZIndex = 12,
    }, top)
    corner(minBtn, 6)

    local closeBtn = new("TextButton", {
        Size = UDim2.new(0, 28, 0, 28),
        Position = UDim2.new(1, -36, 0, 6),
        BackgroundColor3 = THEME.red,
        Text = "X",
        TextColor3 = Color3.new(1,1,1),
        TextSize = 14,
        Font = Enum.Font.GothamBold,
        ZIndex = 12,
    }, top)
    corner(closeBtn, 6)

    -- Barra de abas
    local tabBar = new("Frame", {
        Size = UDim2.new(1, 0, 0, 34),
        Position = UDim2.new(0, 0, 0, 40),
        BackgroundColor3 = THEME.bg,
        BorderSizePixel = 0,
        ZIndex = 11,
    }, main)

    local tabList = {"HOME", "ESP", "AUTO FARM", "MOVEMENT", "SETTINGS"}
    local tabs = {}
    local content = new("Frame", {
        Size = UDim2.new(1, 0, 1, -74),
        Position = UDim2.new(0, 0, 0, 74),
        BackgroundTransparency = 1,
        ZIndex = 11,
    }, main)

    local pages = {}
    local function selectTab(name)
        for n, p in pairs(pages) do
            p.Visible = (n == name)
        end
        for n, b in pairs(tabs) do
            b.BackgroundColor3 = (n == name) and THEME.purple or THEME.panel
            b.TextColor3 = (n == name) and Color3.new(1,1,1) or THEME.textDim
        end
    end

    for i, name in ipairs(tabList) do
        local btn = new("TextButton", {
            Size = UDim2.new(1 / #tabList, -4, 1, -6),
            Position = UDim2.new((i - 1) / #tabList, 2, 0, 3),
            BackgroundColor3 = THEME.panel,
            Text = name,
            TextColor3 = THEME.textDim,
            TextSize = 12,
            Font = Enum.Font.GothamBold,
            ZIndex = 12,
        }, tabBar)
        corner(btn, 6)
        tabs[name] = btn
        btn.MouseButton1Click:Connect(function() selectTab(name) end)

        local page = new("Frame", {
            Size = UDim2.new(1, -20, 1, -20),
            Position = UDim2.new(0, 10, 0, 10),
            BackgroundTransparency = 1,
            Visible = false,
            ZIndex = 12,
        }, content)
        pages[name] = page
    end

    -- ===== HOME =====
    local home = pages["HOME"]
    new("TextLabel", {
        Size = UDim2.new(1, 0, 0, 30),
        BackgroundTransparency = 1,
        Text = "NIGHTFALL PANEL v" .. VERSION,
        TextColor3 = THEME.purple,
        TextSize = 20,
        Font = Enum.Font.GothamBold,
        TextXAlignment = Enum.TextXAlignment.Left,
    }, home)

    local statusLabels = {}
    local function addStatus(parent, label, y)
        local row = new("Frame", {
            Size = UDim2.new(1, 0, 0, 26),
            Position = UDim2.new(0, 0, 0, y),
            BackgroundColor3 = THEME.panel2,
            BorderSizePixel = 0,
        }, parent)
        corner(row, 6)
        new("TextLabel", {
            Size = UDim2.new(0, 160, 1, 0),
            Position = UDim2.new(0, 12, 0, 0),
            BackgroundTransparency = 1,
            Text = label,
            TextColor3 = THEME.text,
            TextSize = 13,
            Font = Enum.Font.Gotham,
            TextXAlignment = Enum.TextXAlignment.Left,
        }, row)
        local val = new("TextLabel", {
            Size = UDim2.new(0, 120, 1, 0),
            Position = UDim2.new(1, -132, 0, 0),
            BackgroundTransparency = 1,
            Text = "OFF",
            TextColor3 = THEME.textDim,
            TextSize = 13,
            Font = Enum.Font.GothamBold,
            TextXAlignment = Enum.TextXAlignment.Right,
        }, row)
        statusLabels[label] = val
    end
    addStatus(home, "ESP Player", 40)
    addStatus(home, "ESP Twisted", 72)
    addStatus(home, "ESP Item", 104)
    addStatus(home, "ESP Machine", 136)
    addStatus(home, "Auto Farm", 168)
    addStatus(home, "Noclip", 200)
    addStatus(home, "Speed", 232)

    task.spawn(function()
        while gui.Parent do
            local function fmt(on) return on and "ON" or "OFF" end
            statusLabels["ESP Player"].Text  = fmt(State.esp.Player)
            statusLabels["ESP Twisted"].Text = fmt(State.esp.Twisted)
            statusLabels["ESP Item"].Text    = fmt(State.esp.Item)
            statusLabels["ESP Machine"].Text = fmt(State.esp.Machine)
            statusLabels["Auto Farm"].Text   = fmt(Farm.running)
            statusLabels["Noclip"].Text      = fmt(State.noclip)
            local hum = getHumanoid()
            statusLabels["Speed"].Text = tostring(hum and hum.WalkSpeed or State.speed)
            task.wait(0.25)
        end
    end)

    -- ===== ESP =====
    local esp = pages["ESP"]
    local function addToggle(parent, label, y, getter, setter)
        local btn = new("TextButton", {
            Size = UDim2.new(1, 0, 0, 34),
            Position = UDim2.new(0, 0, 0, y),
            BackgroundColor3 = THEME.panel2,
            Text = "",
            BorderSizePixel = 0,
            ZIndex = 13,
        }, parent)
        corner(btn, 8)
        new("TextLabel", {
            Size = UDim2.new(0, 200, 1, 0),
            Position = UDim2.new(0, 12, 0, 0),
            BackgroundTransparency = 1,
            Text = label,
            TextColor3 = THEME.text,
            TextSize = 14,
            Font = Enum.Font.Gotham,
            TextXAlignment = Enum.TextXAlignment.Left,
            ZIndex = 14,
        }, btn)
        local ind = new("Frame", {
            Size = UDim2.new(0, 44, 0, 22),
            Position = UDim2.new(1, -56, 0.5, -11),
            BackgroundColor3 = THEME.bg,
            BorderSizePixel = 0,
            ZIndex = 14,
        }, btn)
        corner(ind, 999)
        local knob = new("Frame", {
            Size = UDim2.new(0, 18, 0, 18),
            Position = UDim2.new(0, 2, 0.5, -9),
            BackgroundColor3 = THEME.textDim,
            BorderSizePixel = 0,
            ZIndex = 15,
        }, ind)
        corner(knob, 999)

        local function refresh()
            local on = getter()
            TweenService:Create(knob, TweenInfo.new(0.15), {
                Position = on and UDim2.new(1, -20, 0.5, -9) or UDim2.new(0, 2, 0.5, -9),
                BackgroundColor3 = on and THEME.purple or THEME.textDim,
            }):Play()
            ind.BackgroundColor3 = on and THEME.purple or THEME.bg
        end
        btn.MouseButton1Click:Connect(function()
            setter(not getter())
            refresh()
        end)
        refresh()
    end

    addToggle(esp, "Player ESP",  0,   function() return State.esp.Player end,  function(v)
        State.esp.Player = v
        if v then scanFor("Player", isOtherPlayer) else ESP.clearKind("Player") end
    end)
    addToggle(esp, "Twisted ESP", 40,  function() return State.esp.Twisted end, function(v)
        State.esp.Twisted = v
        if v then scanFor("Twisted", isTwisted) else ESP.clearKind("Twisted") end
    end)
    addToggle(esp, "Item ESP",    80,  function() return State.esp.Item end,    function(v)
        State.esp.Item = v
        if v then scanFor("Item", isItem) else ESP.clearKind("Item") end
    end)
    addToggle(esp, "Machine ESP", 120, function() return State.esp.Machine end, function(v)
        State.esp.Machine = v
        if v then scanFor("Machine", isMachine) else ESP.clearKind("Machine") end
    end)

    -- ===== AUTO FARM =====
    local farm = pages["AUTO FARM"]
    local farmBtn = new("TextButton", {
        Size = UDim2.new(0, 180, 0, 44),
        Position = UDim2.new(0.5, -90, 0, 20),
        BackgroundColor3 = THEME.purple,
        Text = "START",
        TextColor3 = Color3.new(1,1,1),
        TextSize = 16,
        Font = Enum.Font.GothamBold,
        ZIndex = 13,
    }, farm)
    corner(farmBtn, 10)

    local farmInd = new("TextLabel", {
        Size = UDim2.new(1, 0, 0, 24),
        Position = UDim2.new(0, 0, 0, 80),
        BackgroundTransparency = 1,
        Text = "Status: IDLE",
        TextColor3 = THEME.textDim,
        TextSize = 14,
        Font = Enum.Font.Gotham,
        ZIndex = 13,
    }, farm)

    farmBtn.MouseButton1Click:Connect(function()
        if Farm.running then
            Farm.stop()
            farmBtn.Text = "START"
            farmBtn.BackgroundColor3 = THEME.purple
            farmInd.Text = "Status: IDLE"
        else
            Farm.start()
            farmBtn.Text = "STOP"
            farmBtn.BackgroundColor3 = THEME.red
            farmInd.Text = "Status: RUNNING"
        end
    end)

    new("TextButton", {
        Size = UDim2.new(0, 180, 0, 36),
        Position = UDim2.new(0.5, -90, 0, 120),
        BackgroundColor3 = THEME.panel2,
        Text = "Reset Completed",
        TextColor3 = THEME.text,
        TextSize = 13,
        Font = Enum.Font.Gotham,
        ZIndex = 13,
        MouseButton1Click = function()
            Farm.done = {}
            farmInd.Text = "Status: RESET"
        end,
    }, farm):AddChild(corner(Instance.new("TextButton"), 8)) -- placeholder

    -- ===== MOVEMENT =====
    local mov = pages["MOVEMENT"]

    addToggle(mov, "Noclip", 0, function() return State.noclip end, function(v)
        Movement.setNoclip(v)
    end)

    local speedLabel = new("TextLabel", {
        Size = UDim2.new(1, 0, 0, 22),
        Position = UDim2.new(0, 0, 0, 50),
        BackgroundTransparency = 1,
        Text = "Speed: 16",
        TextColor3 = THEME.text,
        TextSize = 14,
        Font = Enum.Font.GothamBold,
        TextXAlignment = Enum.TextXAlignment.Left,
        ZIndex = 13,
    }, mov)

    -- Slider
    local sliderBg = new("Frame", {
        Size = UDim2.new(1, -20, 0, 8),
        Position = UDim2.new(0, 0, 0, 82),
        BackgroundColor3 = THEME.bg,
        BorderSizePixel = 0,
        ZIndex = 13,
    }, mov)
    corner(sliderBg, 999)
    local sliderFill = new("Frame", {
        Size = UDim2.new((16 - 8) / (200 - 8), 0, 1, 0),
        BackgroundColor3 = THEME.cyan,
        BorderSizePixel = 0,
        ZIndex = 14,
    }, sliderBg)
    corner(sliderFill, 999)
    local sliderKnob = new("Frame", {
        Size = UDim2.new(0, 16, 0, 16),
        Position = UDim2.new((16 - 8) / (200 - 8), -8, 0.5, -8),
        BackgroundColor3 = THEME.cyan,
        BorderSizePixel = 0,
        ZIndex = 15,
    }, sliderBg)
    corner(sliderKnob, 999)

    local MIN_SPD, MAX_SPD = 8, 200
    local function setSlider(val)
        val = math.clamp(val, MIN_SPD, MAX_SPD)
        local frac = (val - MIN_SPD) / (MAX_SPD - MIN_SPD)
        sliderFill.Size = UDim2.new(frac, 0, 1, 0)
        sliderKnob.Position = UDim2.new(frac, -8, 0.5, -8)
        speedLabel.Text = "Speed: " .. math.floor(val)
        Movement.setSpeed(val)
    end

    local draggingSlider = false
    sliderBg.InputBegan:Connect(function(inp)
        if inp.UserInputType == Enum.UserInputType.MouseButton1 or inp.UserInputType == Enum.UserInputType.Touch then
            draggingSlider = true
            local x = (inp.Position.X - sliderBg.AbsolutePosition.X) / sliderBg.AbsoluteSize.X
            setSlider(MIN_SPD + x * (MAX_SPD - MIN_SPD))
        end
    end)
    sliderBg.InputEnded:Connect(function(inp)
        if inp.UserInputType == Enum.UserInputType.MouseButton1 or inp.UserInputType == Enum.UserInputType.Touch then
            draggingSlider = false
        end
    end)
    UserInputService.InputChanged:Connect(function(inp)
        if draggingSlider and (inp.UserInputType == Enum.UserInputType.MouseMovement or inp.UserInputType == Enum.UserInputType.Touch) then
            local x = (inp.Position.X - sliderBg.AbsolutePosition.X) / sliderBg.AbsoluteSize.X
            setSlider(MIN_SPD + x * (MAX_SPD - MIN_SPD))
        end
    end)

    -- Campo numérico
    local numBox = new("TextBox", {
        Size = UDim2.new(0, 100, 0, 34),
        Position = UDim2.new(0, 0, 0, 108),
        BackgroundColor3 = THEME.panel2,
        Text = "16",
        TextColor3 = THEME.text,
        TextSize = 14,
        Font = Enum.Font.Gotham,
        ClearTextOnFocus = false,
        ZIndex = 13,
    }, mov)
    corner(numBox, 8)
    numBox.FocusLost:Connect(function()
        local n = tonumber(numBox.Text)
        if n then setSlider(n) end
    end)

    local function mkBtn(text, x, cb)
        local b = new("TextButton", {
            Size = UDim2.new(0, 40, 0, 34),
            Position = UDim2.new(0, x, 0, 108),
            BackgroundColor3 = THEME.panel2,
            Text = text,
            TextColor3 = THEME.text,
            TextSize = 16,
            Font = Enum.Font.GothamBold,
            ZIndex = 13,
        }, mov)
        corner(b, 8)
        b.MouseButton1Click
