The below sections discuss the contents of this dissertation template repository

## Class and package files

The `gsudiss.cls` class file defines macros and commands to structure different page types (e.g. the abstract, table of contents, figure, table, and abbreviation lists) programmtically, automating the format of your document. Both class `.cls` and pre-supplied style `.sty` files (i.e. "packages") are located in the [Styles](https://github.com/cgallimore25/GSU-CAS-LaTeX-dissertation/tree/main/Styles) subdirectory of this template.

## Settings

The `settings.json` file in [.vscode](https://github.com/cgallimore25/GSU-CAS-LaTeX-dissertation/tree/main/.vscode) defines the VS code settings you'd like to use.
May be helpful to review official [documentation](https://code.visualstudio.com/docs/getstarted/settings#_settings-file-locations).
This file is intended to be project-specific, and a ***wide*** variety of LaTeX Workshop [compilation](https://github.com/James-Yu/LaTeX-Workshop/wiki/Compile) rules and recipes can be defined here.

The provided settings are rather minimalist, explicitly defining the citation backend and build recipe (`biblatex`, and `latexmk`, respectively), as well as some auto-cleaning of auxiliary files and "synctex" for snapping PDF interactions to location in code, and vice versa from code to PDF.
These interactions are described in more detail in [Viewing & SyncTeX](Viewing-&-SyncTeX).

## Directories

The core design of this repository is as a [multi-file project](https://github.com/James-Yu/LaTeX-Workshop/wiki/Compile#multi-file-projects), where individual Chapters have their own [directory](https://github.com/cgallimore25/GSU-CAS-LaTeX-dissertation/tree/main/Chapters), and each section has its own `.tex` file which are incorporated in the master chapter file (e.g. `Chapter_XX.tex`) using `\subfile{}` commands.

This hierarchy can be visualized as follows:

```text
Root/
├── backmatter.tex
├── bibliography.bib
├── frontmatter.tex
├── main.tex                      % Main document
├── usercommands.tex
├── Chapters/                     % Chapter folders
│   ├── appendices
│   ├── ch_01
│       ├── Chapter_01.tex        % master Chapter file
│       ├── ch01-intro.tex        % individual sections, included in master file
│       ├── ...
│       └── ch01-conclusion.tex   
│   ├── ch_02
│   └── ch_03
├── Frontmatter/                  % Frontmatter pages
│   ├── abbreviations.tex
│   ├── abstract.tex
│   ├── acknowledgements.tex
│   ├── dedication.tex
│   └── preface.tex
├── Plots/                        % Figures & diagrams
│   ├── figure1-1.pdf             % files of any image format (png, jpeg, etc)
│   ├── figure1-2.pdf
│   └── etc.
├── Styles/                       % GSU class & LaTeX package files
│   ├── gsudiss.cls
│   ├── <latex-package.sty>
│   └── etc.
└── Tables/                       % Tables directory
│   ├── table1-1.tex              % code for LaTeX tables
│   ├── table2-1.tex
    └── etc.
```

Structuring the project in this way confers a few advantages, namely:

1. The ability to work on and view specific sections in isolation without compiling/viewing the entire document — enabled by the `subfiles` package.
2. The ability to version control (edit, commit, and push) individual section files separately, giving them their own history — enabled by `git`.

This design is favorable for liberal use of git `branches`, allowing you to keep track of different "states" of the work.
While the `main` (or `master`) branch of your repository should always have the most current, "ready to publish" state, creation of separate `branches` allow you to prepare other versions (e.g. `advisor-edits`, or `journal-submission`) that you can maintain and develop in isolation without affecting the main body of work.

---

[← Step 5: LaTeX Workshop](Step-5-LaTeX-Workshop) | [Citation Style →](Citation-Style)
