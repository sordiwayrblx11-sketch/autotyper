-- TYPEFLO AUTO TYPER V23
-- V17.1 working systems preserved
-- 500 WPM maximum with piecewise calibration from three in-game tests
--============================================================

local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local PlayerGui = Players.LocalPlayer:WaitForChild("PlayerGui")

--============================================================
-- RAYFIELD
--============================================================

local Rayfield = loadstring(
    game:HttpGet("https://sirius.menu/rayfield")
)()

if not Rayfield then
    warn("Typeflo: Rayfield failed.")
    return
end

local Window = Rayfield:CreateWindow({
    Name = "Typeflo Auto Typer",
    LoadingTitle = "Typeflo",
    LoadingSubtitle = "Automatic Typing System",
    Theme = "Default",
    ToggleUIKeybind = Enum.KeyCode.F8,

    ConfigurationSaving = {
        Enabled = false
    },

    Discord = {
        Enabled = false
    },

    KeySystem = false
})

local Tab = Window:CreateTab("Auto Typer", 4483362458)

local function notify(title, content)
    Rayfield:Notify({
        Title = title,
        Content = content,
        Duration = 4
    })
end

--============================================================
-- SETTINGS
--============================================================

local WPM = 80
local SCAN_INTERVAL = 1

local Enabled = false
local RunId = 0

local Sequence = nil
local PendingSnapshot = nil

local PauseUntil = 0
local toggleBusy = false

-- Piecewise calibration from the user's three V22 in-game tests:
-- Slider 138 -> game 203 WPM
-- Slider 237 -> game 307 WPM
-- Slider 500 -> game 499 WPM
-- Scale the delay by the measured overshoot at the selected slider value.
-- This is a measured approximation, not a guarantee against game/scheduler variation.
local function getCalibrationFactor()
    local lowWPM, lowFactor = 138, (203 / 138)
    local midWPM, midFactor = 237, (307 / 237)
    local highWPM, highFactor = 500, (499 / 500)

    if WPM <= midWPM then
        local t = (WPM - lowWPM) / (midWPM - lowWPM)
        return lowFactor + (midFactor - lowFactor) * t
    else
        local t = (WPM - midWPM) / (highWPM - midWPM)
        return midFactor + (highFactor - midFactor) * t
    end
end

-- Keep the same non-blocking per-character pacing as V19/V22.
local function getDelay()
    local calibratedRate = (WPM + 25) / 0.65
    local originalDelay = (12 / calibratedRate) * (553 / 500)
    return originalDelay * getCalibrationFactor()
end

--============================================================
-- RIGHT SHIFT
-- V17 WORKING HANDLER PRESERVED
--============================================================

UIS.InputBegan:Connect(function(input, gameProcessed)

    if input.KeyCode ~= Enum.KeyCode.RightShift then
        return
    end

    if toggleBusy then
        return
    end

    toggleBusy = true
    PauseUntil = os.clock() + 0.7

    task.spawn(function()

        local ok, currentlyVisible = pcall(function()
            return Rayfield:IsVisible()
        end)

        if not ok then
            warn("Typeflo: Could not check menu visibility.")
            toggleBusy = false
            return
        end

        local desiredVisibility = not currentlyVisible

        for attempt = 1, 12 do

            pcall(function()
                Rayfield:SetVisibility(desiredVisibility)
            end)

            task.wait(0.12)

            local checkOK, actualVisibility = pcall(function()
                return Rayfield:IsVisible()
            end)

            if checkOK and actualVisibility == desiredVisibility then
                break
            end
        end

        task.wait(0.25)
        toggleBusy = false
    end)
end)

local function waitForPause(myRun)

    while Enabled and RunId == myRun do

        if os.clock() >= PauseUntil then
            return true
        end

        task.wait(0.01)
    end

    return false
end

--============================================================
-- INPUT BACKEND
-- V17 INPUT METHODS PRESERVED
--============================================================

local Env = _G

pcall(function()
    if type(getgenv) == "function" then
        Env = getgenv()
    end
end)

