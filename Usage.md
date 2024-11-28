The Tactigon Skin is a device that recognizes hand gestures and finger movements, allowing users to interact with various technologies in an intuitive way.

## Scan for Tactigon Skin
Before running any tactigon python files, we need to find the Mac address of the Tactigon Skin device.

- Go to the **examples** folder and here you will see a Python script [scan.py](https://github.com/TactigonTeam/Tactigon-SDK/blob/main/examples/scan.py) for searching Tactigon Skin devices 
- Run the **scan.py** file and you will see all the Mac addresses for each Tactigon Skin device.
- Copy the mac address.

![image](https://github.com/user-attachments/assets/487612bb-d632-4fb3-b24a-f475db8aa69c)

## Tactigon Gear
After copying the Mac address, go to **examples -> gesture** folder and you will find [app.py](https://github.com/TactigonTeam/Tactigon-SDK/blob/main/examples/gear/app.py)  file inside the gesture folder.

- Modify the file by adding Braccio Mac address
- Execute the program 
- You will see Angle values with roll, pitch, and yaw on the terminal

![image](https://github.com/user-attachments/assets/6f015dfa-098a-4090-934d-32fb6da88091)

## Tactigon Speech
After copying the Mac address, go to **examples -> speech** folder and you will find [app.py](https://github.com/TactigonTeam/Tactigon-SDK/blob/main/examples/speech/app.py)  file inside the speech folder.

- Replace the mac address to TSKIN_MAC 
- Execute the program 
- You will see **Single Tap to enable listening mode** and the **options** on the terminal.
- Try with any option and you will see the transcription.

![image](https://github.com/user-attachments/assets/88e7e5f5-1ae9-4a59-b7c1-8d505519b6d9)

## Tactigon Braccio
The Braccio is a programmable mechanical arm that mimics the functions of a human arm.

For Tactigon Braccio, You need to have Braccio device in order to send commands. 

![0-81753d1c-500-Braccio-Robotico-Tinkerkit-(Kit-di-montaggio)](https://github.com/user-attachments/assets/47bc4b73-e8c7-4dce-840c-97ee79ee35c7)

Let's rerun the scan.py file to find the mac address of the Tactigon Braccio device.

- Go to the **examples** folder and here you will see a python script [scan.py](https://github.com/TactigonTeam/Tactigon-SDK/blob/main/examples/scan.py) for searching Tactigon Braccio devices.
- Run the **scan.py** file and you will see all the Mac addresses for each Tactigon Braccio device.
- Copy the mac address.

![image](https://github.com/user-attachments/assets/dc76fa47-929f-4b68-9df5-3a71e8a5fadc)

###  How to control Tactigon Braccio?

After copying the Mac address, go to examples -> braccio folder and you will find the [app.py](https://github.com/TactigonTeam/Tactigon-SDK/blob/main/examples/braccio/app.py).

- Modify the file by adding Braccio Mac address
- Execute the **app.py** program
- You will see Connected on the terminal after successfully connecting to the device.

![image](https://github.com/user-attachments/assets/9482e3f2-1312-4a62-b0e6-39f8666389b1)

### How do you control Tactigon Braccio with a Tactigon Skin device?

By connecting the Tactigon Skin to the Braccio via Bluetooth, users can control the Braccio arm using specific gestures made with their hands. This setup opens up innovative ways to operate the arm, making it accessible and interactive.

Here are some of the gestures and their corresponding actions:

- SINGLE_TAP - Controls the opening and closing of the robotic gripper.
- UP GESTURE - Moves the arm up within the Z axis. 
- DOWN GESTURE - Moves the arm down within the Z axis. 
- TWIST GESTURE - Rotates the Braccio wrist.
- TAP_AND_HOLD - Moves the arm within the XY directions, by combination of the base and shoulder.
- CIRCLE GESTURE - Terminate the Program.

After copying the Mac address, go to examples -> braccio folder and you will find the [tskin_braccio.py](https://github.com/TactigonTeam/Tactigon-SDK/blob/main/examples/braccio/tskin_braccio.py) file.

- Modify the file by adding Braccio and TSkin Mac addresses 
- Execute the **tskin_braccio.py** program
- You will see Connected both TSkin and Braccio on the terminal after successfully connecting to the devices.

![image](https://github.com/user-attachments/assets/90f27bcd-3ca4-4ceb-977a-4eb0128a815d)

[Back to Home](Home)