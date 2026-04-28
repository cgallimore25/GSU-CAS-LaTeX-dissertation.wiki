[![LaTeX](https://img.shields.io/badge/latex-%23008080.svg?style=for-the-badge&logo=latex&logoColor=white)](https://www.tug.org/texlive/)

This step may take anywhere from 10 minutes to a few hours, depending on which LaTeX installation method you landed on in [determining the distribution for you](The-Right-Distribution).
For a local LaTeX distribution, the table below summarizes OS-specific suggestions.

| Operating System | Windows  | MacOS   |  Linux  |
| :--------------: | :------: | :-----: | :-----: |
| TeX distribution | [TeX Live](https://www.tug.org/texlive/) *or* [TinyTex](https://yihui.org/tinytex/#installation) | [TinyTex](https://yihui.org/tinytex/#installation) *or* [MacTeX](https://www.tug.org/mactex/mactex-download.html) |  [TinyTex](https://yihui.org/tinytex/#installation)

For a lean distribution (~420 MB), go with TinyTex, linked in [Option 2](The-Right-Distribution#option-2):

- Downloading the `install-bin-windows.bat` referenced in their docs (for Windows) to the basic `Downloads` directory then double-clicking will automatically create a the TinyTex install directory in `User/AppData/Roaming` **and** add it to the user `PATH` (bearing in mind you may not have admin rights).
Follow the respective steps in their linked docs for Mac or Linux.

- If your university machine's firewall prevents you from running Windows `.bat` files, you can install from executable with a single line of powershell, which uses the April 2026 release from [TinyTex releases](https://github.com/rstudio/tinytex-releases/releases)

    ```powershell
    $dest="$env:APPDATA\"; New-Item -ItemType Directory -Force -Path $dest | Out-Null; curl.exe -L https://github.com/rstudio/tinytex-releases/releases/download/v2026.04/TinyTeX-1-windows-v2026.04.exe -o "$dest\install.exe"; Push-Location $dest; Start-Process ".\install.exe"
    ```

- **NOTE** that this will install in the `AppData/Roaming` directory which TinyTeX defaults to, though you could just as easily specify a special folder directly under your User with `$dest="$env:USERPROFILE\tinytex-test-env"` or change the GitHub url to point to any build you'd like.

For a larger distribution, see the TeX Live options linked in the LaTeX badge above:

- Distributions installed this way, however, will ***NOT*** automatically be added to the `PATH`, so their binaries (typically inside of `C:/Users/<myName>/texlive/2024/bin/windows`) ***must*** also be added using the Windows/Mac specific methods from [Step 1](Step-1-Install-VS-Code)

***NOTE:***

- TeX Live is the **strongly recommended** [LaTeX distribution](https://github.com/James-Yu/latex-workshop/wiki/Install) by developers of the VS Code LaTeX Workshop extension, and all of the links here provide TeX Live dists. If you *really* want to use MiKTeX, I leave that up to you.

## Verifying `PATH` accessibility

### Echoing your `PATH`

To verify your distribution is on the path after installation, you can search `cmd` in the Windows Search bar, then run:

```cmd
echo %PATH%
```

or in PowerShell:

```powershell
$env:Path -split ';'
```

For MacOS/Linux terminal:

```bash
echo $PATH
```

### Locating `tlmgr`

You can also verify by assessing the location of `tlmgr`, which in Windows `cmd` terminal can be accomplished with:

```cmd
where tlmgr
```

or PowerShell:

```powershell
Get-Command tlmgr | Select-Object Source
```

### Additional `tlmgr` operations

The below `tlmgr` commands (specific to TeX Live) are common across all OS, and are also worth knowing for:

1. Verifying `tlmgr` is available on the `PATH`, and
2. Later package management when using LaTeX.

| Function              |       Command            |
| :-------------------: | :----------------------: |
|`tlmgr` accessibility  |    `tlmgr --version`     |
| package installation  | `tlmgr install package`  |
| package location      |  `kpsewhich package.sty` |
| package update        |   `tlmgr update --all`   |
| manager update        |   `tlmgr update --self`  |

---

[← Step 2: Install Perl](Step-2-Install-Perl) | [Installation Procedure](Installation-Procedure) | [Step 4: Required Packages →](Step-4-Required-Packages)
