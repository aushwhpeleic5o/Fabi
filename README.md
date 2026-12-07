-- =========================================
--   FABI - RIVALS
-- =========================================
local NOMBRE = "Fabi"
local KEY_CORRECTA = "Fabi123"

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")

local LocalPlayer = Players.LocalPlayer
local PlayerGui = LocalPlayer:WaitForChild("PlayerGui")

local VERDE = Color3.fromRGB(0, 255, 85)

local CONFIG = {
	aimbot = true,
	espVerde = true,
	fov = 420,
}

local estadoScript = {
	destruido = false,
	ultimoEsp = 0,
	espCache = {},
	conexiones = {},
	guis = {},
}

local function registrarConexion(conn)
	if conn then
		table.insert(estadoScript.conexiones, conn)
	end
	return conn
end

local function registrarGui(gui)
	if gui then
		table.insert(estadoScript.guis, gui)
	end
	return gui
end

local function limpiarEspJugador(player)
	local data = estadoScript.espCache[player]
	if not data then return end
	if data.highlight then
		pcall(function() data.highlight:Destroy() end)
	end
	if data.box then
		pcall(function() data.box:Destroy() end)
	end
	estadoScript.espCache[player] = nil
end

local function limpiarTodoEsp()
	for player in pairs(estadoScript.espCache) do
		limpiarEspJugador(player)
	end
end

local function destruirScriptCompleto()
	if estadoScript.destruido then return end
	estadoScript.destruido = true

	CONFIG.aimbot = false
	CONFIG.espVerde = false

	for _, conn in ipairs(estadoScript.conexiones) do
		pcall(function() conn:Disconnect() end)
	end
	table.clear(estadoScript.conexiones)

	limpiarTodoEsp()

	for _, gui in ipairs(estadoScript.guis) do
		pcall(function() gui:Destroy() end)
	end
	table.clear(estadoScript.guis)

	for _, nombreGui in ipairs({ "Fabi_Key_Gui", "Fabi_Menu_Gui", "Fabi_Confirm_Gui" }) do
		local existente = PlayerGui:FindFirstChild(nombreGui)
		if existente then
			pcall(function() existente:Destroy() end)
		end
	end
end

local function esObjetivoValido(player)
	if estadoScript.destruido then return false end
	if not player or player == LocalPlayer then return false end

	local char = player.Character
	if not char then return false end

	local hum = char:FindFirstChildOfClass("Humanoid")
	local head = char:FindFirstChild("Head")
	local root = char:FindFirstChild("HumanoidRootPart")

	if not hum or hum.Health <= 0 then return false end
	if not head or not head:IsA("BasePart") then return false end
	if not root or not root:IsA("BasePart") then return false end

	if LocalPlayer.Team and player.Team and LocalPlayer.Team == player.Team then
		return false
	end

	return true
end

local function asegurarEspJugador(player)
	if estadoScript.destruido or not CONFIG.espVerde then
		limpiarEspJugador(player)
		return
	end

	if not esObjetivoValido(player) then
		limpiarEspJugador(player)
		return
	end

	local char = player.Character
	local root = char:FindFirstChild("HumanoidRootPart")
	local data = estadoScript.espCache[player]

	if not data then
		local highlight = Instance.new("Highlight")
		highlight.Name = "Fabi_ESP_Highlight"
		highlight.FillColor = VERDE
		highlight.OutlineColor = VERDE
		highlight.FillTransparency = 0.72
		highlight.OutlineTransparency = 0
		highlight.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
		highlight.Adornee = char
		highlight.Parent = char

		local box = Instance.new("BoxHandleAdornment")
		box.Name = "Fabi_ESP_Box"
		box.Color3 = VERDE
		box.Transparency = 0.55
		box.AlwaysOnTop = true
		box.ZIndex = 5
		box.Size = Vector3.new(4, 5.5, 2.5)
		box.Adornee = root
		box.Parent = root

		estadoScript.espCache[player] = {
			highlight = highlight,
			box = box,
		}
	else
		if data.highlight and data.highlight.Adornee ~= char then
			data.highlight.Adornee = char
		end
		if data.box and data.box.Adornee ~= root then
			data.box.Adornee = root
		end
	end
end

local function actualizarEsp()
	if estadoScript.destruido or not CONFIG.espVerde then
		limpiarTodoEsp()
		return
	end

	for _, player in ipairs(Players:GetPlayers()) do
		asegurarEspJugador(player)
	end
end

local function estaDisparandoOApuntando()
	if estadoScript.destruido then return false end
	return UserInputService:IsMouseButtonPressed(Enum.UserInputType.MouseButton1)
		or UserInputService:IsMouseButtonPressed(Enum.UserInputType.MouseButton2)
		or UserInputService:IsKeyDown(Enum.KeyCode.ButtonR2)
