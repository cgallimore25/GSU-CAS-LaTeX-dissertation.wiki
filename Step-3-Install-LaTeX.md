[![LaTeX](https://img.shields.io/badge/latex-%23008080.svg?style=for-the-badge&logo=latex&logoColor=white)](https://www.tug.org/texlive/)

This step may take anywhere from 30 minutes to a few hours, depending on which LaTeX installation method you landed on in [determining the distribution for you](The-Right-Distribution).
For a local LaTeX distribution, the table below summarizes OS-specific suggestions.

| Operating System | Windows  | MacOS   |  Linux  |
| :--------------: | :------: | :-----: | :-----: |
| TeX distribution | [TeX Live](https://www.tug.org/texlive/) *or* [TinyTex](https://yihui.org/tinytex/) | [TinyTex](https://yihui.org/tinytex/) *or* [MacTeX](https://www.tug.org/mactex/mactex-download.html) |  [TinyTex](https://yihui.org/tinytex/)

For a lean distribution (~650 MB), go with TinyTex, linked in [Option 2](The-Right-Distribution#option-2):

- Downloading the `install-bin-windows.bat` referenced in their docs (for Windows) to the basic `Downloads` directory then double-clicking will automatically create a the TinyTex install directory in `User/AppData/Roaming` **and** add it to the user `PATH` (bearing in mind you may not have admin rights).
Follow the respective steps in their linked docs for Mac or Linux.

For a larger distribution, see the TeX Live options linked in the LaTeX badge above:

- Distributions installed this way, however, will ***NOT*** automatically be added to the `PATH`, so their binaries (typically inside of `C:/Users/<myName>/texlive/2024/bin/windows`) ***must*** also be added using the Windows/Mac specific methods from [Step 1](Step-1-Install-VS-Code)

***NOTE:***

- TeX Live is the **strongly recommended** [LaTeX distribution](https://github.com/James-Yu/latex-workshop/wiki/Install) by developers of the VS Code LaTeX Workshop extension, and all of the links here provide TeX Live dists. If you *really* want to use MiKTeX, I leave that up to you.

## Verifying `PATH` accessibility

To verify your distribution is on the path after installation, you can search `cmd` in the Windows Search bar, then run:

```cmd
echo %PATH%
```

or in a MacOS/Linux terminal:

```bash
echo $PATH
```

The below `tlmgr` commands (specific to TeX Live) are common across all OS, and are also worth knowing for:

1. Verifying `tlmgr` is available on the `PATH`, and
2. Later package management when using LaTeX.

| Function              |       Command            |
| :-------------------: | :----------------------: |
|`tlmgr` accessibility  |    `tlmgr --version`     |
| package installation  | `tlmgr install package` |
| package location      |  `kpsewhich package.sty` |
| package update        |   `tlmgr update --all`   |
| manager update        |   `tlmgr update --self`  |

---

[← Step 2: Install Perl](Step-2-Install-Perl) | [Installation Procedure](Installation-Procedure) | [Step 4: Required Packages →](Step-4-Required-Packages)
