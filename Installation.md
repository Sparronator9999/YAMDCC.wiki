## Windows

Go to [GitHub releases](https://github.com/Sparronator9999/YAMDCC/releases) and
download a copy of YAMDCC if you haven't already.

You can also [build YAMDCC](https://github.com/Sparronator9999/YAMDCC/wiki/Building)
yourself or download pre-built binaries from [GitHub Actions](https://github.com/Sparronator9999/YAMDCC/actions)
or [nightly.link](https://nightly.link/Sparronator9999/YAMDCC/workflows/build/main?preview)
if you want to test the latest changes before they're published.

Once you've downloaded or built YAMDCC, copy the whole directory to somewhere where you're unlikely
to delete it (e.g. Program Files).

Now run `YAMDCC.exe`.

(Do NOT run `yamdccsvc.exe` directly! This is the background service that gets installed in the next step)

You should be greeted with a window similar to this:

![Dialog asking to install the YAMDCC service](Media/YAMDCC-ServiceInstall.png)

Click `Yes` here. This will install the YAMDCC service (responsible for keeping your fan profile
up to date) to your computer and set it to start automatically.

The main interface will now appear, assuming everything went right:

![The "Fan control" interface of YAMDCC. All of the options are greyed out](Media/YAMDCC-FanControlTab-NoConf.png)

If you got this far, great! You have successfully installed YAMDCC. Proceed
[here](https://github.com/Sparronator9999/YAMDCC/wiki/Configuration) for
configuration options.
