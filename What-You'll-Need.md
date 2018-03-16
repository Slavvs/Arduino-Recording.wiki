# Hardware

As I previously mentioned most Arduinos can't deal with audio very well on their own, so you'll need some extra hardware.

* Arduino: Obviously you'll need one of these. Any Arduino Uno, Nano, Mega etc will work. I used an Arduino Uno since that was the one I happened to have on hand.

* Sound Sensor: Most Arduinos do not come with a built in microphone, so you'll need to get one. This'll turn sound waves into electrical signals that the Arduino's analog pins can sample. You'll probably want one that comes with an amplifier. I used a the Sparkfun Sound Detector (found [here](https://www.sparkfun.com/products/12642)). In addition to outputting an audio signal it also provides the envelope output of the audio signal which tracks the amplitude of the sound, and a binary signal that goes high whenever it detects sound above a certain threshold. However while the additional outputs are nice, we won't really be using them.

* MicroSD card: All Arduino boards come equipped with a 10-bit Analog-to-Digital converter. The ADC converter has a sampling speed of about 10kHz or about 10,000 samples per second. So storing one second's worth of sampled audio takes about 12.5KB of memory, for comparison the Arduino Uno has 2KB of SRAM and 32KB of flash memory. Audio files are too big to store directly on the Arduino so you need an some kind of external storage capable of holding all that data. A microSD card is small, portable, and they have plenty of room with the added bonus of being compatible with most lap  tops and other PCs. You will need a way to communicate between the Arduino and the uSD. I used Sparkfun's uSD Breakout Board (found [here](https://www.sparkfun.com/products/13743?_ga=2.87776731.2119876233.1520637224-255816552.1519417475)).

* Speaker: You'll need something to play the sound files you create, either a headphone jack or a speaker of some kind. I used a simple 0.5W speaker but I found it to be a bit too quiet, if I had the chance I'd probably grab something more powerful. 

# Software
The main library used for this project was the [TMRpcm Library](https://github.com/TMRh20/TMRpcm). This is an open source Arduino library designed for playing PCM and WAV files directly from an SD card. It also includes a function to record sound directly to a .wav file. We'll also need the SD and SPI library to communicate with the microSD card, both of   which are part of the standard Arduino library.