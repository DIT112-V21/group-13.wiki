**1.Environment settings:**

Software and platform:
. Microsoft Windows and Mac OS
. Android Studio
. JDK1.8
. SmartCarEmulator
. ArduinoIDE
. Hivemq-ce(or any other MQTT broker)

**2.Get started:**

After you clone or download the whole project from our repository.
Use the Android Studio to open the “JoystickTest” file and sync the “build.gradle”file.
![Screenshot 2021-05-29 at 01 46 08](https://user-images.githubusercontent.com/81154027/120051122-acc45800-c01f-11eb-8578-0ff4b818964b.png)


 
Next, you should start the local broker(Here I use Hivemq-ce as an example)
![Screenshot 2021-05-29 at 01 48 36](https://user-images.githubusercontent.com/81154027/120051206-062c8700-c020-11eb-9665-45db7b5fd48a.png)

 
The default MQTThost is your local-IP and the default MQTTport is 1883.
You can set the MQTThost in the “MainActivity.java”.

![Screenshot 2021-05-29 at 01 50 40](https://user-images.githubusercontent.com/81154027/120051302-5e638900-c020-11eb-883c-a557583dceef.png)
 

Then, use the Arduino IDE to open the “joystickcar.ino”. And set the same host, port, USERNAME, and PASSWORD.

<img width="605" alt="Screenshot 2021-05-30 at 02 17 08" src="https://user-images.githubusercontent.com/81154027/120088040-3ee66200-c0ed-11eb-9134-2d1d7cddfcd2.png">

  

Open the SMCE(SmartCarEmulator) to compile “joystickcar.ino” and run the android studio “JoystickTest” project.

<img width="332" alt="Screenshot 2021-05-30 at 02 24 27" src="https://user-images.githubusercontent.com/81154027/120088310-676f5b80-c0ef-11eb-84b4-942a549ac37c.png">





















Click the “REGISTER” to register an account. Make sure you enter the same password twice. After you confirm your account, click 'back' to log into the system.


<img width="325" alt="Screenshot 2021-05-30 at 02 24 47" src="https://user-images.githubusercontent.com/81154027/120088326-837b100-c0ef-11eb-91bf-847a526790cc.png">







































When you login into the system successfully, you need to start the SMCE car and click the connect button to connect with the car. The camera will work after you click the black space above the joystick. After the image appears, you can control the car by moving the red joystick.

<img width="326" alt="Screenshot 2021-05-30 at 02 25 48" src="https://user-images.githubusercontent.com/81154027/120088355-bcab6d00-c0ef-11eb-973b-2210e08d0893.png">



<img width="1269" alt="Screenshot 2021-05-30 at 02 37 36" src="https://user-images.githubusercontent.com/81154027/120088374-085e1680-c0f0-11eb-8b59-e16d96e4d93e.png">


















