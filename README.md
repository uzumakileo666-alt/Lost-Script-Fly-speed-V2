--[[
    SCRIPT: Lost Scripts Universal
    VERSÃO: Fly, Speed, TP & God - OFFICIAL KEY EDITION (FIXED FLY)
    KEY ATUALIZADA: Lost Oficial
    FUNCIONALIDADES: 
    1. KEY: Lost Oficial (Nova).
    2. TP Fix: Sem rubber banding (ir e voltar).
    3. Notificações: Local Setado!! / TP Concluido!!
    4. God Mode: Proteção ao teletransportar.
    5. UI: Sliders abaixo dos botões, abas Fly, Speed, TP, Info.
    6. Fix Visual: HumanoidRootPart 100% invisível.
    7. Multi-Checkpoint: Suporte a múltiplos locais com nomes editáveis.
    8. Matrix Effect: Números verdes caindo no fundo da UI.
    9. Melting Effect: Efeito derretido realista e boleado.
    10. FIX: Voo agora funciona corretamente sem bugs de instância ou reset.
    11. EXPL: Nova aba com Anti Cooldown E (Auto-hold E) - OTIMIZADO.
]]
 
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local StarterGui = game:GetService("StarterGui")
local TweenService = game:GetService("TweenService")
local LocalPlayer = Players.LocalPlayer
local Camera = workspace.CurrentCamera
 
local IsMobile = UserInputService.TouchEnabled
 
-- Configurações Globais
local Settings = {
    FlyEnabled = false,
    FlySpeed = 50,
    FlyNoclip = false,
    SpeedEnabled = false,
    WalkSpeedValue = 16,
    SpeedNoclip = false,
    MenuOpen = true,
    Checkpoints = {}, -- Alterado para tabela para suportar múltiplos
    GodMode = false,
    AntiCooldownE = false
}
 
local DiscordLink = "https://discord.gg/WSc2GqetE"
local RealKey = "Lost Oficial" -- KEY ATUALIZADA
 
-- Cores
local Colors = {
    Black = Color3.fromRGB(10, 10, 10),
    Dark = Color3.fromRGB(18, 18, 18),
    Green = Color3.fromRGB(0, 255, 100),
    White = Color3.fromRGB(255, 255, 255),
    Grey = Color3.fromRGB(50, 50, 50)
}
 
-- ==========================================
-- 1. FUNÇÕES AUXILIARES
-- ==========================================
 
local function Notify(title, text)
    StarterGui:SetCore("SendNotification", {
        Title = title;
        Text = text;
        Duration = 3;
    })
end
 
local function CreateStroke(parent, color, thickness)
    local stroke = Instance.new("UIStroke", parent)
    stroke.Color = color
    stroke.Thickness = thickness
    stroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
    return stroke
end
 
local function CreateCorner(parent, radius)
    local corner = Instance.new("UICorner", parent)
    corner.CornerRadius = UDim.new(0, radius)
    return corner
end

-- Função para o Efeito Matrix (Números caindo)
local function CreateMatrixEffect(parent)
    local Container = Instance.new("Frame", parent)
    Container.Name = "MatrixContainer"
    Container.Size = UDim2.new(1, 0, 1, 0)
    Container.BackgroundTransparency = 1
    Container.ClipsDescendants = true
    Container.ZIndex = 0

    task.spawn(function()
        while task.wait(0.1) do
            if not parent or not parent.Parent then break end
            if parent.Visible then
                local label = Instance.new("TextLabel", Container)
                label.BackgroundTransparency = 1
                label.Size = UDim2.new(0, 20, 0, 20)
                label.Position = UDim2.new(math.random(), 0, -0.1, 0)
                label.Text = tostring(math.random(0, 9))
                label.TextColor3 = Colors.Green
                label.Font = Enum.Font.Code
                label.TextSize = math.random(10, 16)
                label.TextTransparency = 0.3

                local fallTime = math.random(2, 5)
                local t = TweenService:Create(label, TweenInfo.new(fallTime, Enum.EasingStyle.Linear), {
                    Position = UDim2.new(label.Position.X.Scale, 0, 1.1, 0),
                    TextTransparency = 1
                })
                t:Play()
                t.Completed:Connect(function() label:Destroy() end)
            end
        end
    end)
end

