# EPICpy Development

This page describes how to set up a development environment for changing EPICpy itself. You do **not** need any of this to run simulations, or to write devices, encoders, and production rules. For that, see [Installing EPICpy](installing.md) and [Model Programming](model_programming.md).

## Overview

EPICpy supports Python versions **3.11-3.15** on Linux, Windows, and MacOS (Python 3.15 requires MacOS 14 or later).

**Key Packages**

- [epiclibcpp](https://pypi.org/project/epiclibcpp/): EPIClib, compiled as a Python module using [PyBind11](https://github.com/pybind/pybind11). It is installed ready to use, so you don't need a C++ compiler.
- [epicpydevicelib](https://pypi.org/project/epicpydevicelib/): The base classes and utilities used by devices and encoders.
- [PySide6](https://wiki.qt.io/Qt_for_Python): Used to build the Graphical User Interface.
- [Pingouin](https://pingouin-stats.org/): Provides access to a variety of statistical and graphing packages.
- [uv](https://docs.astral.sh/uv/): Installs EPICpy, manages Python versions, and runs the tests.
- [pytest](https://docs.pytest.org/) and [ruff](https://docs.astral.sh/ruff/): Used to test and format the code.

## Setup Dev Environment

### 1. Install Prerequisites

You need `git` and `uv`. See [Installing EPICpy](installing.md) for how to install them.

On Debian-based Linux variants (e.g., Ubuntu, Mint, PopOS, etc.), also run this command:

```bash
sudo apt install libxcb-cursor0 make
```

### 2. Retrieve Source Files from GitHub

```bash
# note: this will create the EPICpy source folder in the directory from which you type these commands: 
git clone https://github.com/travisseymour/EPICpy.git
cd EPICpy
```

If you plan to contribute your changes, clone your own fork instead. See [CONTRIBUTING.md](https://github.com/travisseymour/EPICpy/blob/main/CONTRIBUTING.md).

### 3. Set Up A Virtual Environment

Create the virtual environment. If you don't have this version of Python, `uv` will download it. You can use any supported version.

```bash
uv venv --seed --python 3.13 .venv
```

Activate the virtual environment

```bash
# Linux and MacOS
source .venv/bin/activate

# Windows
.venv\Scripts\activate
```

Check it

```bash
python -V
```

This should report `Python 3.13.x`

### 4. Install EPICpy and Its Dependencies

```bash
pip install -e ".[dev]"
```

This installs EPICpy in "editable" mode, so changes you make to the code take effect the next time you start it. If you have `make`, `make install` does the same thing.

### 5. Run EPICpy

With the virtual environment activated:

```bash
epicpy-debug
```

This is the same application as `epicpy`, but it always shows messages in the terminal. If all goes well, you should be looking at the EPICpy GUI.

## Testing and Formatting

Run the automated tests before you submit any changes:

```bash
make test

# use another Python version
make test PYTHON=3.13

# only run some of the tests
make test ARGS="-k timing"
```

This runs the tests in a temporary environment, so it doesn't change your virtual environment. If you don't have `make` (e.g., on Windows), run `python -m pytest` in your virtual environment.

The same tests run automatically on GitHub for every pull request (on Linux and Windows).

To check and format the code:

```bash
make format
```

## Setup EPICpy in Your Python IDE

The following assumes you are using [PyCharm](https://www.jetbrains.com/pycharm/download/). For others (e.g., VSCode, Sublime, etc.) you should modify the instructions accordingly. The screenshots are from an older version of PyCharm, so some details may look different.

###### Open The EPICpy folder as a new PyCharm Project

![](resources/images/pycharm_projec_open_1.png)
![](resources/images/pycharm_projec_open_2.png)

###### Open The File Viewer

![](resources/images/pycharm_show_files.png)

###### Set Up The Interpreter

If the bottom right of the IDE already shows the Python version of your virtual environment, PyCharm has found it, and you can skip this step.

Otherwise, click on the **\<NoInterpreter\>** button in the bottom right of the IDE, choose **AddNewInterpreter**, then **AddLocalInterpreter**:

![](resources/images/pycharm_add_interpreter_1.png)

Choose **Existing**, make sure the **Location** field contains the path to the virtual environment (`.venv` folder) you created earlier and press **OK**:

![](resources/images/pycharm_add_interpreter_2.png)

###### Run EPICpy

Finally, right-click the file `epicpy/main.py` and choose **Run main**
