1: Download and install the Arduino IDE from [here](https://downloads.arduino.cc/arduino-ide/arduino-ide_2.3.2_Windows_64bit.msi)

2: Once installed, open the Arduino IDE and load the Arduino ISP example sketch

![image](https://github.com/gavazquez/TransverterControl/assets/12727761/53ecef20-ca32-4f65-a01b-878548eef759)

3: Connect your Arduino UNO to your computer and upload the sketch

![image](https://github.com/gavazquez/TransverterControl/assets/12727761/6d145bff-0351-4ed4-8c2c-45e409865a11)

![image](https://github.com/gavazquez/TransverterControl/assets/12727761/91d830a5-a12e-49d6-b196-3d20477c6df0)

![image](https://github.com/gavazquez/TransverterControl/assets/12727761/c80ef305-e9fe-45ea-badb-42202632bb4e)

Check that everything goes fine and that the sketch is uploaded to your board:

![image](https://github.com/gavazquez/TransverterControl/assets/12727761/fa4ac486-b9ca-4265-ad2a-a6f930c74e29)

4: At this point our Arduino is a programmer and it's capable of programming other Arduinos or Atmel chips like the one in the transverter

5: Download the Microcore board so we are able to program the Attiny13 that runs inside the transverter

![image](https://github.com/gavazquez/TransverterControl/assets/12727761/9d4aa4e6-d24a-4415-9cfa-bdd7b498bb84)

![image](https://github.com/gavazquez/TransverterControl/assets/12727761/860f0a36-c2be-4998-9dbf-ba4515ca27e4)

Paste the following line and press OK:

`https://mcudude.github.io/MicroCore/package_MCUdude_MicroCore_index.json`

![image](https://github.com/gavazquez/TransverterControl/assets/12727761/fb6a496a-e6a8-42fb-8a14-6538dac181b0)

Open the file `core_settings.h` located in: `C:\Users\{YourUsername}\AppData\Local\Arduino15\packages\MicroCore\hardware\avr\2.3.0\cores\microcore`

Replace this lines:

```
#ifndef UART_TX_PIN
  #define UART_TX_PIN B,0
#endif
#ifndef UART_RX_PIN
  #define UART_RX_PIN B,1
#endif
```

With:

```
#ifndef UART_TX_PIN
  #define UART_TX_PIN B,1
#endif
#ifndef UART_RX_PIN
  #define UART_RX_PIN B,0
#endif
```

6: Now connect the Attiny13 to the arduino using the following pinout and **turn off the transverter**:

![image](https://github.com/gavazquez/TransverterControl/assets/12727761/5a25cfbc-e0dd-4f75-a342-faccbf2c8e6e)

If you connected everything fine, the board of the transverter should be powered on by the arduino USB connection

7: Now copy the code of the [attiny independent](https://github.com/gavazquez/TransverterControl/blob/main/Sketches/AttinyIndependent/AttinyIndependent.ino) sketch and paste it in the arduino IDE

![image](https://github.com/gavazquez/TransverterControl/assets/12727761/6560eb9c-85df-4be0-9d98-2ba1a9fbf893)

With this code the position 1 of the selector is a 0 offset (TX = RX), the position 1 a +25 offset and position 3 a +50 offset.

8: Select the Attiny13 board

![image](https://github.com/gavazquez/TransverterControl/assets/12727761/6eccb1fb-9888-4ba5-8f8b-7686f942eebe)

![image](https://github.com/gavazquez/TransverterControl/assets/12727761/8dd82575-8ddb-4dd7-b883-e913356c895a)

9: Select the arduino as the programmer

![image](https://github.com/gavazquez/TransverterControl/assets/12727761/83e4ce12-c066-4555-8847-5f8b5ddd4335)

10: Upload the code to the transverter

![image](https://github.com/gavazquez/TransverterControl/assets/12727761/6f99f453-f32c-4c16-a84e-47d988da493c)

11: Now the transverter should have your new offsets configured






