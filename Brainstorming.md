### Todo:

- [ ] User stories?
- [ ] Volumetric laser shader proof-of-concept

### Questions:

> What is the basic unit of laser control? 

From [Ether Dream protocol](http://ether-dream.com/protocol.html)


    struct dac_point {
        uint16_t control;
        int16_t x;
        int16_t y;
        uint16_t i;
        uint16_t r;
        uint16_t g;
        uint16_t b;
        uint16_t u1;
        uint16_t u2;
    };


> An X-Y move? 

No, the atomic unit of control is a signed 16 bit x and y value, and an unsigned 16 bit intensity, red, green, and blue value.

> Are individual moves linear, or is a curve applied in hardware?

Since we're not sending moves, but instead points, we have to calculate lots of things in order to successfully drive galvos.  For instance, to draw a line, you have to send a few dwell points at the beginning, subdivide the length of the line into N additional points, and then send a few dwell points at the end.

> The basic unit is a tuple of `(x, y, color)`, where color is usually RGB (but some projectors are monochrome, and some on the very high end have extra colors to give an extremely wide gamut). Laser people call this a "point", but "sample" would be a better term, since it's basically just a PCM stream that's then converted to analog by the DAC and fed into the laser projector. It's a lot like audio, but DC-coupled. Inside the projector, there's very little signal processing going on. The R, G, and B signals control the current through each set of laser diodes. The X and Y are used as the control input for the galvo drivers, which are PID control loops implemented in the analog domain with a whole bunch of opamps.

> The term "point rate", measured in kpps, can refer to two different things. One is the PCM sample rate of the digital-to-analog converter. The other is a measure of the performance of the galvos, in terms of an industry-standard test pattern (a defined sequence of samples): a galvo set being rated at "30 kpps" means "when you project the ILDA test pattern through this at 30 kpps, parts of it are distorted in a given way". (This roughly correlates with the -3dB point at a given signal magnitude, I think. Or maybe slew rate. I dunno.)

> The industry standard baseline for galvo performance is 30kpps, meaning "when you feed the test pattern to these at 30k samples per second, the output isn't overly distorted". This means that one generally also runs the DAC at 30ksps, though there's no good reason for that correlation to exist...

> Finally, a few things to watch out for: there's generally an offset on the order of 100uS ("a few points") between the galvos (X, Y) and the diode controllers (R, G, B) - the galvos lag behind. This can be compensated for by inserting a delay before the ADC, and/or by being conservative with the patterns (inserting dwell time at the beginning/end of lines, as Matt said).

> Hope that helps - I'm not sure what your electronics and signal processing experience are, so I may be talking at either too high or too low a level here. :)

Safety features: 
- confine to volume? Yes, absolutely.  We need to support projection zones
  - Software beam attenuation maps in Pangolin: http://www.laserist.org/Laserist/tech_tips_2.html
- What is guaranteed in hardware? Nothing

> Almost nothing. In terms of protecting you from the hardware: some lasers have "scan-fail protection", which monitors the galvo signals and turns off the lasers if the galvos aren't moving sufficiently in at least one axis. Many don't. Without scan-fail, if you send a fixed voltage to the X and Y inputs and full signal into the color channels, the laser will happily burn a hole in your wall. As for protecting the hardware from you: very little. If you send something really nasty into the galvos, like full-power white noise, the *best* case scenario is that overcurrent protection on the galvo driver board will trip. The worst-case scenario is that a mirror snaps.

- What do we not want to be liable for? 

How to FFT in nw.js. Web audio API? 

nw.js vs. Electron

Phaser vs. Three.js

### Crazy ideas:

Concept of generators and modifiers, stack to produce paths

Visual programming environment? Use Flood library?
Data types: path, number
Generators, modifiers, compositors
Audio reactivity nodes

OSC control of generator inputs / modifier params / compositor params

Modifiers:
Squeeze path around other path
Limit/mask
Vary speeds along path to thicken light around vertices
Modulate control points or speeds or position with sound

Five-finger Leap Motion OSC control demo

Feature to output masking path for laser cutter?

Is there a role for http://github.com/TonicAudio/Tonic (via Emscripten or native?)