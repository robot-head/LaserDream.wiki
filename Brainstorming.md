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

Safety features: 
- confine to volume? Yes, absolutely.  We need to support projection zones
  - Software beam attenuation maps in Pangolin: http://www.laserist.org/Laserist/tech_tips_2.html
- What is guaranteed in hardware? Nothing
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

