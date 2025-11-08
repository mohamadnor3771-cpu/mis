-- SCARY VOICE / JUMPSCARE SOUND SCRIPT
local Sound = Instance.new("Sound")
Sound.SoundId = "rbxassetid://911916932" -- Ganti dengan ID suara seram sesuai keinginan
Sound.Volume = 10
Sound.PlayOnRemove = false
Sound.Parent = game.Players.LocalPlayer.Character.Head

Sound:Play()

game.StarterGui:SetCore("SendNotification",{
    Title = "JUMPSCARE!!",
    Text = "Scary voice telah diputar",
    Duration = 3
})

-- Efek jika mau layar ngeblank (optional)
local blur = Instance.new("BlurEffect",game.Lighting)
blur.Size = 24
wait(1.5)
blur:Destroy()
