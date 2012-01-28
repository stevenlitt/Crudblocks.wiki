Welcome!

**Crudblocks** is the exciting new project from **Crudlabs**.

Crudblocks is a **MODULAR ROBOTIC DRUM SEQUENCING SYSTEM**.  It is currently based around of three types of modules: sequencer modules, solenoid drum modules, and control modules.  By daisy chaining a number of modules, it can create a sequence of any length, can make use of an endless number of robotic drums to sequence, and can add enough "controls" (knobs, switches, rotary encoders, etc) to control lots of parameters for the sequencers (tempo, swing, etc) and the drums (pwm, attack/decay, etc).

Each module has one input jack, and one output jack, and the modules are connected by a single daisy chain of DIN-5 MIDI cables.  The chain begins with a power module, which takes a 5v input and a 12v input.  This module sends 5v down the daisy-chained line to power the Arduinos, and sends 12v down the line to power the drums (solenoids, motors, etc).  This takes 4 of the DIN-5's 5 pins. The last pin is used to send and receive serial communication between modules.

The brains of the various modules are Arduino based.  As in, each uses one ATMega328 chip, programmed on a normal Arduino board, then pulled off and stuck onto an "Arduino on a Breadboard" circuit on each module.  Eventually, each module will have a USB jack for directly programming the ATMega.
<br /><br />
Here are some photos of the currently existing Arduino-based Crudblocks modules.

<img src="http://www.crudlabs.org/images/wiki/8step.jpg">
<img src="http://www.crudlabs.org/images/wiki/pcb_8step.jpg">
<br />_8 step sequencer modules_<br /><br />
<img src="http://www.crudlabs.org/images/wiki/solenoid.jpg">
<img src="http://www.crudlabs.org/images/wiki/pcb_solenoid.jpg">
<br />_solenoid drum modules_<br /><br />
<img src="http://www.crudlabs.org/images/wiki/double_solenoid.jpg">
<br />_double solenoid "drum roll" drum module_<br /><br />
<img src="http://www.crudlabs.org/images/wiki/sevenseg.jpg">
<img src="http://www.crudlabs.org/images/wiki/pcb_sevenseg.jpg">
<br />_4x7 segment display + rotary encoder controller modules_<br /><br />
<img src="http://www.crudlabs.org/images/wiki/power.jpg">
<br />_power module_<br /><br />
<img src="http://www.crudlabs.org/images/wiki/system.jpg">
<br />_one example of what a series of connected modules can look like:<br />
three 8 step modules creating a 24 step sequence<br />
one controller module setting tempo and current channel<br />
three solenoid modules and one double solenoid module_<br /><br />
...
<br /><br />
More new modules will be coming in the first half of 2012:
<br /><br />**MIDI Translator module**, with proper MIDI spec optoisolated MIDI-IN, -OUT, and -THRU so an arrangement of Crudblocks modules can be controlled as a single MIDI instrument from other hardware and software, _[UPDATE 1/22/12: prototype done, pics coming soon]_
<br />**Memory module**, consisting of an EEPROM non-volatile memory chip, a rotary encoder knob, and a 7 segment display, allowing a user to save and load preset patterns into the sequencer modules, and
<br />**more new and unique solenoid drums and electromechanical noisemakers**
<br /><br />
Prototype PCBs are being ordered through <a href="http://dorkbotpdx.org/wiki/pcb_order">Dorkbot PDX</a>.  The first round was sent out January 2, 2012 with a two week turnaround time.  Pics will be posted here when they arrive, and as things progress. _[UPDATE 1/22/12: pcbs arrived, pics coming soon]_
<br /><br />
Designs for simple laser cut enclosures will be posted as they become available.  Likely January or February 2012.  These will be ordered from <a href="http://www.ponoko.com">Ponoko</a>.
<br /><br />
If you have any comments or questions please get in touch at **lab@crudlabs.org**.