## Clone Tactigon SDK from Github to your computer
- Open this link with a new tab [Tactigon-SDK GitHub](https://github.com/TactigonTeam/Tactigon-SDK) and copy the URL for HTTPS.

![3](https://github.com/user-attachments/assets/8efbfa00-0cef-4011-819a-25438a57ee34)

- Open the Command Line for Windows or Terminal for Mac/Linux and run following command.
```
git clone https://github.com/TactigonTeam/Tactigon-SDK.git
```

## Create Virtual Environment
It is recommended to create a dedicated python virtual environment and install the packages into the virtual environment:  

To create a virtual environment, run the following code.
```
python -m venv venv
```

If your operating system is MacOS or Linux you can activate the virtual environement by running this command.
```
source venv/bin/activate
```
For Windows users you can execute this command to activate the Virtual Environment.
```
.\venv\Scripts\activate
```

Depending on your installation (Linux, Raspberry, Mac users) you may need to use `python3` and `pip3` instead of `python` and `pip` respectively

## Install Tactigon packages from PIP
You can install all the Tactigon libraries into your Virtual Environment.

```
pip install tactigon-gear
pip install tactigon-speech
```

[Back to Home](Home)