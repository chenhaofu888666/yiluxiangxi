-- === KILL AURA by kisamm (с настройкой биндов) ===
-- Запускается через 5 секунд
-- Работает в Westbound

spawn(function()
    wait(5) -- Задержка для полной загрузки

    local Players = game:GetService("Players")
    local ReplicatedStorage = game:GetService("ReplicatedStorage")
    local RunService = game:GetService("RunService")
    local UserInputService = game:GetService("UserInputService")
    local TweenService = game:GetService("TweenService")

    local LocalPlayer = Players.LocalPlayer
    local PlayerGui = LocalPlayer:WaitForChild("PlayerGui", 10)
    if not PlayerGui then return end

    -- Подключение к системе атаки
    local HitRemote = nil
    pcall(function()
        HitRemote = ReplicatedStorage:WaitForChild("GunScripts", 5):WaitForChild("Events", 5):WaitForChild("Hit", 5)
    end)
    if not HitRemote then
        warn("Не удалось подключиться к HitRemote")
        return
    end

    -- Переменные
    local killAuraEnabled = true
    local distance = 180
    local neonColor = Color3.fromRGB(0, 255, 255) -- Неоновый циан

    -- === Функция: Получить ближайшего врага ===
    local function getNearestEnemy(radius)
        local closestEnemy = nil
        local shortestDistance = radius

        for _, player in pairs(Players:GetPlayers()) do
            if player ~= LocalPlayer and player.Character and player.Character:FindFirstChild("HumanoidRootPart") then
                local localTeam = LocalPlayer.Team and tostring(LocalPlayer.Team.Name) or "None"
                local otherTeam = player.Team and tostring(player.Team.Name) or "None"

                local isEnemy = false
                if localTeam == "Cowboys" then
                    isEnemy = otherTeam ~= "Cowboys"
                elseif localTeam == "Outlaws" then
                    isEnemy = true
                else
                    isEnemy = true
                end

                if isEnemy then
                    local dist = (player.Character.HumanoidRootPart.Position - LocalPlayer.Character.HumanoidRootPart.Position).Magnitude
                    if dist <= shortestDistance then
                        shortestDistance = dist
                        closestEnemy = player
                    end
                end
            end
        end

        return closestEnemy
    end

    -- === ОСНОВНОЙ KILL AURA ЦИКЛ ===
    task.spawn(function()
        while task.wait(0.2) do
            if not killAuraEnabled then continue end
            if not LocalPlayer.Character then continue end

            local rootPart = LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
            if not rootPart then continue end

            local tool = LocalPlayer.Character:FindFirstChildOfClass("Tool")
            if not tool then continue end

            local target = getNearestEnemy(distance)
            if target and target.Character then
                local head = target.Character:FindFirstChild("Head")
                local humanoid = target.Character:FindFirstChild("Humanoid")
                if head and humanoid then
                    local args = {
                        {
                            HitPart = head,
                            HitCallback = "Bullet",
                            BulletOwner = LocalPlayer,
                            Lifetime = 1,
                            Speed = 80,
                            Material = Enum.Material.SmoothPlastic,
                            Tool = tool,
                            Normal = Vector3.new(0, 1, 0),
                            AmmoType = "PistolAmmo",
                            cframe = rootPart.CFrame,
                            PlayerRootPos = rootPart.Position,
                            ToolName = tool.Name,
                            StartTime = tick(),
                            MaxDistance = 1000,
                            Shot = nil,
                            GunType = "Pistol",
                            HitPosition = head.Position,
                            HitHum = humanoid,
                            Delay = 0.1,
                            RootPosition = head.Position
                        }
                    }
                    pcall(function()
                        HitRemote:FireServer(unpack(args))
                    end)
                end
            end
        end
    end)

    -- === GUI: KILL AURA by kisamm (с настройкой биндов) ===
    local ScreenGui = Instance.new("ScreenGui")
    ScreenGui.Name = "KisammKillAura"
    ScreenGui.ResetOnSpawn = false
    ScreenGui.Parent = PlayerGui

    local Frame = Instance.new("Frame", ScreenGui)
    Frame.Size = UDim2.new(0, 400, 0, 300) -- Увеличено для биндов
    Frame.Position = UDim2.new(1, -420, 0.3, 0)
    Frame.BackgroundColor3 = Color3.fromRGB(15, 15, 15)
    Frame.BorderSizePixel = 0
    Frame.Visible = true

    -- Неоновая обводка
    local UIStroke = Instance.new("UIStroke", Frame)
    UIStroke.Color = neonColor
    UIStroke.Thickness = 2
    UIStroke.Transparency = 0.5
    UIStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border

    -- Заголовок
    local Title = Instance.new("TextLabel", Frame)
    Title.Size = UDim2.new(1, -20, 0.15, 0)
    Title.Position = UDim2.new(0, 10, 0, 10)
    Title.Text = "KILL AURA by kisamm"
    Title.TextColor3 = neonColor
    Title.Font = Enum.Font.Arcade
    Title.TextSize = 24
    Title.BackgroundTransparency = 1

    local TitleStroke = Instance.new("UIStroke", Title)
    TitleStroke.Color = neonColor
    TitleStroke.Thickness = 2
    TitleStroke.Transparency = 0.3

    -- Кнопка Kill Aura
    local ToggleButton = Instance.new("TextButton", Frame)
    ToggleButton.Size = UDim2.new(0.9, 0, 0.15, 0)
    ToggleButton.Position = UDim2.new(0.05, 0, 0.2, 0)
    ToggleButton.Text = "Desactivar Kill Aura"
    ToggleButton.Font = Enum.Font.GothamBold
    ToggleButton.TextSize = 16
    ToggleButton.BackgroundColor3 = Color3.fromRGB(100, 0, 0)
    ToggleButton.TextColor3 = Color3.fromRGB(255, 255, 255)
    ToggleButton.AutoButtonColor = true

    ToggleButton.MouseEnter:Connect(function()
        TweenService:Create(ToggleButton, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(130, 0, 0)}):Play()
    end)
    ToggleButton.MouseLeave:Connect(function()
        TweenService:Create(ToggleButton, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(100, 0, 0)}):Play()
    end)

    ToggleButton.MouseButton1Click:Connect(function()
        killAuraEnabled = not killAuraEnabled
        ToggleButton.Text = killAuraEnabled and "Desactivar Kill Aura" or "Activar Kill Aura"
        ToggleButton.BackgroundColor3 = killAuraEnabled and Color3.fromRGB(100, 0, 0) or Color3.fromRGB(30, 30, 30)
    end)

    -- Поле ввода дистанции
    local DistanceContainer = Instance.new("Frame", Frame)
    DistanceContainer.Size = UDim2.new(0.9, 0, 0.15, 0)
    DistanceContainer.Position = UDim2.new(0.05, 0, 0.4, 0)
    DistanceContainer.BackgroundTransparency = 1

    local DistanceLabel = Instance.new("TextLabel", DistanceContainer)
    DistanceLabel.Size = UDim2.new(0.4, 0, 1, 0)
    DistanceLabel.Text = "Distancia:"
    DistanceLabel.TextColor3 = Color3.fromRGB(200, 200, 200)
    DistanceLabel.Font = Enum.Font.Gotham
    DistanceLabel.TextSize = 14
    DistanceLabel.TextXAlignment = Enum.TextXAlignment.Left
    DistanceLabel.BackgroundTransparency = 1

    local DistanceBox = Instance.new("TextBox", DistanceContainer)
    DistanceBox.Size = UDim2.new(0.5, 0, 0.8, 0)
    DistanceBox.Position = UDim2.new(0.5, 0, 0.1, 0)
    DistanceBox.PlaceholderText = "Ej: 140"
    DistanceBox.Text = tostring(distance)
    DistanceBox.TextColor3 = Color3.new(1, 1, 1)
    DistanceBox.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
    DistanceBox.Font = Enum.Font.Gotham
    DistanceBox.TextSize = 14
    DistanceBox.ClearTextOnFocus = false

    DistanceBox.FocusLost:Connect(function()
        local newVal = tonumber(DistanceBox.Text)
        if newVal and newVal > 0 then
            distance = newVal
            DistanceBox.Text = tostring(distance)
        else
            DistanceBox.Text = tostring(distance)
        end
    end)

    -- Статус
    local StatusLabel = Instance.new("TextLabel", Frame)
    StatusLabel.Size = UDim2.new(0.9, 0, 0.1, 0)
    StatusLabel.Position = UDim2.new(0.05, 0, 0.6, 0)
    StatusLabel.Text = "Estado: ACTIVO ("..distance.." studs)"
    StatusLabel.TextColor3 = Color3.fromRGB(0, 255, 0)
    StatusLabel.Font = Enum.Font.Gotham
    StatusLabel.TextSize = 14
    StatusLabel.BackgroundTransparency = 1

    spawn(function()
        while wait(0.5) do
            if killAuraEnabled then
                StatusLabel.Text = "Estado: ACTIVO ("..distance.." studs)"
                StatusLabel.TextColor3 = Color3.fromRGB(0, 255, 0)
            else
                StatusLabel.Text = "Estado: Inactivo"
                StatusLabel.TextColor3 = Color3.fromRGB(255, 50, 50)
            end
        end
    end)

    -- === РАЗДЕЛ БИНДОВ ===
    local BindContainer = Instance.new("Frame", Frame)
    BindContainer.Size = UDim2.new(0.9, 0, 0.2, 0)
    BindContainer.Position = UDim2.new(0.05, 0, 0.72, 0)
    BindContainer.BackgroundTransparency = 1

    local BindTitle = Instance.new("TextLabel", BindContainer)
    BindTitle.Size = UDim2.new(1, 0, 0.2, 0)
    BindTitle.Text = "B I N D S"
    BindTitle.TextColor3 = neonColor
    BindTitle.Font = Enum.Font.Arcade
    BindTitle.TextSize = 16
    BindTitle.BackgroundTransparency = 1

    -- Бинд: Открытие GUI
    local OpenBindLabel = Instance.new("TextLabel", BindContainer)
    OpenBindLabel.Size = UDim2.new(0.4, 0, 0.3, 0)
    OpenBindLabel.Position = UDim2.new(0, 0, 0.3, 0)
    OpenBindLabel.Text = "Abrir GUI:"
    OpenBindLabel.TextColor3 = Color3.fromRGB(200, 200, 200)
    OpenBindLabel.Font = Enum.Font.Gotham
    OpenBindLabel.TextSize = 14
    OpenBindLabel.BackgroundTransparency = 1

    local OpenBi
