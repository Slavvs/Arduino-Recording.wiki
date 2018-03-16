# Filtering the Audio Input

Now that we've got everything hooked up it's time to make sure that all the parts are working properly. You can call some functions from Arduino's SD library to confirm the card reader is hooked up correctly, and you can easily test the speaker by hooking it up to a signal generator or using the tone() function, however testing the sound detector is more complicated. The first think you'll need to do is hook up an oscilloscope so you can actually see what your input signal looks like. 

What we're looking for is the analog signal produced by the microphone. Which should be a relatively small AC signal centered around 0 volts. However once you hook up your input 

The actual output of the sound detector is a combination of AC and DC signals. The AC signal is the audio output from the microphone and is the information we actually care about. However that AC signal is riding 