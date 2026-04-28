As mentioned in [Step 0](Step-0-Template-Download), we now turn back to the directory where you extracted this template to.
This step runs a useful terminal command that installs remaining dependencies listed in `requirements.txt`, which aren't supplied by our [Styles](https://github.com/cgallimore25/GSU-CAS-LaTeX-dissertation/tree/main/Styles) subdirectory.

***NOTE:***

- If you installed a larger TeX Live distribution, you may not need the below commands.
Though running them won't do any harm.
- If you went with the compact TinyTex distribution, then you *will* need the below commands.

## Windows

Pull up your `cmd` terminal, and navigate to your extracted template directory.
For example, on a Windows machine (may autocomplete with backslashes) and if you're inside of your user folder (`C:/Users/<myName>`)

```cmd
cd Documents/<your-template-dir>
```

Then run the below terminal command from inside the extracted template project directory.
This installs other standalone package requirements:

```cmd
for /f "delims=" %i in (requirements.txt) do tlmgr install %i
```

The comparable operation in Powershell is:

```powershell
Get-Content requirements.txt | ForEach-Object { tlmgr install $_ } 
```

or in more explicit long-form:

```powershell
foreach ($pkg in Get-Content requirements.txt) { tlmgr install $pkg }
```

## MacOS/Linux

For MacOS/Linux, you can try these `bash` commands from the project dir:

```bash
while read package; do
    tlmgr install "$package"
done < requirements.txt
```

Or for loop:

```bash
for package in $(cat requirements.txt); do
    tlmgr install "$package"
done
```

---

[← Step 3: Install LaTeX](Step-3-Install-LaTeX) | [Installation Procedure](Installation-Procedure) | [Step 5: LaTeX Workshop →](Step-5-LaTeX-Workshop)
