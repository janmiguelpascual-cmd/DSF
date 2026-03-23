-- Miggy Mods: True Dead Server Finder v3
-- Scans the lowest populated servers and picks a random ghost town.

local HttpService = game:GetService("HttpService")
local TeleportService = game:GetService("TeleportService")
local Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer

local PlaceId = game.PlaceId
local CurrentJobId = game.JobId

local function notify(message)
    pcall(function()
        game.StarterGui:SetCore("SendNotification", {
            Title = "Miggy Mods: Server Hopper",
            Text = message,
            Icon = "rbxassetid://4483362458",
            Duration = 5
        })
    end)
    print("[Server Hopper]: " .. message)
end

notify("Scanning Roblox API for dead servers...")

-- Executor HTTP Request Handling
local Request = (syn and syn.request) or (http and http.request) or http_request or (fluxus and fluxus.request) or request
if not Request then
    notify("Error: Your executor does not support HTTP requests.")
    return
end

local validServers = {}
local cursor = ""
local pagesToScan = 2 -- We only need the first 2 pages for Ascending order

for i = 1, pagesToScan do
    local url = "https://games.roblox.com/v1/games/" .. tostring(PlaceId) .. "/servers/Public?sortOrder=Asc&limit=100"
    if cursor ~= "" then
        url = url .. "&cursor=" .. cursor
    end
    
    local success, result = pcall(function()
        return Request({
            Url = url,
            Method = "GET"
        })
    end)
    
    if success and result and result.StatusCode == 200 then
        local decoded = HttpService:JSONDecode(result.Body)
        
        -- Filter the servers immediately
        for _, server in ipairs(decoded.data) do
            if server.id ~= CurrentJobId and type(server.playing) == "number" then
                -- Target servers with 1, 2, or 3 players maximum
                if server.playing >= 1 and server.playing <= 3 then
                    table.insert(validServers, server.id)
                end
            end
        end
        
        cursor = decoded.nextPageCursor
        if not cursor then
            break -- No more pages available
        end
    else
        notify("Roblox API rate limit hit! Processing found servers...")
        break
    end
    
    task.wait(0.2) -- Prevent HTTP 429 Rate Limit
end

if #validServers > 0 then
    -- Pick a completely random server from our filtered pool
    local randomTarget = validServers[math.random(1, #validServers)]
    
    notify("Found " .. #validServers .. " dead servers! Teleporting to one now...")
    task.wait(1.5)
    TeleportService:TeleportToPlaceInstance(PlaceId, randomTarget, LocalPlayer)
else
    notify("No servers with 1-3 players found right now. Try again later!")
end
