## Downloading the source code

Clone the repository using [git](https://git-scm.com/download/win): `git clone https://github.com/Sparronator9999/YAMDCC.git`.

You can also download the latest source code from GitHub by clicking the green `<> Code` button, then `Download ZIP`.

## Building on Windows

### Installing Visual Studio and dependencies

Download and install [Visual Studio 2022](https://visualstudio.microsoft.com/downloads/)
(the Community version should be fine) from Microsoft's website.

When the installer presents you with a workload selection, select `.NET Desktop Development` (red),
then make sure `.NET Framework 4.8 development tools` is selected (green):

![Screenshot of the Visual Studio installer, showing which dependencies to install](Media/VS-Deps.png)

Whether the other optional dependencies are checked or not should not matter for building YAMDCC.

### Building YAMDCC

Once everything finishes installing, open `YAMDCC.sln` (from the downloaded Git repository) in Visual Studio by double-clicking it.

To build and run YAMDCC, select `YAMDCC.ConfigEditor` from the list of startup projects (red in screenshot), then click the green "play" button at the top (green):

![Cropped screenshot of Visual Studio, showing which buttons to press to build and run YAMDCC](Media/VS-RunProject.png)

To just build YAMDCC (without running it), right click on the *solution* (called `Solution 'YAMDCC'` in Visual Studio), then click `Build solution`:

![Cropped screenshot of Visual Studio, showing how to build all of YAMDCC](Media/VS-BuildSolution.png)

In both cases, your output will be located at `YAMDCC.GUI\bin\Debug\`.

### Installing the YAMDCC service

First, make sure you haven't installed or run YAMDCC from anywhere else. If you did, either uninstall it (if you installed from an installer), or run the config editor from the other location, then navigate to `Options` > `Uninstall service and exit`, click `Yes`, then `No` on the second message box (unless you want to reset your installation).

Then, run `ConfigEditor.exe` from your build folder. You can also click the green "play" button in Visual Studio and accept the UAC prompt that appears to debug the Config Editor.

You should be greeted with a window similar to this:

![Dialog asking to install the YAMDCC service](Media/YAMDCC-ServiceInstall.png)

Click `Yes` here. This will install the YAMDCC service (responsible for keeping your fan profile
up to date) to your computer and set it to start automatically.

The main interface will now appear:

![The "Fan control" interface of the YAMDCC config editor. All of the options are greyed out](Media/YAMDCC-FanControlTab-NoConf.png)

and you can proceed to [[configuring YAMDCC|Configuration]].

## Building on Linux

Linux is not currently supported by YAMDCC.