-- Função para o Efeito Derretido Realista e Boleado
local function CreateRealisticMelt(parent)
    local MeltContainer = Instance.new("Frame", parent)
    MeltContainer.Name = "MeltContainer"
    MeltContainer.Size = UDim2.new(1, 0, 0, 20)
    MeltContainer.Position = UDim2.new(0, 0, 1, -8)
    MeltContainer.BackgroundTransparency = 1
    MeltContainer.ZIndex = 5

    local count = 30
    for i = 1, count do
        local drip = Instance.new("Frame", MeltContainer)
        drip.BackgroundColor3 = Colors.Black
        drip.BorderSizePixel = 0
        drip.Size = UDim2.new(0, math.random(6, 12), 0, math.random(8, 18))
        drip.Position = UDim2.new((i/count) - (1/count), 0, 0, 0)
        CreateCorner(drip, 10) -- Boleado
        
        task.spawn(function()
            while true do
                local newSize = math.random(8, 22)
                local t = TweenService:Create(drip, TweenInfo.new(math.random(2, 4), Enum.EasingStyle.Sine, Enum.EasingDirection.InOut), {
                    Size = UDim2.new(0, drip.Size.X.Offset, 0, newSize)
                })
                t:Play()
                task.wait(math.random(2, 5))
            end
        end)
    end
end
 
-- ==========================================
-- 2. KEY SYSTEM
-- ==========================================
local KeyGui = Instance.new("ScreenGui")
KeyGui.Name = "LostKeySystem"
KeyGui.Parent = LocalPlayer:WaitForChild("PlayerGui")
KeyGui.ResetOnSpawn = false
KeyGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
 
local function LoadKeySystem()
    local Blur = Instance.new("BlurEffect", Camera); Blur.Size = 20
    local MainBox = Instance.new("Frame", KeyGui)
    MainBox.Size = UDim2.new(0, 320, 0, 220)
    MainBox.Position = UDim2.new(0.5, 0, 0.5, 0)
    MainBox.AnchorPoint = Vector2.new(0.5, 0.5)
    MainBox.BackgroundColor3 = Colors.Black
    CreateCorner(MainBox, 10); CreateStroke(MainBox, Colors.Green, 2)
 
    local TitleContainer = Instance.new("Frame", MainBox)
    TitleContainer.Size = UDim2.new(1, 0, 0.25, 0)
    TitleContainer.BackgroundTransparency = 1
 
    local function CreateMeltText(text, offset, transparency, size, parent)
        local t = Instance.new("TextLabel", parent)
        t.Size = UDim2.new(1, 0, 1, 0)
        t.Position = offset
        t.BackgroundTransparency = 1
        t.Text = text
        t.TextColor3 = Colors.Green
        t.TextTransparency = transparency
        t.Font = Enum.Font.GothamBlack
        t.TextSize = size
        t.TextXAlignment = Enum.TextXAlignment.Center
        return t
    end
 
    CreateMeltText("Lost Scripts | KEY", UDim2.new(0, 0, 0, 2), 0.7, 20, TitleContainer)
    CreateMeltText("Lost Scripts | KEY", UDim2.new(0, 0, 0, 4), 0.8, 20, TitleContainer)
    CreateMeltText("Lost Scripts | KEY", UDim2.new(0, 0, 0, 0), 0, 20, TitleContainer)
 
    local Drip = Instance.new("TextLabel", TitleContainer)
    Drip.Size = UDim2.new(1, 0, 1, 0)
    Drip.Position = UDim2.new(0, 0, 0, 10)
    Drip.BackgroundTransparency = 1
    Drip.Text = "ι  ι  ι  ι  ι  ι  ι  ι  ι  ι  ι"
    Drip.TextColor3 = Colors.Green
    Drip.TextTransparency = 0.5
    Drip.Font = Enum.Font.GothamBlack
    Drip.TextSize = 16
    Drip.TextXAlignment = Enum.TextXAlignment.Center
 
    local KeyInput = Instance.new("TextBox", MainBox)
    KeyInput.Size = UDim2.new(0.8, 0, 0.2, 0)
    KeyInput.Position = UDim2.new(0.1, 0, 0.35, 0)
    KeyInput.BackgroundColor3 = Colors.Dark
    KeyInput.TextColor3 = Colors.Green
    KeyInput.PlaceholderText = "Cole a Key aqui..."
    KeyInput.Text = ""
    CreateCorner(KeyInput, 6)
 
    local function CreateBtnMelt(btn, text)
        local container = Instance.new("Frame", btn)
        container.Size = UDim2.new(1, 0, 1, 0)
        container.BackgroundTransparency = 1
 
        local function CreateLayer(offset, transparency)
            local t = Instance.new("TextLabel", container)
            t.Size = UDim2.new(1, 0, 1, 0)
            t.Position = offset
            t.BackgroundTransparency = 1
            t.Text = text
            t.TextColor3 = Colors.Black
            t.TextTransparency = transparency
            t.Font = Enum.Font.GothamBold
            t.TextSize = 12
            t.TextXAlignment = Enum.TextXAlignment.Center
            return t
        end
 
        CreateLayer(UDim2.new(0, 0, 0, 1), 0.7)
        CreateLayer(UDim2.new(0, 0, 0, 0), 0)
 
        local Drip = Instance.new("TextLabel", container)
        Drip.Size = UDim2.new(1, 0, 1, 0); Drip.Position = UDim2.new(0, 0, 0, 6); Drip.BackgroundTransparency = 1
        Drip.Text = "ι ι ι ι"; Drip.TextColor3 = Colors.Black; Drip.TextTransparency = 0.5
        Drip.Font = Enum.Font.GothamBold; Drip.TextSize = 10; Drip.TextXAlignment = Enum.TextXAlignment.Center
    end
 
    local VerifyBtn = Instance.new("TextButton", MainBox)
    VerifyBtn.Size = UDim2.new(0.35, 0, 0.15, 0)
    VerifyBtn.Position = UDim2.new(0.55, 0, 0.65, 0)
    VerifyBtn.BackgroundColor3 = Colors.Green
    VerifyBtn.Text = ""
    CreateCorner(VerifyBtn, 6)
    CreateBtnMelt(VerifyBtn, "ENTRAR")
 
    local DiscordBtn = Instance.new("TextButton", MainBox)
    DiscordBtn.Size = UDim2.new(0.35, 0, 0.15, 0)
    DiscordBtn.Position = UDim2.new(0.1, 0, 0.65, 0)
    DiscordBtn.BackgroundColor3 = Color3.fromRGB(88, 101, 242)
    DiscordBtn.Text = ""
    CreateCorner(DiscordBtn, 6)
    CreateBtnMelt(DiscordBtn, "Discord")
 
    local Status = Instance.new("TextLabel", MainBox)
    Status.Size = UDim2.new(1, 0, 0.15, 0)
    Status.Position = UDim2.new(0, 0, 0.85, 0)
    Status.BackgroundTransparency = 1
    Status.Text = ""
    Status.Font = Enum.Font.Gotham
    Status.TextColor3 = Colors.Green
    Status.TextSize = 12
 
    DiscordBtn.MouseButton1Click:Connect(function() setclipboard(DiscordLink); Status.Text = "Link copiado!" end)
    VerifyBtn.MouseButton1Click:Connect(function()
        if KeyInput.Text == RealKey then
            Status.TextColor3 = Color3.new(0,1,0); Status.Text = "Sucesso!"; task.wait(1)
            KeyGui:Destroy(); Blur:Destroy(); LoadMainScript()
        else
            Status.TextColor3 = Colors.Green; Status.Text = "Key Incorreta!"
        end
    end)
