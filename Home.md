# Ornaments & Crimes: Extended Firmware for the Ornament & Crime DIY eurorack module

Ornaments & Crimes extends the original firmware for the Ornament & Crime (O+C) DIY eurorack module designed by Max Stadler. O+C was originally designed as a digital ASR (analogue shift register) module, and the original firmware only performed that function. There is still an ASR function, now named _CopierMaschine_, in Ornaments & Crimes, but several other "apps" have been added. An "app" is a mode or specific function for the module, analogous to "apps" on a smartphone. However, O+C can only run one app at a time, although other apps can be selected in just a few seconds, on-the-fly, without having to reboot the module or toggle the power. 

The apps currently available in Ornaments & Crimes are:
- [_CopierMaschine_](#CopierMaschine) is an enhanced version of the original digital emulation of a four stage analogue shift register (ASR).
- [_Harrington 1200_](#harrington-1200) Basic neo-Riemannian tonnetz transformations, triggered by the digital (gate/trigger) inputs
- [_Automatonnetz_](#automatonnetz) Combines tonnetz transforms with a "vector" sequencer
- [_Quantermain_](#VierfStSpQuaMo) Quad quantiser for external voltages, or for quad built-in Turing Machines and May-Verhulst logistic map semi-random sources.
- [_Quadraturia_](#PolyLfo) Wavetable quadrature LFO
- [_Low-rents_](#low-rents) Dual Lorenz and Rössler generators (strange attractors)
- [_Piqued_](#piqued) Quad voltage-controlled envelope generator
- [_Dialectic Ping Pong_](#bouncing-balls) Quad bouncing ball envelope generators
- [_Viznutcracker, sweet!_](#bytebeats) Quad byte beat equation generators

For information about the O+C module hardware, including DIY build details, please start [here](https://github.com/mxmxmx/O_C/wiki/hardware-basics). In brief, the module uses the popular Teensy v3.1 or v3.2 board and associated firmware, which provides an ARM Cortex M4 processor to run in the Arduino development environment. The on-board 14-bit ADCs (analogue-to-digital converters) on the Teensy ARM chip are used for inputs,but a precision Texas Instruments 16-bit DAC chip is used for outputs. A 128 by 64 pixel monochrome OLED display is used, along with two rotary encoders and two push buttons. There are four digital inputs (gate or trigger inputs), four analogue CV inputs, and four analogue CV outputs. There are no digital (gate/trigger) outputs because these were not needed for the ASR function for which the O+C module was originally designed. 

For some implementation notes regarding the Ornaments & Crimes firmware, see [here](Implementation-Notes).

For the poem-mascot for this module, see [here](pity-this-busy-monster,-manunkind).

### Startup
The start-up phase is indicated by a line at the bottom of the display which progressively shrinks right-to-left. By default, following start-up phase, the module boots into the last saved app, unless one of the encoders is held down:
- hold down the Left encoder: Boot into calibration mode (unchanged from the original O+C firmware)
- hold down the Right encoder: Enter the app selection menu

### App Selection
The app selection menu can be reached either when the module is first powered on, as described above, or by depressing the right encoder for two seconds or longer (a long press) during normal use.

- Turn the right encoder to select an app
- Press the right encoder to switch to the selected app
- Long press the right encoder (>2s) to save the module state and make the selected app the default at the next boot. This also saves the current settings of all apps.
- Pressing the Up button (the upper button to the right of the display) toggles encoder acceleration on and off (there is no visual indication of this). Encoder acceleration increases the amount by which values are incremented or decremented on each encoder rotational click when you are rapidly spinning the encoder, rather than advancing it slowly one click at a time. This speeds up sweeping across the full range of values, while still retains full precision when moving the encoder one step at a time.

The settings are saved in (written to) the Teensy EEPROM storage and uses a basic form of wear-levelling. EEPROM memory can only be written to a certain number of times before it becomes unreliable. The EEPROM storage on the Teensy 3.x used in O+C is good for at least 100,000 write cycles, and probably a lot more. The wear levelling ensures that each memory location in the EEPROM is only re-written every third time settings are saved. Therefore, you are very unlikely to wear out the EEPROM memory in the Teensy processor in your O+C module with normal use. If you do, then just buy a new Teensy processor (at a cost of about US$20)! However, the encoders are more likely to wear out long before you need to do that.

## CopierMaschine
Should work the same as the original ASR firmware.
Some code was moved around and/or bludgeoned to work with the app switching.

## Harrington 1200

This is a relatively straight-forward implementation of the neo-Riemannian transformations for generating chord progressions (.

The mode of the root chord is set in the menu (`mode`) to either major or minor, and the trigger inputs are used to apply the P, L or R transformations. TR1 resets back to the root.

If multiple triggers are received, the reset always has priority, then all triggered transforms are applied. The order in which they are applied can be set in the menu.

The transformations themselves are quite simple, and "reversible" i.e. applying them twice returns the original triad. The following basic tranformations are used here:

- P (Parallel): Moves the third up or down a semitone, so P(Cmaj) = Cmin, P(Cmin) = Cmaj.
- L (Leittonwechsel): Converts a major triad to a minor by shifting the root down a semitone and making the third the root, or from minor to major by moving the fifth up a semitone to become the root.
- R (Relativ): Converts a major triad to it's relative minor, or a minor triad to it's relative major.

Internally, the triad is stored in a neutral form (basically just offsets) so the chord voicing is preserved and it can be shifted easily to the quantized root note, and inversions created on-the-fly. For an alternate implementation, see the documentation of the [Tonnetz Sequent](http://www.noiseengineering.us/tonnetz-sequent/).

Thanks to Tim Churches (aka bennelong.bicyclist) for the screensaver visualisation! Much better than my columns of numbers ;)

### Settings
|Setting|Meaning|
|---|---|
|`transpose`|Shift root/triad in semitones|
|`mode`|Mode of root triad, either `maj` or `min`|
|`inversion`|Chord inversion (can be offset by CV)|
|`trigger prio`|Order in which transforms are applied if multiple triggers clocked simultaneously (not all combos currently implemented)|
|`output`|Output mode, with the default being `chord`, or use `tune` to output the quantized root on all four DAC channels|


### Controls
|Control|Function|
|---|---|
|Left encoder (turn)| Select parameter |
|Left encoder (press)| Toggle display of note # or names (note: the names are simplest possible mapping, so no enharmonic substitutions)|
|Left encoder (long)|Reset to defaults|
|Right encoder (turn)| Change parameter value|
|Right encoder (press)| Select next parameter|
|Up|Chord inversion +1|
|Down|Chord inversion -1|


### IO
|IO|Function|
|---|---|
|TR1|Reset to root triad|
|TR2|P transform|
|TR3|L transform|
|TR4|R transform|
|CV1|Root note|
|CV4|Chord inversion|
|A | Quantized root|
|B, C, D| Transformed & inverted triad|

## Automatonnetz

This mode uses the transformations implemented in Harrington 1200, with the sequence of transformations  determined not through triggers, but by navigating a 5x5 grid of cells. On each clock  input the `dx` and `dy` (hence "vector" sequencer) values are added to the current position to determine the next cell. The position simply wraps around when an edge is hit, so "backwards" motion is also possible. The position and movement can also be fractional, allowing for clock divisions and all kinds of patterns.

Each cell can contain a transformation (or reset) as well as other parameters. In this mode, there are three additional transforms available, which can be represented as a combination of the basic three transforms:

- S (Slide): *LPR*, example S(Cmaj) = C#min
- H (Hexatonic): *LPL*, example H(Cmaj) = A-min
- N (Nebenverwandt): *RLP*, example N(CMaj) = Fmin

The implementation computes these in a single transform step however, not sequentially.


### Controls
|Control|Function|
|---|---|
|Left encoder (turn)| Select cell|
|Left encoder (press)| Toggle between editing grid or cell settings|
|Left encoder (long)|Clear/reset grid (depends on `clr` setting)|
|Right encoder (turn)| Change parameter value|
|Right encoder (press)| Select next parameter|
|Up|Reset grid|
|Down|Clock grid|


### Grid settings
Setting | Meaning |
| --- | --- |
`dx` | Amount of movement along x-axis (horizontal) per clock |
`dy` | Amount of movement along y-axis (vertical) per clock |
`mode` | Mode of root triad, either `maj` or `min` |
`octave` | Move outputs up/down in octave steps
`outA` | Switch output mode of channel A: `root` outputs root note, `trig` outputs a trigger when the triad is transformed, `arp` arpeggiates the triad, `strm` arpeggiates once when the triad is transformed
`clr` | Sets how the grid is cleared on long-press of left encoder. `zero` clears the grid, `rT` fills with random transforms, `rTev` sets each cell's event to `randT`


### Per-cell settings

|Setting | Meaning |
|---|---|
| `tra` | Determines the transform that is applied when this cell is active; special values are `@` (reset) and `*` (no transform)|
| `off` | Offset in semitones applied while this cell is active |
| `inv` | Inversion of the transformed triad |
| `evt` | Event that is applied when the cell is left (i.e. on the next clock after the cell's transform is applied). Valid values are `none` (nothing happens) and `rndT` (transform is set to a random value) |

### Jack assignment

IO|Function|
--- | --- |
TR1 | Clock
TR2 | Arpeggio clock (if mode is `arp` or `strm`)
TR3 | 
TR4 | If high, inhibits arpeggio clock
CV1 | quantized as root note of triad (before transform)
CV2 |
CV3 | 
CV4 | Modulate triad inversion
A | Depending on mode: quantized root, arppegio, trigger out
B, C, D | Triad after transformation


## Quantermain

Initially, this was more of a test of the app "framework" using the same quantization as the original ASR firmware, but on four channels. It has now been extended to integrate the quantizer from Mutable Instruments [Braids](https://github.com/pichenettes/eurorack/blob/master/braids/quantizer.h) which allows for more flexible scales (48 are included).

The output accuracy should be excellent, however some more work may be necessary to calibrate the input side to get better accuracy. The input side uses the Teensy internal ADCs.


|Channel|IO
|---|---|
|1| TR1 + CV1 -> A
|2| TR2 + CV2 -> B
|3| TR3 + CV3 -> C
|4| TR4 + CV4 -> D

### Controls
|Control|Function|
|---|---|
|Left encoder (turn)| Select channel, or scale in edit mode|
|Left encoder (press)| Toggle between channel select and scale edit|
|Left encoder (long)|Set selected scale and current root to all channels|
|Right encoder (turn)| Change parameter value|
|Right encoder (press)| Select next parameter|
|Up|Octave +1 for current channel|
|Down|Octave -1 for current channel|

### Available settings (per-channel)
|Setting | Meaning |
|---|---|
|`scale`|Current scale|
|`root`|Root note for scale|
|`update`|`cont` samples and quantizes the input CV continuously, `trig` only when a trigger is received|
|`transpose`|Offset output note in scale (after quantization)|
|`octave`|Shift output|
|`source`|Select CV input used; if not current channel, CV is added to transpose|
|`fine`|Fine tune the DAC output value|

## Quadraturia

A quick port of Mutable Instruments [Frames' Easter egg LFO mode](https://github.com/pichenettes/eurorack/tree/master/frames), but adding voltage control over three of the four parameters (as well as frequency/rate) of the LFO). Since the background ISR runs at 16.6KHz instead of 32KHz (128/4) on Frames, the behaviour may not be identical, but it is nonetheless a very useful modulator. For a description of what it might approximately do (assuming I didn't bungle it too much), see the [Frames Manual](http://mutable-instruments.net/modules/frames/manual)...

- Outputs are just raw uint16_t values, these should probably be scaled
- No input CVs or triggers used

|IO|Function|
|---|---|
|A, B, C, D | LFO channels

### Settings
Setting | Meaning |
| --- | --- |
|`FREQ` | Frequency, range is 0-255 |
|`SHAPE`| controls the waveform|
|`SHAPE SPREAD`|difference in wavetable position between each channel|
|`SPREAD`|phase or frequency offset between each channel|
|`COUPLING`|phase-modulation “bleed” between each channel|

## Low-rents

A quick port of the Lorenz generator from the Mutable Instruments Stream Easter egg, plus Rössler generators as well.

## Piqued

A port of the envelop generator functions from Mutable Instruments Peaks.

# Thanks, acknowledgements, and sources of inspiration and ideas
- mxmxmx for creating the module :)
- Tim Churches (aka bennelong.bicyclist) suggested the Tonnetz stuff in the first place and naming the Harrington 1200.
- Automatonnetz sequencer heavily inspired by fcd72: https://dmachinery.wordpress.com/2013/01/05/the-vector-sequencer/
- Stephen from Noise Engineering for helpful notes and info
- Olivier Gillet for the quantizer code in Braids and the Frames PolyLfo

## B1 Known Issues/work-in-progress
- Note names and input/output voltage may not match in Harrington 1200/Automatonnetz modes
- Root quantization and output not verified yet
- ~~No chromatic scale in quantizer mode (see [roadmap](#roadmap))~~

# Roadmap
- More flexible quantizer implementation in 4x mode
 - ~~SCALA-style scale definitions~~ => using Braids' quantizer
 - ~~Check hysteresis/ADC jitter since I've been able to find settings where it's "stuck" between two steps in cont mode~~ => internally ADC sampling/smoothing improved, seems good enough
 - bit-mask or other way to choose which notes in scale are active
 - ~~(meaningful) linking of channels and/or offsets?~~ => Source CV is selectable, original source is used as transpose
- Extend tonnetz to support other chord modes (augmented, diminished) and maybe more transforms?
- CV control of dx/dy and other parameters
- Note grid sequencer (TBD)