If you've worked with LaTeX before, you know that citation formatting can be one of the largest, most painful hurdles.
Fortunately, you only have to solve it once. And here, it already is.

## Default

The default style implemented here is superscripted citations using the Springer Nature style (`biblatex`, with `biber` backend), where article titles follow sentence casing.
This choice was a personal preference based on the style's compactness (and the fact that it doesn't seem to be strictly specified by CAS in Neuroscience dissertations I've seen).

Citation style can be changed by modifying the arguments to `\usepackage[...]{biblatex}` in `main.tex`.
This part will take some research — there is no "one size fits all" procedure for getting the citation style you want.
You may have to change the citation backend, you may have to download alternative `.bst` files.
YMMV.
The important thing is that you land on something that meets your requirements and it compiles correctly.

## Generating the .bib file

I recommend creating your bibliography in [Zotero](https://www.zotero.org/), an open-source reference manager (also available in GSU's Software Center), using the [Better BibTeX](https://github.com/retorquere/zotero-better-bibtex) (BBT) for Zotero plugin.
This extension is better optimized for text-based toolchains such as LaTeX and Markdown by generating more informative citation keys.

> ***NOTE:*** As of April 2026, Zotero is on the beta of [version 9](https://www.zotero.org/download/), and more recent [Better BibTeX releases](https://github.com/retorquere/zotero-better-bibtex/releases) are now compatible with updated versions of Zotero.

---

[← Document Structure](Document-Structure) | [Git Guides →](Git-Guides)
