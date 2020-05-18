![](https://raw.githubusercontent.com/ResistanceVault/rpage/master/docs/img/rpage_logo.png)

## API Documentation

See: [resistancevault.github.io/rpage](https://resistancevault.github.io/rpage/)

## Visual Studio Code configuration

See : [[vscode-configuration]]

**.vscode/c_cpp_properties.json**

```json
{
    "configurations": [
        {
            "name": "amiga",
            "includePath": [
                "${workspaceFolder}/**",
                "c:/dev/sasc658/sc/include/"
            ],
            "defines": [
                "LATTICE"
            ],
            "cStandard": "c89",
            "cppStandard": "c++17",
            "intelliSenseMode": "msvc-x64"
        }
    ],
    "version": 4
}
```

## Requirements

* On the Host side (Windows/Linux)
  * [Visual Studio Code](https://code.visualstudio.com/)
    * [C/C++ for Visual Studio Code](https://github.com/microsoft/vscode-cpptools)
  * [SAS/C AmigaOS lib/includes](https://github.com/ResistanceVault/rpage/blob/master/.setup/sasc658-includes.zip?raw=true)
  * [Python 3.7](https://www.python.org/downloads/release/python-370/)
  * UAE ([WinUAE](http://www.winuae.net/) / [FS-UAE](https://fs-uae.net/))
* On the AmigaOS side
  * [AmigaOS 3.0](https://www.amigaos.net/content/4/where-buy) (dev)
  * Legacy [AmigaOS 1.3](https://www.amigaforever.com/) (run)
  * SAS/C Compiler
    * [SAS/C 6.50 (or 6.51) Retail version]
    * [6.55 Patch](http://aminet.net/package/dev/c/sc655pch)
    * [6.56 Patch](http://aminet.net/package/dev/c/sc656pch)
    * [6.57 Patch](http://aminet.net/package/dev/c/sc657pch)
    * [6.58 Patch](http://aminet.net/package/dev/c/sc658pch)
    * [SAS/C Y2K Patch](http://aminet.net/package/dev/c/SASC_Y2k_patch)
    * [Patches alternative URLs](https://www.warped.com/amiga/)

## Documentation

* SAS/C
  * [SAS/C User's Guide, Volume 1](https://archive.org/details/sasc-650-vol1/mode/2up)
  * [SAS/C User's Guide, Volume 2](https://archive.org/details/sasc-650-vol2/mode/2up)
  * [Amiga SAS/C 6.5 Library Reference](https://archive.org/details/sasc-65-lib/mode/2up)
* AmigaOS
  * [Elowar's Amiga Developer CD v2.1 (OS 3.5)](http://amigadev.elowar.com/)
  * [Elowar's ADCD_2.1/Includes and Autodocs](http://amigadev.elowar.com/read/ADCD_2.1/Includes_and_Autodocs_2._guide/node000E.html)
  * [Amiga Developer CD at Vesalia online store](https://www.vesalia.de/e_developer2.htm)

## Debugging

See : [[debugging-on-amigaos]]
See : [[winuae-dma-debugging]]

### SAS/C Debugger

SAS/C debugger is known as **Codeprobe**.

**Start Codeprobe from an Amigashell prompt**
```
cd my_project
cpr -startup main.exe 
```

**Set a breakpoint from Codeprobe prompt**<br>
To set a brealpoint in the function `game_update` at line 650:
```
break game_update 650
```

**Start the execution**
```
go
```