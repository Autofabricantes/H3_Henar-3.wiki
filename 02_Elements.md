02_Elements

This sections covers a description for each of the elements that have been developped for the **_Henar#3_** project (both final prototype and intermediate versions). This elements can be _HW_, _SW_ or _Mechanical_. The references used in this Wiki match the present files in the _GitHub_ repository.

***

## H3_MIDIController_Rev_3_MainBoard
The H3_MIDIController_Rev_3_MainBoard is the main control board of the H3_MIDIController_Rev_3. It covers the following responsibilites:
* Control of the whole controller through the Arduino Leonardo Microcontroller.
* Management of the HMI Elements and MIDI Messages (forwarded to the MIDI Executer) through the Arduino Leonardo Microcontroller.
* Power supply input and power regulation of the whole MIDI Controller (Through J_PW).
* Connection of up to 32x H3_SWPad_Rev_1, Rev_2, Rev_3 (Through J_SW[00:31]).
* Connection of up to 01x H3_MIDIController_Rev_3_PZBoard (Through J_PZBoard).
* Connection of up to 01x MIDI Jack (Through J_MIDI). This feature has not yet been tested.
It's aim is to be part of the first functional Henar#3 Prototype.
* Connection of up to 01x H3_MIDIController_Rev_3_PZBoard (Through J_PZBoard).
### Symbol
This element can be identified in documentation through the following symbol:

![](https://raw.githubusercontent.com/Autofabricantes/Henar-3/master/02_Elements/H3_MIDIController_Rev_3_MainBoard/00_Documentation/H3_MIDIController_Rev_3_MainBoard_2DRender_0.png)



***

# H3_SWPad_Small_Rev_3
The H3_SWPad_Small_Rev_3 is one of the main and most attractive elements of the Henar#3. It consist on a digital button with RGB LED illumination.
