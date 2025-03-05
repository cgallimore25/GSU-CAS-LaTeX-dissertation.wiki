[![Visual Studio Code](https://img.shields.io/badge/Visual%20Studio%20Code-0078d7.svg?style=for-the-badge&logo=visual-studio-code&logoColor=white)](https://code.visualstudio.com/download)

Install VS Code using the link in the badge above.

Alternatively, if you are GSU student/faculty/staff, the Software Center for GSU networked machines also supplies VS Code — while it is ultimately open-source, sometimes it's best to go through the Software Center when available.

All software here should be added to your `PATH` environment variables, which allows you to run programs at the command line from any directory under your User folder (e.g. `C:/Users/<myName>/`, for a Windows machine).

Visit these links to learn how to add programs to your `PATH` environment variables [[Windows](https://www.computerhope.com/issues/ch000549.htm) | [MacOS](https://techpp.com/2021/09/08/set-path-variable-in-macos-guide/)]

From the official [VS Code Windows setup](https://code.visualstudio.com/docs/setup/windows) documentation:

>By default, VS Code is installed under `C:\Users\{Username}\AppData\Local\Programs\Microsoft VS Code`.
>
> ***Windows Tip***
>
> Setup adds Visual Studio Code to your `%PATH%` environment variable, to let you type `code .` in the console to open VS Code on that folder.
> You need to restart your console after the installation for the change to the `%PATH%` environmental variable to take effect.
>
>| Setup Type | Description  |
>| :--------------: | ------ |
>| User | Does not require administrator privileges to run, as the location is under your user Local AppData (`LOCALAPPDATA`) folder. Since it requires no elevation, the user setup is able to provide a smoother background update experience. This is the preferred way to install VS Code on Windows. ***Note:*** When running VS Code as Administrator in a user setup installation, updates are disabled. |
>| System | Requires elevation to administrator privileges to run and places the installation under the system's `Program Files`. The in-product update flow also requires elevation, making it less streamlined than the user setup. On the other hand, installing VS Code using the system setup means that it is available to all users in the system.  |

See a comparable set of instructions tailored to [Mac OS](https://code.visualstudio.com/docs/setup/mac)

## Recommended:

[![Git](https://img.shields.io/badge/git-%23F05033.svg?style=for-the-badge&logo=git&logoColor=white)](https://git-scm.com/downloads)

If version control is of interest to you (i.e. Git), now would be the time to install it at the linked badge above.
I specify this **after** VS code installation because you can then make VS Code your default editor during Git install, if you like having a consolidated editing environment.

---

[← Step 0: Template Download](Step-0-Template-Download) | [Installation Procedure](Installation-Procedure) | [Step 2: Install Perl →](Step-2-Install-Perl)
