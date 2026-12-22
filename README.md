# VEM


![VEM](https://github.com/rcmdnk/VEM/raw/master/pics/VEM.png "VEM")

Vim Emulation Menubar icon.

This application work with [Vim Emulation](https://github.com/rcmdnk/KE-complex_modifications/)
using [Karabiner-Elements](https://karabiner-elements.pqrs.org/).

If you run Karabiner-Elements and Vim Emulation is enabled,
VEM' icon indicates the current mode of Vim Emulation.

* Insert Mode:

![insert](https://github.com/rcmdnk/VEM/raw/master/pics/menubar_insert.jpg "insert")

* Normal Mode:

![normal](https://github.com/rcmdnk/VEM/raw/master/pics/menubar_normal.jpg "normal")

* If you check `Gray icon` option, all icons will be gray icons.

![insert gray](https://github.com/rcmdnk/VEM/raw/master/pics/menubar_insert_gray.jpg "insert gray")

# Installation
With [Homebrew Cask](http://caskroom.io/), do:

    $ brew cask install rcmdnk/rcmdnkcask/vem

Or download the app from
[releases](https://github.com/rcmdnk/VEM/releases) and install it in **/Applications** or **~/Applications**.

The first time you launch VEM, you might see the alert like:

    "VEM" cannot be opened because the developer cannot be verified

Then, click `Cancel` and open **System Preferences**, go to **Security & Privacy**, **General** tab.

You will see

    "VEM" was blocked from use because it is not from an identified developer.

Click `Open Anyway` button in the right of the message.

Then you will see the alert like:

    macOS cannot verify the developer of "VEM". Are you sure you wan to open it?

Now you have `Open` button in the dialog.
Click `Open` and start VEM.

> [Safely open apps on your Mac - Apple Support](https://support.apple.com/en-us/HT202491)

# Uninstall

Launch VEM, and click **Uninstall** menu from menu bar icon.

This function will remove

* $HOME/Library/LaunchAgents/menubargmail.plist
* VEM.app

If you want to remain settings (or don't care about it), just remove VEM.app.

# Getting started

Install [Karabiner-Elements](https://karabiner-elements.pqrs.org/).

Add [Vim emulation](https://rcmdnk.com/KE-complex_modifications/) in Complex modifications Rules of Karabiner-Elements
and enable settings.

Launch VEM.app.

> **Note**
> Karabiner-Elements 15.6.0 or later no longer exports its variables to a file,
> so VEM v0.3.0 or later reads the current mode from **~/.config/vim_emu/mode**,
> which is written by the Vim emulation rules when the mode is changed.
> If the icon does not follow the mode, update the Vim emulation rules
> in Karabiner-Elements to the latest ones.
> The icon is shown as disabled if the file does not exist (the rules have never written the mode).

# Menus

* About: Show information of VEM.
* Gray icon: Check if you want to use gray icons.
* Set check interval: Set interval to check state (Default: 1 (sec)).
* Start at login: Toggle if starting at login or not.
* Uninstall: Uninstall VEM.
* Quit: Quit VEM.

# How to build

* Required Python
    * **Python 3.12 or later installed with [Homebrew](https://brew.sh/) is required.**

            $ brew install python@3.13

    * Use the Homebrew Python directly (e.g. `/opt/homebrew/opt/python@3.13/bin/python3.13`).
    * Python installed via `uv` or `mise` does **not** work. Those are
      [python-build-standalone](https://github.com/astral-sh/python-build-standalone)
      builds that statically link the standard library, so `py2app` fails with an error like:

            AttributeError: module 'zlib' has no attribute '__file__'. Did you mean: '__name__'?

      Homebrew's Python is a framework build whose stdlib modules are shared
      libraries (`.so`), which `py2app` expects.

* Setup
    * Homebrew's Python does not allow `pip install` directly
      (`externally-managed-environment`), so create a virtual environment
      with the Homebrew Python and install the required packages
      ([rumps](https://github.com/jaredks/rumps) and
      [py2app](https://pypi.python.org/pypi/py2app/)) into it:

            $ /opt/homebrew/opt/python@3.13/bin/python3.13 -m venv venv
            $ ./venv/bin/pip install rumps py2app

* Test
    * Run

            $ ./venv/bin/python VEM.py
* Build
    * Run

            $ rm -rf build dist && ./venv/bin/python setup.py py2app

    * Then, **VEM.app** will appear in **./dist** directory.


# Icons

* Menu bar icons were created with; [CMAN](https://sozai.cman.jp/icon/string/alphabet1/)
* Application icon was created with; [hatchful](https://hatchful.shopify.com/ja/)
