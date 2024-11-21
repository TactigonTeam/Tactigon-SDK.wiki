## Clone Tactigon SDK 
- Open this link with a new tab [Tactigon-SDK GitHub](https://github.com/TactigonTeam/Tactigon-SDK) and copy the URL for HTTPS.

![3](https://github.com/user-attachments/assets/8efbfa00-0cef-4011-819a-25438a57ee34)

- Open the Command Line for Windows or Terminal for Mac/Linux and run following command.
```
git clone https://github.com/TactigonTeam/Tactigon-SDK.git
```
![4](https://github.com/user-attachments/assets/cb89ae59-c9ad-4fed-a987-a9f75bf95445)

- Navigate to the Tactigon SDk folder and open the project with your favourite code editor.

![image](https://github.com/user-attachments/assets/a48e0cf4-be53-4174-8e3d-310453a5fbe9)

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

## Install Tactigon packages
You can install all the Tactigon libraries into your Virtual Environment.

```
pip install tactigon-gear
pip install tactigon-speech
```
## Scan for Tactigon Skin
Before run any tactigon python files, we must find the mac address of the Tactigon Skin device.

- Go to the **examples** folder and here you will see a pyton script for search Tactigon Skin devices.
- Run the **scan.py** file and you will see all the mac addresses for each Tactigon Skin device.
- Copy the mac address.

![image](https://github.com/user-attachments/assets/487612bb-d632-4fb3-b24a-f475db8aa69c)

## Run Tactigon Gear
After copied the Mac address, go to **examples -> gesture** folder and you will find **app.py** file inside the gesture folder.

- Replace the mac addre to TSKIN_MAC 
- Execute the program 
- You will see Angle values with roll, pitch, yaw on the terminal

![image](https://github.com/user-attachments/assets/6f015dfa-098a-4090-934d-32fb6da88091)

## Run Tactigon Speech
After copied the Mac address, go to **examples -> speech** folder and you will find **app.py** file inside the speech folder.

- Replace the mac addre to TSKIN_MAC 
- Execute the program 
- You will see **Tap and hold to enable listening mode** and the **options** on the terminal.
- Try with any option and you will see the transcription.

![image](https://github.com/user-attachments/assets/1311f5be-4400-4c93-a221-3a3474512c8e)


[Back to Home](Home)