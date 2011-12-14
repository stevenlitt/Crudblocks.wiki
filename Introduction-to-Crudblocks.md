Welcome!

**Crudblocks** is the exciting new project from **Crudlabs**.

Crudblocks is a **MODULAR ROBOTIC DRUM SEQUENCING SYSTEM**.  It is currently based around of three types of modules: sequencer modules, solenoid drum modules, and control modules.  By daisy chaining a number of modules, it can create a sequence of any length, can make use of an endless number of robotic drums to sequence, and can add enough "controls" (knobs, switches, rotary encoders, etc) to control lots of parameters for the sequencers (tempo, swing, etc) and the drums (pwm, attack/decay, etc).

Each module has one input jack, and one output jack, and the modules are connected by a single daisy chain of DIN-5 MIDI cables.  The chain begins with a power module, which takes a 5v input and a 12v input.  This module sends 5v down the daisy-chained line to power the Arduinos, and sends 12v down the line to power the drums (solenoids, motors, etc).  This takes 4 of the DIN-5's 5 pins. The last pin is used to send and receive serial communication between modules.

The brains of the various modules are Arduino based.  As in, each uses one ATMega328 chip, programmed on a normal Arduino board, then pulled off and stuck onto an "Arduino on a Breadboard" circuit on each module.  Eventually, each module will have a USB jack for directly programming the ATMega.
<br /><br />
Here are some photos of the currently existing Arduino-based Crudblocks modules.

<img src="http://www.crudlabs.org/images/wiki/8step.jpg">
<br />_8 step sequencer module_<br /><br />
<img src="http://www.crudlabs.org/images/wiki/solenoid.jpg">
<br />_solenoid drum module_<br /><br />
<img src="http://www.crudlabs.org/images/wiki/double_solenoid.jpg">
<br />_double solenoid "drum roll" drum module_<br /><br />
<img src="http://www.crudlabs.org/images/wiki/sevenseg.jpg">
<br />_4x7 segment display + rotary encoder controller module_<br /><br />
<img src="http://www.crudlabs.org/images/wiki/power.jpg">
<br />_power module_<br /><br />
<img src="http://www.crudlabs.org/images/wiki/system.jpg">
<br />_a simple example of what a series of connected modules can look like:<br />
three 8 step modules creating a 24 step sequence<br />
one controller module setting tempo and current channel<br />
three solenoid modules and one double solenoid module_<br /><br />
...
<br /><br />
Several new modules, including some new and unique solenoid drums and electromechanical noisemakers, will be coming in the first half of 2012.
<br /><br />
Printed circuit boards for all modules, and the Eagle files used to create them, will also be posted here in the first half of 2012.
<br /><br />
If you have any comments or questions please get in touch at **lab@crudlabs.org**.