end

local function obtenerMejorCabeza(camera)
	if not camera then return nil end

	local centro = Vector2.new(camera.ViewportSize.X * 0.5, camera.ViewportSize.Y * 0.5)
	local mejorHead = nil
	local mejorDist = CONFIG.fov

	for _, player in ipairs(Players:GetPlayers()) do
		if esObjetivoValido(player) then
			local char = player.Character
			local head = char:FindFirstChild("Head")
			local posScreen, enPantalla = camera:WorldToViewportPoint(head.Position)

			if enPantalla and posScreen.Z > 0 then
				local dist2D = (Vector2.new(posScreen.X, posScreen.Y) - centro).Magnitude
				if dist2D <= mejorDist then
					mejorDist = dist2D
					mejorHead = head
				end
			end
		end
	end

	return mejorHead
end

local function mostrarConfirmacionDesactivar()
	if estadoScript.destruido then return end
	if PlayerGui:FindFirstChild("Fabi_Confirm_Gui") then return end

	local gui = Instance.new("ScreenGui")
	gui.Name = "Fabi_Confirm_Gui"
	gui.ResetOnSpawn = false
	gui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
	gui.Parent = PlayerGui
	registrarGui(gui)

	local box = Instance.new("Frame")
	box.Size = UDim2.fromOffset(270, 125)
	box.Position = UDim2.fromScale(0.5, 0.5)
	box.AnchorPoint = Vector2.new(0.5, 0.5)
	box.BackgroundColor3 = Color3.fromRGB(16, 18, 20)
	box.BorderSizePixel = 0
	box.Active = true
	box.Parent = gui

	local corner = Instance.new("UICorner")
	corner.CornerRadius = UDim.new(0, 8)
	corner.Parent = box

	local stroke = Instance.new("UIStroke")
	stroke.Color = VERDE
	stroke.Thickness = 1.2
	stroke.Parent = box

	local msg = Instance.new("TextLabel")
	msg.Size = UDim2.new(1, -20, 0, 52)
	msg.Position = UDim2.fromOffset(10, 10)
	msg.BackgroundTransparency = 1
	msg.Text = "¿Estás seguro de desactivar Fabi?"
	msg.TextColor3 = Color3.new(1, 1, 1)
	msg.Font = Enum.Font.GothamBold
	msg.TextSize = 14
	msg.TextWrapped = true
	msg.Parent = box

	local btnSi = Instance.new("TextButton")
	btnSi.Size = UDim2.new(0.5, -14, 0, 34)
	btnSi.Position = UDim2.fromOffset(10, 74)
	btnSi.BackgroundColor3 = Color3.fromRGB(130, 32, 32)
	btnSi.BorderSizePixel = 0
	btnSi.Text = "Sí"
	btnSi.TextColor3 = Color3.new(1, 1, 1)
	btnSi.Font = Enum.Font.GothamBold
	btnSi.TextSize = 13
	btnSi.Parent = box

	local btnNo = Instance.new("TextButton")
	btnNo.Size = UDim2.new(0.5, -14, 0, 34)
	btnNo.Position = UDim2.new(0.5, 4, 0, 74)
	btnNo.BackgroundColor3 = Color3.fromRGB(22, 95, 42)
	btnNo.BorderSizePixel = 0
	btnNo.Text = "No"
	btnNo.TextColor3 = Color3.fromRGB(170, 255, 190)
	btnNo.Font = Enum.Font.GothamBold
	btnNo.TextSize = 13
	btnNo.Parent = box

	registrarConexion(btnSi.MouseButton1Click:Connect(function()
		destruirScriptCompleto()
	end))

	registrarConexion(btnNo.MouseButton1Click:Connect(function()
		gui:Destroy()
	end))
end

local function iniciarLoops()
	registrarConexion(RunService.RenderStepped:Connect(function(dt)
		if estadoScript.destruido then return end

		local camera = workspace.CurrentCamera
		if not camera then return end

		if CONFIG.espVerde then
			estadoScript.ultimoEsp += dt
			if estadoScript.ultimoEsp >= 0.35 then
				estadoScript.ultimoEsp = 0
				actualizarEsp()
			end
		end

		if CONFIG.aimbot and estaDisparandoOApuntando() then
			local targetHead = obtenerMejorCabeza(camera)
			if targetHead then
				camera.CFrame = CFrame.new(camera.CFrame.Position, targetHead.Position)
			end
		end
	end))

	registrarConexion(Players.PlayerRemoving:Connect(function(player)
		limpiarEspJugador(player)
	end))

	actualizarEsp()
end