local function getFunction(...)

    for _, name in ipairs({...}) do

        local fn

        pcall(function()
            fn = Env[name]
        end)

        if type(fn) == "function" then
            return fn
        end

        pcall(function()
            fn = _G[name]
        end)

        if type(fn) == "function" then
            return fn
        end
    end

    return nil
end

local KeyPress = getFunction("keypress", "_keypress")
local KeyRelease = getFunction("keyrelease", "_keyrelease")
local KeyTap = getFunction("keytap", "_keytap")

local VirtualInput

pcall(function()
    VirtualInput = UIS:CreateVirtualInput()
end)

local LegacyInput

pcall(function()
    LegacyInput = game:GetService("VirtualInputManager")
end)

--============================================================
-- KEY MAPPING
--============================================================

local VK = {}

for i = 0, 9 do
    VK[tostring(i)] = 0x30 + i
end

for i = 0, 25 do
    local letter = string.char(65 + i)

    VK[letter] = 0x41 + i
    VK[string.lower(letter)] = 0x41 + i
end

local punctuation = {
    [" "] = {0x20, false},
    ["."] = {0xBE, false},
    [","] = {0xBC, false},
    ["-"] = {0xBD, false},
    ["_"] = {0xBD, true},
    ["/"] = {0xBF, false},
    ["?"] = {0xBF, true},
    [";"] = {0xBA, false},
    [":"] = {0xBA, true},
    ["'"] = {0xDE, false},
    ['"'] = {0xDE, true},
    ["!"] = {0x31, true},
    ["@"] = {0x32, true},
    ["#"] = {0x33, true},
    ["$"] = {0x34, true},
    ["%"] = {0x35, true},
    ["^"] = {0x36, true},
    ["&"] = {0x37, true},
    ["*"] = {0x38, true},
    ["("] = {0x39, true},
    [")"] = {0x30, true},
    ["="] = {0xBB, false},
    ["+"] = {0xBB, true}
}

local function getVK(c)

    if VK[c] then
        local shift =
            c:match("%u") ~= nil
            and c:match("%l") == nil

        return VK[c], shift
    end

    local entry = punctuation[c]

    if entry then
        return entry[1], entry[2]
    end

    return nil, false
end

local function getEnumKey(c)

    local upper = string.upper(c)

    if upper:match("%a") then
        return Enum.KeyCode[upper],
            c ~= string.lower(c)
    end

    local numbers = {
        ["0"] = Enum.KeyCode.Zero,
        ["1"] = Enum.KeyCode.One,
        ["2"] = Enum.KeyCode.Two,
        ["3"] = Enum.KeyCode.Three,
        ["4"] = Enum.KeyCode.Four,
        ["5"] = Enum.KeyCode.Five,
        ["6"] = Enum.KeyCode.Six,
        ["7"] = Enum.KeyCode.Seven,
        ["8"] = Enum.KeyCode.Eight,
        ["9"] = Enum.KeyCode.Nine
    }

    if numbers[c] then
        return numbers[c], false
    end

    local keys = {
        [" "] = Enum.KeyCode.Space,
        ["."] = Enum.KeyCode.Period,
        [","] = Enum.KeyCode.Comma,
        ["-"] = Enum.KeyCode.Minus,
        ["/"] = Enum.KeyCode.Slash,
        [";"] = Enum.KeyCode.Semicolon,
        ["'"] = Enum.KeyCode.Quote
    }

    return keys[c], false
end

--============================================================
-- CHARACTER INPUT
--============================================================

