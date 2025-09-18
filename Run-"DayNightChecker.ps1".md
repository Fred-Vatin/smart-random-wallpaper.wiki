> [!NOTE]
> This script is used by the rainmeter config to determine if current time is in day or night period.

Open a pwsh 7 session in your terminal and change the working directory to the `DayNightChecker.ps1` parent with:

```pwsh
Set-Location "path/to/script/folder"
```

and run:
```pwsh
& '.\DayNightChecker.ps1'
```

This command will display the detected period in the console with an output like this:

```
Season : Autumn
Current Time : 20:25
Sunrise : 7.00
Sunset : 19.00
Result : night
```

Check [About "DayNightChecker.ps1"](https://github.com/Fred-Vatin/smart-random-wallpaper/wiki/About-"DayNightChecker.ps1%22) to set the script for your region.

---

[NEXT](https://github.com/Fred-Vatin/smart-random-wallpaper/wiki/Rainmeter-%E2%80%90-install-skin-and-set#install)