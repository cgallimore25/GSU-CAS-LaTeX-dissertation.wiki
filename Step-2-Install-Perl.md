[![Perl](https://img.shields.io/badge/perl-%2339457E.svg?style=for-the-badge&logo=perl&logoColor=white)](https://strawberryperl.com/)

Perl is a useful scripting language that you'll never have to use here explicitly.
The reason for installing it is this template (as I've configured it) specifies `latexmk` as the document compilation mechanism, which itself is a Perl script.
The above badge links to a "Strawberry Perl" installation for Windows.

***NOTE:***

- Mac OS users may already have Perl installed by default — open a terminal using `Cmd+Space` > type "terminal" > run `perl -v` to check for this

For Windows users, the decision table below indicates which Strawberry Perl installer you should use depending on your admin rights status:

| Admin Rights   | Yes     | No |
| :----------:   | :------: | :-----: |
| Perl Installer | MSI *or* Portable zip | Portable zip    |

For windows, if you ***have*** admin rights, you can use either the MSI installer — if you want it to be available to ***any*** User on the system — or the Portable installer for a custom directory that will be specific to ***your*** User.

***NOTE:***

- Installing to your *system* (MSI) will automatically add the variables to the `PATH`.

If you ***don't*** have admin rights on your computer, select the Portable zip installer in the Strawberry Perl badge link above and extract it to a new folder in your user directory (e.g. `C:/Users/<myName>/strawberry/`).

Add the following Perl directories (these will depend on your installer method)

1. `C:/Users/<myName>/strawberry/perl/bin`
2. `C:/Users/<myName>/strawberry/perl/site/bin`, and
3. `C:/Users/<myName>/strawberry/c/bin`

to your `PATH` by editing environment variables for your user account, as linked in [Step 1](Step-1-Install-VS-Code)

---

[← Step 1: Install VS Code](Step-1-Install-VS-Code) | [Installation Procedure](Installation-Procedure) | [Step 3: Install LaTeX →](Step-3-Install-LaTeX)
