# machine setup

## windows

- need to be using Windows 10
    - download Windows 10 from <https://www.microsoft.com/en-us/software-download/windows10>
    - select download tool and proceed to ISO file
    - install Windows 10, clean or upgrade
- navigate to Settings, select Windows Insider Program, choose Slow Ring (register, if needed)
- navigate to Settings, check for latest Updates (download, install, restart if needed)
- navigate to Settings, open Windows Features On/Off, activate Virtual Machine Platform and Windows Subsystem Linux
- restart your machine
- verify Windows Build OS Info is at least 19041 or greater
- download Ubuntu from the Microsoft Store (just Ubuntu)
- launch powershell in admin mode
    - run command --> wsl --help (verify that flag --set-default-version)
    - run command --> wsl --set-default-version 2
- launch Ubuntu and fill out your name and password (no whitespace, all lowercase)
    - run command --> sudo apt update
    - run command --> sudo apt upgrade -y
- download/install Windows Terminal (Microsoft Store)
    - under Settings, change default to WSL
- download/install Visual Studio Code <https://code.visualstudio.com/> (stable version)
    - install Remote WSL extension by Microsoft
    - install C# extension by Microsoft
- download/install .NET Core <https://dot.net/> (lts version)
- download/install Docker Engine (edge version)
    - during installation, select WSL2 Backend
    - use Linux Containers
    - under Settings --> Resources, select Ubuntu as the environment

## linux

- launch Windows Terminal (Ubuntu), download/install Homebrew for WSL
    - run command --> sudo apt install -y build-essentials curl file git (before install Homebrew)
    - run post-install commands for Ubuntu
- using Homebrew,
    - run command --> brew install docker
- download/install .NET Core <https://dot.net/> (lts version)
    - follow the instructions for Ubuntu 18.04

## resources
- https://docs.microsoft.com/en-us/dotnet/csharp/
- https://www.robmiles.com/c-yellow-book/
- https://csharpindepth.com/
- https://www.amazon.com/Mark-Michaelis/e/B001IOFCFA/ref=dp_byline_cont_book_1
- https://channel9.msdn.com/Series/Programming-in-C-Jump-Start
- https://www.pluralsight.com/search?categories=course&q=C#

