## In order to use the Tactigon SDK the following prerequisites needs to be observed:

***


## Instructions for Mac/Linux:
To setup the required tools on your system, follow the steps below:

- Python 3.8 [Download Python 3.8](https://www.python.org/downloads/release/python-380/)

## Instructions for Windows Users:
To setup the required tools on your Windows 10 or Windows 11 operaing system, follow the steps below:
- Python 3.8 [Download Python 3.8](https://www.python.org/downloads/release/python-380/)
- Microsoft C++ Build Tools 
  - Open the Visual Studio Installer on your system. if you do not have, [Download Visual Studio Installer](https://aka.ms/vs/17/release/vs_BuildTools.exe) 
  - From the Visual Studio Installer, click Modify or select install for new installation.
  - Go to the individual components tab and install latest version 
    - MSVC v143 - VS 2022 C++ Build Tools x64/x86 _(is the latest version at the time of writing this documentation)_
  - CPU with AVX/FMA support
    - To check if your CPU support AVX/FMA you can press **Win + R** then type **msinfo32** and press Enter. Check the CPU model and verify its features online.

It is recommended to create a dedicated python virtual environment and install the packages into the virtual environment:  
```
python -m venv venv
pip install tactigon-gear
```

Depending on your installation (Linux, Raspberry, Mac users) you may need to use `python3` and `pip3` instead of `python` and `pip` respectively