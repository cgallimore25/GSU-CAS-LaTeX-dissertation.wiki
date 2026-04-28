This guide walks through the complete setup process for working on the GSU CAS LaTeX dissertation template in VS Code.

The most essential, key ingredients for working on a LaTeX project are:

1. Having a LaTeX distribution
2. Making that distribution accessible from anywhere on your computer (through `PATH` environment variables)
3. (Specific to this repository) Having Perl installed, allowing you to compile your document at the command line from inside the root of your project, e.g.

```powershell
latexmk -pdf main.tex
```

Each step is detailed in its own dedicated page for clarity, linked below.

## Overview of Steps

1. [Template Download](Step-0-Template-Download)
   - Getting the template files from our repository

2. [Install VS Code](Step-1-Install-VS-Code)
   - Setting up your primary editing environment

3. [Install Perl](Step-2-Install-Perl)
   - What to do *with* or *without* admin rights

4. [Install LaTeX](Step-3-Install-LaTeX)
   - Verifying installation and path accessibility

5. [Required Packages](Step-4-Required-Packages)
   - Bash scripting required package installations

6. [LaTeX Workshop Setup](Step-5-LaTeX-Workshop)
   - Configure the extension that runs LaTeX

---

[← The Right Distribution](The-Right-Distribution) | [Step 0: Template Download →](Step-0-Template-Download)