local function sendCharacter(c)

    if VirtualInput then

        local success = pcall(function()
            VirtualInput:SendTextInput(c)
        end)

        if success then
            return true
        end
    end

    local code, shift = getVK(c)

    if code and KeyPress and KeyRelease then

        local success = pcall(function()

            if shift then
                KeyPress(0x10)
                task.wait(0.005)
            end

            KeyPress(code)
            KeyRelease(code)

            if shift then
                KeyRelease(0x10)
            end
        end)

        if success then
            return true
        end
    end

    if code and KeyTap and not shift then
        if pcall(KeyTap, code) then
            return true
        end
    end

    if LegacyInput then

        local key, needsShift = getEnumKey(c)

        if key then

            return pcall(function()

                if needsShift then
                    LegacyInput:SendKeyEvent(
                        true,
                        Enum.KeyCode.LeftShift,
                        false
                    )
                end

                LegacyInput:SendKeyEvent(true, key, false)
                LegacyInput:SendKeyEvent(false, key, false)

                if needsShift then
                    LegacyInput:SendKeyEvent(
                        false,
                        Enum.KeyCode.LeftShift,
                        false
                    )
                end
            end)
        end
    end

    return false
end

--============================================================
-- TEXT PROCESSING
--============================================================

local function cleanText(raw)

    local text = tostring(raw or "")

    text = text:gsub("<[^>]*>", "")
    text = text:gsub("&nbsp;", " ")
    text = text:gsub("&amp;", "&")
    text = text:gsub("&lt;", "<")
    text = text:gsub("&gt;", ">")
    text = text:gsub("&quot;", '"')
    text = text:gsub("&#39;", "'")
    text = text:gsub("%s+", " ")

    return text:match("^%s*(.-)%s*$") or ""
end

local function readLabel(label)

    local success, content = pcall(function()
        return label.ContentText
    end)

    if success and type(content) == "string"
        and content ~= "" then

        return cleanText(content)
    end

    return cleanText(label.Text)
end

local function splitWords(raw)

    local words = {}

    for word in cleanText(raw):gmatch("%S+") do

        if word:find("[%w]") then
            table.insert(words, word)
        end
    end

    return words
end

local function makeKey(words)
    return table.concat(words, "\31")
end

local function sameWord(a, b)
    return string.lower(a or "") == string.lower(b or "")
end

--============================================================
-- DYNAMIC SCROLLER DETECTION
--============================================================

local function countWordLabels(scroller)

    local count = 0

    for _, obj in ipairs(scroller:GetDescendants()) do

        if obj:IsA("TextLabel")
            and tonumber(obj.Name:match("^W(%d+)$")) then

            count = count + 1
        end
    end

    return count
end

local function findCurrentScroller()

    local typeLab = PlayerGui:FindFirstChild("TypeLab")

    if not typeLab then
        return nil
    end

    local root = typeLab:FindFirstChild("Root")
    local page = root and root:FindFirstChild("Page")
    local area = page and page:FindFirstChild("TestArea")
    local words = area and area:FindFirstChild("Words")
    local preferred = words and words:FindFirstChild("Scroller")

    if preferred and countWordLabels(preferred) > 0 then
        return preferred
    end

    local best = nil
    local bestCount = 0

    for _, obj in ipairs(typeLab:GetDescendants()) do

        if obj.Name == "Scroller" then

            local count = countWordLabels(obj)

            if count > bestCount then
                best = obj
                bestCount = count
            end
        end
    end

    return best
end

--============================================================
-- READ EXACT W1, W2, W3...
--============================================================

local function readSnapshot()

    local scroller = findCurrentScroller()

    if not scroller then
        return nil
    end

    local entries = {}

    for _, obj in ipairs(scroller:GetDescendants()) do

        if obj:IsA("TextLabel") then

            local number = tonumber(
                obj.Name:match("^W(%d+)$")
            )

            if number then

                local text = readLabel(obj)

                if text ~= "" then

                    table.insert(entries, {
                        number = number,
                        word = text,
                        label = obj
                    })
                end
            end
        end
    end

    table.sort(entries, function(a, b)
        return a.number < b.number
    end)

    local words = {}
    local labels = {}
    local numbers = {}

    for _, entry in ipairs(entries) do

        for word in entry.word:gmatch("%S+") do
            table.insert(words, word)
            table.insert(labels, entry.label)
            table.insert(numbers, entry.number)
        end
    end

    if #words == 0 then
        return nil
    end

    return {
        scroller = scroller,
        words = words,
        labels = labels,
        numbers = numbers,
        key = makeKey(words),
        count = #words
    }
end

