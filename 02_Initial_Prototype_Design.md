# Initial Design:

## Pre-Simulated Prototype Drawing

Below is the initial drawing for the prototype design. I chose an Iquiescent of around 1-10mA, an Re of 22Ω, and a Vbe of 0.6V.

![image](https://user-images.githubusercontent.com/113714411/190713130-b073f7e6-2b06-4c04-a086-c4644558d37f.png)

## LTspice Simulation

### Initial LTspice Simulations

I added an input op-amp gain stage to the design and built the design in LTspice for simulations. See schematic and simulation below:

![image](https://user-images.githubusercontent.com/113714411/190714636-8bdf80e9-d251-4bf1-9a1d-5364dcf01003.png)

![image](https://user-images.githubusercontent.com/113714411/190714661-1044e789-2ed7-4f89-b748-e3d662121e11.png)

## Breadboard Prototype Build

From the LTspice simulation, I built up the circuit on a breadboard to test out the design.

![image](https://user-images.githubusercontent.com/113714411/190715203-eb7557ac-73ff-4f39-b5b9-bdd0d90e3528.png)

To test out a simple clean 1kHz sine wave audio signal, I went to YouTube ([link](https://www.youtube.com/watch?v=RUqIISudOL4)) for a 1kHz tone. I measured the output signal from the iPhone's audio jack (see waveform below):

![image](https://user-images.githubusercontent.com/113714411/190715745-d61c5d4a-3eac-40bc-a6ec-c509ad657f27.png)

The 1kHz signal actually read out as 2kHz (we don't really care about that though), and had a Vpk of around 185mVpk. I hooked this input signal into the amplifier with my MH40 headphones on the output and got the following signal waveform:

![image](https://user-images.githubusercontent.com/113714411/190716261-e0193995-7c2b-4ad7-aef8-9f568b986859.png)

This distortion had an amplitude of around 45mVpk which showed that there was something wrong with the design and some values needed to be tweaked. In addition, I noticed that my transistors were heating up and I was able to capture a thermal image of the parts.

![image](https://user-images.githubusercontent.com/113714411/190716575-44182bb4-da47-4d1b-ba25-9f9c8e16d7da.png)

102°F, yikes! I went through the circuit probing the relevant nodes in my amplifier output stage illustrated in the next drawing to determine what might be going wrong.

![image](https://user-images.githubusercontent.com/113714411/190716803-a8b26463-365b-4148-89df-fafe4460fc99.png)

![image](https://user-images.githubusercontent.com/113714411/190716850-dfeaae16-3116-4087-b02b-38d83c293134.png)

The Iquiescent was roughly 35mA which was way too high for transistors and I needed to adjust some component values in the circuit. I adjusted the Rbias resistors with 1.4kΩ to drop that Iquiescent to only a few mA. I also adjusted my feedback loop gain by changing R11 to 22kΩ.<br/>

With these adjustments, I got the final output signal to look like this:

![image](https://user-images.githubusercontent.com/113714411/190717918-5a45246b-cad2-4adb-b5fa-4af23145f3ea.png)

Although the output waveform was a bit bigger than I expected, the headphones still worked properly with the signal. Although, there was some clipping at max volume on the output which suggests I need to make a slight adjustment again to my feedback loop gain.


