# Installing EPICpy

### <font color="blue">**Operating System Requirements**</font>

Although we have not tested widely, EPICpy seems to work as expected in the following contexts:

- Windows 10-11
- MacOS 12 (Monterey) and later (Both Intel and ARM based chips)
- Linux: Debian/Ubuntu based distributions version 20.04 and later
- Linux: Fedora version 42+

> Other Linux distributions will likely work properly if they are relatively recent, but only Debian/Ubuntu and Fedora is actively tested.

### <font color="blue">**Installing Prerequisites**</font>

Installing EPICpy requires the following utilities to be installed on your computer:

- curl
- git
- uv

#### Installing `curl` 

`curl` is installed by default on MacOS (10.3+) and Windows (10+). Most Linux distributions come with `curl`, and some (especially "minimal" distributions) may not.

If you use **Linux** and this check reports that `curl` is _not_ installed:

```bash
curl --version
```

then you can install curl with your Linux package manager, e.g.:

```bash
# replace apt if your distro uses something else, e.g., dnf on Fedora
sudo apt install curl
```

#### Installing `git` 

`git` is not typically installed by default.

If this check reports that `git` is _not_ installed:

```bash
git --version
```

then you may need to install `git`. In all most cases, you can go here: https://git-scm.com/downloads and use the installer that goes with your operating system. 

If you prefer a command-line solutions:

- MacOS:
    1. Install [homebrew](https://brew.sh/).
    2. run `brew install git`
- Windows:
    1. Install [scoop](https://scoop.sh/)
    2. run `scoop install git`
- Linux:
    1. run `sudo apt install git` on Debian/Ubuntu distributions
    2. run `sudo dnf install git` on Fedora. 
    3. ditto for the package manager on other Linux distributions 

#### Installing `uv`

`uv` is not automatically installed on any operating system. 

If this check reports that `uv` is _not_ installed:

```bash
uv --version
```

Then you can see the installation instructions for on the [uv installation webpage](https://docs.astral.sh/uv/getting-started/installation/), which currently suggests use these commands:

MacOS and Linux

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Windows

```bash
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

### <font color="blue">**Downloading Sample EPICpy Simulations**</font>

To download the sample simulations (_Task Devices_, associated _rules_, etc.), you can "clone" (or download) them like this:

First open a terminal, and then change to the directory where you want the sample devices folders to live. E.g. `cd Desktop`.

Then download the Task Device collection.
```bash
git clone https://www.github.com/travisseymour/EPICpyDevices
```

This will create a folder called `EPICpyDevices`. You can see what is in this folder like this:

```bash
cd EPICpyDevices
# Linux & MacOS
ls
# Windows
#  ls will also work if you are using powershell
dir
```

### <font color="blue">**Downloading EPICpy**</font>

First make sure you have working versions of `git` and `uv` (see above).

#### Install EPICpy

Open a terminal window and type this:

```bash
uv tool install git+https://www.github.com/travisseymour/EPICpy.git
```

EPICpy supports Python versions **3.11-3.15** on Linux, Windows, and MacOS (Python 3.15 requires MacOS 14 or later). If you don't have a supported version, `uv` will download one automatically. If you'd prefer to choose the version yourself, add it to the command:

```bash
uv tool install git+https://www.github.com/travisseymour/EPICpy.git --python 3.13
```

> Additional Step For **Ubuntu/Debian Linux** Users:

Run this command, or EPICpy will give you an error when you first try to run the application.
```bash
sudo apt install libxcb-cursor0
```

> Additional Step For **Windows** Users:

If EPICpy fails to run due to missing libraries, install them directly from Microsoft: [https://aka.ms/vs/17/release/vc_redist.x64.exe](https://aka.ms/vs/17/release/vc_redist.x64.exe)

#### Testing Your Installation

To ensure that `EPICpy` is correctly installed, try running it:

```bash
epicpy
```

The first launch after installing can take a few minutes, especially on MacOS or in a virtual machine. The splash screen shows what EPICpy is doing. Later launches are much faster.

If you see the EPICpy graphical interface, it worked!

#### If EPICpy Doesn't Start

Run this command in a terminal to see any error messages:

```bash
epicpy-debug
```

Also look for these files in the EPICpy config folder (`Documents\epicpy` on Windows, `~/.config/epicpy` on Linux and MacOS):

- `epicpy_error.log`: errors that prevented EPICpy from starting.
- `epicpy_crash.log`: details of the last crash, if EPICpy was launched without a terminal. It is normally empty.

#### Choose a Text Editor

You will need a text editor to read and edit rule files and devices. See [Text Editors for EPIC Modeling](text_editor_for_epic_modeling.md) for editors that can color EPIC's production rules.

### <font color="blue">**Running EPIC Simulations**</font>

**IMPORTANT**: If you just installed `EPICpy`, then you have the latest version. However, if you installed it during a previous session, you want to make sure you check for updates before running it.

```bash
uv tool upgrade epicpy
```

Now, run a simulation:

- To **start** EPICpy, just type `epicpy` in a terminal.
- If this is your first time running `EPICpy` and the graphical interface seems wonky, then go to the menu and select `Windows🡆RestoreDefaultLayout`
- To **load** a model, you'll need to do:
    - `File🡆LoadDevice` and then locate your device file. A device file is a python file like `choice_device.py`
    - `File🡆CompileRules` and then locate your rules file. A rules file is a text file like `choicetask_rules_VM.prs`
- To **run** a model, you'll need to do:
    - `Run🡆Run`
- Try to run the Choice task simulation with the "VM" rules 3 times, by entering `10 4 Easy [r1|r2|r3]` as the Device Parameter String in `Run🡆RunSettings`. If you do not see the colorful graph at the end, you may not have the Stats Window open. In the menu, select `Windows🡆RestoreStatsOutput`.