--============================================================
-- SEQUENCE MANAGEMENT
--============================================================

local function setSequence(snapshot)

    Sequence = {
        scroller = snapshot.scroller,
        words = snapshot.words,
        labels = snapshot.labels,
        numbers = snapshot.numbers,
        key = snapshot.key,
        nextIndex = 1
    }
end

local function syncSequence(snapshot)

    if not Sequence then
        setSequence(snapshot)
        return true
    end

    if Sequence.scroller ~= snapshot.scroller then
        setSequence(snapshot)
        return true
    end

    if Sequence.key == snapshot.key then

        Sequence.words = snapshot.words
        Sequence.labels = snapshot.labels
        Sequence.numbers = snapshot.numbers

        return true
    end

    local oldWords = Sequence.words
    local oldNext = Sequence.nextIndex
    local newWords = snapshot.words

    if #newWords > #oldWords then

        local matches = true

        for i = 1, #oldWords do
            if not sameWord(oldWords[i], newWords[i]) then
                matches = false
                break
            end
        end

        if matches then

            Sequence.words = snapshot.words
            Sequence.labels = snapshot.labels
            Sequence.numbers = snapshot.numbers
            Sequence.key = snapshot.key

            return true
        end
    end

    if oldNext > #oldWords then
        setSequence(snapshot)
        return true
    end

    local bestStart = nil
    local bestLength = 0

    for start = 1, #newWords do

        local matches = 0

        while oldWords[oldNext + matches]
            and newWords[start + matches]
            and sameWord(
                oldWords[oldNext + matches],
                newWords[start + matches]
            ) do

            matches = matches + 1
        end

        if matches > bestLength then
            bestLength = matches
            bestStart = start
        end
    end

    local remaining = #oldWords - oldNext + 1
    local required = math.min(2, remaining, #newWords)

    if bestStart and required > 0
        and bestLength >= required then

        Sequence = {
            scroller = snapshot.scroller,
            words = snapshot.words,
            labels = snapshot.labels,
            numbers = snapshot.numbers,
            key = snapshot.key,
            nextIndex = bestStart
        }

        return true
    end

    return false
end

--============================================================
-- SCAN WORDS
--============================================================

local function manualScan()

    local snapshot = readSnapshot()

    if not snapshot then

        notify(
            "Scan Failed",
            "No W-numbered words found. Open a typing test first."
        )

        return false
    end

    if Enabled then
        PendingSnapshot = snapshot
    else
        setSequence(snapshot)
    end

    local preview = {}

    for i = 1, math.min(12, snapshot.count) do
        table.insert(preview, snapshot.words[i])
    end

    notify(
        "Words Found",
        snapshot.count .. " words: " .. table.concat(preview, " ")
    )

    return true
end

--============================================================
-- SILENT SCANNER EVERY SECOND
--============================================================

local function scannerLoop(myRun)

    while Enabled and RunId == myRun do

        task.wait(SCAN_INTERVAL)

        if not Enabled or RunId ~= myRun then
            break
        end

        local snapshot = readSnapshot()

        if snapshot then
            PendingSnapshot = snapshot
        end
    end
end

--============================================================
-- TYPE WORD CHARACTER BY CHARACTER
-- THIS IS THE IMPORTANT V19 CHANGE
--============================================================

local function typeWord(word, label, myRun)

    for i = 1, #word do

        if not waitForPause(myRun) then
            return "stopped"
        end

        if not label or not label.Parent then
            return "changed"
        end

        if not sameWord(readLabel(label), word) then
            return "changed"
        end

        -- Send exactly ONE character.

        if not sendCharacter(word:sub(i, i)) then

            Enabled = false
            RunId = RunId + 1

            warn("Typeflo: Keyboard input failed.")

            return "failed"
        end

        -- Wait before sending the NEXT character.
        -- This prevents entire words being sent in one burst.

        task.wait(getDelay())
    end

    if not Enabled or RunId ~= myRun then
        return "stopped"
    end

    -- Space is also paced separately.

    if not sendCharacter(" ") then

        Enabled = false
        RunId = RunId + 1

        warn("Typeflo: Space input failed.")

        return "failed"
    end

    task.wait(getDelay())

    return "complete"
end

--============================================================
-- AUTO TYPER
--============================================================

local function autoLoop(myRun)

    local snapshot = nil

    for attempt = 1, 40 do

        if not Enabled or RunId ~= myRun then
            return
        end

        snapshot = readSnapshot()

        if snapshot then
            break
        end

        task.wait(0.25)
    end

    if not snapshot then

        Enabled = false

        notify(
            "Scan Failed",
            "No Typeflo words found."
        )

        return
    end

    setSequence(snapshot)

    while Enabled and RunId == myRun do

        if not waitForPause(myRun) then
            break
        end

        if PendingSnapshot then

            local pending = PendingSnapshot
            PendingSnapshot = nil

            if not syncSequence(pending) then

                Enabled = false

                warn(
                    "Typeflo: Unable to match updated words. Stopped safely."
                )

                break
            end
        end

        local liveSnapshot = readSnapshot()

        if liveSnapshot then

            if not syncSequence(liveSnapshot) then

                Enabled = false

                warn(
                    "Typeflo: Word sequence changed unexpectedly."
                )

                break
            end

            if Sequence.nextIndex > #Sequence.words then

                task.wait(0.1)

            else

                local index = Sequence.nextIndex
                local word = Sequence.words[index]
                local label = Sequence.labels[index]

                local result = typeWord(word, label, myRun)

                if result == "complete" then

                    Sequence.nextIndex =
                        Sequence.nextIndex + 1

                elseif result == "changed" then

                    local updated = readSnapshot()

                    if updated and not syncSequence(updated) then

                        Enabled = false

                        warn(
                            "Typeflo: Could not synchronize updated words."
                        )

                        break
                    end

                elseif result == "failed"
                    or result == "stopped" then

                    break
                end
            end

        else

            task.wait(0.1)
        end

        task.wait(0.02)
    end
end

--============================================================
-- RAYFIELD CONTROLS
-- ORIGINAL FEATURE NAMES PRESERVED
--============================================================

Tab:CreateSection("Main Controls")

Tab:CreateToggle({
    Name = "Auto Typer",
    CurrentValue = false,
    Flag = "AutoTyper",

    Callback = function(value)

        Enabled = value
        RunId = RunId + 1

        local myRun = RunId

        if value then

            PendingSnapshot = nil

            task.spawn(function()
                scannerLoop(myRun)
            end)

            task.spawn(function()
                autoLoop(myRun)
            end)

        else

            PendingSnapshot = nil
            notify("Auto Typer", "Stopped.")
        end
    end
})

Tab:CreateSlider({
    Name = "Typing Speed",
    Range = {20, 500},
    Increment = 1,
    Suffix = "WPM",
    CurrentValue = 80,
    Flag = "TypingWPM",

    Callback = function(value)
        WPM = value
    end
})

Tab:CreateSection("Word Detection")

Tab:CreateButton({
    Name = "Scan Words",

    Callback = function()
        manualScan()
    end
})

Tab:CreateButton({
    Name = "Reset Typing Progress",

    Callback = function()

        if Enabled then

            notify(
                "Stop First",
                "Turn off Auto Typer before resetting."
            )

            return
        end

        local snapshot = readSnapshot()

        if snapshot then

            setSequence(snapshot)
            PendingSnapshot = nil

            notify(
                "Progress Reset",
                "Ready from W1."
            )

        else

            notify(
                "Reset Failed",
                "No word display found."
            )
        end
    end
})

Tab:CreateParagraph({
    Title = "Controls",

    Content =
        "Right Shift: Open / close menu\n" ..
        "F8: Backup menu toggle\n" ..
        "Auto Typer: Start / stop\n" ..
        "Typing Speed: 20-500 WPM\n" ..
        "Scan Words: Read current words\n" ..
        "Automatic scanning: Every 1 second"
})

print("TYPEFLO V22 READY")
notify("Typeflo V22", "Loaded successfully.")
