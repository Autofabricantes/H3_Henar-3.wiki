# 02_Elements

This sections covers a description for each of the elements that have been developped for the **_Henar#3_** project (both final prototype and intermediate versions). This elements can be _HW_, _SW_ or _Mechanical_. The references used in this Wiki match the present files in the _GitHub_ repository.

Each Element is describeb following a fixed structure. If one Element does not apply for one of the regarded fields, this field appears empty.

* **General Description:** Contains a summary of the Element characteristics, purpose and task within the system.
* **Change Log:** Contains a simple description of the changes towards the previous versions of the element (if any).
* **Detected Problem os Improvement:** Contains a list and description of any problems or improvements detected, and their fix (if any).
* **Bill of Materials:** Contains a simplified version of the BOM (Bill of Materials), regardless most have a formal one in their Element folder in the repository.
* **Symbol:** Contains a renderized symbol of the Element, in order to identify it in diagrams or schematic representations.
* **Mechanical Information:** Contains a description of the most relevant mechanical aspects of the Element.

***

## H3_MIDIController_Rev_3_MainBoard
### General Description
The _H3_MIDIController_Rev_3_MainBoard_ is the main control board of the _H3_MIDIController_Rev_3_. It covers the following functions:
* Control of the whole controller through the _Arduino Leonardo_ Microcontroller.
* Management of the HMI Elements and MIDI Messages (forwarded to the MIDI Executer) through the _Arduino Leonardo_ Microcontroller.
* Power supply input and power regulation of the whole MIDI Controller (Through **_J_PW_**).
* Connection of up to 32x _H3_SWPad_Rev_1, Rev_2, Rev_3_ (Through **_J_SW[00:31]_**).
* Connection of up to 01x _H3_MIDIController_Rev_3_PZBoard_ (Through **_J_PZBoard_**).
* Connection of up to 01x **_MIDI Jack_** (Through **_J_MIDI_**). This feature has not yet been tested.
It's aim is to be part of the first functional Henar#3 Prototype.
* Connection of up to 01x _H3_MIDIController_Rev_3_PZBoard_ (Through **_J_PZBoard_**).

### Change Log
The main changes of this version of this element compared to the previous versions are:
* _H3_MIDIController_Rev_3_MainBoard_ includes the SWPad connections (it merges _H3_MIDIController_Rev_2_MainBoard_ and _H3_MIDIController_Rev_2_SWBoard_).
* _H3_MIDIController_Rev_3_MainBoard_ is designed and prepared to be manufactured at factory (It contains serigraphy and vias under component footprints).

### Detected Problems or Improvements
The detected problems and improvements detected for this element are:
#### Power Supply Problem (TODO)

### Bill of Materials BOM
A detailled BOM can be found in the Element files, this is a simplified text summary:

[HERE THE BOM]

### Symbol
This element can be identified in documentation through the following symbol:

[HERE AN IMAGE OF THE SYMBOL]

***

## NEW ELEMENT TEMPLATE
### General Description
The NEW ELEMENTis the main control board of the NEW ELEMENT. It covers the following functions:

### Change Log
The main changes of this version of this element compared to the previous versions are:

### Detected Problems or Improvements
The detected problems and improvements detected for this element are:

### Bill of Materials BOM
A detailled BOM can be found in the Element files, this is a simplified text summary:

[HERE THE BOM]

### Symbol
This element can be identified in documentation through the following symbol:

[HERE AN IMAGE OF THE SYMBOL]

***