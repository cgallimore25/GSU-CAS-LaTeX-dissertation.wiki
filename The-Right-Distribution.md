# Determining the right distribution for you

There are a few options available for using LaTeX, and they ultimately depend on constraints and/or priorities that are specific to you.

Factors worth considering:

- Portability
- Available storage
- Version control (VC) compatibility
- Complexity

[Option 1](#option-1) details installation of a ***full*** TeX Live distribution — this approach requires more available storage (on the order of gigabytes), but maximizes control. 
You can also install smaller TeX distributions in this way, but not as compact as the option immediately below.

[Option 2](#option-2) details installation of a ***lean*** TeX Live distribution — this approach is a good middle ground, including only the base packages needed to run this template (~650 megabytes), but with the caveat that packages you decide to use when customizing your document will have to be added and managed on your own.

[Option 3](#option-3) details ***cloud-based*** usage of LaTeX with Overleaf — this approach has the easiest and most intuitive barrier to entry, obviating the need to install any LaTeX distribution on your local machine, but with the caveat that it requires an internet connection and greatly hinders version control compatibility.

The table below summarizes where these options rank on the above factors.

<table style="width: 50%">
  <tr>
    <th style="width: 20%; text-align: center; padding: 10px">Distribution</th>
    <th style="width: 20%; text-align: center; padding: 10px">Portability</th>
    <th style="width: 20%; text-align: center; padding: 10px">Storage</th>
    <th style="width: 20%; text-align: center; padding: 10px">Version control</th>
    <th style="width: 20%; text-align: center; padding: 10px">Complexity</th>
  </tr>
  <tr>
    <td style="text-align: center; padding: 10px">Option 1</td>
    <td style="background-color: #98FB98; color: black; text-align: center; padding: 10px">Most</td>
    <td style="background-color: #FFB6C6; color: black; text-align: center; padding: 10px">Most</td>
    <td style="background-color: #98FB98; color: black; text-align: center; padding: 10px">Most</td>
    <td style="background-color: #FFD700; color: black; text-align: center; padding: 10px">Moderate</td>
  </tr>
  <tr>
    <td style="text-align: center; padding: 10px">Option 2</td>
    <td style="background-color: #98FB98; color: black; text-align: center; padding: 10px">Most</td>
    <td style="background-color: #FFD700; color: black; text-align: center; padding: 10px">Moderate</td>
    <td style="background-color: #98FB98; color: black; text-align: center; padding: 10px">Most</td>
    <td style="background-color: #FFB6C6; color: black; text-align: center; padding: 10px">Most</td>
  </tr>
  <tr>
    <td style="text-align: center; padding: 10px">Option 3</td>
    <td style="background-color: #FFB6C6; color: black; text-align: center; padding: 10px">Least</td>
    <td style="background-color: #98FB98; color: black; text-align: center; padding: 10px">Least</td>
    <td style="background-color: #FFB6C6; color: black; text-align: center; padding: 10px">Least</td>
    <td style="background-color: #98FB98; color: black; text-align: center; padding: 10px">Least</td>
  </tr>
</table>

***Major takeaway***: If local, offline, portable work and version control are important factors for you, use a local installation of a LaTeX distribution (Options 1 or 2)

## Option 1:

If distribution size is no concern for you, install the TeX Live full distribution (~9 GB). It will take a while, but it comes with ***everything***, meaning you have it all on your local machine.

This gives you:

1. The easiest configuration for adding new packages to your document whenever you want
2. The most portability to work completely offline, and
3. The full range of local and remote version control capabilities (e.g. branching) with Git

You pay for that level of control with computer memory. And the LaTeX badge in the [installation procedure](Installation-Procedure) below will take you to this option.

## Option 2:

If you need to be conservative with your computer's storage space (we've all hammered out a thesis on a 5-year old laptop on its last legs), then I recommend installing [TinyTex](https://yihui.org/tinytex/), compatible with Mac, Windows, and Linux.
I include a procedure for a *very* lean distribution (~650 MB).

You pay for this compactness with more complexity, and will at some point or another need to become comfortable using only one command in the terminal — `tlmgr` — to install missing pieces if and when you begin to customize your dissertation by including more packages.

I provide a `required_packages.txt` file and some suggested installation routines (see [Step 4](Step-4-Required-Packages) of the Installation Procedure).
This, also being a local installation, is compatible with full Git functionality.

## Option 3:

If version control and mobility are not important to you, and you're looking for a user-friendly, cloud-based LaTeX alternative that you can easily collaborate with colleagues on real-time (with internet), this set-up should be fully compatible with Overleaf.
Just move all files from the [Styles](/Styles/) directory to the main project directory where `main.tex` is.

***Drawbacks:***
You forfeit autonomy when you opt for cloud-based over local.

- Git integration through Overleaf directly requires a premium subscription.
You may be able to version control locally using command line Git without an Overleaf subscription, but I have not pursued this avenue. 
- You will only be able to work on this document with an internet connection.
If Overleaf's servers are down, you cannot write.
