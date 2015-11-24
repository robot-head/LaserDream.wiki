### Todo:

- [ ] User stories?
- [ ] Volumetric laser shader proof-of-concept

### Questions:

What is the basic unit of laser control? An X-Y move? Are individual moves linear, or is a curve applied in hardware?

Safety features: 
- confine to volume? 
  - Software beam attenuation maps in Pangolin: http://www.laserist.org/Laserist/tech_tips_2.html
- What is guaranteed in hardware? 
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

