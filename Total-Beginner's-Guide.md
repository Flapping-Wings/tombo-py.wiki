Total beginners to programming may not have the necessary programs and environment that the README assumes you already have. This guide is for such users. 

This guide shows you how to:
1. Set up a Unix-like environment
2. Install Git
3. Install Python and pip
4. Set up VS Code
5. Set up a Python virtual environment

Note that this guide is mostly for Windows users because I, the writer, am not very familiar with macOS. However, there are plenty of guides online that will show you how to do each of these steps, for both macOS and Windows.

Beginners will also likely have to learn to be comfortable with working in a Unix terminal, for which there are many guides online. You will also have to become familiar with Git and GitHub, for which I suggest the [Atlassian tutorial](https://www.atlassian.com/git/tutorials) and the [official GitHub docs](https://docs.github.com/en/get-started).

## Set up a Unix-like environment

macOS users already have a Unix-like environment, so this section is only for Windows users. For this, I suggest using WSL (Windows Subsystem for Linux) and Ubuntu. Ubuntu's official guide can be found [here](https://ubuntu.com/tutorials/install-ubuntu-on-wsl2-on-windows-11-with-gui-support#1-overview).

## Install Git

Ubuntu should come with Git pre-installed. The following command will print your version of Git if it is installed:
```shell
git --version
```
If it is not installed, you can install Git with the commands
```shell
sudo apt update
sudo apt install git
```

## Install Python and pip

Ubuntu should come with Python 3 pre-installed. Check if Python is already installed with
```shell
python3 --version
```
However, if you need to install it again for whatever reason, you can do so with the commands
```shell
sudo apt update
sudo apt install python3
```
You can then install pip, a Python package manager, with
```shell
sudo apt update
sudo apt install python3-pip
```
Check that pip was correctly installed by running
```shell
pip --version
```

## Set up VS Code

You can use any text editor or IDE that you like, but this guide will show you how to set up VS Code. The official guide for working with VS Code and WSL is [here](https://code.visualstudio.com/docs/remote/wsl). For beginners, you really only need to follow the "Getting started" section.

Once you have VS Code and the WSL extension installed, you can open VS Code in WSL (in your current directory) by running
```shell
code .
```

Since `tombo-py` is written in Python, you will also need the [VS Code Python extension](https://marketplace.visualstudio.com/items?itemName=ms-python.python). Make sure you install the extension in your WSL environment. You can do this opening VS Code in WSL with the above command, navigating to the Extensions tab on the left, and searching for the Python extension.

## Set up a Python virtual environment

Python virtual environments are a way to isolate different Python programs so that there are no conflicts between their dependencies. To create virtual environments, we will be using the `venv` module.

In order to use `venv`, Ubuntu users will first need to run the commands
```shell
sudo apt update
sudo apt install python3.10-venv
```
You may need to replace `3.10` with the version of Python that you have installed.

Then install `venv` with the command
```shell
pip install venv
```

To set up a virtual environment for `tombo-py`, you first need to clone the repository onto your machine. Run the following command to do so:
```shell
git clone https://github.com/Flapping-Wings/tombo-py.git
```
If the URL above is outdated, you can find the latest URL for the repository by clicking the green "<> Code" button on the repository's main page.

You can then navigate into the cloned repository and create a virtual environment with the following:
```shell
cd tombo-py              # navigate into the directory
python3 -m venv venv     # create a virtual environment called venv
```

The second `venv` is the name of the newly created virtual environment. It's a little confusing, but it is standard practice to name it this way. You can now activate the virtual environment by running
```shell
source venv/bin/activate
```

The name of your virtual environment will appear in your shell prompt when it is active. When you follow the instructions in the README, you should do so while your virtual environment is active. You can deactivate the virtual environment by running
```shell
deactivate
```

If you are using VS Code and have the Python extension installed and you open a Python project directory with a virtual environment in it, VS Code will automatically activate the virtual environment for you. You will see the name of the virtual environment in the status bar in the bottom right when the virtual environment is active.