## Windows

At the time of writing, there is currently no release of YAMDCC.

You will have to [build the program from source](https://github.com/Sparronator9999/YAMDCC/wiki/Building)
yourself, or download pre-built binaries from [GitHub Actions](https://github.com/Sparronator9999/YAMDCC/actions)
or [nightly.link](https://nightly.link/Sparronator9999/YAMDCC/workflows/build/main?preview).

Once you've downloaded or built YAMDCC, copy the whole directory to somewhere where you're unlikely
to delete it (e.g. Program Files).

Now run `YAMDCC.exe`.

(Do NOT run `yamdccsvc.exe` directly! This is the background service that gets installed in the next step)

You should be greeted with a window similar to this:

*TODO: screenshot*. The window asks if you would like to install the YAMDCC service.

Click `Yes` here. This will install the YAMDCC service (responsible for keeping your fan profile
up to date) to your computer and set it to start automatically.

The main interface will now appear, assuming everything went right:

*TODO: screenshot*

If you got this far, great! You have successfully installed YAMDCC. Proceed
[here](https://github.com/Sparronator9999/YAMDCC/wiki/Configuration) for configuration options.
