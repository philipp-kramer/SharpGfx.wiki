# Installation Guide

Dotnet and a dotnet development environment installation is probably not for granted under Linux. Do something like the following steps.
If you use SharpGfx.OpenGL.OpenTK and you should be able to use it under Linux without any special installation procedure, just as under Windows. Alternatively you can use SharpGfx.OpenGL.Native; in which case you need to perform something like the following setup procedure.

Tested with Debian 11 & KDE Plasma.

## Installation of dotnet 7

Follow the instructions on 
https://docs.microsoft.com/en-us/dotnet/core/install/linux?WT.mc_id=dotnet-35129-website 
or run the following commands in a terminal using administrative rights

    wget https://packages.microsoft.com/config/debian/11/packages-microsoft-prod.deb -O packages-microsoft-prod.deb
    dpkg -i packages-microsoft-prod.deb
    apt-get update
    apt-get install -y dotnet-sdk-7.0

## Installation of Visual Studio Code

Follow the instructions on https://code.visualstudio.com/. Inside VS Code install the C# extension from Microsoft, you will also need to create launch and tasks configurations for a comfortable development experience.

## Basic Installation Test

* Create a test folder and run the following commands to create and build a test project in the terminal.

        dotnet new console
        dotnet restore
        dotnet build
        dotnet run

* Open it in VS Code using the following command.

        code .


## Installation of SharpGfx:

* Run `apt-get install -y libglfw3-dev` in the terminal to add the necessary OpenGL dependencies.
* Run `dotnet add package SharpGfx.OpenGL.OpenTK` in the terminal to add the SharpGfx packages.
* Replace the `Program.cs` contents with the C# code of the First Steps page and build it.

### _In case OpenTK should not run under Linux_

* Run `dotnet add package SharpGfx.OpenGL.Native` in the terminal to add the SharpGfx packages.
* Go to the `bin/Debug/net7.0` folder, create a sub-folder x64 and put the OpenGL.dll ([pre-built](/philipp-kramer/SharpGfx/tree/main/SharpGfx.OpenGL/Linux_x64)) file into it (the next section instructs how to build it).
* Run the test program pressing F5, it should open a window showing a triangle.

### _In case of using the native-gl-package, instructions to build OpenGL.dll yourself_

* Get VS Code and install it, if not done so already. Within VS Code, activate the C++ extension from Microsoft. Install a C++ compiler if not available.
* Run `apt-get install -y mesa-utils libglfw3-dev` in the terminal.
* Create a local project folder and copy the .cpp and .h source files from [this folder](/philipp-kramer/SharpGfx/tree/main/OpenGL/src) into it. Open this folder in VS Code.
* Go to https://glad.dav1d.de/ and generate glad files selecting OpenGL version 4.5. Put `glad.c` next in the project folder. Put the glad include folder containing the subfolders glad and KHR in the project folder. 
* Create a `.vscode` folder and move the `tasks.json` file into it. 
* Open the `.cpp` file and build the project with the menu Terminal / Run Build Task…
* Rename the file to `OpenGL.dll`.
