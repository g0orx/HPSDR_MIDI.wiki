# HPSDR_MIDI

HPSDR-MIDI is a custom MIDI controller for HPSDR radios.

It uses an Arduino Due as the processor.

There are 7 endcoders (with switches).  One of the encoders is designed to be the VFO so uses one without indents.

There are 28 push button switches and an additional switch with an LED that is used as a 'Shift' button so that all the encoders nad switches can have dual uses.

The PCB includes pads for pull up resistors, but they are not required as the Arduino Due has internal pull up resistors that are enabled in the sketch.

All 7 encoders and 28 switches can be configured in the application software.  It has been tested with piHPSDR, linHPSDR, PowerSDR and Thetis.

## PCB

A simple 2 layer PCB has been designed and the Gerber files to manufacture it are included.  The board is designed to fit a Hammond 1455P2201 series enclosure.

![PCB Front](https://github.com/g0orx/HPSDR_MIDI/blob/main/photos/MIDI-1.1-front.png)

![PCB Back](https://github.com/g0orx/HPSDR_MIDI/blob/main/photos/MIDI-1.1-back.png)

## Early Prototype

![Early Prototype](https://github.com/g0orx/HPSDR_MIDI/blob/main/photos/MIDI-1.0.png)

## linHPSDR MIDI Dialog

![linHPSDR MIDI Dialog](https://github.com/g0orx/HPSDR_MIDI/blob/main/photos/linhpsdr-MIDI.png)