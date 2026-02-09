# These are the parameters for `Set random Wallpaper.ps1`

First of all, when you have fallowed the previous steps, open a pwsh 7 session in your terminal and run:

```pwsh
sw
```

or if you didn’t set `sw` as an alias, change working directory to the `Set random Wallpaper.ps1` parent with:

```pwsh
Set-Location "path/to/script/folder"
```

and run:
```pwsh
& '.\Set random Wallpaper.ps1'
```

This command will display the documentation in the console and path values used by this script.

## Context and default variables

### `ListPath`
This is where the `Wallpapers list.ps1` is saved. By default in the same path as this script. Edit this script to customize this path if you really need it.

### `Binary path`
This is the install path of `Lively.exe` or the `Livelycu.exe`. By default it searches for `$env:ProgramFiles/Lively Wallpaper/Lively.exe`.  
If not found, it searches if Livelycu CLI tool is available in environment variable path

## Parameters

### `-Help`
Displays this help in the console (default)

### `-Man`
Use this to open this wiki

### `-UpdateList`
Create or update the wallpapers list and save it to `$ListPath`.
This function is automatically called if the list is not found when using other parameters below.  
Use it to force an update of the list.

### `-Restart`
Restart Lively. Do it when wallpaper is unresponsive, buggy or crashes.

---

Here are the parameters to set a random wallpaper using tags. You can use both `-IncludeTags` and `-ExcludeTags` at the same time. But `-IncludeTags` must come first.

### `-All`
It will set a wallpaper using any wallpapers in `Wallpapers list.ps1`

### `-IncludeTags <String>`
Pass one or several tags as word like `"day clock"`.
Only wallpapers having those tags in description will be used

### `-ExcludeTags <String>`
Pass one or several tags as word like `"day clock"`.
Wallpapers having those tags in description will NOT be used even if they are in `-IncludeTags`

---

You can add parameters below after `-All` or `-IncludeTags` or `-ExcludeTags`

### `-Show`
Display the list returned by tags filter in a table in the console.  
No wallpaper is set when using this parameter.

**Special**: use `-All -Show -NoTags` to display the list of wallpapers that don’t have tags set.
No wallpaper is set when using these parameters.

### `-SetWallpapersPath`
Use this parameter to run an assistant to help you to define the custom lively wallpapers path to use. It will be saved in the environment variable named `WallpapersPath`. By default, this script use the working directory (the same path as this script). The path expects some sub-directories: `wallpapers` and `SaveData\wptmp`.
If not found it tries to use the default path: `$env:LOCALAPPDATA/Lively Wallpaper/Library`.  

### `-ForgetWallpapersPath`
Use this parameter to delete the `WallpapersPath` environment variable. Then this script will use the `wallpapers` directory in the same path as this script  
Or `$env:LOCALAPPDATA/Lively Wallpaper/Library/wallpapers` if not found.

---

[NEXT](https://github.com/Fred-Vatin/smart-random-wallpaper/wiki/Run-%22DayNightChecker.ps1%22)