local function abrirMenu()
	if estadoScript.destruido then return end
	if PlayerGui:FindFirstChild("Fabi_Menu_Gui") then
		PlayerGui.Fabi_Menu_Gui:Destroy()
	end

	local gui = Instance.new("ScreenGui")
	gui.Name = "Fabi_Menu_Gui"
	gui.ResetOnSpawn = false
	gui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
	gui.Parent = PlayerGui
	registrarGui(gui)

	local main = Instance.new("Frame")
	main.Size = UDim2.fromOffset(250, 165)
	main.Position = UDim2.fromScale(0.5, 0.5)
	main.AnchorPoint = Vector2.new(0.5, 0.5)
	main.BackgroundColor3 = Color3.fromRGB(16, 18, 20)
	main.BorderSizePixel = 0
	main.Active = true
	main.Draggable = true
	main.Parent = gui

	local corner = Instance.new("UICorner")
	corner.CornerRadius = UDim.new(0, 8)
	corner.Parent = main

	local stroke = Instance.new("UIStroke")
	stroke.Color = VERDE
	stroke.Thickness = 1.2
	stroke.Parent = main

	local titulo = Instance.new("TextLabel")
	titulo.Size = UDim2.new(1, -72, 0, 28)
	titulo.Position = UDim2.fromOffset(10, 6)
	titulo.BackgroundTransparency = 1
	titulo.Text = NOMBRE
	titulo.TextColor3 = VERDE
	titulo.Font = Enum.Font.GothamBlack
	titulo.TextSize = 18
	titulo.TextXAlignment = Enum.TextXAlignment.Left
	titulo.Parent = main

	local btnMin = Instance.new("TextButton")
	btnMin.Size = UDim2.fromOffset(26, 24)
	btnMin.Position = UDim2.new(1, -62, 0, 8)
	btnMin.BackgroundColor3 = Color3.fromRGB(28, 32, 30)
	btnMin.BorderSizePixel = 0
	btnMin.Text = "-"
	btnMin.TextColor3 = Color3.new(1, 1, 1)
	btnMin.Font = Enum.Font.GothamBold
	btnMin.TextSize = 14
	btnMin.Parent = main

	local btnCerrar = Instance.new("TextButton")
	btnCerrar.Size = UDim2.fromOffset(26, 24)
	btnCerrar.Position = UDim2.new(1, -32, 0, 8)
	btnCerrar.BackgroundColor3 = Color3.fromRGB(115, 30, 30)
	btnCerrar.BorderSizePixel = 0
	btnCerrar.Text = "X"
	btnCerrar.TextColor3 = Color3.new(1, 1, 1)
	btnCerrar.Font = Enum.Font.GothamBold
	btnCerrar.TextSize = 13
	btnCerrar.Parent = main

	local contenido = Instance.new("Frame")
	contenido.Size = UDim2.new(1, -20, 1, -42)
	contenido.Position = UDim2.fromOffset(10, 38)
	contenido.BackgroundTransparency = 1
	contenido.Parent = main

	local btnAimbot = Instance.new("TextButton")
	btnAimbot.Size = UDim2.new(1, 0, 0, 44)
	btnAimbot.Position = UDim2.fromOffset(0, 4)
	btnAimbot.BorderSizePixel = 0
	btnAimbot.Font = Enum.Font.GothamBold
	btnAimbot.TextSize = 14
	btnAimbot.Parent = contenido

	local btnEsp = Instance.new("TextButton")
	btnEsp.Size = UDim2.new(1, 0, 0, 44)
	btnEsp.Position = UDim2.fromOffset(0, 58)
	btnEsp.BorderSizePixel = 0
	btnEsp.Font = Enum.Font.GothamBold
	btnEsp.TextSize = 14
	btnEsp.Parent = contenido

	local function estilizar(boton, textoBase, activo)
		if activo then
			boton.Text = textoBase .. ": ON"
			boton.BackgroundColor3 = Color3.fromRGB(22, 95, 42)
			boton.TextColor3 = Color3.fromRGB(170, 255, 190)
		else
			boton.Text = textoBase .. ": OFF"
			boton.BackgroundColor3 = Color3.fromRGB(32, 35, 34)
			boton.TextColor3 = Color3.fromRGB(210, 210, 210)
		end
	end

	local function refrescar()
		estilizar(btnAimbot, "Aimbot (Head)", CONFIG.aimbot)
		estilizar(btnEsp, "ESP Verde", CONFIG.espVerde)
	end

	registrarConexion(btnAimbot.MouseButton1Click:Connect(function()
		if estadoScript.destruido then return end
		CONFIG.aimbot = not CONFIG.aimbot
		refrescar()
	end))

	registrarConexion(btnEsp.MouseButton1Click:Connect(function()
		if estadoScript.destruido then return end
		CONFIG.espVerde = not CONFIG.espVerde
		actualizarEsp()
		refrescar()
	end))

	local minimizado = false
	registrarConexion(btnMin.MouseButton1Click:Connect(function()
		if estadoScript.destruido then return end
		minimizado = not minimizado
		contenido.Visible = not minimizado
		main.Size = minimizado and UDim2.fromOffset(250, 40) or UDim2.fromOffset(250, 165)
		btnMin.Text = minimizado and "+" or "-"
	end))

	registrarConexion(btnCerrar.MouseButton1Click:Connect(function()
		mostrarConfirmacionDesactivar()
	end))

	refrescar()
	iniciarLoops()
