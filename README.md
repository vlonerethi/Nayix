# Nayix

Nayix is a client-side Roblox menu with embedded artwork, draggable panels, and toggle notifications.

## Run in Roblox Studio

1. Import [RobloxUILibrary.luau](RobloxUILibrary.luau) into `ReplicatedStorage` as a ModuleScript named `RobloxUILibrary`. If you have the supplied `RobloxUILibrary.rbxmx` model, insert that file into `ReplicatedStorage`.
2. Create a LocalScript in `StarterPlayer > StarterPlayerScripts` and paste in this loader.

```luau
local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")

local Nayix = require(ReplicatedStorage:WaitForChild("RobloxUILibrary"))
Nayix.new(Players.LocalPlayer:WaitForChild("PlayerGui"))
```

3. Select **Play** to start the client and open the menu.

All switches start off. Press **Right Shift** to hide the menu and press it again to show it. Click a swatch or drag the spectrum slider to set the color of the **Player** label and the preview brackets.

The embedded artwork uses `EditableImage`. Enable **Allow Mesh / Image APIs** in a published experience to display it. The menu uses simpler native controls when the image API is unavailable. [Roblox EditableImage documentation](https://create.roblox.com/docs/reference/engine/classes/EditableImage)
