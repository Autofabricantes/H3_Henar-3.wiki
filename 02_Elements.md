02_Elements

This sections covers a description for each of the elements that have been developped for the **_Henar#3_** project (both final prototype and intermediate versions). This elements can be _HW_, _SW_ or _Mechanical_. The references used in this Wiki match the present files in the _GitHub_ repository.

***

## H3_MIDIController_Rev_3_MainBoard
The _H3_MIDIController_Rev_3_MainBoard_ is the main control board of the _H3_MIDIController_Rev_3_. It covers the following responsibilites:
* Control of the whole controller through the _Arduino Leonardo_ Microcontroller.
* Management of the HMI Elements and MIDI Messages (forwarded to the MIDI Executer) through the _Arduino Leonardo_ Microcontroller.
* Power supply input and power regulation of the whole MIDI Controller (Through **_J_PW_**).
* Connection of up to 32x _H3_SWPad_Rev_1, Rev_2, Rev_3_ (Through **_J_SW[00:31]_**).
* Connection of up to 01x _H3_MIDIController_Rev_3_PZBoard_ (Through **_J_PZBoard_**).
* Connection of up to 01x **_MIDI Jack_** (Through **_J_MIDI_**). This feature has not yet been tested.
It's aim is to be part of the first functional Henar#3 Prototype.
* Connection of up to 01x _**H3_MIDIController_Rev_3**__PZBoard (Through **_J_PZBoard_**).
### Change Log
The main changes of this revision H3_MIDIController_Rev_3_MainBoard compared to H3_MIDIController_Rev_2_Mainboard are:
* 


### Symbol
This element can be identified in documentation through the following symbol:

![](https://raw.githubusercontent.com/Autofabricantes/Henar-3/master/02_Elements/H3_MIDIController_Rev_3_MainBoard/00_Documentation/H3_MIDIController_Rev_3_MainBoard_2DRender_0.png)



***

# H3_SWPad_Small_Rev_3
The H3_SWPad_Small_Rev_3 is one of the main and most attractive elements of the Henar#3. It consist on a digital button with RGB LED illumination.