end
 
-- ==========================================
-- 3. MAIN SCRIPT
-- ==========================================
function LoadMainScript()
    local ScreenGui = Instance.new("ScreenGui")
    ScreenGui.Name = "LostMenu"
    ScreenGui.Parent = LocalPlayer:WaitForChild("PlayerGui")
    ScreenGui.ResetOnSpawn = false
 
    local ToggleContainer = Instance.new("Frame", ScreenGui)
    ToggleContainer.Name = "ToggleContainer"
    ToggleContainer.Size = UDim2.new(0, 150, 0, 32)
    ToggleContainer.Position = UDim2.new(0, 20, 0, 20)
    ToggleContainer.BackgroundTransparency = 1
 
    local ToggleBtn = Instance.new("TextButton", ToggleContainer)
    ToggleBtn.BackgroundColor3 = Colors.Black; ToggleBtn.Position = UDim2.new(0, 0, 0, 0); ToggleBtn.Size = UDim2.new(0, 110, 0, 32); ToggleBtn.Text = ""
    CreateCorner(ToggleBtn, 50); CreateStroke(ToggleBtn, Colors.Green, 2)
 
    local ToggleLabel = Instance.new("TextLabel", ToggleBtn)
    ToggleLabel.Size = UDim2.new(1, 0, 1, 0)
    ToggleLabel.BackgroundTransparency = 1
    ToggleLabel.Text = "Lost Scripts"
    ToggleLabel.TextColor3 = Colors.Green
    ToggleLabel.Font = Enum.Font.GothamBlack
    ToggleLabel.TextSize = 14
    ToggleLabel.TextXAlignment = Enum.TextXAlignment.Center
 
    local DragBtn = Instance.new("TextButton", ToggleContainer)
    DragBtn.BackgroundColor3 = Colors.Black; DragBtn.Position = UDim2.new(0, 115, 0, 0); DragBtn.Size = UDim2.new(0, 30, 0, 32); DragBtn.Text = "⇄"
    DragBtn.TextColor3 = Colors.Green; DragBtn.Font = Enum.Font.GothamBold; DragBtn.TextSize = 18
    CreateCorner(DragBtn, 8); CreateStroke(DragBtn, Colors.Green, 1)
 
    -- Lógica de Arrastar o Botão
    local dragging, dragInput, dragStart, startPos
    DragBtn.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true; dragStart = input.Position; startPos = ToggleContainer.Position
        end
    end)
    DragBtn.InputChanged:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
            dragInput = input
        end
    end)
    UserInputService.InputChanged:Connect(function(input)
        if input == dragInput and dragging then
            local delta = input.Position - dragStart
            ToggleContainer.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
        end
    end)
    DragBtn.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = false
        end
    end)
 
    local MainFrame = Instance.new("Frame", ScreenGui)
    MainFrame.BackgroundColor3 = Colors.Black
    MainFrame.Size = IsMobile and UDim2.new(0, 320, 0, 300) or UDim2.new(0, 360, 0, 320)
    MainFrame.Position = UDim2.new(0.5, 0, 0.5, 0); MainFrame.AnchorPoint = Vector2.new(0.5, 0.5)
    CreateStroke(MainFrame, Colors.Green, 2)
    
    -- Efeito Matrix no Fundo
    CreateMatrixEffect(MainFrame)
 
    local Header = Instance.new("Frame", MainFrame); Header.BackgroundColor3 = Colors.Black; Header.Size = UDim2.new(1,0,0,40)
    CreateStroke(Header, Colors.Green, 1)
    
    -- Efeito Derretido Realista no Header
    CreateRealisticMelt(Header)
 
    local TitleContainer = Instance.new("Frame", Header)
    TitleContainer.Size = UDim2.new(1, 0, 1, 0)
    TitleContainer.Position = UDim2.new(0, 0, 0, 0)
    TitleContainer.BackgroundTransparency = 1
 
    local function CreateMeltText(text, offset, transparency, size)
        local t = Instance.new("TextLabel", TitleContainer)
        t.Size = UDim2.new(1, 0, 1, 0)
        t.Position = offset
        t.BackgroundTransparency = 1
        t.Text = text
        t.TextColor3 = Colors.Green
        t.TextTransparency = transparency
        t.Font = Enum.Font.GothamBlack
        t.TextSize = size
        t.TextXAlignment = Enum.TextXAlignment.Center
        return t
    end
 
    CreateMeltText("Lost Scripts", UDim2.new(0, 0, 0, 1), 0.6, 16)
    CreateMeltText("Lost Scripts", UDim2.new(0, 0, 0, 3), 0.75, 16)
    CreateMeltText("Lost Scripts", UDim2.new(0, 0, 0, 5), 0.85, 16)
    local HTxt = CreateMeltText("Lost Scripts", UDim2.new(0, 0, 0, 0), 0, 16)
 
    local Drip1 = Instance.new("TextLabel", TitleContainer)
    Drip1.Size = UDim2.new(1, 0, 1, 0); Drip1.Position = UDim2.new(0, 0, 0, 8); Drip1.BackgroundTransparency = 1
    Drip1.Text = "ι  ι  ι  ι  ι  ι  ι  ι"; Drip1.TextColor3 = Colors.Green; Drip1.TextTransparency = 0.4
    Drip1.Font = Enum.Font.GothamBlack; Drip1.TextSize = 14; Drip1.TextXAlignment = Enum.TextXAlignment.Center
 
    local Drip2 = Instance.new("TextLabel", TitleContainer)
    Drip2.Size = UDim2.new(1, 0, 1, 0); Drip2.Position = UDim2.new(0, 0, 0, 12); Drip2.BackgroundTransparency = 1
    Drip2.Text = "  ι    ι    ι    ι"; Drip2.TextColor3 = Colors.Green; Drip2.TextTransparency = 0.6
    Drip2.Font = Enum.Font.GothamBlack; Drip2.TextSize = 12; Drip2.TextXAlignment = Enum.TextXAlignment.Center
 
    local Close = Instance.new("TextButton", Header); Close.BackgroundTransparency=1; Close.Position=UDim2.new(1,-40,0,0); Close.Size=UDim2.new(0,40,0,40); Close.Text="X"; Close.TextColor3=Colors.Green; Close.Font=Enum.Font.GothamBold; Close.TextSize=18
 
    local draggingM, dragInputM, dragStartM, startPosM
    Header.InputBegan:Connect(function(input) if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then draggingM = true; dragStartM = input.Position; startPosM = MainFrame.Position end end)
    Header.InputChanged:Connect(function(input) if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then dragInputM = input end end)
    UserInputService.InputChanged:Connect(function(input) if input == dragInputM and draggingM then local delta = input.Position - dragStartM; MainFrame.Position = UDim2.new(startPosM.X.Scale, startPosM.X.Offset + delta.X, startPosM.Y.Scale, startPosM.Y.Offset + delta.Y) end end)
    Header.InputEnded:Connect(function(input) if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then draggingM = false end end)
    ToggleBtn.MouseButton1Click:Connect(function() MainFrame.Visible = not MainFrame.Visible end)
    Close.MouseButton1Click:Connect(function() MainFrame.Visible = false end)
 
    local TabCont = Instance.new("Frame", MainFrame); TabCont.BackgroundTransparency = 1; TabCont.Position=UDim2.new(0,0,0,40); TabCont.Size=UDim2.new(1,0,0,30)
    local function NewTab(text, order)
        local B = Instance.new("TextButton", TabCont); B.BackgroundTransparency=1; B.Size=UDim2.new(0.2,0,1,0); B.Position=UDim2.new((order-1)*0.2,0,0,0); B.Text=text; B.TextColor3=Colors.Green; B.Font=Enum.Font.GothamBold; B.TextSize=10
        local L = Instance.new("Frame", B); L.BackgroundColor3=Colors.Green; L.Size=UDim2.new(0.8,0,0,2); L.Position=UDim2.new(0.1,0,1,-2); L.Visible=false; CreateCorner(L, 2)
        return B, L
    end
    local Tab1, Line1 = NewTab("FLY", 1); local Tab2, Line2 = NewTab("SPEED", 2); local Tab3, Line3 = NewTab("TP", 3); local Tab5, Line5 = NewTab("EXPL", 4); local Tab4, Line4 = NewTab("INFO", 5); Line1.Visible = true
 
    local PageHold = Instance.new("Frame", MainFrame); PageHold.BackgroundTransparency=1; PageHold.Position=UDim2.new(0,0,0,70); PageHold.Size=UDim2.new(1,0,1,-70)
    local P1 = Instance.new("ScrollingFrame", PageHold); P1.BackgroundTransparency=1; P1.Size=UDim2.new(1,0,1,0); P1.ScrollBarThickness=2
    local P2 = Instance.new("ScrollingFrame", PageHold); P2.BackgroundTransparency=1; P2.Size=UDim2.new(1,0,1,0); P2.ScrollBarThickness=2; P2.Visible=false
    local P3 = Instance.new("ScrollingFrame", PageHold); P3.BackgroundTransparency=1; P3.Size=UDim2.new(1,0,1,0); P3.ScrollBarThickness=2; P3.Visible=false
    local P5 = Instance.new("ScrollingFrame", PageHold); P5.BackgroundTransparency=1; P5.Size=UDim2.new(1,0,1,0); P5.ScrollBarThickness=2; P5.Visible=false
    local P4 = Instance.new("Frame", PageHold); P4.BackgroundTransparency=1; P4.Size=UDim2.new(1,0,1,0); P4.Visible=false
 
    Tab1.MouseButton1Click:Connect(function() P1.Visible=true; P2.Visible=false; P3.Visible=false; P4.Visible=false; P5.Visible=false; Line1.Visible=true; Line2.Visible=false; Line3.Visible=false; Line4.Visible=false; Line5.Visible=false end)
    Tab2.MouseButton1Click:Connect(function() P1.Visible=false; P2.Visible=true; P3.Visible=false; P4.Visible=false; P5.Visible=false; Line1.Visible=false; Line2.Visible=true; Line3.Visible=false; Line4.Visible=false; Line5.Visible=false end)
    Tab3.MouseButton1Click:Connect(function() P1.Visible=false; P2.Visible=false; P3.Visible=true; P4.Visible=false; P5.Visible=false; Line1.Visible=false; Line2.Visible=false; Line3.Visible=true; Line4.Visible=false; Line5.Visible=false end)
    Tab5.MouseButton1Click:Connect(function() P1.Visible=false; P2.Visible=false; P3.Visible=false; P4.Visible=false; P5.Visible=true; Line1.Visible=false; Line2.Visible=false; Line3.Visible=false; Line4.Visible=false; Line5.Visible=true end)
    Tab4.MouseButton1Click:Connect(function() P1.Visible=false; P2.Visible=false; P3.Visible=false; P4.Visible=true; P5.Visible=false; Line1.Visible=false; Line2.Visible=false; Line3.Visible=false; Line4.Visible=true; Line5.Visible=false end)
 
    local function AddUI(p) local l=Instance.new("UIListLayout", p); l.Padding=UDim.new(0,8); l.HorizontalAlignment=Enum.HorizontalAlignment.Center; l.SortOrder=Enum.SortOrder.LayoutOrder; local pd=Instance.new("UIPadding", p); pd.PaddingTop=UDim.new(0,10) end
    AddUI(P1); AddUI(P2); AddUI(P3); AddUI(P5)
 
    local function Toggle(p, t, def, cb)
        local f=Instance.new("Frame",p); f.BackgroundColor3=Colors.Dark; f.Size=UDim2.new(0.9,0,0,40); CreateCorner(f,6)
        local l=Instance.new("TextLabel",f); l.BackgroundTransparency=1; l.Position=UDim2.new(0,10,0,0); l.Size=UDim2.new(0.7,0,1,0); l.Text=t; l.TextColor3=Colors.Green; l.Font=Enum.Font.GothamSemibold; l.TextSize=12; l.TextXAlignment=Enum.TextXAlignment.Left
        local b=Instance.new("TextButton",f); b.BackgroundColor3=def and Colors.Green or Colors.Grey; b.Position=UDim2.new(0.85,-5,0.5,-10); b.Size=UDim2.new(0,20,0,20); b.Text=""; CreateCorner(b,4)
        b.MouseButton1Click:Connect(function() def=not def; b.BackgroundColor3=def and Colors.Green or Colors.Grey; cb(def) end)
    end
 
    local function Button(p, t, cb)
        local f=Instance.new("Frame",p); f.BackgroundColor3=Colors.Dark; f.Size=UDim2.new(0.9,0,0,40); CreateCorner(f,6)
        local b=Instance.new("TextButton",f); b.BackgroundTransparency=1; b.Size=UDim2.new(1,0,1,0); b.Text=t; b.TextColor3=Colors.Green; b.Font=Enum.Font.GothamBold; b.TextSize=12
        b.MouseButton1Click:Connect(cb)
    end
 
    local function Slider(p, t, min, max, def, cb)
        local f=Instance.new("Frame",p); f.BackgroundColor3=Colors.Dark; f.Size=UDim2.new(0.9,0,0,50); CreateCorner(f,6)
        local l=Instance.new("TextLabel",f); l.BackgroundTransparency=1; l.Position=UDim2.new(0,10,0,5); l.Size=UDim2.new(1,0,0,15); l.Text=t..": "..def; l.TextColor3=Colors.Green; l.Font=Enum.Font.GothamSemibold; l.TextSize=12; l.TextXAlignment=Enum.TextXAlignment.Left
        local bg=Instance.new("Frame",f); bg.BackgroundColor3=Colors.Black; bg.Position=UDim2.new(0,10,0,30); bg.Size=UDim2.new(0.9,0,0,6); CreateCorner(bg,3)
        local fil=Instance.new("Frame",bg); fil.BackgroundColor3=Colors.Green; fil.Size=UDim2.new((def-min)/(max-min),0,1,0); CreateCorner(fil,3)
 
        local btn=Instance.new("TextButton",f); btn.BackgroundTransparency=1; btn.Position=UDim2.new(0,0,0,25); btn.Size=UDim2.new(1,0,0,25); btn.Text=""
        local draggingS = false
        local function UpdateSlide(input)
            local pos = input.Position.X
            local rel = math.clamp((pos - bg.AbsolutePosition.X) / bg.AbsoluteSize.X, 0, 1)
            fil.Size = UDim2.new(rel, 0, 1, 0)
            local val = math.floor(min + (max-min)*rel)
            l.Text = t .. ": " .. val
            cb(val)
        end
        btn.InputBegan:Connect(function(input) if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then draggingS = true; UpdateSlide(input) end end)
        btn.InputEnded:Connect(function(input) if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then draggingS = false end end)
        UserInputService.InputChanged:Connect(function(input) if draggingS and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then UpdateSlide(input) end end)
    end
 
    -- ==========================================
    -- ABA FLY
    -- ==========================================
    Toggle(P1, "Ativar Fly", false, function(v) Settings.FlyEnabled = v end)
    Toggle(P1, "Fly Noclip", false, function(v) Settings.FlyNoclip = v end)
    Slider(P1, "Velocidade Fly", 1, 1000, 50, function(v) Settings.FlySpeed = v end)
 
    -- ==========================================
    -- ABA SPEED
    -- ==========================================
    Toggle(P2, "Ativar Speed", false, function(v) Settings.SpeedEnabled = v end)
    Toggle(P2, "Speed Noclip", false, function(v) Settings.SpeedNoclip = v end)
    Slider(P2, "Velocidade Speed", 16, 1000, 16, function(v) Settings.WalkSpeedValue = v end)
 
    -- ==========================================
    -- ABA TP (SISTEMA DE MÚLTIPLOS CHECKPOINTS)
    -- ==========================================
    local CPList = Instance.new("Frame", P3)
    CPList.BackgroundTransparency = 1
    CPList.Size = UDim2.new(0.9, 0, 0, 0)
    CPList.AutomaticSize = Enum.AutomaticSize.Y
    
    local CPListLayout = Instance.new("UIListLayout", CPList)
    CPListLayout.Padding = UDim.new(0, 5)
    CPListLayout.SortOrder = Enum.SortOrder.LayoutOrder
	
    local function CreateCPItem(id, name, pos)
        local item = Instance.new("Frame", CPList)
        item.BackgroundColor3 = Colors.Dark
        item.Size = UDim2.new(1, 0, 0, 40)
        item.Name = "CP_" .. id
        CreateCorner(item, 6)

        local nameInput = Instance.new("TextBox", item)
        nameInput.BackgroundTransparency = 1
        nameInput.Position = UDim2.new(0, 10, 0, 0)
        nameInput.Size = UDim2.new(0.5, 0, 1, 0)
        nameInput.Text = name
        nameInput.TextColor3 = Colors.Green
        nameInput.Font = Enum.Font.GothamSemibold
        nameInput.TextSize = 12
        nameInput.TextXAlignment = Enum.TextXAlignment.Left
        nameInput.ClearTextOnFocus = false
        
        nameInput.FocusLost:Connect(function()
            if Settings.Checkpoints[id] then
                Settings.Checkpoints[id].Name = nameInput.Text
            end
        end)

        local tpBtn = Instance.new("TextButton", item)
        tpBtn.BackgroundColor3 = Colors.Green
        tpBtn.Position = UDim2.new(0.65, 0, 0.2, 0)
        tpBtn.Size = UDim2.new(0, 50, 0.6, 0)
        tpBtn.Text = "TP"
        tpBtn.TextColor3 = Colors.Black
        tpBtn.Font = Enum.Font.GothamBold
        tpBtn.TextSize = 10
        CreateCorner(tpBtn, 4)

        tpBtn.MouseButton1Click:Connect(function()
            if LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart") then
                local Root = LocalPlayer.Character.HumanoidRootPart
                Root.Velocity = Vector3.new(0,0,0)
                Root.RotVelocity = Vector3.new(0,0,0)
                
                local wasFly = Settings.FlyEnabled
                if wasFly then Settings.FlyEnabled = false end
                
                Settings.GodMode = true
                Root.CFrame = pos
                
                task.wait(0.1)
                Root.Velocity = Vector3.new(0,0,0)
                Root.RotVelocity = Vector3.new(0,0,0)
                
                Notify("TP Checkpoint", "Teleportado para: " .. nameInput.Text)
                
                task.wait(0.2)
                if wasFly then Settings.FlyEnabled = true end
                Settings.GodMode = false
            end
        end)

        local delBtn = Instance.new("TextButton", item)
        delBtn.BackgroundColor3 = Color3.fromRGB(200, 50, 50)
        delBtn.Position = UDim2.new(0.85, 0, 0.2, 0)
        delBtn.Size = UDim2.new(0, 30, 0.6, 0)
        delBtn.Text = "X"
        delBtn.TextColor3 = Colors.White
        delBtn.Font = Enum.Font.GothamBold
        delBtn.TextSize = 10
        CreateCorner(delBtn, 4)

        delBtn.MouseButton1Click:Connect(function()
            Settings.Checkpoints[id] = nil
            item:Destroy()
        end)
    end

    Button(P3, "Marcar Novo Checkpoint", function()
        if LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart") then
            local id = os.time() .. math.random(1, 1000)
            local pos = LocalPlayer.Character.HumanoidRootPart.CFrame
            local name = "Local " .. (#CPList:GetChildren() - 1)
            
            Settings.Checkpoints[id] = {Name = name, Position = pos}
            CreateCPItem(id, name, pos)
            Notify("Checkpoint", "Novo local salvo!")
        end
    end)

    -- ==========================================
    -- ABA EXPL
    -- ==========================================
    Toggle(P5, "Anti Cooldown E", false, function(v) 
        Settings.AntiCooldownE = v 
        if v then
            -- Aplica imediatamente ao ativar
            for _, prompt in pairs(workspace:GetDescendants()) do
                if prompt:IsA("ProximityPrompt") then
                    prompt.HoldDuration = 0
                end
            end
        end
    end)
 
    local InfoL = Instance.new("TextLabel",P4); InfoL.BackgroundTransparency=1; InfoL.Size=UDim2.new(1,0,1,0); InfoL.Text="Lost Scripts\n\nOFFICIAL KEY EDITION\nKEY: Lost Oficial\nVelocidade Máx: 1000\nDesign Matrix\n\nRECURSOS:\n+ TP Sem Rubber Banding\n+ Notificações Visuais\n+ God Mode Otimizado\n+ HumanoidRootPart Oculto\n+ Multi-Checkpoint\n+ Matrix Effect\n+ Realistic Melt\n+ Anti Cooldown E"; InfoL.TextColor3=Colors.Green; InfoL.Font=Enum.Font.Gotham; InfoL.TextSize=12
 
    -- ==========================================
    -- 4. LÓGICA CORE
    -- ==========================================
 
    -- Otimização Anti Cooldown E: Monitora novos prompts sem loop infinito
    workspace.DescendantAdded:Connect(function(descendant)
        if Settings.AntiCooldownE and descendant:IsA("ProximityPrompt") then
            descendant.HoldDuration = 0
        end
    end)

    RunService.RenderStepped:Connect(function()
        if LocalPlayer.Character then
            -- Fix HumanoidRootPart
            if LocalPlayer.Character:FindFirstChild("HumanoidRootPart") then
                LocalPlayer.Character.HumanoidRootPart.Transparency = 1
                LocalPlayer.Character.HumanoidRootPart.LocalTransparencyModifier = 1
            end
 
            -- God Mode Otimizado
            if Settings.GodMode then
                local Hum = LocalPlayer.Character:FindFirstChild("Humanoid")
                if Hum then Hum.Health = Hum.MaxHealth end
            end
 
            -- Speed Fluido
            local Hum = LocalPlayer.Character:FindFirstChild("Humanoid")
            if Hum then
                if Settings.SpeedEnabled then
                    Hum.WalkSpeed = Settings.WalkSpeedValue
                else
                    Hum.WalkSpeed = 16
                end
            end
        end
 
        -- Noclip Inteligente
        if (Settings.SpeedEnabled and Settings.SpeedNoclip) or (Settings.FlyEnabled and Settings.FlyNoclip) then
            if LocalPlayer.Character then
                for _, part in pairs(LocalPlayer.Character:GetDescendants()) do
                    if part:IsA("BasePart") and part.CanCollide then 
                        part.CanCollide = false 
                    end
                end
            end
        end
    end)
 
    -- Lógica de Fly Otimizada
    local BodyGyro = Instance.new("BodyGyro")
    local BodyVelocity = Instance.new("BodyVelocity")
    BodyGyro.P = 9e4; BodyGyro.MaxTorque = Vector3.new(9e9, 9e9, 9e9)
    BodyVelocity.P = 1250; BodyVelocity.MaxForce = Vector3.new(9e9, 9e9, 9e9)
 
    RunService.RenderStepped:Connect(function()
        if Settings.FlyEnabled and LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart") then
            local Root = LocalPlayer.Character.HumanoidRootPart
            local Hum = LocalPlayer.Character:FindFirstChild("Humanoid")
            
            -- Garante que as instâncias estejam no Root
            if BodyGyro.Parent ~= Root then BodyGyro.Parent = Root end
            if BodyVelocity.Parent ~= Root then BodyVelocity.Parent = Root end
            
            BodyGyro.CFrame = Camera.CFrame
 
            local MoveDir = Vector3.new(0, 0, 0)
            if UserInputService:IsKeyDown(Enum.KeyCode.W) then MoveDir = MoveDir + Camera.CFrame.LookVector end
            if UserInputService:IsKeyDown(Enum.KeyCode.S) then MoveDir = MoveDir - Camera.CFrame.LookVector end
            if UserInputService:IsKeyDown(Enum.KeyCode.A) then MoveDir = MoveDir - Camera.CFrame.RightVector end
            if UserInputService:IsKeyDown(Enum.KeyCode.D) then MoveDir = MoveDir + Camera.CFrame.RightVector end
            if UserInputService:IsKeyDown(Enum.KeyCode.Space) then MoveDir = MoveDir + Vector3.new(0, 1, 0) end
            if UserInputService:IsKeyDown(Enum.KeyCode.LeftControl) then MoveDir = MoveDir - Vector3.new(0, 1, 0) end
 
            BodyVelocity.Velocity = MoveDir * Settings.FlySpeed
            if Hum then 
                Hum.PlatformStand = true 
            end
            Root.Velocity = Vector3.new(0,0,0)
            Root.RotVelocity = Vector3.new(0,0,0)
        else
            BodyGyro.Parent = nil
            BodyVelocity.Parent = nil
            if LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("Humanoid") then 
                LocalPlayer.Character.Humanoid.PlatformStand = false 
            end
        end
    end)
end
 
LoadKeySystem()
