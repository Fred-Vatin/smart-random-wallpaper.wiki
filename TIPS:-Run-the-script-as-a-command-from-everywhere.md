*Well, it is not really from everywhere but from every default terminal session*

It is not very user friendly if you have to run the script using is full path every time like:
```pwsh
& 'path\to\Set random Wallpaper.ps1' -All
```

Once your script is “installed” and won’t move…

## Create an alias

Here is the way to do it.

Open the Windows Terminal and set your powershell 7 profile as default.

<img width="1232" height="871" alt="image" src="https://github.com/user-attachments/assets/19530bae-c0e0-41e8-91bf-809d3e2d6bd1" />

Open a new powershell 7 tab.

If you have VS Code installed, run
```pwsh
Code $Profile
```

else run
```
notepad $Profile
```
or use any editor you want to edit your pwsh profile.

Now your profile should be open in an editor. Add this line and save the file.
```pwsh
Set-Alias -Name 'sw' -Value (Get-Item "$env:OneDrive\Documents\LivelyWallpaper\Set random Wallpaper.ps1").FullName -Description 'UserAlias: call "$env:OneDrive\Documents\LivelyWallpaper\Set random Wallpaper.ps1"'
```
Replace `$env:OneDrive\Documents\LivelyWallpaper\Set random Wallpaper.ps1` with the actual path where you put the `Set random Wallpaper.ps1` script.

Open a new pwsh tab or run `. $Profile` in the current tab to reload the profile in the current pwsh session.

## Use the alias

Now you can use `sw` alias in any pwsh session instead of `& 'path\to\Set random Wallpaper.ps1'`

---

[NEXT](https://github.com/Fred-Vatin/smart-random-wallpaper/wiki/About-%22DayNightChecker.ps1%22)
