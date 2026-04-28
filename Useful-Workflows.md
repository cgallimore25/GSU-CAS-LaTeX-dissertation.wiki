The below sections document some really useful tips and tricks for optimizing efficiency with this approach to writing.

## Create VS Code template for Chapter sections

I've found that creating new section files can be a little tedious, involving a lot of copying, pasting, and excessive clicks for compatibility with the `subfiles` package (e.g. the `\documentclass{}` reference).
Here's a great routine that allows you to create new dissertation section files with requisite `subfiles` pkg lines in just a few clicks.

### Create a LaTeX source `.tex` template with "File Templates"

First, install the `File Templates` extension by Bruno Paz in VS Code:

1. Open Extensions panel (`Ctrl+Shift+X` or <kbd>&#8984;</kbd>`+Shift+X` on Mac)
2. Search and install for "File Templates" by Bruno Paz

Next, create a new LaTeX source file:

1. `File > New Text File`
2. `File > Save As > Save as type: > LaTeX`
3. Paste in the below lines

```latex
\documentclass[../../main.tex]{subfiles}  % Two levels up to main.tex
\begin{document}



\end{document}
```

You can now name this template something like `diss-section`, which can be opened using this "File Templates" extension by right-clicking on the target subfolder you want this to reside in and selecting `New File from template`.

## Set-up VS Code snippets

An alternative way of achieving the above would be to use a VS Code snippet `.code-snippets` file.
Code snippets can be global, or scoped locally in a project-specific way by inserting the file in your `.vscode/` folder at the root of your project.
This really cool feature allows you to create your own shortcuts that essentially auto-fill tedious lines you find yourself typing often.

> ***NOTE:*** As of April 2026, `v4.0.0`, a `.code-snippets` file should already be deployed with this repository, though I leave the below steps in place for general reference.

Setting up a code snippet:

1. In VS Code, go to `File > Preferences > Configure Snippets`, or alternatively the shortcut `Ctrl+Shift+P` > `Snippets: Configure Snippets`
2. Select `New Global Snippets file...`, or in the case of a project-specific snippet, `New Snippets file for <project>...`.
3. I recommend putting all of your snippets scoped to the same language (e.g. `latex`) in the same file, which you can name something like `diss-latex` (this should already exist in your repository)
4. VS Code will create a `.code-snippets` file with some example code

Replace the content with:

```json
{
    "New LaTeX Section": {
        "scope": "latex",
        "prefix": "your-cmd-name",
        "body": [
            "\\documentclass[../../main.tex]{subfiles}",
            "\\begin{document}",
            "",
            "$0",
            "",
            "\\end{document}"
        ],
        "description": "Create new section subfile"
    }
}
```

where `"prefix": "your-cmd-name"` is the name that you want to type when populating your template (e.g. `diss-section`).

To use it:

1. Create a new file in whatever chapter directory you want using the `File Templates` right-click functionality, and give it whatever name you want (e.g. `chxx-section`)
2. Type `your-cmd-name` and hit Tab

Now you have a way to rapidly create new sections without having to go through all of the manual selection processes or insertion of redundant code.

### Other uses for global snippets

You can extend this approach to alias an unlimited number of tedious operations, obviating the need to remember complex syntax used by individual packages.

For example, the `siunitx` package is used by this LaTeX template to properly typeset SI units.
One formulation I often use abstracts away the syntax that defines ranges used in experimental conditions (e.g. 10-20 degrees C)

Opening your `diss-latex.code-snippets` file, the same as above, you can add:

```json
"Hyphenated Single Unit Quantity Range": {
    "scope": "latex",
    "prefix": "qrh",
    "body": [
        "\\qtyrange[range-units=single,range-phrase=-]{${1}}{${2}}{${3}}$0"
    ],
    "description": "Create a quantity range with single units display and hyphen separator"
}
```

after placing a comma following the curly brace which closes your `New LaTeX Section` snippet (but inside of the curly braces on the first and last line).

> ***NOTE:*** This specific snippet should already be present in your project.

You can now type `qrh` and tab complete, which produces code for defining quantity ranges, and simply input your 2 values and the units as the 3 arguments (tabbing through each).

### Snippets that come by default

The LaTeX Workshop extension provides a variety of simple [Snippets](https://github.com/James-Yu/latex-workshop/wiki/Snippets), that they detail in their Wiki.
Here's another resource to a separate repository specifically dedicated to VS Code [LaTeX snippets](https://github.com/Einlar/latex_snippets).

## File cleaning after individual section compilations

Compiling individual sections is a compelling feature of the `subfiles` package that allows you to narrow your focus on one specific Chapter section, rather than compiling the entire dissertation document after small edits.

This, however, results in auxiliary files that you don't want to track with `git`, which will be missed by the default file cleaning routines specified here.

One useful utility command for keeping your Chapters directory clean of compilation artifacts is to run the below snippet in your VS Code integrated powershell terminal (you'll know your terminal is powershell by navigating over to "Terminal" in the debug console at the very bottom, and seeing `PS` beside your project's absolute path)

```powershell
gci .\Chapters -r *.tex | % { pushd $_.Directory; latexmk -C $_; popd }
```

***NOTE:***

- The above powershell command is for windows.
I don't know the equivalent in MacOS or Linux.

---

[← Git Guides](Git-Guides) | [Viewing & SyncTeX →](Viewing-&-SyncTeX)
