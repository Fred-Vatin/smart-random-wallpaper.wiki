# PREREQUISITES 

For applications mentioned, I will also mention their package ID if available so you can use `winget` or (better) [UniGetUI](https://www.marticliment.com/unigetui/) to install them easily.

## Lively Wallpapers

If not already installed, I recommend the [github version](https://github.com/rocksdanister/lively) over the MS store one. Package ID: `rocksdanister.LivelyWallpaper`.

Check if `Lively.exe` is installed in `%ProgramFiles%\Lively Wallpaper\Lively.exe`. The pwsh command:
```pwsh
(Test-Path -Path "$env:ProgramFiles/Lively Wallpaper/Lively.exe" -PathType Leaf)
```
must return `True`

IF NOT, you will also need the `livelycu.exe` CLI tool from [here](https://github.com/rocksdanister/lively/wiki/Command-Line-Controls) and add it to your user `Path`. To do so, I suggest you to move `livelycu.exe` to `%LocalAppData%\Microsoft\WindowsApps`

## PWSH

The scripts won’t run on the default installed `Powershell 5`. Run it in a modern pwsh terminal environment. If not installed, use Uniget or Winget and search for ID: `Microsoft.PowerShell`.

<img width="1210" height="500" alt="image" src="https://github.com/user-attachments/assets/4a2e63a6-57a4-46ab-bf93-7d02d5c40517" />

Install the **winget** version. Be sure to select the one whose ID is `Microsoft.Powershell` and version > 7.

## Rainmeter

It is only required if you want to use the [rainmeter](https://www.rainmeter.net/) config of course. Package ID: `Rainmeter.Rainmeter`.

# GETTING STARTED

1. [Add tags to your wallpapers](https://github.com/Fred-Vatin/smart-random-wallpaper/wiki/Add-tags-to-your-wallpapers)
2. [Download the scripts](https://github.com/Fred-Vatin/smart-random-wallpaper/wiki/Download-the-scripts)
3. Powershell Scripts
   - Settings
      - [Where to put them on you PC ?](https://github.com/Fred-Vatin/smart-random-wallpaper/wiki/Where-to-put-the-scripts-on-your-PC%E2%80%AF%3F)
      - [TIPS: Run the script as a command from everywhere](https://github.com/Fred-Vatin/smart-random-wallpaper/wiki/TIPS:-Run-the-script-as-a-command-from-everywhere)
      - [About "DayNightChecker.ps1"](https://github.com/Fred-Vatin/smart-random-wallpaper/wiki/About-"DayNightChecker.ps1%22)
   - Running scripts
      - [Parameters](https://github.com/Fred-Vatin/smart-random-wallpaper/wiki/Parameters) for `Set random Wallpaper.ps1`
      - [Run "DayNightChecker.ps1"](https://github.com/Fred-Vatin/smart-random-wallpaper/wiki/Run-"DayNightChecker.ps1%22)
4. Rainmeter Skin
   - [Install](https://github.com/Fred-Vatin/smart-random-wallpaper/wiki/Rainmeter-%E2%80%90-install-skin-and-set#install)
   - [Configuration](https://github.com/Fred-Vatin/smart-random-wallpaper/wiki/Rainmeter-%E2%80%90-install-skin-and-set#configure)
   - [Presentation](https://github.com/Fred-Vatin/smart-random-wallpaper/wiki/Rainmeter-Skin)
   - [Skin commands](https://github.com/Fred-Vatin/smart-random-wallpaper/wiki/Rainmeter-skin-commands)