end

local function pedirKey()
	if PlayerGui:FindFirstChild("Fabi_Key_Gui") then
		PlayerGui.Fabi_Key_Gui:Destroy()
	end

	local gui = Instance.new("ScreenGui")
	gui.Name = "Fabi_Key_Gui"
	gui.ResetOnSpawn = false
	gui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
	gui.Parent = PlayerGui
	registrarGui(gui)

	local frame = Instance.new("Frame")
	frame.Size = UDim2.fromOffset(270, 160)
	frame.Position = UDim2.fromScale(0.5, 0.5)
	frame.AnchorPoint = Vector2.new(0.5, 0.5)
	frame.BackgroundColor3 = Color3.fromRGB(16, 18, 20)
	frame.BorderSizePixel = 0
	frame.Active = true
	frame.Draggable = true
	frame.Parent = gui

	local corner = Instance.new("UICorner")
	corner.CornerRadius = UDim.new(0, 8)
	corner.Parent = frame

	local stroke = Instance.new("UIStroke")
	stroke.Color = VERDE
	stroke.Thickness = 1.2
	stroke.Parent = frame

	local titulo = Instance.new("TextLabel")
	titulo.Size = UDim2.new(1, -20, 0, 26)
	titulo.Position = UDim2.fromOffset(10, 8)
	titulo.BackgroundTransparency = 1
	titulo.Text = NOMBRE .. " - KEY"
	titulo.TextColor3 = VERDE
	titulo.Font = Enum.Font.GothamBlack
	titulo.TextSize = 16
	titulo.TextXAlignment = Enum.TextXAlignment.Left
	titulo.Parent = frame

	local caja = Instance.new("TextBox")
	caja.Size = UDim2.new(1, -20, 0, 34)
	caja.Position = UDim2.fromOffset(10, 42)
	caja.BackgroundColor3 = Color3.fromRGB(28, 32, 30)
	caja.BorderSizePixel = 0
	caja.Text = ""
	caja.PlaceholderText = "Ingresa la key..."
	caja.PlaceholderColor3 = Color3.fromRGB(120, 130, 125)
	caja.TextColor3 = Color3.new(1, 1, 1)
	caja.Font = Enum.Font.Gotham
	caja.TextSize = 13
	caja.ClearTextOnFocus = false
	caja.Parent = frame

	local btnEntrar = Instance.new("TextButton")
	btnEntrar.Size = UDim2.new(1, -20, 0, 34)
	btnEntrar.Position = UDim2.fromOffset(10, 84)
	btnEntrar.BackgroundColor3 = Color3.fromRGB(22, 95, 42)
	btnEntrar.BorderSizePixel = 0
	btnEntrar.Text = "Entrar"
	btnEntrar.TextColor3 = Color3.fromRGB(170, 255, 190)
	btnEntrar.Font = Enum.Font.GothamBold
	btnEntrar.TextSize = 13
	btnEntrar.Parent = frame

	local estado = Instance.new("TextLabel")
	estado.Size = UDim2.new(1, -20, 0, 18)
	estado.Position = UDim2.fromOffset(10, 124)
	estado.BackgroundTransparency = 1
	estado.Text = ""
	estado.TextColor3 = Color3.fromRGB(245, 95, 95)
	estado.Font = Enum.Font.Gotham
	estado.TextSize = 11
	estado.TextXAlignment = Enum.TextXAlignment.Left
	estado.Parent = frame

	local function validar()
		local entrada = tostring(caja.Text):gsub("^%s+", ""):gsub("%s+$", "")
		if entrada == KEY_CORRECTA then
			gui:Destroy()
			abrirMenu()
		else
			estado.Text = "Key incorrecta"
			caja.Text = ""
		end
	end

	registrarConexion(btnEntrar.MouseButton1Click:Connect(validar))
	registrarConexion(caja.FocusLost:Connect(function(enter)
		if enter then validar() end
	end))
end

pedirKey()
