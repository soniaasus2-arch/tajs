
local room = workspace.CurrentRooms["50"]
local assets = room.Assets
local character = game.Players.LocalPlayer.Character
local humanoid = character:FindFirstChildOfClass("Humanoid")
local hrp = character:WaitForChild("HumanoidRootPart")

local FIGURE_RADIUS = 15

local function getBookPositions()
    local books = {}
    for _, shelf in ipairs(assets:GetDescendants()) do
        if shelf.Name == "Shelf" then
            local book = shelf:FindFirstChild("Book", true)
            if book then
                local pos = (book:IsA("BasePart") and book.Position)
                            or book:GetPivot().Position
                table.insert(books, {Obj = book, Pos = pos})
            end
        end
    end
    return books
end


local function getFigure()
    return workspace.CurrentRooms["50"].FigureSetup:FindFirstChild("Figure", true)
end


local function figureDistance()
    local figure = getFigure()
    if figure then
        local part = figure.PrimaryPart
                     or figure:FindFirstChildWhichIsA("BasePart", true)
        if part then
            return (hrp.Position - part.Position).Magnitude
        end
    end
    return math.huge
end


local function walkToBooks()
    local books = getBookPositions()

    for _, entry in ipairs(books) do
        local finished = false
        humanoid:MoveTo(entry.Pos)

        humanoid.MoveToFinished:Once(function()
            finished = true
        end)

        while not finished do
            -- Se o Figure estiver perto,pare
            if figureDistance() <= FIGURE_RADIUS then
                humanoid:MoveTo(hrp.Position)  -- para no lugar
                repeat
                    task.wait(0.2)
                until figureDistance() > FIGURE_RADIUS

                humanoid:MoveTo(entry.Pos)     -- volta a ir pro livro
            end
            task.wait(0.1)
        end

        task.wait(0.5)
    end
end

walkToBooks()
