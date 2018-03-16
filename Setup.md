# Wiring the Arduino

## Speaker
Lets start from the output and work backwards. The speaker is an extremely simple circuit. Just connect one end to ground and the other to a PWM pin on the Arduino. The TMRpcm library requires that the output speaker be connected to pin 9 on the Uno or Nano and to pin 5,6,11, or 46 on the Mega. 

## Micro SD Card Reader
The SD card needs to be connected to a 5V power supply and ground as well as the Arduino's SPI pins. For the Uno these are pins 10,11,12, and 13. 
* Pin 11 is MOSI (Master Out, Slave In) which sends data from the Arduino to the SD card. (DI on the uSD breakout board) 

* Pin 12 is MISO (Master In Slave Out) which sends data from the SD card back to the Arduino. (DO on the breakout board)

* Pin 13 is the SCK(Slave Clock) which determines the clock speed and communication times between the SD card and the Arduino

* Pin 10 is the SS(Slave Select) which is used to signal which device on an SPI line a command is directed at, on the breakout board this is labeled as CS(Chip Select). Unlike the other pins CS does not have to be connected to pin 10, you can connect it to any of the other digital pins so long as you specify which pin you're using when you initialize the SD card in your code. **However even if you connect CS to something else, pin 10 must remain in OUTPUT mode at all times otherwise the SD library won't work.** This is because pin 10 is the hardware SS pin which means if it ever reads a low input then the Arduino will think it is a slave device instead of the master. So even if you've connected CS to some other pin make sure you aren't using pin 10 to read input and ensure it remains in OUTPUT mode. 

* In addition to the Vcc and GND pins the uSD breakout board also has a CD (Chip Detect) pin. The CD pin is used to detect whether there is an actual SD card present the card reader. It returns HIGH when there is a card in the reader and LOW otherwise. Like the CS pin it can be connected to any digital pin. However since none of the functions in the SD class actually require input from the CD pin feel free to leave it disconnected if you want to. 
  
## Sound Detector
The sound detector gives 3 simultaneous outputs, however the only one we are going to be using is the one labeled AUDIO, which outputs the amplified analog voltage directly from the microphone. This signal should be fed into one of the Arduino's analog pins. The sound detector also requires a power supply between 3.5 and 5 volts, with 5 volts giving the best performance. It will also require some additional circuitry which will be covered in the next section. 
  
## Buttons/Switches
In addition, we will also need 2 button or switches. One to enable/disable recording, and the other to enable/disable playback of those recordings. Pretty much any switch will do, I used a couple simple push buttons from an Arduino kit I had lying around. Since the TMRpcm library is designed for asynchronous processing we will be programming these buttons as interrupts instead of putting them in the loop() or setup() functions like we might do normally. That means we need to connect them to the external interrupt pins, which on the Uno are pins 2 and 3. You don't need to do any kind of special wiring, just connect them as normal and the rest will be taken care of in the code.